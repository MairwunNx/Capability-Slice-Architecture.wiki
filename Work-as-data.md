# Work as data

A capability never starts a coroutine, a request, or a timer. It describes the work as data, and the runtime runs it. This page explains what that description holds and what the runtime promises in return.

## What a work is

A work has four parts:

- a **key** that names it inside its capability
- a **policy** that says what a second start under the same key does
- a **source:** a one-shot block that ends with one signal, or a stream that sends a signal for each value
- an **error handler** that turns a failure into a signal.

```kotlin
private val SEARCH = WorkKey("search")

onIntent<QueryChanged> { state, intent ->
    Decision(
        state = state.copy(query = intent.query),
        work = work(key = SEARCH, onError = { SearchFailed }, debounce = 300.milliseconds) {
            ResultsLoaded(api.search(intent.query))
        },
    )
}
```

Keys belong to their capability. Two capabilities that both use the key `load` never touch each other’s works.

## Policies

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/work-policies-dark.svg">
  <img alt="Three policies on a timeline: Latest cancels the running work and runs the newest, KeepExisting ignores new starts while a work runs, Parallel runs every start" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/work-policies-light.svg">
</picture>

| Policy | A second start under the same key | Use it for |
|---|---|---|
| **Latest** | Cancels the running work and starts the new one | Search, refresh, anything where the newest request wins. The default |
| **KeepExisting** | Ignored while the first one runs | An initial load, a submit button |
| **Parallel** | Runs next to the first one | Independent jobs. A cancel by the key stops all of them |

A decision can also cancel works by key, without starting anything. Cancellation isn’t an error: a cancelled work sends no signal at all.

## Stale signals

A request answers late, after the user has asked for something else. In CSA the runtime handles this, not your code. When a work is cancelled or replaced under **Latest**, the runtime revokes its run, and any signal of that run that arrives later, or still waits in the queue, never reaches a capability.

So a capability needs no request ids and no “is this answer still current” checks. The search for “ca” can’t overwrite the results for “cat”.

## Failures become state

Every work chooses its own failure signal, so a failure turns into state instead of disappearing. A reaction to `SearchFailed` shows an error in the slice, and a test checks that slice. When the error handler itself throws, that is a bug in the contract, and the runtime reports it.

Debounce and retries are parameters of the work, not a manual `delay` or a loop in the block. The runtime sees them, so it can cancel a debounce on a newer start and show the retries in its journal. A retry runs the whole block again. A call that must not run twice, such as a payment, gets a work of its own, and only a work that is safe to repeat gets a retry.

A subscription the user can’t see, such as a timer on a screen in the back stack, may pause while the screen is hidden. When the screen comes back, the stream starts again from the current value.

## The honest optimistic like

The [README](https://github.com/MairwunNx/Capability-Slice-Architecture#one-capability-one-test) rolls a failed like back to the opposite of what is shown. That is fine for one tap. With two quick taps it lies:

1. The first tap shows the like and starts request A: “liked”.
2. The second tap removes it and starts request B: “not liked”. **Latest** cancels A on the client, but A may have reached the server already.
3. B fails. The simple rollback flips the heart back to “liked”, the state after the first tap. The server may never have stored it.

The honest version keeps two things in the slice: what the user sees and what the server last confirmed. Each request sends the target value, not “toggle”, so repeating it is safe. A failure goes back to the confirmed value and asks the server for the truth, because the cancelled request might have landed.

```kotlin
data class Like(val liked: Boolean = false, val likes: Int = 0)
data class LikeSlice(val shown: Like = Like(), val confirmed: Like = Like())

sealed interface LikeIntent : Intent
data object LikeClicked : LikeIntent

sealed interface LikeSignal : Signal
data class LikeSettled(val like: Like) : LikeSignal // what the server holds now
data object LikeFailed : LikeSignal
data object LikeUnknown : LikeSignal

data object ShowLikeError : Effect

fun interface LikeApi {
    suspend fun setLiked(liked: Boolean): Like
}
fun interface LikeReader {
    suspend fun current(): Like
}

private val SAVE = WorkKey("save")

context(_: CapabilityScope)
fun likes(api: LikeApi, reader: LikeReader) = capability<LikeSlice, LikeIntent, LikeSignal>(name = "likes", initial = LikeSlice()) {
    val works = object {
        fun save(liked: Boolean) = work(key = SAVE, onError = { LikeFailed }) { LikeSettled(api.setLiked(liked)) }
        fun read() = work(key = SAVE, onError = { LikeUnknown }) { LikeSettled(reader.current()) }
    }

    onIntent<LikeClicked> { state, _ ->
        val liked = !state.shown.liked
        val shown = Like(liked, state.shown.likes + if (liked) 1 else -1)
        Decision(state = state.copy(shown = shown), work = works.save(liked))
    }
    onSignal<LikeSettled> { _, settled -> Decision(state = LikeSlice(shown = settled.like, confirmed = settled.like)) }
    // A cancelled request may have reached the server, so ask it instead of guessing.
    onSignal<LikeFailed> { state, _ -> Decision(state = state.copy(shown = state.confirmed), effect = ShowLikeError, work = works.read()) }
    onSignal<LikeUnknown> { state, _ -> Decision(state = state) }
}
```

Why it holds:

- **Only the newest answer counts.** The save and the read share one key under **Latest**, so a new tap cancels whatever runs, and the runtime drops its late answer.
- **The rollback shows only what the server confirmed.** It never invents the state after the first tap.
- **The read settles the doubt.** If request A landed after all, the read brings the heart back to “liked”, now with the server’s word for it.
- **When even the read fails,** the screen keeps the last confirmed value, the safest guess it has.

The capability still makes no call itself, so a test drives all of it with two fake lambdas and a virtual clock.
