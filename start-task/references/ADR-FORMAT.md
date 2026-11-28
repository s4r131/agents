# ADR Format

ADRs live under `docs/adr/` using sequential numbering (`0001-short-slug.md`, `0002-short-slug.md`, ...). Create `docs/adr/` lazily only when the first qualifying decision is recorded.

## Three-Gate Qualification Rule

Offer an ADR only when **all three** are true:
1. **Hard to reverse:** Changing direction later carries meaningful cost.
2. **Surprising without context:** A future reader could reasonably wonder why it was built this way.
3. **Real trade-off:** Genuine alternatives existed and one was chosen for specific reasons.

Skip ADRs for obvious defaults or easily reversible choices.

## Minimal Template

```markdown
---
status: accepted
---

# NNNN: <Short Decision Title>

<1-3 crisp sentences: context, what we decided, and why.>
```

Add **Considered Options** or **Consequences** sections only when rejected alternatives or downstream effects are genuinely worth remembering.

## Common Qualifying Decisions
- Architectural shape (monorepo vs. multi-repo, storage/event model)
- Cross-module or cross-service integration boundaries
- High-lock-in tech choices (database, auth, messaging, runtime)
- Deliberate deviations from standard idioms (prevents future "helpful" rewrites)
- Invisible constraints (compliance, SLA, sandbox/proxy restrictions)
