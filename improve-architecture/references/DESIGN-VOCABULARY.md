# Design Vocabulary

The language for designing **deep modules**: a lot of behaviour behind a small interface, placed at a clean seam, and testable through that interface. The aim is leverage for callers, locality for maintainers, and testability for everyone.

This is architecture vocabulary. Domain vocabulary lives in the repo's `GLOSSARY.md`.

## Terms

Use these terms exactly. Consistent language is the whole point.

**Module**:
Anything with an interface and an implementation, at any scale: a function, a class, a package, or a slice spanning several layers. This is wider than Python's own meaning (a `.py` file) — say "file" or "package" when you mean those.
_Avoid_: unit, component, service

**Interface**:
Everything a caller must know to use the module correctly: the type signature, plus invariants, ordering constraints, the exceptions it raises, required configuration, and performance characteristics. In Python the visible part is the public names (no leading underscore, exported from the package's `__init__.py` or `__all__`).
_Avoid_: API, signature (both cover only the type-level surface)

**Implementation**:
What is inside a module: its body of code. Use "adapter" when the seam is the topic, "implementation" otherwise.

**Depth**:
Leverage at the interface: how much behaviour a caller or test can exercise per unit of interface they have to learn. A module is **deep** when a lot of behaviour sits behind a small interface, and **shallow** when the interface is nearly as complex as the implementation.

**Seam** _(Michael Feathers)_:
A place where behaviour can be altered without editing in that place; the location where a module's interface lives. Where the seam goes is its own design decision, separate from what goes behind it.
_Avoid_: boundary (overloaded with DDD's bounded context)

**Adapter**:
A concrete thing that satisfies an interface at a seam. It names a role (the slot it fills), not its substance: a Postgres repository is a small adapter with a large implementation; an in-memory fake is the reverse.

**Port**:
An interface declared at a seam so that adapters can be swapped across it. In Python, a `typing.Protocol`.

**Leverage**:
What callers get from depth: more capability per unit of interface learned. One implementation pays back across N call sites and M tests.

**Locality**:
What maintainers get from depth: change, bugs, knowledge, and verification concentrate in one place. Fix once, fixed everywhere.

## Relationships

- A **module** has exactly one **interface**, the surface it presents to callers and tests.
- **Depth** is a property of a **module**, measured against its **interface**.
- A **seam** is where a **module**'s **interface** lives.
- An **adapter** sits at a **seam** and satisfies the **interface**.
- **Depth** produces **leverage** for callers and **locality** for maintainers.

## Deep vs shallow

```
Deep (aim for this)              Shallow (avoid)
┌─────────────────────┐          ┌─────────────────────────────────┐
│   Small interface   │          │         Large interface         │
├─────────────────────┤          ├─────────────────────────────────┤
│                     │          │  Thin implementation            │
│ Deep implementation │          └─────────────────────────────────┘
│                     │
└─────────────────────┘
```

When shaping an interface, ask:

- Can it have fewer entry points?
- Can the parameters be simpler?
- Can more complexity move inside?

## Principles

- **Depth belongs to the interface, not the implementation.** A deep module can be built from small, swappable parts inside; they are not part of its interface. A module can have **internal seams** (private, used by its own tests) as well as the **external seam** at its interface.
- **The deletion test.** Imagine deleting the module. If complexity vanishes, it was a pass-through. If complexity reappears across N callers, it was earning its keep.
- **The interface is the test surface.** Callers and tests cross the same seam. Wanting to test past the interface means the module is the wrong shape.
- **One adapter means a hypothetical seam; two adapters mean a real one.** Don't introduce a seam unless something actually varies across it. This is YAGNI applied to seams.
- **The simplest deep module is a function.** A typed function with a short parameter list is often the whole interface. Reach for a class when there is state to hold between calls, and a `Protocol` only when a seam is real.

## Designing for testability

1. **Accept dependencies, don't create them.**

   ```python
   # Testable: the gateway is passed in
   def process_order(order: Order, gateway: PaymentGateway) -> Receipt: ...

   # Hard to test: the gateway is built inside
   def process_order(order: Order) -> Receipt:
       gateway = StripeGateway()
       ...
   ```

2. **Return results, don't mutate arguments.**

   ```python
   # Testable: the result is returned
   def calculate_discount(cart: Cart) -> Discount: ...

   # Hard to test: the caller's object is changed in place
   def apply_discount(cart: Cart) -> None:
       cart.total -= compute(cart)
   ```

3. **Keep the surface small.** Fewer entry points mean fewer tests; fewer parameters mean simpler setup.

4. **Type the seam.** Every name crossing the interface is annotated with a real type — a `dataclass`, `TypedDict`, `Protocol`, or union, never `Any`. An untyped interface cannot be held steady by the typechecker.

## Rejected framings

- **Depth as the ratio of implementation lines to interface lines** (Ousterhout): rewards padding the implementation, and line counts are never a target. Depth here means leverage.
- **"Interface" as a `Protocol`, an ABC, or a class's public methods**: too narrow. The interface includes every fact a caller must know.
- **"Boundary"**: overloaded with DDD's bounded context. Say **seam** or **interface**.
