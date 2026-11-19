# Why

Small screens are fine in any architecture. The pain starts when a screen carries a real product scenario, and that is where most architectures quietly give up. This page shows the shape of that pain and what CSA changes about it.

## One class owns the screen

You know the shape:

```text
PostScreen
├── PostViewModel.kt     # 1 200 lines, 9 state flows, 30 public methods
├── PostUiState.kt       # one giant data class nobody can build in a test
└── PostScreen.kt        # a composable that also decides things
```

The screen shows a post with a like, comments, a search over them, a timer for a live event, and a reply form. Each of these is a scenario of its own, and all of them live in one class. Here is what goes wrong:

- **Every change touches someone else’s scenario.** Twelve independent scenarios share one class, one state, and one set of private helpers.
- **State spreads across many flows.** The invalid combinations of them are exactly the ones that ship.
- **Navigation starts from three places:** a command channel, a callback, and the view model itself.
- **Async work starts inline.** Whether the second tap cancels the first request depends on whoever wrote that method.
- **A test needs the whole screen.** To check the like, you build the state of the comments, the timer, and the form.

Splitting the composable into smaller composables doesn’t help. The composable was never the problem: the logic behind it is.

## What CSA changes

CSA moves the unit of ownership from the screen to the scenario. A screen becomes a set of small capabilities, and the UI renders their slices side by side.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/screen-split-dark.svg">
  <img alt="One screen before and after slicing: one class that owns search, timer, list, likes, form, navigation, and analytics becomes five capabilities, each with its own slice" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/screen-split-light.svg">
</picture>

| The usual approach | CSA |
|---|---|
| The screen owns the logic | A **capability** owns the logic of one scenario |
| One state object for the whole screen | One **slice** per capability |
| The logic launches coroutines itself | The logic returns a **work**, and the runtime runs it |
| The view model calls the router | The logic returns an **effect**, and the host performs it |
| “The user tapped” and “the server answered” both arrive as method calls | An **intent** and a **signal** are different types |

Each capability is a pure function of its slice and a fact. You read it on its own, change it without touching a neighbour, and test it without a device. The [Vocabulary](Vocabulary) names every piece, and the [Five rules](Five-rules) keep them apart.

## When it pays off

CSA pays off on a screen with three or more independent scenarios, or with logic that another screen should reuse. A screen with three widgets gains nothing and costs you more files: [Tradeoffs](Tradeoffs) lists what CSA doesn’t solve.
