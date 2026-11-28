# Engineering Principles

The default standard for all code `run-plan` writes and reviews. Where the repo documents its own standards, those win.

- Maintain KISS, DRY, YAGNI, explicit typing and readable Python.
- When new code seems needed, prefer deletion and reuse over adding it.
- Do not pursue arbitrary line-count or complexity-reduction targets.
- Keep the linters clean: Ruff (lint and format), Mypy (types) and Vulture (dead code).

Pythonic is the goal: code an experienced Python developer would find obvious.

## In Practice

- **Reuse before you write:** Before adding a function, class, or module, look for one that already does the job and call or extend it — the task's Notes and `RESEARCH.md` name known candidates. Delete whatever your change makes dead in the same task.
- **YAGNI:** Build what the acceptance criteria require and stop. No parameters, flags, base classes, or hooks for needs nobody has stated.
- **KISS:** Use the plainest construct that reads well: a function before a class, the standard library before a new dependency, straight-line code before an abstraction.
- **DRY:** Keep one source of truth for each piece of knowledge (a rule, a constant, a schema). Code that merely looks alike is not yet duplication — leave it until a shared name would make it clearer.
- **Explicit typing:** Annotate every function's parameters and return type, and any variable whose type its value doesn't make obvious, so the typechecker can hold contracts steady across tasks. Never use `Any`, in any form (`Any`, `dict[str, Any]`, an unparameterised `dict` or `list`) — it switches the typechecker off and is cheating. Name the real type instead: a `dataclass`, `TypedDict`, `Protocol`, union, or `TypeVar`; use `object` for a value that is truly opaque. `# type: ignore` is allowed only for a fault in third-party code you cannot fix, scoped to the specific error code, with a comment saying why.
- **Readable and Pythonic:** Intent-revealing names and standard idioms (comprehensions, context managers, dataclasses, `pathlib`) over patterns ported from other languages. Clear beats clever.
- **Linters:** Run Ruff, Mypy and Vulture with the repo's own configuration as part of every verification gate, and fix what they report rather than silencing it. A `# noqa` or Vulture whitelist entry needs a comment saying why; `# type: ignore` follows the stricter typing rule above. Vulture guesses, so confirm code is really unused before deleting it. If the repo doesn't have one of these tools set up, say so in the handoff instead of installing it unasked.
- **No arbitrary targets:** The aim is clearer code, not less of it. Don't golf code, split a function to satisfy a size limit, or restructure working code the task doesn't touch.
