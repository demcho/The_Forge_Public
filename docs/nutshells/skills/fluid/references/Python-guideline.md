# Python — FLUID Design Guideline
**Last_Synced:** 2026-09-20T00:42:02Z

> Project FLUID's language-agnostic modularity and Methodology into Python without
> allowing conventional Python layering, dynamic-typing looseness, framework
> accidentals, or cosmetic contract translation to redefine Concept ownership.

## §1 Authority and Boundary

This guideline is a Python host-language projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for the substrate-neutral grammar and construct spine.

It does not redefine those authorities. When this guideline conflicts with a
current governing Concept or protocol, the governing source wins and this
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply this guideline to Python identities we own and intentionally forge.
- Preserve borrowed Python, library, legacy, JSON, XML, database, REST, generated
  schema, and shared-model vocabulary exactly when contract fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic local
  dataclass, wrapper, or mapper.
- Translate only when contracts materially differ, and localize that translation
  at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign
vocabulary that our system has promised to honor.

### 1.2 Supported Python Baseline

The deterministic targets in this guideline assume Python 3.11 or newer. This
baseline includes `typing.Protocol`, dataclass slots, modern typing, exception
groups, and `asyncio.TaskGroup`. A project constrained to an older borrowed
runtime must declare that constraint and select explicit backports or
version-qualified translations; it does not silently weaken this guideline.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate mirrors
exactly at the Concept segment.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md

Mechanical (atomic module-as-Concept):
src/<organizationRoot>/<relativeScope>/<Concept>.py

Mechanical (expanded package-as-Concept):
src/<organizationRoot>/<relativeScope>/<Concept>/__init__.py
src/<organizationRoot>/<relativeScope>/<Concept>/<Concept>.py

Test:
tests/<relativeScope>/test_<Concept>.py
   (or tests/<relativeScope>/<Concept>/test_<Concept>.py for a package Concept)

Concept-owned resources:
src/<organizationRoot>/<relativeScope>/<Concept>/resources/...
tests/<relativeScope>/<Concept>/fixtures/...
```

Python differs from Java here: the cognitive side keeps a folder per Concept
(DKR convention), while the mechanical side projects the same `<Concept>` segment
as either one atomic module or one expanded package. The mirror holds at the
segment name and its casing, not at the file/folder arity.

### 2.1 Exact Concept Identity

- An owned Concept identity segment uses exact `PascalCase` for the module file
  or package directory and for the sovereign class: `Concept.py`, `class Concept`.
- Taxonomy, organization, and borrowed namespace segments retain conventional
  lowercase (`okc`, `concepts`, `automation`); this guideline does not authorize a
  global casing migration.
- This deliberately overrides PEP 8's "modules should be short, all-lowercase"
  for Concept-identity segments only, to preserve the Twin Taxonomy exact-casing
  mirror ratified for Java. This is an explicit FLUID exception to Python's
  conventional lowercase module/package names, not a claim that PascalCase
  modules are the Python norm.
- Linters may flag PascalCase modules/packages; configure targeted exceptions
  for Concept-identity segments, never a global naming-rule disablement and
  never abandonment of the mirror.
- Case-only moves require case-sensitive verification because a case-insensitive
  workstation (macOS) can hide failures that Linux CI will expose.

### 2.2 Colocation Means One Semantic Cell

The same Concept coordinate gathers the mechanical matter that changes and must
be verified together:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- Python behavior and state remain in the mirrored Concept module/package;
- tests and owned fixtures remain in their mirrored roots;
- external configuration, migrations, and borrowed contracts remain with their
  physical owners and are linked rather than copied.

One Concept does not imply one document per incidental Python symbol. Roles,
Facts, and mechanical parts remain owned by the Concept module until a modular
tradeoff earns an independent Concept.

### 2.3 Atomic Module-to-Package Promotion

An atomic `Concept.py` cannot own child modules or package resources. When a
Concept earns either, promote it to a package in one pointer migration:

```text
Before:
<scope>/Concept.py

