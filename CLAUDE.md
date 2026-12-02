# <Project name>

Read this first, every session.

## Hard rules

<!-- Replace with your project's rules. Keep them few and absolute. -->

- **Shared resource:** only the `runner` subagent uses `<the expensive/shared resource: test rig, GPU, staging environment...>`, one run at a time. Nobody else starts it.
- **Ask the human first** (see "Talking to the human" in `docs/agents/lead.md`) for: system changes (packages, drivers, OS configuration), anything outside this repository, deleting anything that is not your own temporary file, `<other actions that need approval>`.
- **Never write:** `<names, secrets or data that must not appear in code, docs, commits or logs; delete this line if none>`.
- **State lives in files, not in your head.** If it matters tomorrow, it is in `docs/tasks/`, `docs/handoff.md` or a commit message.

## Who does what

The main session is the **lead**. It follows `docs/agents/lead.md`: it plans, writes tasks and decides, but it does not write code and does not read raw logs.

Subagents (`.claude/agents/`):

| Agent | Does | Never does |
|---|---|---|
| `implementer` | one task's code, on its task branch; builds; runs unit tests and local checks | uses the shared resource, merges, edits other tasks |
| `runner` | runs the benchmark as specified on the shared resource, writes results to `<results dir>` | edits code, interprets beyond the numbers |
| `verifier` | checks a task against its Definition of Done, from artifacts only | edits code, trusts the implementer's summary |
| `researcher` | reads code, docs and external sources and answers one question | edits anything |

## Where things are

- Design docs: `<paths>`
- Day-by-day state: `docs/handoff.md`
- Tasks: `docs/tasks/NNN-slug.md` (template: `docs/tasks/TEMPLATE.md`), index and scoreboard in `docs/tasks/README.md`
- Benchmark contract: `docs/agents/benchmark.md`
- Build: `<command>`    Tests: `<command>`    Benchmark: `<command, once task 001 exists>`
