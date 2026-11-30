---
name: run-plan
description: "Execute a sliced plan under plans/{slug}/ in an automated loop: work the task frontier with red-green TDD at agreed seams, run tests and repo checks per task, run a two-axis (Standards + Spec) code review, fix issues, and verify green before handoff. Use when ready to build a plan."
version: 0.1.0
capability: plan-execution
requires_bins: ["git"]
requires_python: []
---

# Run Plan

Execute every task in `plans/<slug>/` on one integration branch using strict **red → green TDD** per task, continuous verification, and a final **two-axis code review**. All code is written and reviewed against [references/ENGINEERING-PRINCIPLES.md](references/ENGINEERING-PRINCIPLES.md) — read it before the first task.

A run can stop at any point and be started again: `INDEX.md` and the task commits hold all of its state. By default one run works through every step. When the user asks for a **single step** (for example `run-plan <slug> once`), run Step 1, do exactly one unit of work, and stop:
- the lowest-numbered frontier task, built in single-agent mode through its gate and commit; or
- when every task is `done`, the review and fix pass (Step 3) followed by the handoff (Step 4).

End a single step by stating what remains. If nothing can run, report why and change nothing. This lets a long plan run one fresh context at a time — for example from a shell loop that repeats until the `Review` field in `INDEX.md` is `done` or a step changes nothing.

## Process

### 1. Load the plan and prepare the branch
- Read `plans/<slug>/PRD.md`, `INDEX.md`, every `tasks/*.md`, `GLOSSARY.md` (if present), and relevant `docs/adr/` files. If `INDEX.md` or the task files are missing, stop and point the user to the `start-plan` skill — never build straight from a PRD.
- Find the repo's exact test, lint, and typecheck commands — including Ruff, Mypy, and Vulture where configured — from its config (`pyproject.toml`, `package.json`, `Makefile`, CI workflows) and record them in `INDEX.md` if blank.
- Create the integration branch (`feat/<slug>`) and record its base commit (`git rev-parse HEAD`) in `INDEX.md` for the final review diff.
- **Resuming a run:** if the integration branch already exists, switch to it, keep the recorded base commit, and bring `INDEX.md` back in line with the branch before continuing. The task commits are the proof of what finished:
  - A task whose commit (`<NN>: <task title>`) is on the branch is `done`, whatever its status says.
  - A task marked `in_progress` with no commit was interrupted: set it to `ready` and take it first.
  - Keep uncommitted work on the integration branch — never discard it. It belongs to the interrupted task (carry on from the first unmet acceptance criterion) or, when every task is `done`, to the fix pass.
  - Merge a leftover task worktree whose branch holds the task's commit, as in Step 2; remove any other leftover worktree.
  - Leave `blocked` tasks `blocked` unless the user says the blocker is resolved.
  - If every task is `done` and the `Review` field is `done`, the run is finished: go straight to the handoff (Step 4). Treat a missing `Review` field as `pending`.
- *(Optional)* If tasks share non-obvious context, run one read-only exploration pass upfront and save compact pointers — including existing code the tasks can reuse — to `plans/<slug>/RESEARCH.md` so implementers can focus on coding.

### 2. Run the task frontier loop
`INDEX.md` is the only record of task status, and only the agent on the integration branch edits it — parallel worktrees editing it would conflict on merge. Repeat until every task is `done`:

1. **Compute the frontier:** all `ready` tasks whose `Blocked by` tasks are all `done`. If there are none while tasks remain, stop and report the exact blocker or cycle.
2. **Execute frontier tasks**, marking each `in_progress` as it starts:
   - **Multi-agent / worktree mode (preferred when frontier tasks are independent):** dispatch one fresh implementer subagent per task, in its own branch/worktree off the integration tip, to run steps 3–4. Pass sparse **context pointers** only: `PRD.md`, the task file, `GLOSSARY.md`, `RESEARCH.md`, the verify commands, and the paths to `TDD-GUIDE.md` and `ENGINEERING-PRINCIPLES.md` — a fresh subagent follows only the rules it is handed. After each passes its gate, merge it onto the integration branch, re-run the verify commands there, and remove the worktree.
   - **Single-agent mode:** build one task at a time directly on the integration branch.
3. **Per-task TDD loop (mandatory — see [references/TDD-GUIDE.md](references/TDD-GUIDE.md)):**
   - Work in vertical red → green micro-cycles at the task's pre-agreed **test seam**: write one failing behavioral test → run it and confirm it fails for the right reason (**red**) → write only the minimal code to pass (**green**) → repeat per acceptance criterion.
   - Mock at **system boundaries only**; verify observable behavior through public interfaces; keep expected values independent (never recomputed from the implementation).
   - Write green code to the engineering principles from the start — reuse before adding, typed, Pythonic. Only the restructuring of code that already passes waits for the review stage (Step 3).
4. **Per-task verification gate:**
   - Run the test suite plus repo lint/typecheck. Fix every failure before moving on. If a task cannot go green without a user decision (a new seam, a gap in the PRD), don't weaken tests or widen scope to force it: mark it `blocked`, record why in the task's Notes, and carry on with the rest of the frontier.
   - Check off each `- [x]` acceptance criterion, mark the task `done`, and make one clean atomic commit (`<NN>: <task title>`). A worktree implementer commits without touching `INDEX.md`; the orchestrator marks the task `done` as it merges.

### 3. Two-axis code review and fix pass
With all tasks `done`, review `git diff <base-ref>...HEAD` using [references/REVIEW-CHECKLIST.md](references/REVIEW-CHECKLIST.md):
- Run **Standards** (repo coding standards, the engineering principles, and the Fowler code-smell baseline) and **Spec** (missing/partial PRD requirements, scope creep, wrong behavior) as **two separate axes** — parallel fresh subagents when available, else two isolated passes. Never let one axis mask the other.
- Fix every confirmed hard violation and spec defect in a dedicated fix pass, re-running red → green TDD for any behavioral fix. Judgement calls are optional: apply one only when it leaves the code plainly easier to read, and list the rest in the handoff.
- Re-run the full suite, linter, and typechecker until 100% green. Clean up any temporary worktrees, then set the `Review` field in `INDEX.md` to `done` and commit it — that field marks the whole run as finished.

### 4. Report handoff (+ optional retro)
Summarize: integration branch and commit list, tasks completed, final test/lint/typecheck results, and both review axes (`Standards` and `Spec`), including judgement calls left as-is. If notable friction occurred (missing linter guardrail, hard-to-find files, flaky checks), offer a concise follow-up retro.

## Completion Criteria
- Every task in `INDEX.md` is `done` with all acceptance criteria checked off.
- The two-axis review (`Standards` and `Spec`) ran on `git diff <base-ref>...HEAD` and every hard violation and spec defect is resolved; the `Review` field in `INDEX.md` is `done`.
- The full test suite, linter, and typecheck pass cleanly on the integration branch with no stray worktrees.
