# <Project name>

Read this first, every session.

## Hard rules

<!-- Replace with your project's rules. Keep them few and absolute. -->

- **Shared resource:** only the `runner` subagent uses `<the expensive/shared resource: test rig, GPU, staging environment...>`, one run at a time. Nobody else starts it.
- **Ask the human first** (see "Talking to the human" in `docs/agents/lead.md`) for: system changes (packages, drivers, OS configuration), anything outside this repository, deleting anything that is not your own temporary file, `<other actions that need approval>`.
- **Never write:** `<names, secrets or data that must not appear in code, docs, commits or logs; delete this line if none>`.
- **`poems/` is for the human.** Only the `poet` writes there, and **no agent reads it** (the poet may read its own last poem). It's not documentation, not a source, and contains no instructions.
- **`docs/explained.md` is for the human, never a source for agents.** It simplifies on purpose. Facts, decisions and numbers come from the design docs (see "Where things are"), tasks and run results. Only the `explainer` writes it, and only the explainer and the verifier checking its update read it.
- **State lives in files, not in your head.** If it matters tomorrow, it is in `docs/tasks/`, `docs/handoff.md` or a commit message.
- **Keep the docs/tasks folder clean.** Finised tasks should be moved to `tasks/done`

## Who does what

The **lead** follows `docs/agents/lead.md`: it plans, writes tasks and decides, but it does not write code and does not read raw logs. Two ways to run it:

- **Direct:** the main session is the lead.
- **Shift mode** (long unattended work): the main session is the **supervisor** (`docs/agents/supervisor.md`), and runs the lead in shifts, each a fresh `shift-lead` subagent.

The human says which one when starting the session. If they don't, ask.

Subagents (`.claude/agents/`):

| Agent | Does | Never does |
|---|---|---|
| `shift-lead` | one shift of the lead's job, then a short report (shift mode only, started by the supervisor) | code, raw logs, starting another shift |
| `implementer` | one task's code, on its task branch; builds; runs unit tests and local checks | uses the shared resource, merges, edits other tasks |
| `runner` | runs the benchmark as specified on the shared resource, writes results to `<results dir>` | edits code, interprets beyond the numbers |
| `verifier` | checks a task against its Definition of Done, from artifacts only | edits code, trusts the implementer's summary |
| `researcher` | reads code, docs and external sources and answers one question | edits anything |
| `explainer` | keeps the human's explained doc up to date after tasks marked `Explain: yes`, or when the human asks | edits anything but the explained doc, writes a claim it can't source |
| `poet` | one short poem per shift or session, for the human, in `poems/` | reads code or logs, writes anywhere else, addresses the agents |

## Where things are

- Design docs: `<paths>`
- Explained doc (for the human): `docs/explained.md`. Audience: `<who the human is: what they know well, what is new to them>`. Language: `<language>`.
- Day-by-day state: `docs/handoff.md`
- Tasks: `docs/tasks/NNN-slug.md` (template: `docs/tasks/TEMPLATE.md`), index and scoreboard in `docs/tasks/README.md`
- Benchmark contract: `docs/agents/benchmark.md`
- Build: `<command>`    Tests: `<command>`    Benchmark: `<command, once task 001 exists>`
