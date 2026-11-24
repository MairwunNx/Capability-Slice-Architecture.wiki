# Effects

An effect is how the logic asks the outside world to do something. Navigation, a snackbar, a share sheet, an analytics event: each leaves a capability as data, and only the host performs it. This page explains why that single door matters and how it behaves.

## One door out

A capability returns effects in its decision and never performs them:

```kotlin
data class OpenAuthor(val authorId: Long) : Effect
data object ShowLikeError : Effect
data class TrackLike(val liked: Boolean) : Effect

onIntent<AuthorClicked> { state, _ -> Decision(state = state, effect = OpenAuthor(state.authorId)) }
```

The host maps each effect type to a handler:

```kotlin
on<OpenAuthor> { router.openAuthor(it.authorId) }
on<ShowLikeError> { snackbar.show("Couldn’t save the like") }
on<TrackLike> { analytics.log("like", mapOf("liked" to it.liked)) }
```

Because effects are data, a test checks them as data: “the tap on the author returns `OpenAuthor(42)`”. No router double, no analytics mock. And because only the host performs them, the router and the snackbar exist in one place on the screen.

## Analytics is an effect too

An analytics call is a side effect like any other. A capability returns `TrackLike`, and the host sends it to whatever SDK the app uses. A test then proves that a tap produces the right event, which a direct call inside the logic can’t show.

## How delivery works

- **Each effect reaches the host once.** The outbox has one consumer. Two collectors would split the effects between them, so the host collects once per screen.
- **Effects wait for the host.** While the screen is stopped, effects stay in the outbox and leave when the host collects again. A navigation on a stopped screen is worse than a delayed one.
- **Every effect needs a handler.** An effect nobody handles is a bug, and the host reports it.
- **A handler is quick.** The host handles effects one after another, so a handler that waits, such as a snackbar until it closes, blocks the navigation behind it. Launch the waiting part separately, or better, describe the async part as a [work](Work-as-data) in the capability.
- **A failing handler doesn’t stop the others.** The host reports the failure and moves on to the next effect.

## Effect or signal?

An effect leaves the screen’s logic for good. If the logic needs to know how it ended, that answer comes back as a signal. A picker screen returns the chosen photo, and the host sends it into the runtime as `PhotoPicked`. So the round trip stays visible: an effect out, a signal in.

Talk between capabilities on the same screen never goes through effects. That is what signals are for, see [rule 3](Five-rules#3-the-runtime-is-the-only-bus).
