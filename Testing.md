# Testing

A capability is a pure function of a slice and a fact, so its tests need no UI, no emulator, and no mock framework. This page says what to test at which level and what to leave to the runtime.

## What to test where

| What | How |
|---|---|
| A reaction without works | Feed facts straight into `decide`, one by one. No coroutines, no runtime. Check the slice, the effects, and how the works are described |
| A capability with works, timers, retries, debounce | Run the real runtime on virtual time with fake ports. Check the slice, the effects, and which works started, were cancelled, or were dropped |
| A chain of signals between capabilities | The same runtime with every capability of the chain installed |
| A projection | A plain function test, often a table of cases |
| The wiring | No test. If it needs one, it holds logic that belongs in a capability |
| The host | Only when the host itself does something, such as saving state or effect handlers it keeps |

## Two kinds of test

A pure replay folds facts through `decide` and needs nothing else. Here it drives the like from the [README](https://github.com/MairwunNx/Capability-Slice-Architecture#one-capability-one-test):

```kotlin
@Test
fun `a tap shows the like at once`() {
    val replay = inCapabilityScope { likes(api = { error("unused") }) }.replay(LikeClicked)

    assertEquals(LikeSlice(liked = true, likes = 1), replay.state)
    assertEquals(1, replay.works.size)
}
```

A runtime test runs works too, on a virtual clock:

```kotlin
@Test
fun `typing faster than the debounce sends one request`() = runTest {
    val queries = mutableListOf<String>()
    val search = inCapabilityScope { search(api = { query -> queries += query; emptyList() }) }
    val harness = capsaHarness(search)

    harness.append(QueryChanged("c"))
    harness.append(QueryChanged("ca"))
    harness.append(QueryChanged("cat"))
    harness.advanceTimeBy(300.milliseconds)

    assertEquals(listOf("cat"), queries)
}
```

The examples use the test tools of [Capsa](https://github.com/MairwunNx/Capsa). Any implementation offers the same two levels under its own names.

## Principles

- **Every intent has a test without the UI.** The test sends facts and checks the slice.
- **Every effect is checked where it leaves the capability,** not in its handler.
- **Ports are lambdas,** so a fake port is a lambda in the test: `save = { error("offline") }`.
- **Time is virtual.** Timeouts, debounce, retries, and timers move the test clock explicitly. A real wait in a test is a bug.
- **The runtime is strict in tests.** The first contract violation, such as a fact nobody handles, fails the test.
- **Errors become state.** Make a port throw and check the slice and the effect, not the exception.
- **Names describe behaviour:** `a failed save rolls the like back`, not `testLikeFailure`.

## What not to test

- That the runtime handles facts in order, drops stale signals, or delivers each effect once. The runtime guarantees it, and the implementation’s own tests check it. [Implementations](Implementations) lists these guarantees.
- Handlers that only pass an effect on to the router or the analytics SDK.
- Private helpers of a capability on their own. Test them through facts.
