# Design It Twice

Use this when the user wants to compare interface shapes for a chosen candidate before the brief is written. Your first idea is unlikely to be the best (Ousterhout). Uses the terms in [DESIGN-VOCABULARY.md](DESIGN-VOCABULARY.md).

The output is a recommended direction for the brief. `start-task` settles the final design with the user.

## Process

### 1. Frame the problem space

Write a short explanation for the user:

- The constraints any new interface must satisfy.
- The dependencies it relies on and their category (see [DEEPENING.md](DEEPENING.md)).
- A rough typed Python sketch that makes the constraints concrete. It illustrates; it is not a proposal.

Show it, then go straight to Step 2 so the user can read while the designs are produced.

### 2. Produce three or more different designs

Dispatch one fresh subagent per design in parallel when available; otherwise produce each design in its own isolated pass. Each must be a **radically different** interface for the deepened module.

Give each a technical brief: the files involved, the coupling, the dependency category, what sits behind the seam, the design vocabulary, the repo's `GLOSSARY.md` terms, and the path to [ENGINEERING-PRINCIPLES.md](ENGINEERING-PRINCIPLES.md) — a fresh subagent follows only the rules it is handed. Give each a different constraint:

- **Design 1:** Minimise the interface. One to three entry points, with the most leverage per entry point.
- **Design 2:** Optimise for the most common caller. Make the default case trivial.
- **Design 3:** Plain functions and dataclasses only. No classes holding state unless state must persist between calls.
- **Design 4 (only for dependency categories 3 and 4):** Ports and adapters across the seam.

Each design returns:

1. The interface: fully annotated signatures with no `Any`, plus invariants, ordering constraints, and the exceptions raised.
2. A usage example from a caller's point of view.
3. What the implementation hides behind the seam.
4. The dependency strategy and any adapters.
5. What existing code it deletes or reuses.
6. Trade-offs: where leverage is high and where it is thin.

### 3. Compare and recommend

Present the designs one at a time, then compare them in prose on **depth** (leverage at the interface), **locality** (where change concentrates), and **seam placement**.

Check each against the engineering principles before recommending. Mark down a design that adds a parameter, flag, base class, or port for a need nobody has stated, or that adds more code than it removes without a stated reason. Flexibility nobody asked for is a cost.

Give your own recommendation and say why. If parts of different designs combine well, propose the hybrid. Be opinionated: the user wants a strong read, not a menu.
