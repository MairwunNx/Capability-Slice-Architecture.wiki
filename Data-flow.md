# Data flow

Everything on a CSA screen moves the same way: a fact enters, capabilities decide, and the runtime carries out their decisions. This page follows one fact through that pass and explains why there is one queue.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/flow-animated-dark.svg">
  <img alt="One fact runs through the screen: the UI sends an intent, the runtime hands the fact to a capability, the capability returns a decision, a work answers with a signal, the projection turns the new slice into a UI model, and the host performs the effect" src="https://raw.githubusercontent.com/MairwunNx/Capability-Slice-Architecture/master/docs/images/flow-animated-light.svg">
</picture>

## One pass

1. **A fact enters the queue.** The UI sends an intent, a work answers with a signal, or the host passes on an outside signal, such as the result of another screen.
2. **The runtime takes the next fact** and hands it to every capability that handles its class, in the order the host installed them. Other capabilities never see it.
3. **Each capability returns a decision:** a new slice, works to start, keys to cancel, effects, and signals.
4. **The runtime carries out the decision.** It stores the slice, puts the effects into the outbox for the host, cancels the listed works, and then starts the new ones. A cancel and a start with the same key in one decision restart the work.
5. **Signals from the decision come next,** before the next fact from the queue. A chain of such signals that runs too deep is a cycle, and the runtime breaks it.
6. **Projections see the new slice** and produce a new UI model, and the UI redraws.

Later a work finishes and sends its signal into the queue, and the pass starts again. If the work was cancelled or replaced meanwhile, the runtime drops its signal: [Work as data](Work-as-data) explains when.

## The first fact

Before any other fact, the runtime sends one start signal, exactly once. Capabilities start their initial load and their subscriptions there. A rotation or a new composition doesn’t send it again, so nothing loads twice.

## Why one queue

The runtime handles one fact at a time, and only it changes slices. Three things follow from that:

- **The order is fixed.** Two taps and a server answer arrive in some order, and every capability sees that same order. No two decisions run at once, so the logic needs no locks.
- **A test replays the screen.** Feed the same facts, get the same slices and effects. Virtual time makes even timers and debounce deterministic.
- **A crash report reads like a story.** The runtime remembers the last facts it handled, and a report of a broken decision carries them.

A capability that throws doesn’t stop the queue either. The runtime keeps the previous slice, reports the error, and handles the next fact. A debug build fails at once, so you see the bug, and a release build logs it and keeps working.

## Facts don’t live long

A fact exists for one pass. What the screen must remember goes into a slice. So there is no hidden state in the queue, and the slices alone describe the screen at any moment.
