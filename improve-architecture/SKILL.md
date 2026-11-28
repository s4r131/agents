---
name: improve-architecture
description: "Scan a Python codebase for deepening opportunities (shallow modules that should become deep ones), filter them through the engineering principles, present the survivors as a visual HTML report, and write a brief for the chosen candidate under plans/{slug}/BRIEF.md ready for start-task. Use when the user wants an architecture review, refactoring candidates, or code that is easier to test and navigate."
version: 0.1.0
capability: architecture-review
requires_bins: ["git"]
requires_python: []
---

# Improve Architecture

Find **deepening opportunities**: refactors that turn shallow modules into deep ones, so callers get more leverage, maintainers get locality, and tests cross one interface. This skill finds and frames a candidate; it does not design the interface in detail or change code. The chosen candidate goes to `start-task` as a brief.

Two references govern everything below — read both before exploring:

- [references/ENGINEERING-PRINCIPLES.md](references/ENGINEERING-PRINCIPLES.md) is the standard every candidate must meet. It is the same file `run-plan` builds and reviews to, bundled verbatim, so a refactor proposed here is one `run-plan` can pass review with. Where the repo documents its own standards, those win.
- [references/DESIGN-VOCABULARY.md](references/DESIGN-VOCABULARY.md) defines the architecture terms (**module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality**). Use them exactly; don't drift into "component", "service", "API", or "boundary".

## Process

### 1. Scope, then explore
Deepening pays off by making future changes easier, so look where change happens (YAGNI applies to the review itself):
- If the user named a direction (a package, a subsystem, a pain point), take it.
- Otherwise walk back through `git log --oneline --stat` to find the hot spots — the paths that keep coming up — and start there. Widen only if changes are scattered.

Read `GLOSSARY.md` (or `GLOSSARY-MAP.md`) and the `docs/adr/` files for the area first: the domain language names good seams, and ADRs record decisions not to re-litigate.

Then walk the code — in a fresh read-only subagent when available — and note where you meet friction:
- Understanding one concept means bouncing between many small modules.
- A module is **shallow**: its interface is nearly as complex as its implementation (one-method "manager" classes, pass-through wrappers, `utils.py` grab bags).
- Pure functions were extracted for testability, but the bugs live in how they are called (no **locality**).
- Modules leak across their seams: callers reach into private names, or know about ordering and configuration they shouldn't.
- Tests patch the repo's own internals (`mock.patch` on its own modules) because the interface can't be tested directly.
- The typechecker is switched off at an interface: `Any`, a bare `dict` or `list`, a missing annotation, or a `# type: ignore`.
- Vulture reports dead code, or a seam has a `Protocol`/ABC with only one adapter.

Apply the **deletion test** to anything that looks shallow: if deleting the module makes complexity vanish, it was a pass-through; if complexity reappears across its callers, it is earning its keep.

### 2. Put every candidate through the principles gate
Drop any candidate that fails a check below — do not list it as "speculative" instead:

| Principle | The candidate must |
| --- | --- |
| **Deletion and reuse first** | Name the code it deletes (wrappers, duplicate helpers, replaced tests) and any existing module that can absorb the behaviour. A candidate that only adds code needs a stated reason. |
| **YAGNI** | Fix friction that exists today in code that is changing. No seam, port, flag, or base class for a need nobody has stated; no port with a single adapter. |
| **KISS** | Use the plainest shape that works: a function before a class, a `Protocol` only at a seam where two adapters really exist, the standard library before a dependency. |
| **DRY** | Give one piece of knowledge one home. Code that merely looks alike is not a candidate. |
| **Explicit typing** | Leave the interface fully annotated with no `Any` in any form; data crossing the seam is a `dataclass`, `TypedDict`, or `Protocol`. |
| **Readable and Pythonic** | Read as obvious to an experienced Python developer — no layering or pattern ceremony ported from other languages. |
| **Linters** | Be reachable with Ruff, Mypy, and Vulture clean, without new `# noqa`, `# type: ignore`, or whitelist entries. |
| **No arbitrary targets** | Be justified by leverage, locality, or testability — never by line count, file size, or a complexity score — and leave working code that causes no friction alone. |

Classify each survivor's dependencies using [references/DEEPENING.md](references/DEEPENING.md); the category decides how the deepened module will be tested.

### 3. Present the candidates as an HTML report
Write one self-contained HTML file to the OS temp directory (`$TMPDIR`, else `/tmp`, or `%TEMP%` on Windows) as `architecture-review-<timestamp>.html`, so nothing lands in the repo. Open it for the user and give the absolute path. Follow [references/REPORT-FORMAT.md](references/REPORT-FORMAT.md): one card per candidate with a before/after diagram, what it deletes, the dependency category, and a recommendation strength, ending with a top recommendation.

- Use `GLOSSARY.md` terms for the domain and the design vocabulary for the architecture: "the Order intake module", not "the FooBarHandler" or "the Order service".
- If a candidate contradicts an ADR, include it only when the friction is real enough to reopen the decision, and mark it clearly on the card.
- Do not propose detailed interfaces yet. Ask: "Which of these would you like to explore?"

### 4. Settle the choice
- **User picks a candidate:** continue to Step 5.
- **User wants to compare interface shapes first:** follow [references/DESIGN-IT-TWICE.md](references/DESIGN-IT-TWICE.md), then carry the preferred design into the brief as the recommended direction.
- **User rejects a candidate for a lasting reason** (one a future review would need in order not to suggest it again): offer to record it as `docs/adr/NNNN-<slug>.md` — next sequential number, `status: accepted`, one to three sentences on the context, decision, and why. Skip reasons that are temporary ("not now") or self-evident.

### 5. Write the brief and hand off
Save `plans/<slug>/BRIEF.md` (`<slug>` is a short kebab-case name for the deepening) using [references/BRIEF-TEMPLATE.md](references/BRIEF-TEMPLATE.md). Record facts and the recommended direction only; open design decisions go in the brief as questions for `start-task` to settle with the user, along with glossary terms, testing seams, and the PRD.

Tell the user the next step: run the `start-task` skill on `plans/<slug>/BRIEF.md`.

## Completion Criteria
- Exploration was scoped to a named direction or to hot spots from the commit history.
- Every candidate in the report passed the principles gate, names what it deletes, and carries a dependency category.
- The HTML report was written outside the repo and its absolute path given to the user.
- The user chose a candidate, and `plans/<slug>/BRIEF.md` is saved and ready for the `start-task` skill — or the user chose none and any lasting rejection reason was offered as an ADR.