After:
<scope>/Concept/__init__.py
<scope>/Concept/Concept.py
<scope>/Concept/<OwnedPart>.py
<scope>/Concept/resources/...
```

- Never retain both `Concept.py` and `Concept/` as live sovereign homes.
- Move the implementation into `Concept/Concept.py`.
- Re-export the prior public Contract from `Concept/__init__.py` and declare it
  in `__all__`, preserving imports such as `from scope.Concept import Concept`.
- Treat re-exports as a bounded compatibility boundary for concrete consumers,
  not as a second implementation.
- Verify the public import surface before and after the atomic move.

### 2.4 Embedded and Externalized Child Concepts

An embedded part remains in its parent's Concept module. A child receives a
nested mirrored coordinate only after it earns sovereign Concept identity and its
own companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md

Mechanical:
<organizationRoot>/<relativeScope>/<Parent>/<Child>.py
   (or <Parent>/<Child>/ as an expanded package)
```

If the parent is still an atomic `Parent.py`, externalizing a child first
promotes the parent to `Parent/` through §2.3. Externalization is an ownership
decision, not a file-count preference.

## §3 Python Form Projection

| FLUID form | Preferred Python projection | Qualification |
| :--- | :--- | :--- |
| Sovereign Concept / Stronghold | Same-named primary unit: a `Concept.py` module or a `class Concept` | Use the lowest-distance earned form; never add a dummy class beside a sufficient module, dataclass, or Protocol. |
| Owned behavior | Instance method on a Concept class, or module-level function colocated with the state it owns | Preserve the ratified owned-behavior casing; do not extract a stateless helper merely to shorten a function. |
| Intentional Role | `typing.Protocol` (structural) by default; `abc.ABC` when nominal identity is earned | A sole concrete class may itself play the Role. |
| Role implementation sibling | `<LensPrefix><DistinctionSuffix>` class | Distinction names the defining characteristic, provider identity, or physical backing; never generic `Impl`. |
| Immutable owned boundary Fact | `@dataclass(frozen=True)`; Pydantic `BaseModel` only at a validation/serialization boundary | Do not force borrowed models, ORM entities, or mutable actors into frozen dataclasses. |
| Invariant / admission / postcondition | Explicit runtime validation at the Concept interface (`__post_init__`, entry checks raising) | Type hints are advisory; the interface enforces. |
| Use/Test Case | Correlated `pytest` test in the mirrored Concept test scope | Test the Contract and postcondition, not incidental private structure. |
| Accidental mechanical part | Module-private (`_leading_underscore`) symbol inside the Concept cell | Promote visibility or a new module only when a Contract requires it. |

### 3.1 First-Choice Shape

Start with one cohesive owner. Python's idiomatic cohesive owner is often a
*module* rather than a class: a `Concept.py` may hold the Concept's state and
behaviors as module-level functions and constants when no per-instance state is
needed, or a single `class Concept` when stateful instances are required.

Select the lowest-distance earned form:

- cohesive stateful owner → `class Concept`;
- pure owned behavior/procedure set → `Concept.py` module of functions;
- immutable Fact Concept → same-named frozen `dataclass`;
- intentional Role Concept → same-named `Protocol`/`ABC`.

Do not introduce an empty companion class beside a sufficient module, dataclass,
or Protocol. Keep owned state as named attributes/fields and owned behaviors as
methods or colocated functions so collaborating behaviors share local scope without
parameter tunneling.

### 3.2 Roles: Protocol vs ABC

- Prefer `typing.Protocol` (PEP 544) for intentional Roles: it is structural,
  matches Python duck typing, and lets static tooling enforce "depend only on
  Contract Lenses" without inheritance coupling.
- Add `@runtime_checkable` only to a `Protocol` when a shallow runtime
  attribute-presence check is sufficient; it does not validate method
  signatures.
- Use `abc.ABC` when nominal identity, shared default implementation, explicit
  subclass registration, or nominal `isinstance` checking is genuinely earned.
- Do not create a Protocol/ABC plus a single `Impl` by reflex; a sole concrete
  class may itself be the Role.

### 3.3 Facts: dataclass vs NamedTuple vs Pydantic

- Default owned immutable Fact: `@dataclass(frozen=True, slots=True)` (stdlib,
  Python 3.10+, no dependency).
- `frozen=True` prevents attribute rebinding; it is shallow, not transitive.
  Fact fields must themselves be immutable or normalized/defensively copied at
  admission.
- Pydantic `BaseModel` only where validation/coercion or serialization crosses a
  boundary; treat it as a framework accidental, not the default Fact form.
