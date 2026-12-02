# Benchmark contract

What every runtime measurement produces, so runs are comparable across tasks and days. Task 001 builds the script that implements it. Until then the runner follows this by hand as far as it can.

<!-- Fill in every <...>. Keep the structure: scenario, window, outputs, correctness, limits. -->

## The scenario

- **What runs:** `<the workload: a test scene, a load profile, a dataset, a request replay...>`. It must be **deterministic or replayable**, so two runs see the same work.
- **Window:** measure from `<a detectable start event>` + `<warm-up>` for `<duration>`. Log the start event so every run measures the same window.
- **Warm state:** `<caches, JIT, compiled shaders, connection pools...>` must be warm. Cold runs are marked as such and not compared with warm ones.
- **Fixed settings:** same as the baseline unless the task says otherwise: `<list>`.

## Outputs: `<results dir>/<run-id>/`

`<run-id>` = `<date>-<task>-<n>`, e.g. `2026-12-03-004-1`.

`summary.json`:

```json
{
  "run_id": "...", "branch": "...", "sha": "...", "settings": {},
  "outcome": "completed | hung | crashed | stopped-resources",
  "window_s": [0, 0],
  "headline": {"<main metric>": 0, "<tail metric, e.g. p99>": 0},
  "breakdown": {"<cost 1>": 0, "<cost 2>": 0},
  "counts": {"<event 1>": 0},
  "resources": {"<memory peak>": 0},
  "errors": {"<error kind>": 0},
  "canary": {"<correctness check>": "ok | wrong | not checked"}
}
```

Fields the code can't produce yet are `null`, **never `0`**. A `0` that means "not measured" will be read as "free".

Also in the folder: the raw logs, any periodic samples (e.g. per-thread CPU time, memory) as CSV, and the canary captures.

## Correctness canary

`<one check a human or script can do quickly that catches the most likely silent breakage: reference output comparison, golden images, checksums, a known-tricky case>`. A wrong canary fails the run, whatever the numbers say.

## Limits: when the runner stops early

- Hang: no progress for `<time>`.
- Resources: `<memory, disk, temperature... thresholds>`.
- Always: leave the shared resource free afterwards.

## Reference points

| Run | Headline | Notes |
|---|---|---|
| `<baseline or competitor>` | | |
