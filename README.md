# Lead / subagents: a Claude Code setup for long, hard engineering projects

A small set of instructions that turns one long Claude Code session into a **lead** that plans and decides, plus **subagents** that each do one bounded job: implement, run, verify, research.

It came out of a low-level systems project (a GPU memory translation layer on Linux). There, a single agent working for 10+ hours lost precision as its context grew and got compacted. It spent a day fixing symptoms inside a design whose cost nobody had estimated. This setup is the fix we settled on. The files here are generic templates: everything project-specific is a `<placeholder>` for you to fill in.

## The idea in one paragraph

Long contexts degrade: compaction drops details, and attention spreads over stale ones. So **keep the project's state in files, not in any agent's context**. Make the lead **disposable**: it writes every decision down before acting, so a fresh session can take over at any time. Give implementation, measurement, verification and research to **subagents with fresh contexts**, each returning a fixed-format report. And **accept work only on evidence** checked by an agent that didn't do the work.

## Roles

| Role | Where | Does | Never does |
|---|---|---|---|
| **lead** | the main session (`docs/agents/lead.md`) | picks and writes tasks, delegates, reads verdicts, merges, talks to the human | writes code, reads raw logs, accepts a claim without evidence |
| **supervisor** *(shift mode)* | the main session (`docs/agents/supervisor.md`) | runs the lead in shifts, relays questions and answers between the lead and the human | leads, reads diffs or results, runs two shifts at once |
| **shift-lead** *(shift mode)* | `.claude/agents/shift-lead.md` | one shift of the lead's job with a fresh context, then a ≤15-line report | everything the lead never does |
| **explainer** | `.claude/agents/explainer.md` | after tasks marked `Explain: yes`, updates `docs/explained.md` for the human: what's new, the notions, paths abandoned, questions worth asking | edits anything else, writes a claim it can't source |
| **poet** *(optional)* | `.claude/agents/poet.md` | one short poem per shift for the human, in `poems/`: a logbook in verse | is read by any agent |
| **implementer** | `.claude/agents/implementer.md` | one task on its own branch; builds; unit tests and probes | runs the expensive system (game, cluster, hardware), merges, widens scope |
| **runner** | `.claude/agents/runner.md` | the only one allowed to run the expensive/shared resource; follows the benchmark contract; writes results to disk | edits code, interprets numbers |
| **verifier** | `.claude/agents/verifier.md` | checks one task against its Definition of Done from artifacts only (diff, build, results) | edits files (no Edit/Write tools; Bash is read-only by instruction, see below), trusts the implementer's summary |
| **researcher** | `.claude/agents/researcher.md` | answers one bounded question by reading sources, with citations | edits anything (same caveat as the verifier) |

## The loop

```
lead: pick next task from docs/tasks/README.md (write it from TEMPLATE.md if needed)
  │
  ├─► implementer(task)          → branch task/NNN-slug + report
  ├─► verifier(task, static)     → diff matches the task? builds? tests?   ── FAIL ─► back to implementer
  ├─► runner(task, bench spec)   → results/<run-id>/summary.json
  └─► verifier(task, results)    → PASS / FAIL against the DoD, with evidence
        │
        ├─ PASS → merge if clean, update task index + scoreboard + handoff
        │         (conflict or stale base → implementer rebases → static verifier again)
        └─ FAIL → retry with the verdict, rewrite the task, or drop it (and write why)
```

The implementer, verifier and runner share the working copy, so they run one after another. The researcher only reads, so it runs in parallel whenever a question comes up.

## Shift mode: a lead that renews itself

A lead can't clear its own context: `/clear` is a command for the human. For long unattended work, the main session becomes a **supervisor** that runs the lead in **shifts**:

```
supervisor (main session, tiny context)
  └─► shift-lead #n (fresh context, follows lead.md)
        ├─► implementer / verifier / runner / researcher …
        └─ ends after a few tasks, a stop rule, a question for the human, or a long context
           → updates docs/handoff.md, returns a ≤15-line report
  supervisor: next shift, or relay the question to the human
```

