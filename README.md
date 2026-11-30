# Code Delivery Skill Pipeline

Four self-contained agent skills. Three form a pipeline that takes a raw idea to tested, reviewed code; the fourth reviews an existing Python codebase and feeds refactoring candidates into that pipeline. All state lives in plain Markdown files inside your repo (`GLOSSARY.md`, `docs/adr/`, `plans/<slug>/`), so you need no issue tracker, no database and no particular harness. Any agent that can read a `SKILL.md` can run them.

```
idea ──► start-task ──► start-plan ──► run-plan ──► reviewed feat/<slug> branch
          (design)       (slicing)      (build)
```

| Stage | Skill | Produces | You approve |
| --- | --- | --- | --- |
| 1. Design | [`start-task`](start-task/SKILL.md) | `plans/<slug>/PRD.md`, `GLOSSARY.md`, `docs/adr/NNNN-*.md` | Every design decision, testing seams, final understanding |
| 2. Slice | [`start-plan`](start-plan/SKILL.md) | `plans/<slug>/INDEX.md`, `plans/<slug>/tasks/NN-*.md` | Task breakdown and `Blocked by` edges |
| 3. Build | [`run-plan`](run-plan/SKILL.md) | `feat/<slug>` branch, one commit per task, review report | The handoff (nothing is merged for you) |

A fourth skill sits in front of the pipeline when the starting point is existing code, not a new idea:

| Skill | Produces | You approve |
| --- | --- | --- |
| [`improve-architecture`](improve-architecture/SKILL.md) | HTML review report (outside the repo), `plans/<slug>/BRIEF.md` | Which candidate to pursue |

```
existing code ──► improve-architecture ──► BRIEF.md ──► start-task ──► start-plan ──► run-plan
```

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
├── run-plan/
│   ├── SKILL.md                       # Frontier loop, TDD, review, handoff
│   └── references/
│       ├── ENGINEERING-PRINCIPLES.md  # KISS / DRY / YAGNI / typing / linters
│       ├── TDD-GUIDE.md               # Red → green vertical cycles, mocking rules
│       └── REVIEW-CHECKLIST.md        # Two-axis (Standards + Spec) review
└── improve-architecture/
    ├── SKILL.md                       # Architecture review → brief for start-task
    └── references/
        ├── ENGINEERING-PRINCIPLES.md  # Copy of run-plan's file (keep the two identical)
        ├── DESIGN-VOCABULARY.md       # Module, interface, depth, seam, adapter, leverage, locality
        ├── DEEPENING.md               # Dependency categories, seam discipline, test strategy
        ├── DESIGN-IT-TWICE.md         # Compare several interface designs
        ├── REPORT-FORMAT.md           # HTML report scaffold and diagram patterns
        └── BRIEF-TEMPLATE.md          # Shape of plans/<slug>/BRIEF.md
