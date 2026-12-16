# Rust — FLUID Design Guideline
**Last_Synced:** 2026-09-20T00:42:02Z

> Project FLUID's language-agnostic modularity and Methodology into Rust without
> allowing borrow-checker appeasement, trait/generic proliferation, async runtime
> topology, unsafe escape hatches, or cosmetic contract translation to redefine
> Concept ownership.

## §1 Authority and Boundary

This guideline is a Rust host-language projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for the substrate-neutral grammar and construct spine.

It does not redefine those authorities. When this guideline conflicts with a
current governing Concept or protocol, the governing source wins and this
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply this guideline to Rust identities we own and intentionally forge.
- Preserve borrowed crates, FFI/ABI, generated clients, Serde wire fields,
  database, REST, C/C++, and shared-model vocabulary exactly when contract
  fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic local
  struct, trait, type alias, wrapper, or conversion chain.
- Translate only when contracts materially differ, and localize that translation
  at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign
vocabulary that our system has promised to honor.

### 1.2 Supported Rust Baseline

The deterministic targets in this guideline assume Rust 1.85 or newer, Edition 2024,
and Cargo's Edition-2024 resolver behavior. A project with a lower MSRV, `no_std`,
embedded, WebAssembly, FFI, or platform constraint must declare that profile and
select qualified mappings; it does not silently weaken this guideline.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate mirrors
exactly.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md

Mechanical:
src/<relativeScope>/<Concept>/mod.rs
src/<relativeScope>/<Concept>/<OwnedPart>.rs

Contract / integration test:
tests/<relativeScope>/<Concept>.rs

Concept-owned resources:
src/<relativeScope>/<Concept>/resources/...
tests/<relativeScope>/<Concept>/fixtures/...
```

The parent module declares the Concept with a narrowly scoped casing exception:

```rust
#[allow(non_snake_case)]
pub mod Concept;
```

### 2.1 Exact Concept Identity

- An owned Concept identity segment uses exact `PascalCase` for the module
  directory, module identifier, and sovereign type/trait.
- Taxonomy, crate, organization, and borrowed namespace segments retain their
  established spelling; this guideline does not authorize a global casing
  migration.
- This deliberately overrides Rust's `snake_case` module convention for Concept
  identity segments only, preserving the exact Twin Taxonomy mirror.
- Scope `#[allow(non_snake_case)]` to the Concept module declaration; never disable
  naming lints crate-wide.
- Case-only moves require case-sensitive verification.

### 2.2 Colocation Means One Semantic Cell

The same Concept coordinate gathers the mechanical matter that changes and must
be verified together:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- Rust state, behavior, Roles, Facts, errors, and adapters remain in the mirrored
  Concept module;
- private unit tests remain with the module; public Contract tests and owned
  fixtures remain in mirrored test roots;
- migrations, generated code, external schemas, and borrowed contracts remain
  with their physical owners and are linked rather than copied.

One Concept does not imply one file per struct/trait/enum. Embedded declarations
remain in `mod.rs` or owned child files until a modular tradeoff earns another
Concept.

### 2.3 Embedded and Externalized Child Concepts

An embedded part remains in its parent's Concept module. A child receives a
nested mirrored coordinate only after it earns sovereign Concept identity and its
own companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md