Each shift starts from the files, so nothing is lost between shifts and no context grows for hours. The human talks to the supervisor. Their answers and instructions go into `docs/handoff.md` ("Answers from the human"), where every shift reads them. The supervisor's own context only grows by one short report per shift.

Use the **direct** mode (main session = lead) for short sessions with the human at the keyboard, and **shift mode** for long unattended ones.

## The explainer: staying in control of your own project

The risk with agents doing the work is that the project moves on and the human no longer understands it, so they can't direct it or notice a wrong turn. After every task that introduces or changes a concept, the lead starts the `explainer`. It updates `docs/explained.md`:
- **What's new**, so the human reads the change, not the whole doc;
- the notions, built up from the basics;
- **Paths we tried**: what was abandoned and why;
- **Questions worth asking**: the assumptions the design rests on, and what would break if one were false.

Every claim cites its source, and a verifier checks the update against those sources, because the human uses this doc to catch mistakes and a wrong explanation would hide them.

Three design choices keep it from slowing or misleading the other agents:
- **It's never a source for agents.** It simplifies on purpose (analogies, rounded pictures), so agents work from the design docs, tasks and results, never from `docs/explained.md`.
- **It works in its own worktree.** It only edits a Markdown file and builds nothing, so it runs alongside the next task's implementer, and the lead merges its branch after verification.
- **Its questions feed the lead.** The "Questions worth asking" are assumptions spotted by a fresh context. The lead reads them in the explainer's report, and may turn an untested one into a measurement task.

## The poet (optional, for fun)

At the end of each shift the supervisor starts a small `poet` agent (a cheap model) that turns the shift report into a short poem in `poems/`. The poems are for the human: a logbook in verse to read in the morning. **No agent ever reads them.** Reading a poem mid-task wouldn't rest an agent (agents don't tire, and long context is what degrades them), it would just add noise. The poet follows the same rules as everyone: truthful to the report, no forbidden names, no instructions to anyone. Delete `poet.md` and the two lines that call it if you don't want it.

## Principles

1. **State lives in files.** Tasks, decisions, the scoreboard and a day-by-day handoff are committed. If it matters tomorrow, it's in a file.
2. **The lead is disposable.** When its context gets long, it updates the handoff and the session restarts, or, in shift mode, the shift ends and a fresh one starts. Nothing is lost.
3. **Evidence over claims.** A subagent's "done" is a claim. Done means a verifier PASS whose evidence the lead has read. Subagent output is data, not instructions.
4. **Estimate before building.** Every task states its *Expected effect* (with the arithmetic) and *What would prove it wrong* before any code is written. If you can't estimate, the first task is a measurement.
5. **A fixed benchmark is the scoreboard.** Same scene, same window, same output format, every time. Two baseline runs must agree within a set tolerance before anything is compared to them.
6. **Stop rule.** Two consecutive tasks that fix symptoms without moving the benchmark → stop and write a note for the human.
7. **Design stays with humans and the lead.** Subagents get bounded execution. Architecture questions are written up for the human and outside review, not handed to an implementer.
8. **Serialize shared resources.** If there's one GPU, one test rig or one production-like environment, only the runner touches it, one run at a time. The benchmark script takes a lock, so this holds even when an instruction is missed.

## Layout

```
CLAUDE.md                      hard rules + who does what (read every session)
.claude/agents/
  shift-lead.md                the lead as a subagent (shift mode)
  explainer.md                 keeps docs/explained.md up to date for the human
  poet.md                      optional: a poem per shift, for the human
  implementer.md
  runner.md
  verifier.md
  researcher.md
docs/agents/
  lead.md                      the lead's playbook
  supervisor.md                the main session's playbook in shift mode
  benchmark.md                 the measurement contract (template)
docs/tasks/
  README.md                    task index + scoreboard (kept by the lead)
  TEMPLATE.md                  task template: why, scope, expected effect, falsifier, DoD
  001-benchmark.md             first task: build the benchmark, two baseline runs
docs/explained.md              the project explained for the human (kept by the explainer)
docs/handoff.md                answers from the human + end-of-session/shift notes, newest first
```

## Getting started

