# Implementations

CSA is a specification, and a library implements it on a platform. This page lists what every implementation must guarantee, so a capability behaves the same on any of them, and which implementations exist.

## The contract

An implementation that calls itself CSA gives every guarantee below. The names of its API are its own business.

### Facts and decisions

- [ ] **One queue per screen.** The runtime handles one fact at a time, in the order the facts arrived. No two decisions of one screen run at once.
- [ ] **A fact reaches only its handlers.** Every capability that handles the fact’s class gets it, in install order. No other capability does.
- [ ] **Signals of a decision come first.** Signals that a decision returns are handled before the next fact from the queue.
- [ ] **Cycles break.** A chain of signals deeper than a fixed limit stops, and the runtime reports a cycle.
- [ ] **One start signal.** The runtime sends it once, before any other fact. A rotation or a new composition doesn’t send it again.
- [ ] **Reactions don’t overlap.** A capability with two reactions for one fact fails when it is built, or at the latest when that fact arrives.
- [ ] **A fact nobody handles is a violation,** not a silent drop.

### Works

- [ ] **The runtime runs works, not the capability.** A decision only describes them.
- [ ] **Keys belong to their capability.** Equal keys in two capabilities never touch each other.
- [ ] **Three policies.** Latest cancels the running work, KeepExisting ignores a new start, Parallel runs both.
- [ ] **Cancel before start.** In one decision the runtime cancels first, so a cancel and a start with one key restart the work.
- [ ] **Stale signals are dropped.** A signal of a cancelled or replaced run never reaches a capability, even if it already waits in the queue.
- [ ] **A failure becomes the work’s own signal.** Cancellation isn’t a failure and sends nothing.

### Effects

- [ ] **Each effect is delivered once,** to one consumer.
- [ ] **Effects wait for the host.** Effects that arrive while nobody collects stay in the outbox until the host collects again.
- [ ] **A failing effect handler doesn’t stop the effects behind it.**

### Failures

- [ ] **A failing decision doesn’t stop the queue.** The runtime keeps the previous slice, reports the violation, and handles the next fact.
- [ ] **Debug fails fast, release stays alive.** A violation, a failing projection, or a failing handler crashes a debug build at once and goes to a log in a release build.
- [ ] **Reports carry history.** A violation report includes the recent facts and decisions of the runtime.
- [ ] **Build errors stay fatal everywhere:** a duplicate capability name, overlapping reactions, installing a capability after the runtime started.

### Testing

- [ ] **A capability tests without the runtime,** by feeding facts straight into its decide function.
- [ ] **The runtime tests on virtual time,** with fake ports and no UI.

The [README](https://github.com/MairwunNx/Capability-Slice-Architecture#implementations) sums the contract up in three of these: one queue of facts, stale signals dropped, each effect delivered once.

## Optional, but recommended

- Pausing a subscription while the screen is hidden, and restarting it from the current value.
- Saving chosen slices across process death. A broken snapshot falls back to the initial slice.
- Projections that join several slices and report a failure through the same debug and release policy.
- A journal of facts and decisions for debug builds.

## Implementations

| Implementation | Platforms | Status |
|---|---|---|
| 📦 [Capsa](https://github.com/MairwunNx/Capsa) | Kotlin Multiplatform: Android, iOS, macOS, and the JVM, with Compose Multiplatform | 0.99 preview |
| F# and Avalonia.FuncUI | .NET desktop | Planned |
| Swift and SwiftUI | iOS and macOS | Planned |

Capsa follows every rule of CSA and holds more: the API, the hosts, the test harness, and skills for AI agents. When Capsa and this wiki disagree, the wiki wins, and Capsa gets fixed.