Mechanical:
<relativeScope>/<Parent>/<Child>/mod.rs
```

Externalization is an ownership decision, not a borrow-checker, generic-size, or
file-count preference. Private modules remain valid embedded parts.

## §3 Rust Form Projection

| FLUID form | Preferred Rust projection | Qualification |
| :--- | :--- | :--- |
| Sovereign Concept / Stronghold | Same-named `struct`, `enum`, `trait`, or cohesive module behavior set | Use the lowest-distance earned form; never add a zero-sized/dummy struct merely for symmetry. |
| Owned behavior | Inherent `impl Concept` method or colocated module function preserving `lowerCamelCase` | Do not extract a helper/trait merely to appease borrowing or shorten a method. |
| Intentional Role | `trait Name`; generic/static dispatch by default, `dyn Name` only for earned runtime heterogeneity | Preserve object-safety and ownership implications. |
| Role implementation sibling | `<LensPrefix><DistinctionSuffix>` struct/enum | Distinction names behavior, provider, or physical backing; never generic `Impl`. |
| Immutable owned boundary Fact | Struct/enum with private fields and validating constructor | Immutable binding is insufficient if fields use interior mutability. |
| Semantic scalar identity | Tuple/newtype struct with owned admission | `type` alias is not nominal identity. |
| Invariant / admission / postcondition | Typed `Result<T, DomainError>` at the Contract Interface | Panic is not recoverable domain control flow. |
| Use/Test Case | Correlated unit/contract test in the mirrored Concept scope | Test Contract outcomes, ownership, cancellation, and terminal Facts. |
| Accidental mechanical part | Private or `pub(super)`/`pub(crate)` item in the Concept module | Expose publicly only when another crate/Concept depends on its Contract. |

### 3.1 First-Choice Shape

Start with one cohesive owner in the Concept module. Select the lowest-distance
earned form:

- cohesive stateful owner → `struct Concept` + inherent `impl Concept`;
- closed sum/state machine → `enum Concept` + inherent methods;
- pure owned behavior set → functions in the Concept module;
- immutable Fact Concept → private-field struct/enum with validating constructor;
- intentional Role Concept → trait.

Do not introduce a zero-sized marker struct beside a sufficient module, enum, or
trait. Keep state and behavior together; split only for ownership, independent
evolution, compilation, or verification benefit—not to quiet the borrow checker.

### 3.2 Roles and Dispatch

- Use a trait for an intentional Role only after contract-relative independence
  is earned.
- Prefer generic/`impl Trait` static dispatch when the collaborator type is known
  per composition and monomorphization cost remains acceptable.
- Use `dyn Trait` only when runtime heterogeneity is real; explicitly own object
  safety, allocation/indirection, `Send`/`Sync`, and lifetime constraints.
- Use associated types when one implementation determines one cohesive related
  type; use generic parameters when callers legitimately choose among types.
- Do not create a trait plus a single `Impl` by reflex; a concrete struct may
  itself play the Role.

### 3.3 Facts and Interior Mutability

- Default owned Fact: struct/enum with private fields, read-only accessors, and an
  admission constructor/factory returning a typed error when invalid.
- `let` immutability and private fields do not imply deep immutability when fields
  contain `Cell`, `RefCell`, atomics, locks, shared mutable handles, or mutable
  collaborators.
- Derive only semantics the Contract owns (`Debug`, `Clone`, `Eq`, `Hash`, Serde);
  do not blanket-derive convenience that exposes secrets, duplicates identity, or
  enables accidental cloning.
- Prefer enums with explicit variants/discriminants for closed domain alternatives.

### 3.4 Semantic Scalar Identity

Rust `type` aliases preserve the original type and do not prevent semantic mixing.
For owned scalar identities, use a tuple/newtype struct with private inner value,
validated construction, and intentional `as_`/`into_` access. Do not wrap every
primitive or borrowed value; earn the boundary from a real invariant.

### 3.5 Ownership, Borrowing, and Sharing

- Express the Concept's ownership Contract intentionally: owned `T` for transfer,
  `&T` for shared borrow, `&mut T` for exclusive mutation.
- Do not call `clone()` merely to satisfy the borrow checker; first repair owner,
  lifetime, and behavior placement. Clone only when the Contract owns duplication
  cost/semantics.
- Do not default to `Arc<Mutex<T>>`; shared synchronization is a lifecycle and
  concurrency boundary requiring an explicit owner and proof surface.
- Keep lifetimes local when possible; leaking complex lifetime/generic machinery
  across the public Contract increases boundary burden.
- Use `Cow` only when a real borrowed/owned dual contract exists, not as an escape
  hatch from deciding ownership.

### 3.6 Error and Panic Model

- Recoverable domain and collaborator failures return typed `Result<T, E>`.
- Expected absence uses `Option<T>` only when absence itself is meaningful; do not
  discard a failure reason by converting `Result` to `Option` casually.
- `panic!`, `unwrap`, and `expect` are reserved for proven programmer invariants,
  process-start configuration certainty, or tests; never normal domain branching.
- Keep typed domain errors in Concept Contracts. Erased-reporting containers
  (`anyhow`-style) belong at application/diagnostic boundaries, not domain Roles.
- Map borrowed errors once at the boundary that owns the translation; preserve
  source chains where diagnostic fidelity matters.

### 3.7 Unsafe Boundary

- `unsafe` is a proof-bearing accidental boundary, not an implementation shortcut.
- Encapsulate each unsafe operation behind the smallest safe owned Contract and
  document the safety invariant immediately adjacent to the block/function.
- Do not expose raw pointers or unchecked lifetime assumptions through a Concept
  Contract unless the Concept itself owns that low-level reality.
- Deny/forbid unsafe code where the product does not need it; audit FFI/layout/
  aliasing/thread-safety obligations mechanically where it does.

### 3.8 Owned Identifier Casing

- Preserve FLUID identity casing for owned semantics: Concepts, Roles, Facts,
  Events, and Scenarios use exact `PascalCase`; behaviors, fields, and parameters
  use exact `lowerCamelCase`.
- This is a deliberate FLUID exception to Rust's `snake_case` value-level naming
  convention so cognitive and mechanical coordinates remain exact.
- Preserve Rust-required and borrowed names verbatim: lifetimes, trait methods,
  FFI symbols, generated APIs, framework callbacks, and external Contracts are
  not renamed.
- Scope `#[allow(non_snake_case)]` to owned FLUID declarations/modules; never
  disable naming lints crate-wide.

