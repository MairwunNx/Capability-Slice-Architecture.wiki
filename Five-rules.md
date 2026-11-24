# Five rules

Five rules keep capabilities apart and the host thin. Each rule below comes with code that breaks it and code that follows it. The broken code is a sketch of the mistake and doesn’t compile. The fixed code runs on [Capsa](https://github.com/MairwunNx/Capsa). The examples use one screen: a post with a like, comments, and a reply form.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/rules-dark.svg">
  <img alt="The five rules: slice by scenario, the host assembles and doesn’t think, the runtime is the only bus, side effects live at the edge, keep the decider small" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/rules-light.svg">
</picture>

| # | Rule | What it means |
|---|---|---|
| 1 | **Slice by scenario** | A capability owns a user scenario: a like, a search, a timer. Never a layout block. |
| 2 | **The host assembles, it doesn’t think** | The UI entry point collects slices, sends intents, and performs effects. It holds no product conditions. |
| 3 | **The runtime is the only bus** | A capability never imports another one or reads its slice. They talk through facts. |
| 4 | **Side effects live at the edge** | The logic describes navigation, snackbars, and analytics as effects, and the host performs them. The router and the snackbar themselves never get into the logic. |
| 5 | **Keep the decider small** | About 150 lines or 12 facts. Past that, split the capability. |

## 1. Slice by scenario

A layout block is how the screen looks today. A scenario is what the user does, and it often spans several blocks. The like button sits on the post and on every comment, but liking is one scenario: a tap, a request, a rollback.

❌ **Broken on purpose, don’t copy it.** One capability per block. The like logic lives twice and drifts apart:

```kotlin
val header = capability<HeaderSlice, HeaderIntent, HeaderSignal>(name = "header", initial = HeaderSlice()) {
    onIntent<PostLikeClicked> { state, _ -> /* optimistic like, request, rollback */ }
}
val commentList = capability<CommentsSlice, CommentsIntent, CommentsSignal>(name = "comments", initial = CommentsSlice()) {
    onIntent<CommentLikeClicked> { state, intent -> /* the same like again, slightly different */ }
}
```

✅ One capability per scenario. It handles the like wherever the button sits:

```kotlin
context(_: CapabilityScope)
fun likes() = capability<LikesSlice, LikeIntent, Nothing>(name = "likes", initial = LikesSlice()) {
    onIntent<LikeClicked> { state, intent ->
        // intent.target is the post or a comment
        val liked = if (intent.target in state.liked) state.liked - intent.target else state.liked + intent.target
        Decision(state = state.copy(liked = liked))
    }
}
```

## 2. The host assembles, it doesn’t think

The host connects pieces. A condition that means something for the product belongs in a capability, where a test sees it.

❌ **Broken on purpose, don’t copy it.** The host decides when to show the paywall:

```kotlin
on<OpenReplies> {
    if (user.isPremium || post.replies < 3) router.openReplies(post.id) else router.openPaywall()
}
```

✅ The capability decides and returns the right effect. The host only performs it:

```kotlin
// in the capability
context(_: CapabilityScope)
fun replies() = capability<RepliesSlice, RepliesIntent, Nothing>(name = "replies", initial = RepliesSlice()) {
    onIntent<RepliesClicked> { state, _ ->
        val effect = if (state.premium || state.replies < 3) OpenReplies(state.postId) else OpenPaywall
        Decision(state = state, effect = effect)
    }
}

// in the host
val handlers = effectHandlers {
    on<OpenReplies> { router.openReplies(it.postId) }
    on<OpenPaywall> { router.openPaywall() }
}
```

## 3. The runtime is the only bus

Two capabilities that call each other become one capability in two files. Facts keep them apart: one publishes a signal, and any number of others react.

❌ **Broken on purpose, don’t copy it.** The form reads the slice of the comments and calls them directly:

```kotlin
onIntent<ReplySent> { state, intent ->
    val known = comments.state.value.items // reads a neighbour’s slice
    comments.refresh()                     // calls a neighbour
    Decision(state = state.copy(text = ""))
}
```

✅ The form reports what happened, and the comments react on their own:

```kotlin
context(_: CapabilityScope)
fun replyForm() = capability<ReplyFormSlice, ReplyFormIntent, ReplyFormSignal>(name = "replyForm", initial = ReplyFormSlice()) {
    onIntent<ReplySent> { state, intent -> Decision(state = state.copy(text = ""), signal = ReplyPosted(intent.reply)) }
}

context(_: CapabilityScope)
fun comments() = capability<CommentsSlice, Nothing, Nothing>(name = "comments", initial = CommentsSlice()) {
    onSignal<ReplyPosted> { state, posted -> Decision(state = state.copy(items = state.items + posted.reply)) }
}
```

## 4. Side effects live at the edge

The logic says what should happen outside, as data. Only the host touches the router, the snackbar, and the analytics SDK. So the logic tests without them, and the host stays the one place that knows the platform.

❌ **Broken on purpose, don’t copy it.** The capability holds a router and an analytics client:

```kotlin
context(_: CapabilityScope)
fun likes(api: LikeApi, router: Router, analytics: Analytics) = capability<LikesSlice, LikeIntent, LikeSignal>(name = "likes", initial = LikesSlice()) {
    onSignal<LikeFailed> { state, _ ->
        router.showSnackbar("Couldn’t save the like")
        analytics.log("like_failed")
        Decision(state = state.rolledBack())
    }
}
```

✅ The capability returns effects, and the host performs them:

```kotlin
context(_: CapabilityScope)
fun likes() = capability<LikesSlice, LikeIntent, LikeSignal>(name = "likes", initial = LikesSlice()) {
    onSignal<LikeFailed> { state, _ -> Decision(state = state.rolledBack(), effects = listOf(ShowLikeError, TrackLikeFailed)) }
}
```

[Effects](Effects) explains the door they leave through.

## 5. Keep the decider small

A capability that handles thirty facts is the big view model again, only renamed. About 150 lines or 12 facts is the point where you look for a second scenario inside it.

❌ One capability handles the comments, their search, their sorting, and the reply form.

✅ Four capabilities: `comments`, `commentSearch`, `sorting`, and `replyForm`. They talk through facts, such as `QueryChanged` and `ReplyPosted`.

The numbers are a guide, not a law. A capability of 40 lines with 14 tiny reactions is fine. One of 300 lines with 6 reactions hides a second scenario.

## One more promise

Every capability declares the facts it handles, and the runtime never delivers the rest. So a new fact can’t silently break a scenario that never asked for it.
