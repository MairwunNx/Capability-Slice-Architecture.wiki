# Comparison

CSA borrows from architectures you may already know. This page says what it shares with each and where it parts ways, so you can map your experience onto it.

## At a glance

| | MVVM | MVI | TCA | Elm | CSA |
|---|---|---|---|---|---|
| Unit of logic | The view model of a screen | The reducer of a screen | A reducer, composed into a tree | The app’s `update` | A capability per scenario |
| State | Several observable fields | One state per screen | One state, scoped down to children | One model for the app | One slice per capability |
| Async work | Coroutines started in methods | Middleware or side-effect handlers | Effects returned from the reducer | Commands returned from `update` | Works returned as data, run by the runtime |
| Cancellation | Manual | Manual, varies | By effect id | Per HTTP request, by tracker | By key and policy |
| Navigation | Called from the view model | Often a side effect | State-driven or a dependency | The app’s model and URL | An effect for the host |
| Talk between parts | Shared view model or callbacks | Through the screen state | Parent sees child actions | One message type | Facts in one runtime |

## MVVM

MVVM moves logic out of the view, and CSA keeps that. The difference is the size of the unit. A view model grows with the screen, while a capability stays the size of one scenario. In MVVM a method starts its own coroutine and decides about cancellation. In CSA a reaction only returns a [work](Work-as-data), and the runtime applies the policy.

A view model often remains the host of a CSA screen: it owns the lifecycle and the runtime, and it holds no product logic.

## MVI

MVI and CSA share the core: an intent comes in, a pure function returns a new state, and side effects leave as data. CSA cuts that reducer into pieces. Each capability is a small reducer with its own slice and its own list of facts, and the runtime routes each fact only to the capabilities that handle it. CSA also adds signals as a separate kind of fact and makes async work part of the decision, not a matter of middleware.

## TCA

The Composable Architecture is the closest relative. Both use pure reducers that return effects, both make dependencies explicit, both test logic with a virtual clock. TCA builds a tree: a parent reducer scopes state down to its children and sees their actions. CSA keeps capabilities flat on one screen: no capability sees another, and they talk only through facts in the runtime. Cancellation in CSA is a policy on a key, chosen when the work starts.

## Elm

Elm gave the world the loop CSA runs on: a message, a pure `update`, a new model, and commands for the outside. Elm keeps one model and one `update` for the whole app. CSA keeps one runtime per screen and many small deciders inside it. Elm’s messages carry everything, while CSA splits them into intents from the UI and signals from the world.

## Feature-Action Architecture

[Feature-Action Architecture](https://github.com/MairwunNx/Feature-Action-Architecture) is my architecture for backends, and CSA grows from it. FAA slices a backend by scenario, one feature per user scenario, and replaces service classes with explicit actions, one function per job. CSA brings the same instinct to client apps: keep each unit small, make every dependency explicit.

The difference is the state. A backend action handles a request and forgets it. A client screen remembers, redraws, and races the user’s taps against slow answers. So CSA adds what a backend doesn’t need: slices, a queue of facts, works with cancellation policies, and effects for the host.

## When another architecture is enough

A screen with one scenario reads fine in MVVM or MVI. CSA earns its files when a screen carries several independent scenarios, or when a scenario should move between screens. [Tradeoffs](Tradeoffs) lists the costs.