### 3.9 Public Surface

- Default accidentals to private; escalate to `pub(super)`, `pub(crate)`, then
  `pub` only as the Contract requires.
- Keep fields private unless direct field access is itself the stable Fact Contract.
- Avoid broad `pub use *` facades; re-export intentionally from one owner.
- Prefer `#[non_exhaustive]` only when external evolution needs justify the caller
  burden; do not use it reflexively.
- Macros must not hide domain branching, ownership, effects, or generated public
  surface from review.

## §4 Rust Practices That Commonly Drift from FLUID

| Common Rust practice | FLUID failure | Guideline response |
| :--- | :--- | :--- |
| Modules named `services`, `models`, `utils`, `helpers`, `traits`, or `dto` | Splits one Concept by technical layer | Module owned matter by Concept identity; retain borrowed/framework names only at real boundaries. |
| Trait for every struct | Speculative abstraction and generic burden | Introduce a Role only when independent Contract/value exists. |
| Clone to satisfy borrow checking | Hides incorrect ownership and cost | Repair ownership/behavior placement; clone only when Contract-owned. |
| `Arc<Mutex<_>>` by default | Hides lifecycle, contention, and shared mutation | Earn shared synchronization as an explicit boundary. |
| Public generic/lifetime complexity | Leaks implementation constraints to callers | Keep machinery local; expose the smallest stable Contract. |
| `type` alias as semantic identity | Domain values remain interchangeable | Use an earned newtype (§3.4). |
| `anyhow`/boxed errors throughout domain | Erases recoverable domain distinctions | Typed errors in Concepts; erased reporting at application edge. |
| `unwrap`/`expect`/panic in ordinary paths | Bypasses explicit failure Contracts | Return/propagate typed failure. |
| Blanket derives/macros | Generate unintended public/semantic behavior | Derive/generate only owned Contract semantics. |
| Unsafe used to defeat borrow/lifetime design | Escapes proof obligations | Isolate behind a documented safe boundary (§3.7). |
| Detached spawned tasks | Loses cancellation, errors, and lifecycle ownership | Scope/join/abort tasks at an owned async boundary (§5.5). |
| One file per type or enormous `mod.rs` | File-count fragmentation or gravity well | Keep one bounded Concept cell; split embedded parts only when needed. |

