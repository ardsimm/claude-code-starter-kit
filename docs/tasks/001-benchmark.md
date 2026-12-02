# 001 — Build the fixed benchmark and record a baseline

**Status:** ready
**Base:** `<main branch>` @ `<sha>`    **Branch:** `task/001-benchmark`
**Depends on:** none

## Why

Without one repeatable measurement, runs can't be compared, fixes get judged by eye, and the verifier has nothing objective to check. Every later task's Definition of Done refers to this one.

## What to change

1. `<tools/bench.sh>` (or equivalent): implements `docs/agents/benchmark.md` end to end. It takes the lock, starts the workload, detects the start event, measures the window, writes `<results dir>/<run-id>/`, and leaves the shared resource free and the lock released, on success and on failure (trap on exit).
2. A periodic sampler for the resource metrics the contract lists, started and stopped by the script.
3. A summarizer that builds `summary.json` from logs and samples. Missing fields are `null`.
4. The canary capture and comparison.
5. Missing metrics that are **cheap** to add and that the contract names. Anything bigger becomes its own task.

Out of scope: any change to the system's behavior.

## Expected effect

None on the headline metric (measurement only, < 1–2% overhead). The output is the baseline every later task compares with.

## What would prove it wrong

- Two back-to-back baseline runs differ by more than `<10>%` on the headline or on any top-3 cost: the scenario isn't repeatable. Fix the window or the warm-up before anything else.
- Instrumentation adds more than `<2>%`: make it cheaper or sample it.

## Definition of Done

- [ ] Builds; existing tests pass.
- [ ] The script produces a complete results folder per the contract, with `null` only where a metric doesn't exist yet (listed in the report).
- [ ] **Two** baseline runs by the runner, outcome `completed`, headline within `<10>%` of each other.
- [ ] Reference canary outputs saved and confirmed by the human. The lead records the confirmation as a dated line in this file's Log ("canary references confirmed by the human: <path>"); the verifier checks for that line.
- [ ] The shared resource is free and the lock released after each run (evidence in the run folder).
- [ ] Starting the script while a run holds the lock exits with code `75` and starts nothing (output of that check in the implementer's report).

## Notes for the runner

Baseline = `<main branch>` HEAD with default settings. Warm state first.

## Log
