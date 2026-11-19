# 🍰 Capability Slice Architecture

Capability Slice Architecture (CSA) is an architecture for client apps with declarative UI: Compose, Compose Multiplatform, SwiftUI, Avalonia.FuncUI. You cut a screen into small capabilities, one per user scenario, and each capability owns its own slice of state.

This wiki holds the specification: the principles, the vocabulary, the rules, and the guarantees every implementation owes. It explains why CSA works the way it does. How to write a screen with a particular library lives in that library’s docs, such as the [Capsa wiki](https://github.com/MairwunNx/Capsa/wiki).

## One picture

A fact enters the runtime, a capability decides what it means for its slice, and the runtime carries out the rest: it stores the new slice, runs the work, and hands the effects to the host.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/flow-dark.svg">
  <img alt="How a fact flows through a screen: the UI sends an intent, the runtime hands the fact to a capability, the capability returns a decision, a work answers with a signal, the projection turns the new slice into a UI model, and the host performs the effect" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/flow-light.svg">
</picture>

## Where to go

Read the pages in this order the first time. Each one takes three to five minutes.

| Page | What you learn |
|---|---|
| [Why](Why) | The pain of one big view model, and what CSA changes |
| [Vocabulary](Vocabulary) | Every term, in one place |
| [Five rules](Five-rules) | Every rule with a broken and a fixed example |
| [Data flow](Data-flow) | One pass of a fact, its order, and why there is one queue |
| [Work as data](Work-as-data) | Keys, policies, cancellation, and stale signals |
| [Effects](Effects) | The one door out of the logic |
| [Projections](Projections) | The slice keeps the meaning, the projection makes the text |
| [Boundaries](Boundaries) | Ports, wiring, and how screens and features talk |
| [Structure](Structure) | The package tree of a screen |
| [Testing](Testing) | What to test, and how without UI |
| [Implementations](Implementations) | What every implementation must guarantee, and which ones exist |
| [Comparison](Comparison) | CSA next to MVVM, MVI, TCA, Elm, and Feature-Action Architecture |
| [Tradeoffs](Tradeoffs) | What CSA doesn’t solve |

## About the examples

The examples are in Kotlin and use the spelling of [Capsa](https://github.com/MairwunNx/Capsa), the Kotlin Multiplatform implementation. The ideas don’t depend on it: an implementation in F# or Swift spells the same things its own way.
