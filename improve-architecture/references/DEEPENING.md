# Deepening

How to deepen a cluster of shallow modules safely, given its dependencies. Uses the terms in [DESIGN-VOCABULARY.md](DESIGN-VOCABULARY.md).

## Dependency categories

Classify the candidate's dependencies. The category decides how the deepened module is tested across its seam.

### 1. In-process

Pure computation and in-memory state, with no I/O. Always deepenable: merge the modules and test through the new interface directly. No adapter and no port.

### 2. Local-substitutable

Dependencies with a real local stand-in: a temporary directory (`tmp_path`) for the filesystem, in-memory SQLite (`sqlite3.connect(":memory:")`) where the SQL is portable, or the test database the repo already runs. Deepenable when the stand-in exists. Tests run the deepened module against the stand-in. The seam is internal; no port appears in the module's external interface.

### 3. Remote but owned (ports and adapters)

Your own services across a network (internal HTTP APIs, queues). Declare a **port** at the seam as a `Protocol`. The deep module owns the logic and receives the transport as an injected **adapter**: an HTTP or queue adapter in production, an in-memory adapter in tests.

```python
class RateSource(Protocol):
    def rate(self, base: Currency, quote: Currency) -> Decimal: ...


def convert(amount: Money, quote: Currency, rates: RateSource) -> Money: ...
```

Recommendation shape: _"Declare a port at the seam, with an HTTP adapter for production and an in-memory adapter for tests, so the logic sits in one deep module even though it is deployed across a network."_

### 4. True external

Third-party services you don't control (payment, SMS, email providers). The deepened module takes the dependency as an injected port, and tests pass a fake adapter: a small hand-written class that satisfies the `Protocol`. Prefer that to `unittest.mock`, which the typechecker cannot check against the port.

## Seam discipline

- **One adapter means a hypothetical seam; two adapters mean a real one.** Don't declare a port unless two adapters are justified, typically production and test. A single-adapter seam is indirection, and YAGNI rules it out.
- **Categories 1 and 2 need no port.** If the real thing or a local stand-in can run in the test suite, inject nothing.
- **Keep internal seams internal.** A deep module can have private seams its own tests use. Don't expose them through the interface because a test wants them.
- **Type every port.** Annotate each method's parameters and return type with real types. A port that passes `Any` or a bare `dict` hides the contract it exists to state.

## Testing strategy: replace, don't layer

- Write new tests at the deepened module's interface. The interface is the test surface.
- Delete the old unit tests on the shallow modules once those exist; they are now waste, and deleting them is part of the candidate.
- Assert on observable outcomes through the interface, using known literal values, not internal state or mock call counts.
- Tests should survive internal refactors. A test that must change when the implementation changes is testing past the interface.
- Mock only at system boundaries (categories 3 and 4). Never patch the repo's own modules.
