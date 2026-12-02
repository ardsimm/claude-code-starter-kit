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

## The lock

The benchmark script holds an exclusive lock on `<lock file, e.g. /var/lock/<project>-bench.lock>` for the whole run (e.g. `exec 9>"$LOCK"; flock -n 9 || exit 75`), and writes its PID and run id into `<lock file>.owner`. If the lock is held, the script exits at once with code `75` and starts nothing. The lock is the only way to start the shared resource: this is what makes "one run at a time" true, not just a rule.

## Limits: when the runner stops early

- Hang: no progress for `<time>`.
- Resources: `<memory, disk, temperature... thresholds>`.
- Always: leave the shared resource free and the lock released afterwards.

## Leftovers: cleaning up after a dead run

A run is dead when the PID in `<lock file>.owner` no longer exists. Then, and only then:

1. Stop what it left behind: `<processes, jobs, containers, device state, and how to stop each>`.
2. Check the resource is free: `<command that shows it>`.
3. Note the run id and what was cleaned in the next run's report.

If the owner PID is still alive, it is not a leftover: don't touch it.

## Reference points

| Run | Headline | Notes |
|---|---|---|
| `<baseline or competitor>` | | |
