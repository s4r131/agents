# Two-Axis Code Review Checklist

Review `git diff <base-ref>...HEAD` along **two strictly separate axes** so passing one never hides failure on the other. When subagents are available, dispatch both axes in parallel with fresh context windows.

## Axis 1 — Standards Review

1. Collect every documented repo standards file (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, linter/style configs, `GLOSSARY.md`, relevant `docs/adr/`).
2. Inspect the diff against those documented standards **and** the bundled baseline — [ENGINEERING-PRINCIPLES.md](ENGINEERING-PRINCIPLES.md) plus the Fowler code smells below:
   - **Repo overrides:** Documented repo standards always win over the baseline.
   - **Skip tooling-enforced rules:** Let linters/typecheckers catch formatting and syntax.
   - **Distinguish severity:** A breach of a documented standard, or a clear breach of the principles (an unannotated new signature, any use of `Any`, code no acceptance criterion needs, a new helper that duplicates an existing one), can be a **hard violation**. Smells are always **judgement calls**.
   - **Weigh the remedy:** Report a smell only when fixing it would leave the code plainly easier to read. Several remedies add code (a new type, a new helper), which the principles' preference for deletion and reuse argues against, and a shorter or "less complex" diff is never a goal in itself.

### Fowler Code-Smell Baseline
- **Mysterious Name:** Name fails to reveal intent -> rename clearly.
- **Duplicated Code:** Same logic shape repeated across hunks/files -> extract shared helper.
- **Feature Envy:** Method reaches into another object's data more than its own -> move it to that data.
- **Data Clumps:** Same group of parameters travels together repeatedly -> bundle into a type/dataclass.
- **Primitive Obsession:** Raw string/int stands in for a domain concept -> give it a small dedicated type.
- **Repeated Switches:** Same conditional dispatch on a type repeats in multiple sites -> use polymorphism or one shared map.
- **Shotgun Surgery:** One logical change scatters edits across many files -> colocate what changes together.
- **Divergent Change:** One module changes for multiple unrelated reasons -> split by responsibility.
- **Speculative Generality:** Unused hooks, flags, or abstractions not required by the PRD -> delete and inline.
- **Message Chains:** Deep `a.b().c().d()` chains -> expose one method on the owning boundary.
- **Middle Man:** Wrapper that only delegates -> call the real target directly.
- **Refused Bequest:** Subclass ignores most of its parent -> switch to composition.

## Axis 2 — Spec Review

Compare the diff directly against `plans/<slug>/PRD.md` and every task's acceptance criteria. Report:
1. **Missing or partial requirements** (quote the exact PRD line or acceptance criterion).
2. **Scope creep** (behavior added in the diff that neither the PRD nor tasks asked for).
3. **Incorrect behavior** (implemented, but diverges from the PRD contract or edge cases).

## Reporting Format

Present findings under separate `## Standards` and `## Spec` headings, citing `file:line` and quoting the violated rule or PRD requirement. End with a one-line count per axis and the highest-severity item within each axis (never merge or rerank across axes).
