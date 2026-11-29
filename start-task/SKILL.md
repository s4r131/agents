---
name: start-task
description: "Interview the user through a design tree, capture domain terminology in GLOSSARY.md and key ADRs inline, agree testing seams, and synthesize a complete PRD under plans/{slug}/PRD.md. Use when starting a new project, feature, or major design before planning."
version: 0.1.0
capability: project-discovery
requires_bins: []
requires_python: []
---

# Start Task

Sharpen a raw idea into a shared design, a crisp domain vocabulary, agreed testing seams, and a written PRD ready for the `start-plan` skill. Do not write the PRD until the design-tree frontier is empty and the user confirms shared understanding.

## Process

### 1. Gather codebase facts first
Inspect the repo — architecture, `GLOSSARY.md` or `GLOSSARY-MAP.md`, `docs/adr/`, tests — before asking anything. **Facts are your job; decisions are the user's:** never ask what you can verify from files or tools. If a round needs a deeper lookup, dispatch a read-only subagent for it and ask the rest of the frontier now.

### 2. Grill the design tree in rounds
Map the problem as a **design tree**, where each decision unlocks the ones that hang off it. Work the **frontier** — every decision whose prerequisites are already settled — one round at a time.

Ask the whole current frontier in a single numbered round. Word each recommended answer so `"yes"` accepts it:

```markdown
**Q1 — <Short title>:** <Question, with concrete options when useful>

-> <Recommended answer>

---

**Q2 — <Short title>:** <Question>

-> <Recommended answer>
```

Recommend the simplest option that meets the stated need. When an answer rests on "we might need it later", recommend leaving it out and record it under the PRD's Out of Scope — the cheapest code to delete is code that was never planned.

Wait for the answers, update the tree, recompute the frontier, and repeat. Hold back any question whose answer depends on an open one in the current round.

### 3. Model the domain inline
As concepts crystallize:
- **Challenge fuzzy terms.** If the user overloads a term or contradicts `GLOSSARY.md`, settle the canonical term on the spot.
- **Update `GLOSSARY.md` inline.** Create it on the first resolved domain term and keep it current, following [references/GLOSSARY-FORMAT.md](references/GLOSSARY-FORMAT.md). Domain vocabulary only — no implementation specs.
- **Offer ADRs sparingly.** Propose one under `docs/adr/NNNN-slug.md` only when a decision is **hard to reverse**, **surprising without context**, and **the result of a real trade-off**. Follow [references/ADR-FORMAT.md](references/ADR-FORMAT.md).

### 4. Agree testing seams
Once the frontier is empty, propose the **seams** (public boundaries) where the feature will be verified:
- Prefer existing seams; pick the highest boundary possible (ideally one per capability).
- Note in one line what each seam **catches** and what it **misses**.
- Confirm the seams and the shared understanding with the user before writing the PRD.

### 5. Write the PRD
Synthesize every decision into `plans/<slug>/PRD.md` (`<slug>` is a short kebab-case name for the feature) using [references/PRD-TEMPLATE.md](references/PRD-TEMPLATE.md):
- Use canonical `GLOSSARY.md` terms throughout and respect existing ADRs.
- Keep decisions at the module / interface / contract level. Omit volatile file paths and throwaway snippets; inline a minimal schema or state-machine snippet only when it pins a decision more precisely than prose.

### 6. Hand off to start-plan
Stop once the PRD is saved. Tell the user the next step is the `start-plan` skill on `plans/<slug>/`, which slices the PRD into tasks. Do not suggest `run-plan`: it needs the `INDEX.md` and task files that only `start-plan` writes. Do not slice tasks or write code here, however small the feature.

## Completion Criteria
- The design-tree frontier is empty and the user has confirmed shared understanding and testing seams.
- `GLOSSARY.md` (if domain terms emerged) and any qualifying `docs/adr/` files are written.
- `plans/<slug>/PRD.md` is saved and the user has been pointed to the `start-plan` skill as the next step.
