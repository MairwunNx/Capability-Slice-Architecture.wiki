# Tradeoffs

CSA solves the big screen with many scenarios. It doesn’t solve everything, and it charges for what it does solve. Know these costs before you start.

## What CSA doesn’t solve

- **Your domain.** Filtering by a feature flag, comparing a deadline with server time, merging three sources: this logic belongs to a use case in the domain layer, which hands a capability a ready model. CSA only leaves it no room in the capability.
- **Navigation.** CSA says navigation leaves the logic as an effect. Which router performs it, and how the back stack looks, is up to the app.
- **Dependency injection.** Any container works, or none. CSA only asks that capabilities never see it.
- **Persistence.** A slice may survive process death, but the source of truth for data is still a repository.

## What CSA costs

- **More files.** A screen with three widgets costs more in CSA than in a plain view model. CSA pays off at three or more independent scenarios, or when a scenario should move to another screen.
- **A longer path to read.** “A tap, a decision, a work, a signal, a decision” is longer than a method call. A journal of facts and decisions in debug builds, and the history in crash reports, shorten the hunt.
- **A vocabulary to learn.** Intent, signal, slice, work, effect: every newcomer learns them before the first change. The [Vocabulary](Vocabulary) is short on purpose.

## Limits by design

- **Slices update one after another.** One fact can change two slices, and the UI may draw the combination between the two updates once. If that combination must never appear, the two pieces of state belong in one slice.
- **Effects have one consumer.** The host collects them. If two parts of the app need to react, the effect leads to a signal or a shared source instead of a second channel.
- **Order between screens isn’t guaranteed.** Each screen has its own queue, and the runtime can’t catch a cycle between screens. Keep the flow between screens one way, see [Boundaries](Boundaries#between-screens).
- **A decision must stay fast and pure.** Anything that touches the network, the disk, or the clock becomes a [work](Work-as-data) or arrives through a port.
- **Shared streams don’t survive process death.** Data that must come back lives in a repository.
