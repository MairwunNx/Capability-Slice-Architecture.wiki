# Boundaries

A capability is pure, yet a screen needs a network, a database, and other screens. Boundaries are how CSA connects the two without letting the outside world into the logic. This page covers ports and wiring, talk between capabilities, and talk between screens.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/boundaries-dark.svg">
  <img alt="Boundaries: a capability calls its ports, and the wiring builds them from real code. On one screen, capabilities talk through signals in the runtime. Between screens, a shared source carries the data, and each screen reads it through a port" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/boundaries-light.svg">
</picture>

## Ports

A port says what a capability needs, in the capability’s own words. It is a class of plain functions:

```kotlin
class LikePorts(
    val setLiked: suspend (postId: Long, liked: Boolean) -> Int,
    val isPremium: suspend () -> Boolean,
)
```

The capability calls ports only inside a [work](Work-as-data). It never imports a use case, a repository, or a platform API. So a test passes lambdas, and the capability can move to another screen or another app without its data layer.

## Wiring

The wiring sits on the other side of the port. It builds ports from the app’s real code:

```kotlin
fun likePorts(posts: PostRepository, billing: Billing) = LikePorts(
    setLiked = { id, liked -> posts.setLiked(id, liked).likes },
    isPremium = { billing.plan() == Plan.Premium },
)
```

The wiring only translates types and calls. A condition that means something for the product moves into the capability, where a test sees it. If the wiring needs a test of its own, it holds logic that belongs elsewhere.

Any DI container works, or none at all. The container builds the ports and hands them to the host. The capability never sees it.

## Inside a screen

Capabilities on one screen talk through facts and nothing else. One returns a signal in its decision, and every capability that handles that signal reacts. The sender doesn’t know who listens, and a listener doesn’t know who sent it.

A capability may listen to a neighbour’s signals but never reads its slice or imports its code. If it needs a neighbour’s data, the neighbour publishes a signal that carries it.

## Between screens

Each screen has its own runtime and its own queue, and facts never leave their screen. Screens share data through a common source in the app, such as a repository or a shared stream, and each capability sees that source as a port.

- **State or event?** A value (“how many points the user has”) is a state stream: a screen that opens later gets the current value at once. A one-time event (“the reply was sent”) is an event stream: a screen that isn’t listening misses it. When unsure, choose state.
- **Publish inside a work** through a port. **Subscribe with a stream** that starts with the screen and turns each value into the screen’s own signal.
- **Keep the flow one way.** The runtime can’t catch a cycle between screens, and the order between them isn’t guaranteed.
- **The source of truth is a repository.** Shared streams don’t survive process death.

The result of a screen opened for an answer, such as a picker, comes back through the host as a signal. [Effects](Effects#effect-or-signal) shows the round trip.

## Between features

When a capability of one feature needs data from another feature, the contract lives in an API module of that feature, in domain terms: a repository interface or a stream of domain values. It is never a fact of a screen. Facts are the private language of one screen.