These are diagnostic warnings, not lexical bans. Borrowed framework `Service`,
Serde DTO, FFI module, or generated type remains valid when it names a real
external contract or earned boundary.

## §5 Framework and Runtime as an Accidental Boundary

Tokio/async-std, Axum/Actix/Rocket, Tower, Tonic, Serde, SQLx/Diesel, FFI, and
observability crates supply mechanical capabilities; they do not own domain
behavior.

Framework traits/types may inhabit the sovereign unit when they bind a lifecycle
or boundary already owned by that Concept. Extract an adapter only when isolation,
independent lifecycle, translation, platform, or proof obligations earn it.

### 5.1 Dependency Wiring

- Prefer explicit constructor/composition-root dependencies.
- Generic parameters or concrete collaborators are valid when composition is
  static; boxed trait objects are earned by runtime heterogeneity.
- Avoid global singletons and service locators (`static mut`, hidden OnceLock
  registries) as wiring.
- Feature flags select coherent product capabilities; they do not replace runtime
  domain decisions or create combinatorial hidden behavior.

### 5.2 HTTP, Messaging, RPC, and Serialization

- Extractors, handlers, middleware, codecs, and transport errors are boundary
  accidentals.
- Deserialize into untrusted boundary values, validate/admit an owned Fact, bind
  the Role, invoke behavior, and translate the terminal response.
- Serde attributes preserve borrowed wire contracts; do not rename fields for
  local aesthetics or duplicate generated schemas.
- Keep business branching out of thin handlers/services.

### 5.3 Persistence and Transactions

- Persistence is delegated behavior behind an intentional Role.
- SQLx/Diesel models, rows, and generated schema may retain required forms/names.
- Do not distribute query/transaction handles through the domain narrative.
- Settle transactions at a declared boundary; do not hold database locks across
  unbounded awaits/network calls.

### 5.4 Configuration and Secrets

- Configuration values are Facts supplied through an owned Contract.
- Environment/files/CLI values are untrusted input; parse/validate once at startup
  or an explicit refresh boundary.
- Keep secret material out of committed configuration, logs, Debug derives, and
  serialized diagnostic Facts.
- Fail closed for required assignments.

### 5.5 Async Futures and Task Lifecycle

- `async`, `Future`, executor, reactor, channel, and spawn mechanics are execution
  topology, not Concept boundaries.
- The lifecycle boundary owns spawned tasks, joins/errors, cancellation, timeout,
  and shutdown. Do not detach owned work silently.
- Dropping a future cancels it only according to that future's implementation;
  cancellation safety must be part of the collaborator Contract where partial
  effects are possible.
- Preserve `Send`/`Sync` constraints only where cross-thread execution requires
  them; do not infect pure domain Contracts reflexively.
- Never block an async executor thread; isolate blocking work through the runtime's
  explicit blocking boundary.

### 5.6 Exact Decimal Semantics

Rust `f32`/`f64` are binary floating point and are not the FLUID `Dec` target.
Use the declared arbitrary-precision/fixed-precision Decimal Contract (the current
profile uses `rust_decimal::Decimal`) and construct constants through
`rust_decimal_macros::dec!` or fallible exact-string parsing. A bounded domain may
use an explicitly scaled integer newtype when scale/rounding/arithmetic are owned
and proven.

## §6 Deterministic Host Translation

This table replaces Rust's final transitional column in
`FLUID_Pseudocode-protocol.md §5`. It maps every construct and defines
deterministic syntax translation only; placement, casing, ownership-bound naming,
and runtime accidentals are governed by §§1–5.