- `NamedTuple` when tuple semantics are natural and interoperability requires it.
- Never wrap a borrowed/shared model in a cosmetic local dataclass.

### 3.4 Contract Enforcement Without a Compiler

Python type annotations are generally retained in `__annotations__`, but the
runtime does not automatically enforce them. A FLUID Contract therefore becomes
trustworthy through both:

- **Static:** type hints checked in CI by `mypy`/`pyright` (the construct-spine
  types are the Contract's declared shape);
- **Runtime:** explicit validation of domain invariants at the Concept interface —
  `__post_init__` for Facts, entry checks raising domain errors for behaviors.

Do not rely on bare `assert` for postconditions: `python -O` strips asserts. Use
explicit `if not cond: raise ...` for invariants that must hold in production.

### 3.5 Owned Identifier Casing

- Preserve FLUID identity casing for owned semantics: Concepts, Roles, Facts,
  Events, and Scenarios use exact `PascalCase`; behaviors, fields, and
  parameters use exact `lowerCamelCase`.
- This is a deliberate FLUID exception to PEP 8 `snake_case` for owned semantic
  identifiers so cognitive and mechanical coordinates remain exact.
- Preserve Python-required and borrowed names verbatim: `__init__`, framework
  callbacks, generated APIs, and external contracts are not renamed.
- Tooling exceptions must be scoped to owned FLUID identifiers; do not disable
  naming checks globally.

### 3.6 Public Surface

- Default mechanical accidentals to module-private (`_leading_underscore`).
- Use `__all__` to document intentional exports and control wildcard imports;
  it does not enforce privacy.
- Make a symbol public because another Concept depends on its Contract, not
  because the file exists.
- Avoid mutable module-level globals as hidden shared state; prefer explicit
  owned state or injected collaborators.
- Avoid `*args`/`**kwargs` and `Any` that erase the Contract signature.

## §4 Python Practices That Commonly Drift from FLUID

| Common Python practice | FLUID failure | Guideline response |
| :--- | :--- | :--- |
| `utils.py`, `helpers.py`, `common.py`, `services.py`, `models.py` | Splits one Concept by technical layer or creates a generic gravity well | Module/package owned matter by Concept identity; retain borrowed/framework names only at their real boundary. |
| Anemic dataclass plus external `service` functions | Separates Data from Behavior and hides Intent | Put owned behavior on the Concept (methods or colocated functions) unless a different owner is proven. |
| Passing bare `dict` everywhere | Erases the Contract; no validation or named fields | Use explicit Fact types (frozen dataclass/Pydantic) at boundaries. |
| Relying on type annotations alone | Annotations describe shape but are not automatically enforced | Static CI check + runtime contract validation (§3.4). |
| Functions scattered across modules | Fragments one Concept across files | Collocate in the Concept module; split only on an earned modular tradeoff. |
| Decorators deciding architecture | Framework topology replaces domain structure | Design the Concept first; decorators serve its Contract. |
| ABC/Protocol plus `Impl` by reflex | Speculative boundary and navigation cost | Introduce a Role only when contract-relative independence is earned. |
| Monkeypatching / global mutable state | Hidden coupling, unverifiable behavior | Prefer explicit dependencies and owned state. |
| God module (everything in one file) | The opposite trap: no Concept boundary | One module is one Concept, not a dumping ground. |
| `# type: ignore` / `Any` escape hatches | Silently erases the Contract | Minimize; justify each at a real boundary. |
| Metaclasses and heavy magic | Hidden complexity, unmeasured CC | Avoid unless a concrete need earns it. |
| Structural comments restating code | Duplicates signatures, hides domain detail | Comments explain domain rules and non-obvious constraints only. |

These are diagnostic warnings, not global lexical bans. A borrowed `Request`,
`Response`, `Schema`, `Repository`, or `View` remains valid when it names a real
external contract or earned boundary.

## §5 Framework as an Accidental Boundary

Python frameworks and runtime libraries (Django, FastAPI, Flask, SQLAlchemy,
Pydantic, Celery, asyncio) supply mechanical capabilities; they do not own
domain behavior.

Framework hooks may inhabit the sovereign type when they bind lifecycle,
transactions, routing, or a boundary already owned by that Concept. Prefer a thin
adapter only when framework isolation, independent lifecycle, contract
translation, or a separate proof surface earns an independent boundary. Do not
create a framework-free wrapper merely to satisfy layering style.

### 5.1 Dependency Wiring

- Prefer visible constructor/`__init__` dependencies for stable collaborators.
- Avoid hidden service locators and import-time singletons as the wiring mechanism.
- Framework DI (e.g., FastAPI `Depends`) is acceptable at the boundary; it does
  not replace explicit Concept construction in owned logic and tests.
- Do not create a parameter object merely to conceal an excessive collaborator
  count; first review Concept cohesion and the coordinator threshold.

### 5.2 HTTP and Messaging

- HTTP endpoints, route decorators, serialization, and transport errors are
  boundary accidentals.
- Keep adapters thin: validate transport form, bind the Concept Role, invoke owned
  behavior, and translate the terminal response.
- A separate router/view/task module may be earned when framework isolation,
  independent lifecycle, or contract translation justifies it.
- Never place owned business branching in a thin transport adapter.

### 5.3 Persistence and ORM

- Persistence is delegated behavior behind an intentional Role.
- ORM models (SQLAlchemy/Django) may retain framework-required forms and names.
- Do not distribute query/session calls throughout the business narrative.
- Transactions and sessions settle at a declared boundary; remote calls and locks
  do not become hidden interleavings inside pure evaluation.

### 5.4 Configuration and Secrets

- Configuration values are Facts supplied through an owned Contract.
- Settings objects, env vars, and config clients are delivery mechanisms, not
  semantic owners.
- Keep secret material outside committed configuration.
- Fail closed for required assignments and make refresh/reload boundaries explicit.

### 5.5 Async and Concurrency

- `async`/`await` is an execution mechanism, not by itself a Concept boundary;
  do not let it fragment one Concept across coroutine plumbing.
- Honor the Network Cliff Isolation Law: wrap remote/awaited calls with
  retry/timeout in an explicit named step, never loose in evaluation scope.
- Structured concurrency (task groups) belongs at the boundary that owns the
  lifecycle, not inside pure domain behavior.

## §6 Deterministic Host Translation

This table is the Python column of the FLUID construct spine owned by
`FLUID_Pseudocode-protocol.md §5`. It maps every construct (no partial table) and
defines deterministic syntax translation only; placement, casing, ownership-bound
naming, and framework accidentals are governed by §§1–5 above.

| FLUID Pseudocode Construct | Python Target |
| :--- | :--- |
| `module Name { ... }` | `Name.py`; define `class Name:` in that module only when the Concept owns per-instance state; promote atomically through §2.3 when child files/resources are earned |
| `module Name binds P { ... }` | import `P`'s module/package and receive the shared parent scope by constructor parameter (composition; the retired `in C` header form) |
| `module Name refines P { ... }` | `class Name(P): ...` — single lineage; redefined members must preserve the inherited contract |
| `shared entity/fact` | module-level `_name` binding or class attribute — one copy on the declaring singleton; writes only through its behaviors |
| `bind x = X(cfg)` (instance bind) | `x = X(cfg)` — a fresh owned cell |
| `bind x = X` (object bind) | `x = X` — reference to the shared singleton, not owned |
| `lens Name { ... }` | `class Name(Protocol): ...`; use `ABC` only under the nominal conditions in §3.2. Provided behaviors → concrete methods on an `ABC` (a `Protocol` body acts as a default only under explicit inheritance) |
| `entity Name(f1: T, ...)` | `class Name:` with private-by-convention `_f1` fields and methods defending its invariant; never a frozen dataclass. Fields default mutable (`var`); a `val` field projects to a read-only `@property` over `_f1`. Consumers receive a `Protocol` lens, not the entity class |
| `behavior name(...) -> T` | `def name(...) -> T:`; use an instance method when it reads/writes per-instance Concept state, otherwise a colocated module function, preserving §3.5 casing |
| `fact Name(f1: T, ...)` | `@dataclass(frozen=True, slots=True) class Name: f1: T` — affordance-free snapshot; derived queries live in module functions or the lens `ABC`, never on the dataclass; select Pydantic only at the boundary defined in §3.3 |
| `event Name(f1: T, ...)` | `@dataclass(frozen=True, slots=True) class Name: f1: T`, published through the bound outbox/channel lens; keep the domain name stable across wire, log, and test |
| `fact Status : Int = Approved = 200 \| ...` (Mapped Sum Fact) | `class Status(IntEnum)` / `(StrEnum)` with explicit values (`APPROVED = 200`) and a fail-closed `from_code()` classmethod; never `auto()`; payload variants → a union (`type AuthResult = Approved \| Declined \| Timeout`) of frozen dataclasses |
| `{ k: v }` / `[ a, b ]` literals | native `dict`/`list` literals projected into frozen dataclasses at contract interfaces (`Item(**raw)` after validation); Pydantic only at §3.3 boundaries — never a parallel DTO schema ($T = 0$) |
| `ref Name` (identity pointer) | object identity + identity-tracked serialization for cycles (JSON-Ref `$ref` encoders, `cbor2` shared-index Tag 28/29); discriminators carry the concise variant name — never import paths (classpath-style deserialization is prohibited), unknown variants fail closed |
| `.filter()` / `.map()` / `.find()` / `where` | comprehensions and builtins are the native projection (`[x for x in xs if p]`, `sum(...)`, `next((x for x in xs if p), None)`); lists/dicts mutate in place inside module local scope under single-writer authority — no wrapper pipeline types |
| `Dec` / `DecLiteral` (`100.00`) | `decimal.Decimal("100.00")` |
| `Float` / `FloatLiteral` (`0.75f`) | `float` (`0.75`) |
| `nameof(Symbol)` | `Symbol.__name__` (instance: `type(obj).__name__`) |
| `this.module` / `this.behavior` | module `__name__` / `inspect.currentframe().f_code.co_name` |
| `stack()` | `traceback.extract_stack()[:-1]` → `list[FrameSummary]` |
| `require cond else fail E` | `if not cond: raise E(...)` |
| `ensure cond` | `if not cond: raise AssertionError(...)` — never bare `assert` (stripped by `-O`) |
| `step Name: { ... }` | Inline the statements in the enclosing function and keep the step name in the cognitive companion; emit no structural comment or synthetic Python scope |
| `retry(P) { ... } trap (E e) { ... }` | Bounded `for attempt in range(P.maxAttempts): try: ... except E as e: ...`; apply declared backoff with `time.sleep(...)` in synchronous behavior or `await asyncio.sleep(...)` in asynchronous behavior, selected by the enclosing behavior's execution Contract |
| `emit Event(...) on ch` | `ch.emit(Event(...))` through the bound channel instance (`on ch` selects it; omitted = default routing) |
| `test S binds M { verify ... }` (`scenario S refines m`) | `pytest` function `def test_S(): ...` in `test_<Concept>.py`, binding `M` and preserving test identity after the discovery prefix |
| `aspect Name { ... }` | Callable decorator class `class Name:` implementing `__call__(self, target)` |
| `advice around b(...)` | `@functools.wraps(target)` wrapper created by `Name.__call__` |
| `proceed(...)` | `return target(*args, **kwargs)` inside that wrapper |

Python has no first-class aspects or named blocks. The callable-decorator and
same-frame inline projections above are the deterministic equivalents and must
not be replaced by structural fragmentation.

## §7 Tests and Resources

### 7.1 Test Correlation

- Correlate `pytest` tests to Concept Use/Test Cases (`test Name binds Module`) and mirror the Concept coordinate under `tests/`.
- Test positive, falsifiable postconditions, state deltas, and terminal Events/Facts (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**:
  1. **First choice:** Integral execution with real components, real owned collaborators, and real persistence/containers from the real entry point.
  2. **Second choice:** Deterministic contract-locked fakes / wire fixtures at cold or non-idempotent boundaries ($D = 22.0$).
  3. **Last choice (only when no option exists):** `unittest.mock` / stubs — never shape production boundaries solely to make mocking easy, and report the proof level honestly via the Verdict Vocabulary (`PASS_LOGIC` vs. `PASS_ENVIRONMENT_VERIFIED`).

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Concept-owned package data | Expanded Concept package `resources/`, loaded with `importlib.resources`; owning resources triggers §2.3 promotion from an atomic module. |
| Concept-owned test fixture | Mirrored Concept coordinate under `tests/.../fixtures`. |
| Collaborator wire fixture owned by the test | Consuming Concept's test-fixture coordinate, preserving the collaborator's exact contract shape. |
| External configuration | Configuration owner's repository and semantic scope. |
| Database migration (e.g., Alembic) | Persistence owner's canonical migration tree. |
| Shared cross-Concept resource | Explicit shared owner established through a modular tradeoff; never an unowned `common/` folder. |

Resource symmetry follows ownership. Do not duplicate an external source merely to
make directory trees look identical.

## §8 Migration and Mechanical Safety

- Do not perform big-bang module/package migrations.
- Preserve import paths, serialized names (`pickle`/JSON), entry points, plugin
  registration, and framework discovery (Django app registry, FastAPI routers,
  `setuptools`/`pyproject` entry points) until a migration proves they can change.
- Use aliases or compatibility re-exports (`__init__.py`) only for concrete shipped
  consumers, persisted data, or framework constraints; remove them through a
  bounded plan.
- When an atomic Concept module earns children/resources, execute the §2.3
  module-to-package move atomically and prove its public imports remain stable.
- Treat case-only module/package changes as atomic pointer migrations; verify on a
  case-sensitive filesystem or Linux CI.
- Verify imports, tests, serialization, framework discovery, packaging, and
  bidirectional Concept ↔ Python pointers.
- Preserve one sovereign home per identity; reachability comes from pointers, not
  copies or symlinks.

## §9 Evaluation Checklist

Before accepting Python design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] The Python module/package mirrors the Concept coordinate and exact Concept casing.
- [ ] The same-named sovereign unit owns cohesive state and behavior.
- [ ] Atomic module-to-package promotion preserved one sovereign home and the public import Contract.
- [ ] New Roles, modules, and public symbols passed a modular tradeoff.
- [ ] Borrowed contracts remain verbatim unless a material difference requires translation.
- [ ] No technical-layer module fragments one Concept.
- [ ] No default `Impl`, anemic `service`, bare-`dict` Contract, or generic utility gravity well was introduced.
- [ ] Contracts are enforced by static hints in CI plus runtime contract validation.
- [ ] Owned behavior/member casing matches the ratified `PG-D6` rule.
- [ ] The declared Python runtime satisfies the ratified `PG-D7` baseline.
- [ ] Framework hooks remain subordinate to the Concept Contract.
- [ ] Tests and owned resources mirror the Concept coordinate.
- [ ] Case-sensitive and framework-discovery checks pass.

## §10 Ratified Promotion Decisions

The Architect ratified these Python-specific refinements on 2026-09-19:

- **`PG-D1` — Concept casing vs PEP 8:** owned Concept module/package/class
  segments preserve exact `PascalCase`; taxonomy and borrowed namespace segments
  retain their established spelling.
- **`PG-D2` — Primary mechanical unit:** use the lowest-distance earned module,
  class, frozen dataclass, or Protocol; promote atomically from module to package
  when child files or resources are earned; never add a dummy class.
- **`PG-D3` — Role projection:** `typing.Protocol` is the structural default;
  use `abc.ABC` only when nominal identity, shared implementation, or nominal
  runtime checking is earned.
- **`PG-D4` — Fact projection:** frozen dataclass is the default owned Fact;
  Pydantic belongs at validation/serialization boundaries; NamedTuple is reserved
  for natural tuple semantics.
- **`PG-D5` — Contract enforcement:** static type checking in CI and explicit
  runtime contract validation jointly enforce Contracts; production
  postconditions do not rely on bare `assert`.
- **`PG-D6` — Owned identifier casing:** owned semantics preserve FLUID
  `PascalCase` / `lowerCamelCase`; Python-required and borrowed names remain
  verbatim.
- **`PG-D7` — Supported baseline:** deterministic targets assume Python 3.11+;
  older constrained runtimes declare explicit backports or qualified mappings.

These decisions are integrated into §§1–3. This section preserves the
ratification trace and does not duplicate the operative rules.

## §11 Provenance

This guideline is a fresh Python projection derived from:

- the ratified `Java-guideline.md` mold (structure and universal rules);
- current FLUID, Methodology, Modular Concept, Verification, and Document canon;
- the `FLUID_Pseudocode-protocol.md §5` construct spine (mirrored in §6).

Unlike Java, there is no recovered legacy Python specialty; the trap matrix and
form projection are derived from current canon and characteristic Python idioms.
The Python translation table remains authoritative here.
`FLUID_Pseudocode-protocol.md §5` provides the reference index and an
evidence-derived generic cross-language table without duplicating Python syntax.
