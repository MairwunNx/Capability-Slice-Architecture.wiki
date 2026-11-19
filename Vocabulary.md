# Vocabulary

CSA has a short vocabulary, and every word in it has one job. The rest of the wiki uses these words exactly as this page defines them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/vocabulary-dark.svg">
  <img alt="The vocabulary as cards: intent, signal, fact, capability, slice, decision, work, effect, projection, ports, host, and slot" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/vocabulary-light.svg">
</picture>

## Terms

| Term | Meaning |
|---|---|
| **Intent** | The user or the UI did something: a click, a typed character, an item shown on screen, a measured size. Only the UI sends intents. |
| **Signal** | The world did something: a work finished, a neighbour capability reported, another screen returned a result, the lifecycle moved. |
| **Fact** | An intent or a signal. The only thing that enters the runtime. A fact lives for one pass and then disappears. |
| **Capability** | A pure function `decide(slice, fact) -> Decision` for one user scenario. It has a name, an initial slice, and the list of facts it handles. |
| **Slice** | The state of one capability, the memory of the screen. It holds meaning, such as `likes: Int`, never formatted text. |
| **Decision** | What a capability returns for a fact: the new slice, works to start, work keys to cancel, effects for the host, and signals to handle next. |
| **Work** | Async work described as data: a key, a policy, a source, and an error handler. The runtime runs it and turns the result into a signal. |
| **Effect** | A request to the outside world as data: navigate, show a snackbar, share, send an analytics event. The host performs it. |
| **Projection** | A pure function from one or more slices to a UI model. Formatting lives here. |
| **Ports** | What a capability needs from the world, in its own terms: `isPremium: suspend () -> Boolean`, not “call the billing use case”. The wiring builds them from real code. |
| **Host** | The entry point of the screen. It installs capabilities, sends intents and outside signals, and performs effects. It holds no product logic. |
| **Slot** | An optional typed UI boundary that renders one UI model and sends intents. Use it only where a real boundary exists, such as a shared host or a public module API. |

The **runtime** isn’t a term you write code against. It is the engine an [implementation](Implementations) provides: it owns the queue of facts, the slices, the running works, and the outbox of effects.

## Intent or signal?

The difference answers one question: where did the fact come from? A fact from the UI is an intent, a fact from anywhere else is a signal. An item that appears on screen is an intent too, because the UI noticed it.

The split matters in practice. The UI can’t forge the answer of a server, and a test can tell at a glance which facts a user can cause.

## Meaning, not text

A slice keeps what the data means. A like keeps `liked: Boolean` and `likes: Int`, and the [projection](Projections) turns them into “1.2K” and a red heart. So the slice stays easy to compare in a test, and a change of wording never touches the logic.

## Read next

[Five rules](Five-rules) puts these words to work, and [Data flow](Data-flow) shows them moving through one pass.
