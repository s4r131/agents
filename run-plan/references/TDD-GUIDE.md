# TDD Guide (Red -> Green Vertical Cycles)

Consult this guide before and during every task in `run-plan`.

## Core Loop Rules

1. **Red before green:** Write one failing test first, run it to observe the expected failure, then write only enough production code to make it pass.
2. **One vertical slice at a time:** One seam -> one behavioral test -> minimal implementation -> repeat. Never bulk-write all tests upfront before writing code (horizontal slicing produces brittle tests coupled to imagined internals).
3. **Test only at pre-agreed seams:** Test through the public boundary specified in the task/PRD (`GLOSSARY.md` terms in test names). If a new seam is needed, pause and confirm it rather than testing private helpers.
4. **No refactoring during red -> green:** Keep implementation cycles focused on behavior; refactoring belongs to the review stage (`REVIEW-CHECKLIST.md`). That defers restructuring, not care: new code follows `ENGINEERING-PRINCIPLES.md` from its first line.

## Good vs. Bad Tests

- **Good test:** Reads like a specification ("user can checkout with valid cart"), exercises the public interface, asserts observable outcomes using **independent known literals**, and survives internal refactors.
- **Implementation-coupled (avoid):** Tests private methods, asserts internal mock call order/counts, or queries internal storage directly instead of reading back through the public interface.
- **Tautological (avoid):** Recomputes the expected result with the same formula/logic as production code, so it can never catch a logic bug.

## Mocking Boundaries

- **Mock ONLY at system boundaries:** External HTTP/API clients, clocks/time, randomness, third-party services, or (when necessary) slow external I/O. Prefer a real in-memory/temp test DB over mocking query layers.
- **Never mock** your own internal classes, modules, or collaborators.
- **Design seams for clean injection:** Pass boundary clients via dependency injection and expose focused operation methods (`get_user`, `create_order`) rather than one generic conditional fetcher.
