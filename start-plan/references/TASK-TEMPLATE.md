# Task & Index Templates

## Per-Task File (`plans/<slug>/tasks/<NN>-<task-slug>.md`)

```markdown
# <NN>: <Short Imperative Task Title>

**PRD:** `plans/<slug>/PRD.md`
**Blocked by:** None (can start immediately)
**Test seam:** `<Public interface / boundary from PRD>`

## What to Build

<1-3 concise sentences describing the end-to-end behavior this slice delivers from the user's or caller's perspective.>

## Acceptance Criteria

- [ ] <Observable behavior verified at the agreed test seam>
- [ ] <Edge case or error handling behavior>
- [ ] Existing and new tests, linter, and typecheck pass

## Notes

<Optional: existing code to reuse or remove (by module or symbol), domain constraints, ADR references, or a schema/state snippet.>
```

## Plan Index (`plans/<slug>/INDEX.md`)

```markdown
# Plan: <Feature Title>

**PRD:** `plans/<slug>/PRD.md`
**Branch:** `feat/<slug>`
**Base commit:** _(set by run-plan)_
**Verify commands:** `<test cmd>` ; `<lint/typecheck cmd>`
**Review:** pending

| ID | Task | Blocked by | Status | File |
| --- | --- | --- | --- | --- |
| 01 | <Task title> | — | ready | `tasks/01-<task-slug>.md` |
| 02 | <Task title> | 01 | ready | `tasks/02-<task-slug>.md` |
```

Task status lives only in this table, so there is one place to update and nothing to drift. Valid values: `ready` (not started) | `in_progress` | `done` | `blocked` (needs a user decision; the reason goes in the task's Notes).

`Base commit` and `Review` belong to `run-plan`. It records the base commit when it creates the branch, and sets `Review` to `done` once the two-axis review passes, which marks the whole run as finished.
