# Brief Template

Save to `plans/<slug>/BRIEF.md`. The brief is the input to `start-task`: it records what the review found and recommends, and leaves the design decisions open. Use `GLOSSARY.md` terms for the domain and the design vocabulary for the architecture. Name modules and symbols, not line numbers.

```markdown
# Brief: <Short Name of the Deepening>

**Slug:** `<slug>`
**Source:** architecture review, <date>
**Recommendation strength:** Strong | Worth exploring
**Dependency category:** in-process | local-substitutable | ports and adapters | true external
**Related ADRs:** `docs/adr/NNNN-slug.md` (or None)

## Friction Today

What hurts and where, in two to four sentences. Include the evidence: how often the area changes, tests that patch internals, untyped interfaces, the result of the deletion test.

## Modules Involved

- `<package.module or symbol>` — <its role today>

## Proposed Deepening

The direction, in plain English: which modules collapse into which deep module, where the seam sits, and what moves behind it. If Design It Twice ran, name the preferred design and why.

## What It Deletes and Reuses

- **Deletes:** <wrappers, duplicate helpers, tests replaced by tests at the new interface>
- **Reuses:** <existing modules that absorb the behaviour>

## Principles Check

One line per principle on how the deepening meets it: deletion and reuse first, YAGNI, KISS, DRY, explicit typing, Pythonic, linters clean, no arbitrary targets.

## Testing Direction

How the deepened module would be tested given its dependency category, and which existing tests it replaces.

## Open Questions for start-task

1. <A design decision the user must make>
2. <A design decision the user must make>

## Out of Scope

Related friction the review saw and deliberately left alone.
```
