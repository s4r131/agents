# Code Delivery Skill Pipeline

Three self-contained agent skills that take a raw idea to tested, reviewed code. All state lives in plain Markdown files inside your repo (`GLOSSARY.md`, `docs/adr/`, `plans/<slug>/`), so you need no issue tracker, no database and no particular harness. Any agent that can read a `SKILL.md` can run them.

```
idea ──► start-task ──► start-plan ──► run-plan ──► reviewed feat/<slug> branch
          (design)       (slicing)      (build)
```

| Stage | Skill | Produces | You approve |
| --- | --- | --- | --- |
| 1. Design | [`start-task`](start-task/SKILL.md) | `plans/<slug>/PRD.md`, `GLOSSARY.md`, `docs/adr/NNNN-*.md` | Every design decision, testing seams, final understanding |
| 2. Slice | [`start-plan`](start-plan/SKILL.md) | `plans/<slug>/INDEX.md`, `plans/<slug>/tasks/NN-*.md` | Task breakdown and `Blocked by` edges |
| 3. Build | [`run-plan`](run-plan/SKILL.md) | `feat/<slug>` branch, one commit per task, review report | The handoff (nothing is merged for you) |

---

## Contents

- [Repository layout](#repository-layout)
- [Installation](#installation)
- [Usage](#usage)
- [The skills in detail](#the-skills-in-detail)
- [Files the pipeline writes into your repo](#files-the-pipeline-writes-into-your-repo)
- [Engineering principles](#engineering-principles)
- [Core concepts](#core-concepts)
- [Requirements](#requirements)
- [Customising](#customising)

---

## Repository layout

```
.
├── start-task/
│   ├── SKILL.md                       # Design interview → PRD
│   └── references/
│       ├── PRD-TEMPLATE.md            # Shape of plans/<slug>/PRD.md
│       ├── GLOSSARY-FORMAT.md         # Rules for GLOSSARY.md / GLOSSARY-MAP.md
│       └── ADR-FORMAT.md              # Three-gate rule + minimal ADR template
├── start-plan/
│   ├── SKILL.md                       # PRD → dependency graph of tasks
│   └── references/
│       ├── SLICING-RULES.md           # Tracer bullets, DAG edges, expand→migrate→contract
│       └── TASK-TEMPLATE.md           # Task file + INDEX.md templates
└── run-plan/
    ├── SKILL.md                       # Frontier loop, TDD, review, handoff
    └── references/
        ├── ENGINEERING-PRINCIPLES.md  # KISS / DRY / YAGNI / typing / linters
        ├── TDD-GUIDE.md               # Red → green vertical cycles, mocking rules
        └── REVIEW-CHECKLIST.md        # Two-axis (Standards + Spec) review
```

Each skill links only to its own `references/` folder, so you can copy a skill folder on its own.

---

## Installation

### Claude Code

Copy (or symlink) the three folders into a skills directory:

| Scope | Location |
| --- | --- |
| All your projects | `~/.claude/skills/` |
| One project only | `<project>/.claude/skills/` |

**macOS / Linux / Git Bash**

```bash
git clone https://github.com/<your-user>/<this-repo>.git
cp -r <this-repo>/start-task <this-repo>/start-plan <this-repo>/run-plan ~/.claude/skills/
```

**Windows PowerShell**

```powershell
git clone https://github.com/<your-user>/<this-repo>.git
Copy-Item -Recurse <this-repo>\start-task, <this-repo>\start-plan, <this-repo>\run-plan "$HOME\.claude\skills\"
```

Restart Claude Code. The skills then appear as `/start-task`, `/start-plan` and `/run-plan`.

> **Tip: keep one copy.** Symlink instead of copying so edits in this repo take effect immediately:
> `ln -s "$PWD/start-task" ~/.claude/skills/start-task` (macOS/Linux), or
> `New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills\start-task" -Target "$PWD\start-task"` (Windows, run as admin or with Developer Mode on).

### Other agents and harnesses

Each `SKILL.md` has standard YAML frontmatter (`name`, `description`, `version`, `capability`, `requires_bins`, `requires_python`) followed by plain Markdown instructions. Point your harness at the folder, or paste the `SKILL.md` into the agent's context and keep the `references/` paths resolvable.

---

## Usage

Run the stages in order from the root of the repo you're working on.

### 1. Design: `/start-task`

```
/start-task Add CSV export to the reports page
```

The agent reads your codebase first, then asks the design questions in numbered rounds. Each question comes with a recommended answer, so replying `yes` accepts it:

```
**Q1 — Export scope:** Current filtered view only, or the full dataset?
-> Current filtered view only

**Q2 — Delivery:** Synchronous download or background job + email?
-> Synchronous download (reports are < 10k rows)
```

When no questions remain open, it proposes testing seams. Once you confirm, it writes `plans/csv-export/PRD.md`.

### 2. Slice: `/start-plan`

```
/start-plan csv-export
```

The agent presents a task table (ID, title, `Blocked by`, deliverable, test seam) and iterates with you until you approve it. Then it writes `plans/csv-export/INDEX.md` and one file per task under `plans/csv-export/tasks/`.

### 3. Build: `/run-plan`

```
/run-plan csv-export
```

The agent creates `feat/csv-export` and builds every task with red → green TDD. It runs your tests, linter and typechecker after each task and commits each task on its own. After the last task it runs a two-axis review and fixes the confirmed problems. Its handoff report lists the commits, the check results and any judgement calls it left alone. It does not merge.

You can re-run `/run-plan` to resume after an interruption. `INDEX.md` records each task's status and the base commit.

---

## The skills in detail

### `start-task`: design interview → PRD

1. **Facts first.** Inspects architecture, existing `GLOSSARY.md`, `docs/adr/` and tests. It never asks what it can look up.
2. **Design tree in rounds.** Asks every open decision whose prerequisites are settled (the *frontier*) in one numbered round. It recommends the simplest option, and "might need it later" items go to *Out of Scope*.
3. **Domain modelling inline.** Challenges fuzzy or overloaded terms and records the canonical term in `GLOSSARY.md`. It offers an ADR only when a decision passes all three gates: hard to reverse, surprising without context, and the result of a real trade-off.
4. **Testing seams.** Proposes the highest public boundaries to test at, noting what each seam catches and misses.
5. **PRD.** Writes `plans/<slug>/PRD.md` from [PRD-TEMPLATE.md](start-task/references/PRD-TEMPLATE.md): problem, solution, numbered user stories, implementation decisions, seams and out-of-scope items.

### `start-plan`: PRD → task graph

1. **Load context.** Reads the PRD, glossary and ADRs. Looks for **prefactoring** ("make the change easy, then make the easy change") and names existing code each task should **reuse** or **delete**.
2. **Draft the graph** using [SLICING-RULES.md](start-plan/references/SLICING-RULES.md):
   - **Vertical tracer bullets.** Each task cuts through every layer for one narrow behaviour, stays green on its own, and fits one fresh context window.
   - **Wide refactors** are split into *expand → migrate batches → contract* so CI stays green.
   - **`Blocked by` edges** list true gates only. The graph must be acyclic.
   - **Nothing speculative.** Every task traces back to a PRD story or decision.
3. **Review with you** as a table until you approve it.
4. **Write files** from [TASK-TEMPLATE.md](start-plan/references/TASK-TEMPLATE.md), numbered so that blockers come first. `INDEX.md` holds status and verify commands.

### `run-plan`: build, verify, review

1. **Prepare.** Reads the plan and finds the repo's real test, lint and typecheck commands, including Ruff, Mypy and Vulture where configured. Creates `feat/<slug>` and records the base commit.
2. **Frontier loop.** Repeatedly picks the `ready` tasks whose blockers are `done`:
   - **Multi-agent mode** (independent tasks): one fresh subagent per task in its own worktree, given only context pointers. Each task merges back once its checks pass.
   - **Single-agent mode:** one task at a time on the integration branch.
   - **Per task:** red → green micro-cycles at the agreed seam ([TDD-GUIDE.md](run-plan/references/TDD-GUIDE.md)), then the full verification gate, then one atomic commit `<NN>: <title>`.
   - If a task can't pass without a decision from you, it is marked `blocked` with the reason. The agent never weakens tests or widens scope to force it green.
3. **Two-axis review** of `git diff <base>...HEAD` ([REVIEW-CHECKLIST.md](run-plan/references/REVIEW-CHECKLIST.md)):
   - **Standards:** repo standards, the engineering principles and Fowler's code smells.
   - **Spec:** missing requirements, scope creep and wrong behaviour.
   - The two axes run separately so neither hides the other. The agent fixes hard violations and spec defects, and applies judgement calls only when they plainly improve readability.
4. **Handoff.** Reports the branch, commits, check results and review outcome, and offers a short retro if anything got in the way.

---

## Files the pipeline writes into your repo

```
your-repo/
├── GLOSSARY.md                 # canonical domain terms (or GLOSSARY-MAP.md for multiple contexts)
├── docs/adr/
│   └── 0001-<decision>.md      # only for decisions that pass the three-gate rule
└── plans/<slug>/
    ├── PRD.md                  # start-task
    ├── INDEX.md                # start-plan: dependency table, status, verify commands, base commit
    ├── RESEARCH.md             # run-plan (optional): shared pointers for implementers
    └── tasks/
        ├── 01-<task>.md        # acceptance criteria as checkboxes, Blocked by, test seam
        └── 02-<task>.md
```

Commit these files with the code. Together they give the next person (or agent) the design history.

---

## Engineering principles

All code is written and reviewed against [ENGINEERING-PRINCIPLES.md](run-plan/references/ENGINEERING-PRINCIPLES.md):

- **KISS, DRY, YAGNI.** Use the plainest construct, keep one source of truth, and build only what the acceptance criteria require.
- **Delete and reuse before adding.** Look for existing code first, and remove whatever the change makes dead.
- **Explicit typing.** Every signature is annotated. `Any` is never allowed, and `# type: ignore` only for third-party faults, with a reason.
- **Readable, Pythonic code.** Standard idioms beat ported patterns, and clear beats clever.
- **Clean linters.** Ruff, Mypy and Vulture problems are fixed, not silenced.
- **No arbitrary targets.** The goal is clearer code, not fewer lines.

The earlier stages apply the same bias. `start-task` recommends the simplest design that meets the need, and `start-plan` names existing code for each task to reuse.

---

## Core concepts

| Term | Meaning |
| --- | --- |
| **Design tree** | The decisions behind a feature, where each decision unlocks the ones that depend on it. |
| **Frontier** | The open items whose prerequisites are all settled: questions in `start-task`, runnable tasks in `run-plan`. |
| **Seam** | A public boundary where behaviour is tested. Agreed during design and carried onto every task. |
| **Tracer bullet** | A thin task that cuts through every layer for one behaviour and is verifiable on its own. |
| **Prefactor** | A small behaviour-preserving change that makes the real change easy. It runs as an early blocking task. |
| **Expand → migrate → contract** | How a wide refactor stays green: add the new form, move callers over in batches, then remove the old form. |
| **Two-axis review** | Separate Standards and Spec reviews, so passing one never hides a failure on the other. |

---

## Requirements

- **`start-task`, `start-plan`:** nothing beyond an agent that can read and write files.
- **`run-plan`:** `git`. It uses your repo's own test, lint and typecheck commands and won't install missing tools; it reports them instead. Multi-agent mode needs a harness that supports subagents and git worktrees, and otherwise falls back to single-agent mode.

The engineering principles are written for Python. For other languages, add your own standards file (see below).

---

## Customising

- **Repo standards win.** If your repo has `CODING_STANDARDS.md`, `CONTRIBUTING.md` or linter configs, the review follows them over the bundled baseline.
- **Change the defaults.** Edit the files under each skill's `references/` folder (templates, slicing rules, principles, review checklist). The `SKILL.md` files link to them by relative path.
- **Other languages.** Replace the Python-specific lines in `ENGINEERING-PRINCIPLES.md` and `TDD-GUIDE.md` with your stack's equivalents (e.g. ESLint and `tsc` instead of Ruff and Mypy).