```

Each skill links only to its own `references/` folder, so you can copy a skill folder on its own.

---

## Installation

### Claude Code

Copy (or symlink) the four folders into a skills directory:

| Scope | Location |
| --- | --- |
| All your projects | `~/.claude/skills/` |
| One project only | `<project>/.claude/skills/` |

**macOS / Linux / Git Bash**

```bash
git clone https://github.com/s4r131/agents.git
cp -r agents/start-task agents/start-plan agents/run-plan agents/improve-architecture ~/.claude/skills/
```

**Windows PowerShell**

```powershell
git clone https://github.com/s4r131/agents.git
Copy-Item -Recurse agents\start-task, agents\start-plan, agents\run-plan, agents\improve-architecture "$HOME\.claude\skills\"
```

Restart Claude Code. The skills then appear as `/start-task`, `/start-plan`, `/run-plan` and `/improve-architecture`.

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

You can re-run `/run-plan` to resume after an interruption. It checks `INDEX.md` against the commits on the branch, picks the interrupted task back up and keeps any uncommitted work.

To build one task per run, add `once`:

```
/run-plan csv-export once
```

Each run then does a single task and stops. When every task is done, the next run does the review and the handoff. This gives every task a fresh context on a long plan, and it is the building block for an unattended loop. The whole run is finished when the `Review` field in `INDEX.md` is `done`.

### Starting from existing code: `/improve-architecture`

```
/improve-architecture
```

Run this in a Python repo when you want refactoring candidates instead of a new feature. You can name an area (`/improve-architecture the billing package`); otherwise the agent reads the commit history and starts with the code that changes most. It opens an HTML report with a before/after diagram for each candidate. Pick one, and it writes `plans/<slug>/BRIEF.md`. Then continue with the normal pipeline:

```
/start-task plans/<slug>/BRIEF.md
```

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
4. **Write files** from [TASK-TEMPLATE.md](start-plan/references/TASK-TEMPLATE.md), numbered so that blockers come first. `INDEX.md` holds each task's status, the verify commands and a `Review` field that starts as `pending`.

### `run-plan`: build, verify, review

1. **Prepare.** Reads the plan and finds the repo's real test, lint and typecheck commands, including Ruff, Mypy and Vulture where configured. Creates `feat/<slug>` and records the base commit. If the branch already exists, it resumes: a task with a commit counts as `done`, an interrupted `in_progress` task goes back to `ready` and runs first, and uncommitted work is kept.
2. **Frontier loop.** Repeatedly picks the `ready` tasks whose blockers are `done`:
   - **Multi-agent mode** (independent tasks): one fresh subagent per task in its own worktree, given only context pointers. Each task merges back once its checks pass.
   - **Single-agent mode:** one task at a time on the integration branch.
   - **Per task:** red → green micro-cycles at the agreed seam ([TDD-GUIDE.md](run-plan/references/TDD-GUIDE.md)), then the full verification gate, then one atomic commit `<NN>: <title>`.
   - If a task can't pass without a decision from you, it is marked `blocked` with the reason. The agent never weakens tests or widens scope to force it green.
3. **Two-axis review** of `git diff <base>...HEAD` ([REVIEW-CHECKLIST.md](run-plan/references/REVIEW-CHECKLIST.md)):
   - **Standards:** repo standards, the engineering principles and Fowler's code smells.
   - **Spec:** missing requirements, scope creep and wrong behaviour.
   - The two axes run separately so neither hides the other. The agent fixes hard violations and spec defects, and applies judgement calls only when they plainly improve readability.
   - Once the checks pass again, it sets the `Review` field in `INDEX.md` to `done`, which marks the run as finished.
4. **Handoff.** Reports the branch, commits, check results and review outcome, and offers a short retro if anything got in the way.

### `improve-architecture`: codebase review → brief

1. **Scope, then explore.** Takes the area you name, or finds hot spots in the commit history. Reads `GLOSSARY.md` and ADRs, then looks for friction: shallow modules, pass-through wrappers, tests that patch the repo's own internals, `Any` or missing annotations at an interface, ports with only one adapter.
2. **Principles gate.** Every candidate must pass each engineering principle. It has to name the code it deletes, fix friction that exists today, use the plainest shape, leave the interface fully typed and keep the linters clean. A candidate that fails is dropped, so the report has no "speculative" entries.
3. **HTML report.** One card per candidate with a before/after diagram, what it deletes, its dependency category ([DEEPENING.md](improve-architecture/references/DEEPENING.md)) and a recommendation strength. The file goes to your temp folder, not the repo.
4. **Settle the choice.** You pick a candidate. If you want to compare interface shapes first, it produces several different designs and recommends one ([DESIGN-IT-TWICE.md](improve-architecture/references/DESIGN-IT-TWICE.md)). If you reject a candidate for a lasting reason, it offers to record that as an ADR so later reviews don't suggest it again.
5. **Brief and handoff.** Writes `plans/<slug>/BRIEF.md` from [BRIEF-TEMPLATE.md](improve-architecture/references/BRIEF-TEMPLATE.md) with the facts, the recommended direction and the open questions. `start-task` settles the design and writes the PRD.

---

## Files the pipeline writes into your repo

```
your-repo/
├── GLOSSARY.md                 # canonical domain terms (or GLOSSARY-MAP.md for multiple contexts)
├── docs/adr/
│   └── 0001-<decision>.md      # only for decisions that pass the three-gate rule
└── plans/<slug>/
    ├── BRIEF.md                # improve-architecture (only when the work starts from a review)
    ├── PRD.md                  # start-task
    ├── INDEX.md                # start-plan: dependency table, status, verify commands, base commit, review status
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

The earlier stages apply the same bias. `start-task` recommends the simplest design that meets the need, and `start-plan` names existing code for each task to reuse. `improve-architecture` uses the principles as a gate: a refactoring candidate that fails any of them never reaches the report.

`improve-architecture` carries its own copy of the file so the skill folder still works when copied alone. If you edit the principles, change both copies.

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
| **Deep module** | A lot of behaviour behind a small interface. A shallow module has an interface nearly as complex as its implementation. |
| **Deepening** | A refactor that turns shallow modules into a deep one. |
| **Deletion test** | Imagine deleting a module. If complexity vanishes, it was a pass-through; if it reappears across callers, the module earns its keep. |
| **Two-axis review** | Separate Standards and Spec reviews, so passing one never hides a failure on the other. |

---

## Requirements

- **`start-task`, `start-plan`:** nothing beyond an agent that can read and write files.
- **`improve-architecture`:** `git` (for the commit history) and a browser to view the report. It is written for Python codebases. The report loads Tailwind and Mermaid from CDNs, so it needs an internet connection to render.
- **`run-plan`:** `git`. It uses your repo's own test, lint and typecheck commands and won't install missing tools; it reports them instead. Multi-agent mode needs a harness that supports subagents and git worktrees, and otherwise falls back to single-agent mode.

The engineering principles are written for Python. For other languages, add your own standards file (see below).

---

## Customising

- **Repo standards win.** If your repo has `CODING_STANDARDS.md`, `CONTRIBUTING.md` or linter configs, the review follows them over the bundled baseline.
- **Change the defaults.** Edit the files under each skill's `references/` folder (templates, slicing rules, principles, review checklist). The `SKILL.md` files link to them by relative path.
- **Other languages.** Replace the Python-specific lines in both copies of `ENGINEERING-PRINCIPLES.md` and in `TDD-GUIDE.md` with your stack's equivalents (e.g. ESLint and `tsc` instead of Ruff and Mypy).