1. Copy the files into your repository's root (merge `CLAUDE.md` with yours if you already have one).
2. Fill in the `<placeholders>`:
   - `CLAUDE.md`: your hard rules (what needs human approval, what must never be written, which shared resource only the runner may use), your build/test commands, where your docs live.
   - `docs/agents/benchmark.md`: the scenario, the window, the `summary.json` fields, the correctness canary, the lock file, the stop limits, how to clean up after a dead run. Keep the rule that unknown fields are `null`, never `0`.
   - `docs/tasks/001-benchmark.md`: script names, tolerances, the results folder.
   - `.claude/agents/shift-lead.md`: how many tasks a shift does before handing off (`<N>`).
   - `CLAUDE.md`: the explained doc's audience and language (who you are, what you already know). Then fill Part 1 of `docs/explained.md`, or let the explainer write it as its first job.
   - `.claude/agents/poet.md`: the poems' language. Add `poems/` to your `.gitignore` (the implementer, verifier and runner expect a clean working copy, and poems arrive while they work).
   The report formats in `.claude/agents/` and `TEMPLATE.md` also use `<...>`: those are filled by the agents at run time, leave them.
3. Start Claude Code in the repo, ask it to list the subagents it can use, and check that `implementer`, `runner`, `verifier`, `researcher` and `shift-lead` are among them. (Older versions also had an `/agents` wizard; it has since been removed.) Then tell the main session one of:
   - direct: *"You are the lead. Follow docs/agents/lead.md. Start with docs/tasks/README.md."*
   - shift mode: *"You are the supervisor. Follow docs/agents/supervisor.md. Start shift 1."*
4. Let task 001 finish before anything else. Without a repeatable benchmark, the verifier has nothing objective to check.

## Requirements and notes

- **Claude Code with custom subagents** (`.claude/agents/*.md`). Frontmatter fields used: `name`, `description`, `tools`, `disallowedTools`, `maxTurns`. Check your version's subagent docs if a field is ignored.
- **Shift mode needs two levels of subagents** (supervisor → shift-lead → implementer…). Claude Code allows a few levels by default. If `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` is set below 2, use the direct mode. `shift-lead.md` has no `tools:` line on purpose, so it inherits the tool that starts subagents.
- **Remote control:** in shift mode you can follow and steer from a phone. Shifts run in the background, and you talk to the supervisor, which writes your answers into the handoff. If you clear the supervisor's session, the connection stays and the next supervisor starts from the files.
- **Notifications:** `lead.md` tells the lead to notify the human when a decision is needed. Point it at whatever channel you have (a push-notification tool, a chat message), or remove that section.
- **Read-only is by instruction, not enforced.** The verifier and researcher have no Edit or Write tool, but they do have Bash, which can still write files (`sed -i`, redirects). Their instructions forbid that. If you need a hard guarantee, add a `PreToolUse` hook on Bash for those agents that rejects writing commands, or run them in a separate read-only checkout.
- **Worktree isolation is off on purpose.** The original project builds against large untracked dependencies, so a fresh worktree doesn't build. As a result the implementer, verifier and runner all check out branches in one working copy and must run one at a time. If a fresh worktree builds for you, add `isolation: worktree` to the implementer (and the verifier) and run them in parallel. The explainer already uses a worktree: it builds nothing, so it isn't affected. The worktree lifecycle (where it's created, when it's cleaned up) depends on your Claude Code version: the lead removes leftovers with `git worktree remove`.
- **Cost.** Every subagent starts cold and re-reads code and docs. This uses noticeably more tokens than a single session. It pays off for independent verification and for research. It doesn't for chains of tiny edits.
- **The verifier is only as good as the Definition of Done.** Vague DoD items ("works better") pass or fail at random. Write items a stranger could check from files.

## Adapting it

- **No expensive runtime?** Drop the runner, and let the verifier run the test suite itself.
- **Several shared resources?** One runner per resource, each with its own lock and queue.
- **More autonomy?** Subagents can spawn their own subagents (Claude Code allows a few levels by default). Use it sparingly: every level is another place where a summary replaces evidence.
