---
name: start-plan
description: "Slice a PRD, spec, or design conversation into vertical tracer-bullet tasks with explicit blocking dependencies under plans/{slug}/tasks/ and an INDEX.md checklist. Use after start-task or whenever breaking work into executable slices before coding."
version: 0.1.0
capability: work-slicing
requires_bins: []
requires_python: []
---

# Start Plan

Turn a PRD (`plans/<slug>/PRD.md`) or design context into a dependency graph of **tracer-bullet** tasks ready for `run-plan`. Do not write task files until the user approves the breakdown.

## Process

### 1. Load context; check prefactoring and reuse
- Read `plans/<slug>/PRD.md` (or the spec path / conversation the user gives), `GLOSSARY.md` / `GLOSSARY-MAP.md`, and relevant `docs/adr/` files.
- Explore the affected code if you haven't yet. Look for **prefactoring** moves ("make the change easy, then make the easy change") to land as early blocking tasks.
- Look too for existing code each slice can **reuse**, and code the change makes obsolete, and name both in the task's Notes (by module or symbol, not file path). Implementers start in a fresh context and will otherwise rebuild what already exists.
- Use canonical `GLOSSARY.md` terms in every task title and description.

### 2. Draft the task graph
Slice the work following [references/SLICING-RULES.md](references/SLICING-RULES.md):
- **Vertical tracer bullets:** Each task cuts a narrow, complete path across layers (model/storage, logic/API, UI/CLI, tests), is verifiable on its own, and fits one fresh context window.
- **Wide refactors:** Never force a repo-wide mechanical rename or retype into one tracer bullet — sequence it as **expand → migrate batches → contract** so checks stay green at every step.
- **Blocking edges:** Give every task a `Blocked by` so `run-plan` knows the exact **frontier** of tasks that can run immediately or in parallel. Verify the graph is acyclic (a valid DAG).
- **Test seams:** Carry the PRD's agreed testing seams onto each task.
- **Nothing speculative:** Every task traces to a PRD user story or decision. `run-plan`'s Spec review treats the task list as legitimate scope, so an unneeded task is scope creep nothing downstream will catch — drop it, or raise it with the user.

### 3. Review the breakdown with the user
Present the task graph as a numbered table:

| ID | Title | Blocked by | What it delivers | Test seam |
| --- | --- | --- | --- | --- |

Then ask the user:
- Does the slice size feel right — any task too coarse or too fine?
- Are the `Blocked by` edges minimal and accurate?
- Should any tasks be merged, split, re-ordered, or dropped?

Iterate until the user approves.

### 4. Write the plan files
Once approved, write under `plans/<slug>/`:
- **One file per task:** `tasks/<NN>-<task-slug>.md` (numbered `01`, `02`, … with blockers first) using [references/TASK-TEMPLATE.md](references/TASK-TEMPLATE.md).
- **Plan index:** `INDEX.md` with the dependency table, a `Status` column (`ready` for all new tasks), the repo's verification commands (test, lint, typecheck), and the `Review` field set to `pending`.
- Omit volatile file paths and throwaway snippets from task files; inline a compact schema or state shape only when prose would be ambiguous.

### 5. Hand off to run-plan
Stop once the plan files are written. Tell the user the next step is the `run-plan` skill on `plans/<slug>/`. Do not start implementing tasks here.

## Completion Criteria
- The user has approved the task breakdown and blocking edges.
- Every task exists as its own numbered markdown file under `plans/<slug>/tasks/` with checkable acceptance criteria and an agreed test seam.
- `plans/<slug>/INDEX.md` exists, matches every task file, has zero dependency cycles, and is ready for `run-plan`.
