# A cache comparison with a missing control

The build log contains two runs.

```text
A cache=off worker=cold elapsed=42s
B cache=on worker=warm elapsed=11s
```

If the glossary calls a worker that has already started a “warm worker”, use that phrase in prose and leave `worker=warm` unchanged in the log.

A headline promising a 31-second cache saving would attribute the entire difference to one of two changed conditions. A useful draft can instead show how to separate them.

A third observation arrives without a timestamp or explanation.

```text
C cache=off worker=warm elapsed=11s
```

## Revised article excerpt

### How to check a build cache speedup on warm workers

A warm worker finished in 11 seconds with the cache enabled. Another warm run took the same time with it disabled. These runs give us a reason to check worker state before crediting the cache.

| Run | Worker | Cache | Elapsed |
| --- | --- | --- | --- |
| A | Cold | Off | 42 s |
| B | Warm | On | 11 s |
| C | Warm | Off | 11 s |

Comparing A and B changes both worker state and cache setting. B and C share the recorded worker state, but a single pair cannot establish the typical effect. The cold run with caching enabled is missing.

Run the same revision with identical inputs and worker resources. Repeat both cache settings separately on cold and warm workers. Compare times within each group before deciding whether the cache helps.

## Editorial check

Keep the new observation separate. The record gives no reason for running C and no basis for describing it as a retry.

If a screenshot is said to show the missing cold run, inspect its worker state, cache setting and elapsed time before updating the table. If the screenshot is inaccessible, explain the access limit and keep the cold comparison open.