| FLUID Pseudocode Construct | Rust Target |
| :--- | :--- |
| `module Name { ... }` | Concept module containing `pub struct Name { ... }` + `impl Name` for state; enum/trait/module functions only under §3.1 conditions |
| `module Name binds P { ... }` | `use p::P;` plus a constructor-held parent scope field `parent: &'a P` (composition; the retired `in C` header form) |
| `module Name refines P { ... }` | `pub trait P` lineage: `pub struct Name` + `impl P for Name` with delegation — single lineage; redefined members must preserve the inherited contract |
| `shared entity/fact` | `static` / `std::sync::LazyLock<T>` item — one copy on the declaring singleton; writes only through owner behaviors behind `Mutex`/`RwLock` |
| `bind x = X(cfg)` (instance bind) | `let x = X::new(cfg);` — a fresh owned cell |
| `bind x = X` (object bind) | `let x = &X;` — reference to the shared singleton (`LazyLock` static), not owned |
| `lens Name { ... }` | `pub trait Name { ... }`; choose static or `dyn` dispatch under §3.2. Provided behaviors → trait default methods |
| `entity Name(f1: T, ...)` | `pub struct Name { f1: T }` with private mutable fields and `&mut self` methods defending the invariant; admit mutation only through those methods. Fields default mutable (`var`); a `val` field exposes no `&mut` accessor. Consumers depend on the `lens` trait, not the struct |
| `behavior name(...) -> T` | `pub fn name(&self, ...) -> T { ... }` for instance state; otherwise a colocated module function; preserve ratified lowerCamelCase and use `async fn` only when the Contract awaits; scope the naming-lint exception under §3.8 |
| `fact Name(f1: T, ...)` | private-field `#[derive(Debug, PartialEq)] pub struct Name { f1: T }` admitted by a validating constructor — affordance-free snapshot; derived queries live in module behaviors or trait defaults, never as inherent methods on the Fact |
| `event Name(f1: T, ...)` | private-field `#[derive(Debug, Clone, PartialEq)] pub struct Name { f1: T }` published through the bound outbox/channel lens; keep the domain name stable across wire, log, and test |
| `fact Status : Int = Approved = 200 \| ...` (Mapped Sum Fact) | `#[repr(i32)] enum Status { Approved = 200, Declined = 402, TimedOut = 504 }` + fail-closed `TryFrom<i32>` (serde `try_from`); payload variants → field-carrying enum variants (native ADT) serialized by concise variant name |
| `{ k: v }` / `[ a, b ]` literals | `serde_json::json!({...})` at diagnostic boundaries; wire data deserializes directly into owned structs (`serde::Deserialize`) — never DTO crates or mapper layers ($T = 0$) |
| `ref Name` (identity pointer) | `Rc<T>`/`Weak<T>` (or `Arc`/`Weak` across threads) identity pointers for cycles; identity-tracked serde (JSON-Ref `$ref`; `ciborium` shared-item Tag 28/29); `"type"` discriminators carry the concise variant name — never `std::any::type_name` paths, unknown variants fail closed |
| `.filter()` / `.map()` / `.find()` / `where` | `iter().filter(p).map(f).collect()` — the iterator entrance tax is accidental and stays out of Contracts; owned `Vec`/`HashMap` mutate in place inside module local scope under single-writer authority |
| `Dec` / `DecLiteral` (`100.00`) | declared Decimal Contract; current profile: `rust_decimal::Decimal` with `rust_decimal_macros::dec!(100.00)` (§5.6) |
| `Float` / `FloatLiteral` (`0.75f`) | `f64` (`0.75_f64`) |
| `nameof(Symbol)` | `std::any::type_name::<Symbol>()` for diagnostics; stable external/Event identity uses an explicit owned constant |
| `this.module` / `this.behavior` | `module_path!()` / explicit owned behavior symbol; no stable standard function-name macro |
| `stack()` | `std::backtrace::Backtrace::capture()` for diagnostics; structured frames require a runtime-adapter Role |
| `require cond else fail E` | `if !cond { return Err(E::...); }` |
| `ensure cond` | `if !cond { return Err(PostconditionError::violated("coordinate").into()); }` for recoverable Contract failure; panic only for a proven programmer invariant |
| `step Name: { ... }` | inline statements in the enclosing function; keep the step name in the cognitive companion rather than a Rust scope/label that changes visibility/lifetimes |
| `retry(P) { ... } trap (E e) { ... }` | bounded sync/async loop matching typed `Err(e)`, applying declared backoff through a bound runtime Role, then executing the terminal branch |
| `emit Event(...) on ch` | `ch.emit(Event { ... })?` through the bound channel instance (`on ch` selects it; omitted = default routing); async channel Role uses `ch.send(Event { ... }).await?` |
| `test S binds M { verify ... }` (`scenario S refines m`) | `#[cfg(test)] #[allow(non_snake_case)] mod STest { ... }`, binding `M` and correlated to behavior `m`; public Contract cases may live under `tests/` |
| `aspect Name { ... }` | owned middleware/interceptor struct implementing the bound framework Role (for example a Tower `Layer`) |
| `advice around b(...)` | typed middleware/service wrapper preserving behavior `b`'s input/output/error Contract |
| `proceed(...)` | invoke the bound next/target exactly once (`next.call(args).await` for async middleware) |

