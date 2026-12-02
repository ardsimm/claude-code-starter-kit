# NNN — <imperative title>

**Status:** draft | ready | in progress | verifying | done | dropped (why)
**Base:** `<main branch>` @ `<sha>`    **Branch:** `task/NNN-slug`
**Depends on:** <task numbers, or none>
**Explain:** yes | no (yes when the task introduces or changes a concept, a mechanism or the design; no for fixes, renames, counters)

## Why

<2–4 sentences: the problem, with the measurement that shows it (run id, number). Link the review or doc section.>

## What to change

<Concrete scope: files/functions, the mechanism. What is explicitly out of scope.>

## Expected effect

<The estimate, with its arithmetic. E.g.: "each request waits ~0.2 ms on the lock × 50 requests per batch = 10 ms per batch; removing the wait should cut batch latency by at least 25%.">

## What would prove it wrong

<The measurement that would show the idea doesn't work, and what we'd conclude. E.g.: "batch latency unchanged while lock wait drops to ~0 → the lock wasn't the cost; look elsewhere.">

## Definition of Done

Each item must be checkable by the verifier from artifacts.

- [ ] Builds; `<tests/probe command>` passes.
- [ ] <Behavior item, e.g. "no path in the request handler holds the cache lock while waiting on I/O" (static check)>
- [ ] <Measurement item vs baseline run `<run-id>`: "breakdown.lock_wait ≤ 1 ms">
- [ ] No new error kinds in the run; canary `ok`.
- [ ] New counters appear in `summary.json` under the names above.

## Notes for the runner

<Settings, the baseline run to compare with, anything unusual.>

## Log

<Lead only: dates, verdicts, decisions. One line each.>
