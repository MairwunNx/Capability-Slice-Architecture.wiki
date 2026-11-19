# Structure

A CSA screen has the same package tree everywhere, so you find a scenario by its name and a rule break by its import. This page shows that tree and the direction its dependencies go.

## The tree of a screen

```text
post/
├── business/                      no UI framework, no navigation, no host
│   ├── capabilities/
│   │   ├── like/
│   │   │   ├── LikeCapability.kt  the reactions
│   │   │   ├── LikeFacts.kt       its intents, signals, and effects
│   │   │   ├── LikeSlice.kt
│   │   │   ├── LikePorts.kt
│   │   │   └── LikeTrack.kt       its analytics effects
│   │   ├── comments/
│   │   ├── replyform/
│   │   └── Refreshed.kt           a screen-wide fact, only when two or more capabilities listen to it
│   └── wiring/
│       ├── LikePortsWire.kt       builds ports from real code
│       └── CommentsPortsWire.kt
└── presentation/
    ├── PostHost.kt                installs capabilities, performs effects
    ├── PostScreen.kt              the UI
    ├── projection/                slice → UI model
    ├── state/                     joins slices into the screen’s UI model
    └── effects/                   effect handlers the host keeps
```

Each capability lives in a package of its own, with its facts, its slice, and its ports. That package is the whole scenario: you can read it, review it, and move it on its own. Facts sit with the capability that owns them, not on the screen level, so a second screen can reuse the capability as it is.

## Dependencies go one way

```text
presentation  →  business/wiring  →  business/capabilities
```

No import goes back. A capability knows nothing about the wiring, and the wiring knows nothing about the UI.

| In | Never import |
|---|---|
| `business/capabilities` | the UI framework, navigation, the DI container, use cases and repositories, another capability’s package, platform resources and context, the clock |
| `business/wiring` | the UI framework, the host, navigation |
| `presentation` projections | DI, the router, domain calls |
| the host | product conditions, domain calls |

A rule that a linter checks stops being a review comment. Teach your architecture linter these boundaries, and fix the structure when it complains instead of suppressing the finding.

## How big to start

One host and one capability is a perfectly good screen. Add a capability when a second scenario appears, not for decoration. Split one when it outgrows [rule 5](Five-rules#5-keep-the-decider-small).

Keep a new screen in its existing module. Move a capability into a shared module only when a second screen needs it: the package is already isolated, so the move is a folder move.

## Names

- A capability is named after its scenario, by a noun: `like`, `search`, `timer`, not `likeManager`.
- A fact says what happened, in the past tense or as a noun phrase: `LikeClicked`, `ResultsLoaded`, `ReplyPosted`.
- An effect says what to do: `OpenAuthor`, `ShowLikeError`, `TrackLike`.