## §7 Tests and Resources

### 7.1 Test Correlation

- Correlate unit/integration tests to Concept Use/Test Cases (`test Name binds Module`).
- Keep private invariant tests in the Concept module; place public Contract tests
  under mirrored `tests/` coordinates.
- Test positive, falsifiable postconditions, typed failures, ownership/drop,
  cancellation, and terminal Events/Facts (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**: (1) **first choice:** integral execution with real components, runtime harness, Miri/sanitizers/loom, and real persistence/containers; (2) **second choice:** deterministic contract-locked fakes / wire fixtures at cold boundaries ($D = 22.0$); (3) **last choice (only when no option exists):** mocks/stubs — never weaken visibility/ownership solely to make mocking easy.

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Concept-owned compile/runtime asset | Mirrored Concept module `resources/`, loaded by an owned API (`include_*` or runtime path Contract). |
| Concept-owned test fixture | Mirrored Concept coordinate under `tests/.../fixtures`. |
| Collaborator wire fixture owned by the test | Consuming Concept fixture coordinate, preserving exact borrowed shape. |
| External configuration/schema/migration | Real configuration/schema/persistence owner. |
| FFI headers/bindings | Interop owner's boundary; generated material remains generated and linked. |
| Shared cross-Concept resource | Explicit shared owner established through a modular tradeoff; never an unowned `common/` module. |

## §8 Migration and Mechanical Safety

- Do not perform big-bang module/casing/edition/MSRV migrations.
- Preserve crate/module paths, Cargo features, public re-exports, ABI/layout,
  Serde names, database schema, generated bindings, macros, and external consumers
  until proven changeable.
- Treat case-only module moves as atomic pointer migrations; verify on a
  case-sensitive filesystem/Linux CI.
- Run formatting/lints (`rustfmt`, strict scoped Clippy), compilation across
  features/targets, tests, docs, examples, and Concept ↔ Rust pointer checks.
- Use Miri/sanitizers/loom or equivalent where unsafe, aliasing, concurrency, or
  memory-model risk warrants it.
- Preserve one sovereign home per identity; reachability comes from `mod`/`use`
  declarations and pointers, not duplicated structs/traits.

## §9 Evaluation Checklist

Before accepting Rust design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] The Rust module mirrors the Concept coordinate and exact Concept casing.
- [ ] The same-named sovereign form owns cohesive state and behavior.
- [ ] New traits, modules, generics, public items, newtypes, and shared synchronization passed a modular tradeoff.
- [ ] Borrowed contracts remain verbatim unless materially different.
- [ ] No technical-layer module, trait-per-struct, helper gravity well, or generic/clone reflex was introduced.
- [ ] Facts protect invariant fields and do not hide interior mutation.
- [ ] Ownership/borrow/share choices match the Contract rather than appeasing compilation.
- [ ] Owned behavior/member casing matches the ratified `RG-D12` rule.
- [ ] Recoverable failures remain typed; panic/unwrap do not replace domain branches.
- [ ] Unsafe code is isolated behind a documented safe boundary.
- [ ] Async task, cancellation, Send/Sync, and runtime ownership are explicit.
- [ ] Exact decimals do not use binary floating point.
- [ ] Tests/resources remain ownership-aligned; required memory/concurrency tools pass.
- [ ] Case-sensitive, feature, target, API, ABI, and framework checks pass.

