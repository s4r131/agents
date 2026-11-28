# PRD Template

Save to `plans/<slug>/PRD.md`. Use canonical `GLOSSARY.md` terminology throughout.

```markdown
# PRD: <Feature or Project Title>

**Slug:** `<slug>`
**Status:** approved
**Glossary:** `GLOSSARY.md` (or path from `GLOSSARY-MAP.md`)
**Related ADRs:** `docs/adr/NNNN-slug.md` (or None)

## Problem Statement

The problem from the user's perspective — why this matters now.

## Solution

The target outcome and experience from the user's perspective.

## User Stories

A thorough, numbered list covering every core path and important edge case:

1. As a <actor>, I want <capability>, so that <benefit>.
2. As a <actor>, I want <capability>, so that <benefit>.

## Implementation Decisions

Key settled architectural and contract decisions:
- Modules / boundaries to reuse, modify, or build (preferred in that order) and their public interfaces
- Data models, schema changes, or state transitions
- External API contracts, auth/security boundaries, and error handling
- Non-functional constraints (latency, compatibility, offline/sandbox limits)

*(Keep file paths and volatile snippets out. Inline a compact schema, type shape, or state machine only when prose would be ambiguous.)*

## Testing Seams & Decisions

- **Agreed seams:**
  - `<Seam name / public interface>` — catches `<behaviors>`; misses `<out-of-seam concerns>`.
- **Testing rules:** Verify observable behavior through public interfaces only; expected values come from independent literals or worked examples, never recomputed from the implementation.
- **Prior art:** Existing test patterns in the repo to mirror (if any).

## Out of Scope

Explicitly list what this PRD does NOT include to prevent scope creep during implementation.

## Open Risks / Further Notes

Any remaining constraints, rollout considerations, or links to prototypes.
```
