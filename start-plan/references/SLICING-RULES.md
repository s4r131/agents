# Vertical Slicing & Dependency Rules

## Tracer-Bullet Vertical Slices (Default)

Every standard task must satisfy all four properties:
1. **End-to-end vertical cut:** Connects every layer needed for one narrow user-visible behavior (schema/model, core logic, interface/API/UI, and behavioral tests) — never "build all DB tables" followed by "build all endpoints" followed by "write tests".
2. **Independently verifiable:** Landing the task keeps the build and test suite green and delivers a behavior you can demo or assert through a public seam.
3. **Single-window sized:** Small enough for one agent in a fresh context window to implement, test, and verify cleanly without context drift.
4. **Prefactor first:** If an existing module blocks clean insertion, schedule a small behavior-preserving prefactor task first and have downstream slices depend on it.

## Blocking Edges (DAG Frontier)

- Only list **true gates** under `Blocked by`. If two slices touch independent capabilities after a shared foundation lands, both depend only on the foundation so they can execute in parallel on the frontier.
- Number tasks topologically (`01`, `02`, ...) so blockers always carry lower numbers than dependents.

## Exception: Wide Refactors (Expand -> Migrate -> Contract)

When a mechanical change (renaming a shared column, changing a ubiquitous type signature) fans across many files and would break the build in one edit:
1. **Expand (Task `01`):** Introduce the new form beside the old form; keep both working and CI green.
2. **Migrate batches (Tasks `02..NN-1`, blocked by `01`):** Convert callers in bounded batches (by package or directory), keeping CI green after each batch.
3. **Contract (Final task, blocked by all migrate batches):** Remove the legacy form once zero callers remain.

If batches cannot stay independently green, let them share an integration branch and block a final integrate-and-verify task on all of them.