## §10 Ratified Promotion Decisions

The Architect ratified these Rust-specific refinements on 2026-09-19:

- **`RG-D1` — Exact Concept module identity:** owned Concept module directory,
  identifier, and sovereign type/trait preserve exact `PascalCase`, with a scoped
  non-snake-case lint exception.
- **`RG-D2` — Primary mechanical form:** use the lowest-distance earned struct,
  enum, trait, or module behavior set; no dummy marker struct.
- **`RG-D3` — Role dispatch:** trait with static dispatch by default; `dyn Trait`
  only for real runtime heterogeneity with explicit object-safety/cost ownership.
- **`RG-D4` — Fact projection:** private-field struct/enum with validating
  admission; interior mutability and derives require explicit Contract need.
- **`RG-D5` — Semantic scalar identity:** earned newtype; `type` alias is never
  nominal identity.
- **`RG-D6` — Ownership Contract:** use owned/borrowed/exclusive forms
  intentionally; no clone or `Arc<Mutex<_>>` reflex.
- **`RG-D7` — Failure Contract:** typed `Result`/meaningful `Option`; panic and
  unwrap only for programmer invariants/startup certainty/tests; erased reporting
  errors stay at the application edge.
- **`RG-D8` — Unsafe boundary:** smallest safe owned boundary with adjacent
  safety invariant and mechanical verification; forbid unsafe when unneeded.
- **`RG-D9` — Async lifecycle:** executor-neutral domain Contract, lifecycle-owned
  tasks/cancellation/Send/Sync, no detached work or blocking executor threads.
- **`RG-D10` — Supported baseline:** Rust 1.85+, Edition 2024; lower MSRV,
  `no_std`, embedded, Wasm, and FFI profiles declare qualified mappings.
- **`RG-D11` — Exact decimals:** declared Decimal Contract (`rust_decimal` in the
  current profile), representation-preserving construction; scaled integer only
  with an owned bounded-scale Contract; never binary float for `Dec`.
- **`RG-D12` — Owned identifier casing:** owned semantics preserve FLUID
  `PascalCase` / `lowerCamelCase`; Rust-required and borrowed names remain
  verbatim, with scoped lint exceptions only.

These decisions are integrated into §§1–5. This section preserves the
ratification trace and does not duplicate the operative rules.

## §11 Provenance

This guideline is a fresh Rust projection derived from:

- the ratified Java, Python, TypeScript, and Kotlin guideline molds;
- current FLUID, Methodology, Modular Concept, Verification, and Document canon;
- the transitional Rust column in `FLUID_Pseudocode-protocol.md §5`;
- official Rust
  [`API naming guidelines`](https://rust-lang.github.io/api-guidelines/naming.html),
  [`Ownership`](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html),
  [`Error handling`](https://doc.rust-lang.org/book/ch09-00-error-handling.html),
  and [`async/.await`](https://rust-lang.github.io/async-book/01_getting_started/04_async_await_primer.html)
  semantics.

This guideline replaces the protocol's final transitional column; its full
translation table is authoritative here. `FLUID_Pseudocode-protocol.md §5`
provides the reference index and an evidence-derived generic cross-language table
without duplicating Rust syntax.
