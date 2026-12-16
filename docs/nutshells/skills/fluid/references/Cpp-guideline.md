# C++ — FLUID Design Guideline
**Last_Synced:** 2026-09-20T00:42:02Z

> Project FLUID's language-agnostic modularity and Methodology into modern C++
> without allowing header/source separation, build topology, template machinery,
> manual ownership, ABI constraints, or unsafe operations to redefine Concept
> ownership.

## §1 Authority and Boundary

This guideline is a C++ host-language projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for the substrate-neutral grammar and construct spine.

It does not redefine those authorities. When this guideline conflicts with a
current governing Concept or protocol, the governing source wins and this
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply this guideline to C++ identities we own and intentionally forge.
- Preserve borrowed standard/vendor libraries, C/FFI/ABI, generated bindings,
  serialization, database, network, build-system, and shared-model vocabulary
  exactly when contract fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic local
  interface, DTO, wrapper, adapter, typedef, or conversion chain.
- Translate only when contracts materially differ, and localize that translation
  at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign
vocabulary that our system has promised to honor.

### 1.2 Supported C++ Baseline

The deterministic targets in this guideline assume ISO C++23, a conforming standard
library, and warnings/static analysis configured for modern safe C++. Traditional
headers remain the canonical public projection because C++ module/toolchain
support is not uniformly portable; named modules are an explicit qualified
projection when the full compiler/build/package pipeline proves them.

Projects constrained to C++20/17, embedded/freestanding, exceptions-disabled,
RTTI-disabled, safety profiles, C ABI, game-engine, or vendor toolchains must
declare that profile and select qualified mappings rather than silently weakening
this guideline.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate mirrors
exactly.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md

Mechanical public Contract:
include/<organizationRoot>/<relativeScope>/<Concept>/<Concept>.hpp

Mechanical implementation:
src/<organizationRoot>/<relativeScope>/<Concept>/<Concept>.cpp

Test:
test/<organizationRoot>/<relativeScope>/<Concept>/<Concept>Test.cpp

Concept-owned resources:
src/<organizationRoot>/<relativeScope>/<Concept>/resources/...
test/<organizationRoot>/<relativeScope>/<Concept>/fixtures/...
```

Header and source are two physical projections of one semantic Concept cell, not
separate owners. Header-only or named-module forms remain one cell when earned by
templates, inlining, build, ABI, or distribution constraints.

### 2.1 Exact Concept Identity

- An owned Concept identity segment uses exact `PascalCase` for directory,
  namespace segment, source/header stem, and sovereign type.
- Taxonomy, organization, borrowed namespaces, ABI names, and generated symbols
  retain their established spelling.
- This rule applies only to owned Concept coordinates; it does not authorize a
  global namespace/casing migration.
- Case-only moves require case-sensitive verification across compiler include
  paths, build graphs, generated files, packaging, and Linux CI.

### 2.2 Colocation Means One Semantic Cell

The same Concept coordinate gathers the mechanical matter that changes and must
be verified together:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- public C++ Contract and implementation remain in mirrored include/src cells;
- embedded Roles, Facts, errors, templates, private helpers, and adapters remain
  with the owning Concept;
- tests and owned fixtures remain in mirrored roots;
- external migrations, generated bindings, third-party headers, and borrowed
  Contracts remain with their physical owners and are linked rather than copied.

Header/source separation, static/shared libraries, object files, and build targets
are mechanical projections. None automatically earns a Concept boundary.

### 2.3 Embedded and Externalized Child Concepts

An embedded part remains in its parent's Concept cell. A child receives a nested
mirrored coordinate only after it earns sovereign Concept identity and its own
companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md

Mechanical:
include/<relativeScope>/<Parent>/<Child>/<Child>.hpp
src/<relativeScope>/<Parent>/<Child>/<Child>.cpp
```

Externalization is an ownership decision, not a header-size, translation-unit,
template-instantiation, or compile-time preference.

## §3 C++ Form Projection

| FLUID form | Preferred C++ projection | Qualification |
| :--- | :--- | :--- |
| Sovereign Concept / Stronghold | Same-named `class`, `struct`, `enum class`, namespace behavior set, or proven named module | Use the lowest-distance earned form; never add a dummy class. |
| Owned behavior | `lowerCamelCase` member or colocated free function | Do not extract a helper/interface merely to shorten implementation or reduce includes. |
| Intentional Role | C++20 `concept` for compile-time structural constraint; abstract class for runtime polymorphism | Select dispatch semantics explicitly. |
| Role implementation sibling | `<LensPrefix><DistinctionSuffix>` concrete type | Distinction names behavior, provider, or physical backing; never generic `Impl`. |
| Immutable owned boundary Fact | Regular value type/closed enum with invariant-preserving construction | Aggregate/public fields only when no invariant exists. |
| Semantic scalar identity | Strong newtype/value class with explicit construction | `using`/`typedef` does not create nominal identity. |
| Resource ownership | RAII value/member or `std::unique_ptr`; non-owning reference/view when lifetime is guaranteed | `std::shared_ptr` only for genuine shared lifetime. |
| Invariant / admission / postcondition | `std::expected<T, E>` or qualified exception policy at the Concept interface | Recoverable failure policy is explicit. |
| Use/Test Case | Correlated test in the mirrored Concept scope | Test Contract, lifetime, failure, cancellation, and terminal Facts. |
| Accidental mechanical part | Private/detail declaration inside the Concept cell | Expose/export only when another Concept depends on its Contract. |

### 3.1 First-Choice Shape

Start with one cohesive owner. Select the lowest-distance earned form:

- cohesive stateful owner with invariants → `class Concept`;
- passive aggregate with no invariant → `struct Concept`;
- closed alternative/state machine → `enum class` plus owning behavior;
- pure cohesive behavior set → functions in the Concept namespace/cell;
- compile-time Role → C++20 `concept`;
- runtime Role → abstract class.

Do not introduce an empty marker class beside a sufficient value, enum, namespace
behavior set, or Role. Avoid inheritance unless substitutability and lifecycle
require it; prefer composition for owned collaborators.

### 3.2 Compile-Time Concepts vs Runtime Roles

C++ uses the word `concept` for compile-time template predicates; FLUID Concept is
a semantic owner. Keep the distinction explicit:

- Use a C++20 `concept`/`requires` clause when the Role is compile-time structural
  capability and static dispatch is desired.
- Use an abstract class with a virtual destructor when runtime heterogeneity,
  dynamic loading, stable ABI, or runtime selection is real.
- Use type erasure (`std::function` or owned erased wrapper) only when its runtime
  flexibility and allocation/indirection cost are earned.
- Do not create an abstract interface and one concrete `Impl` by reflex.
- Keep template constraints semantic; a long syntactic-expression dump is not a
  trustworthy Role Contract.

### 3.3 Facts and Regular Value Semantics

- Prefer regular value types: deterministic construction, copy/move/destruction,
  equality where meaningful, and no hidden ownership surprises.
- Use `struct` with public fields only for a true aggregate with no invariant.
- Use a class with private fields and validating factory/constructor when an
  invariant exists; expose observations, not setter pairs.
- Do not add `const` data members merely to simulate immutability when they break
  assignment/move regularity; protect invariants through encapsulation and
  immutable access.
- Derive/default/delete special members intentionally (Rule of Zero first); do not
  accidentally copy unique resources or identity-bearing Facts.

### 3.4 Semantic Scalar Identity

`using` and `typedef` aliases preserve the underlying type and do not prevent
semantic mixing. For owned scalar identities, use a strong newtype/value class
with explicit validated construction and intentional conversion/access methods.
Do not wrap every primitive or borrowed value; earn the type from a real invariant.

### 3.5 Resource Ownership and RAII

- Own resources directly by value whenever practical; otherwise use RAII handles.
- Use `std::unique_ptr<T>` for exclusive heap ownership and transfer by move.
- Use `std::shared_ptr<T>` only when shared lifetime—not mere shared access—is a
  real Contract; avoid cycles and make weak relationships explicit.
- Raw pointers, references, `std::span`, and `std::string_view` are non-owning;
  their lifetime relation must be evident and cannot outlive the owner.
- Do not allocate by default, manually pair `new/delete`, or return owning raw
  pointers.
- Destructors are lifecycle settlement and must not fail.

### 3.6 Recoverable Errors and Exceptions

- Default recoverable domain/collaborator failures to `std::expected<T, E>` in
  C++23, preserving typed failure in the Contract.
- Exceptions are allowed when the application/profile owns exception semantics
  and stack unwinding is the established boundary policy; translate once at the
  owning boundary.
- Do not use return codes without typed meaning, swallow exceptions, or throw raw
  strings/integers.
- `assert`/termination is reserved for programmer invariants that cannot be
  recovered; production pre/postconditions require explicit typed handling.
- Mark `noexcept` only when the complete call path satisfies it; incorrect
  `noexcept` turns failure into termination.

### 3.7 Templates and Compile-Time Machinery

- Templates serve a semantic family or compile-time Role; they do not earn their
  own layer merely for reuse.
- Constrain public templates with named C++ concepts and keep diagnostics near the
  Contract.
- Avoid template-metaprogramming cleverness, CRTP, policy stacks, and expression
  templates unless measured performance/zero-cost abstraction earns the cognitive
  and build burden.
- Explicit-instantiation or type-erasure boundaries may be earned to control ABI,
  compile times, code size, or binary distribution; record the tradeoff.
- Header-only is required for ordinary templates unless modules/explicit
  instantiation provide a proven alternative; it remains one Concept cell.

### 3.8 Unsafe and Undefined-Behavior Boundary

- Raw memory, casts, unions, pointer arithmetic, placement construction, FFI,
  atomics, and lifetime tricks carry explicit proof obligations.
- Encapsulate each unsafe/UB-prone operation behind the smallest owned safe
  Contract; document preconditions, ownership, alignment, aliasing, lifetime, and
  threading immediately at the boundary.
- Prefer standard-library/GSL abstractions, bounds-aware views, and checked
  conversions over raw operations.
- No `reinterpret_cast`, C-style cast, unchecked narrowing, or dangling view in
  ordinary domain behavior.
- Verify risk-bearing code with sanitizers, static analysis, fuzz/property tests,
  and platform-specific tooling as appropriate.

### 3.9 Owned Identifier Casing

- Preserve FLUID identity casing for owned semantics: Concepts, Roles, Facts,
  Events, and Scenarios use exact `PascalCase`; behaviors, fields, parameters,
  and local variables use exact `lowerCamelCase`.
- Preserve borrowed macros, ABI/FFI symbols, standard-library conventions,
  generated names, and framework callbacks verbatim.
- C++ has no universal enforced naming standard; this rule establishes the owned
  FLUID coordinate without renaming external Contracts.

### 3.10 Public and ABI Surface

- Default accidentals to private/internal linkage; export only intentional
  Contracts.
- Keep implementation details in private members/detail files; Pimpl is earned by
  ABI stability, binary distribution, or compile-time isolation—not layering style.
- Avoid exposing ownership-ambiguous raw pointers, standard-library implementation
  details across unstable ABI boundaries, and macros in public APIs.
- Namespaces organize semantic scope; do not use anonymous/global namespaces as
  substitute Concept ownership.

## §4 C++ Practices That Commonly Drift from FLUID

| Common C++ practice | FLUID failure | Guideline response |
| :--- | :--- | :--- |
| Folders named `services`, `managers`, `controllers`, `models`, `interfaces`, `utils`, or `common` | Splits one Concept by technical layer or creates a gravity well | Package owned matter by Concept identity. |
| Interface (`IName`) plus `NameImpl` for every type | Speculative runtime boundary | Select C++ concept, concrete class, or abstract Role only when earned. |
| Header and source treated as separate layers | One Concept gains two owners | Treat `.hpp`/`.cpp` as one semantic cell. |
| Getter/setter-rich anemic class | Separates behavior from invariant-owning data | Put owned behavior on the Concept and expose observations. |
| Inheritance hierarchy by default | Couples lifecycle and substitution unnecessarily | Prefer composition; inherit only for real is-a/substitution. |
| `shared_ptr` everywhere | Hides ownership/lifetime and adds atomic contention | Value/unique ownership first; share only real lifetime. |
| Raw `new/delete` or owning pointers | Leaks resource settlement | RAII/value/smart ownership (§3.5). |
| Template/CRTP/policy proliferation | Moves complexity to compile time and headers | Earn from semantic family or measured performance. |
| Macro/metaprogramming magic | Hides generated behavior and proof | Prefer typed language facilities; bound necessary generation. |
| Exception swallowing or integer error codes | Erases failure Contract | Typed expected/error or declared exception boundary. |
| Build target/library per folder | Build topology masquerades as modularity | Earn process/ABI/build boundaries independently of Concept ownership. |
| Pimpl everywhere | Adds heap/indirection and dual-file navigation | Use only for ABI/compile isolation with measured benefit. |
| `reinterpret_cast`/C cast to bypass design | Invites undefined behavior | Isolate behind a verified unsafe boundary. |
| Detached thread/coroutine | Loses lifecycle, cancellation, and failure | Scope/join/stop at the owning boundary. |

These are diagnostic warnings, not lexical bans. Borrowed Qt/Boost/Unreal types,
generated interfaces, C ABI, or platform conventions remain valid when they name
real external contracts.

## §5 Framework, Build, and Runtime as Accidental Boundaries

Qt, Boost/Asio, gRPC, Protobuf, Unreal, database libraries, build systems,
toolchains, allocators, and operating-system APIs supply mechanical capabilities;
they do not own domain behavior.

Framework inheritance/macros may inhabit the sovereign type when they bind a
lifecycle or boundary already owned by that Concept. Extract an adapter only when
isolation, ABI, lifecycle, translation, platform, or proof obligations earn it.

### 5.1 Build, Link, Modules, and ABI

- CMake/Bazel targets, translation units, shared libraries, and named modules are
  deployment/build decisions, not automatic Concept boundaries.
- Keep include dependencies intentional; forward declarations/Pimpl/modules are
  tools for compile/ABI burden, not excuses to fragment behavior.
- Record ABI/export/visibility guarantees explicitly when external binaries depend
  on them.
- Avoid cyclic package dependencies; repair ownership rather than masking cycles
  with global registries or linker tricks.

### 5.2 UI, Networking, Messaging, and Serialization

- Event loops, signals/slots, handlers, serializers, and transport errors are
  boundary accidentals.
- Parse/validate borrowed input, bind the Concept Role, invoke owned behavior, and
  translate the terminal response/event.
- Generated Protobuf/IDL/engine types remain authoritative borrowed contracts;
  never copy them into cosmetic local DTOs.
- Keep business branching out of thin callbacks/controllers.

### 5.3 Persistence and Transactions

- Persistence is delegated behavior behind an intentional Role.
- ORM/database records may retain library/schema-required shapes and names.
- Do not distribute connection/transaction handles throughout domain behavior.
- Settle transactions at a declared boundary; do not hold locks/transactions
  across unbounded network waits.

### 5.4 Configuration and Secrets

- Configuration values are Facts supplied through an owned Contract.
- CLI/env/file/service values are untrusted; parse and validate once at startup or
  an explicit refresh boundary.
- Keep secrets outside committed files, logs, core dumps, and diagnostic output;
  use zeroization/locked storage when the threat model requires it.
- Fail closed for required assignments.

### 5.5 Threads, Coroutines, and Cancellation

- Threads, executors, coroutines, strands, and event loops are execution topology,
  not Concept boundaries.
- The lifecycle boundary owns `std::jthread`, `std::stop_token`, task handles,
  joins, cancellation, timeouts, and shutdown. Do not detach owned work.
- C++ coroutines provide language mechanics but no universal task/executor type;
  bind a runtime Role and keep its types out of pure domain Contracts.
- Preserve cancellation and partial-effect safety explicitly across suspension.
- Avoid data races by ownership/isolation first; locks/atomics are earned shared
  synchronization boundaries with proof.

### 5.6 Exact Decimal Semantics

Native `float`/`double` are binary floating point and are not the FLUID `Dec`
target. Use a declared exact Decimal Contract backed by an approved decimal/
arbitrary-precision implementation and construct from representation-preserving
strings. A bounded domain may use an explicitly scaled integer strong type when
scale, rounding, overflow, and arithmetic are owned and proven.

## §6 Deterministic Host Translation

This table is the C++ mapping of the FLUID construct spine owned by
`FLUID_Pseudocode-protocol.md §5`. It maps every construct and defines
deterministic syntax translation only; placement, casing, ownership-bound naming,
and framework/build accidentals are governed by §§1–5.

| FLUID Pseudocode Construct | C++23 Target |
| :--- | :--- |
| `module Name { ... }` | `class Name final { ... };` for invariant-bearing state; struct/enum/namespace behavior set only under §3.1 conditions |
| `module Name binds P { ... }` | constructor-injected parent scope member `P& p_;` (composition; the retired `in C` header form) |
| `module Name refines P { ... }` | `class Name : public P { ... };` — single lineage; redefined virtuals must preserve the inherited contract |
| `shared entity/fact` | `static` (inline) class member — one copy on the declaring singleton; writes only through its member functions |
| `bind x = X(cfg)` (instance bind) | `X x{cfg};` or `std::make_unique<X>(cfg)` — a fresh owned cell |
| `bind x = X` (object bind) | `X& x = X::instance();` — reference to the shared singleton (Meyers), not owned |
| `lens Name { ... }` | compile-time `template<class T> concept Name = ...;` (required affordances only) or runtime abstract `class Name` under §3.2 conditions. Provided behaviors → concrete members of the abstract base (concepts cannot carry bodies) |
| `entity Name(f1: T, ...)` | `class Name final { T f1_; ... };` — private mutable fields with member functions defending the invariant and a stable identity; never a public aggregate. Fields default mutable (`var`); a `val` field projects to `const T f1_;`. Consumers depend on the `lens` concept/abstract class |
| `behavior name(...) -> T` | `T name(...)` member when using Concept state; otherwise a colocated free function, preserving ratified lowerCamelCase |
| `fact Name(f1: T, ...)` | regular value `struct Name final { T f1; };` when no invariant; private-field class/factory when invariant-bearing — affordance-free snapshot; derived queries live in module behaviors or the lens base, never on the Fact |
| `event Name(f1: T, ...)` | regular value `struct Name final { T f1; };` published through the bound outbox/channel lens; keep the domain name stable across wire, log, and test |
| `fact Status : Int = Approved = 200 \| ...` (Mapped Sum Fact) | `enum class Status : int { Approved = 200, Declined = 402, TimedOut = 504 };` + fail-closed `from_code()` (never implicit casts); payload variants → `std::variant<Approved, Declined, TimedOut>` with concise variant visitation |
| `{ k: v }` / `[ a, b ]` literals | brace-init lists / `std::map` projected into value types at contract interfaces; the JSON library's `from_json` binds directly into domain structs — never DTO headers ($T = 0$) |
| `ref Name` (identity pointer) | `std::shared_ptr<T>`/`std::weak_ptr<T>` identity pointers for cycles; identity-tracked serializer (JSON-Ref `$ref`, CBOR Tag 28/29); `"type"` discriminators carry the concise variant name — never RTTI/mangled names (deserialization gadget vector prohibited), unknown variants fail closed |
| `.filter()` / `.map()` / `.find()` / `where` | `std::ranges::views::filter/transform` are the accidental projection — view pipelines stay out of Contracts; STL containers mutate in place inside module local scope under single-writer authority |
| `Dec` / `DecLiteral` (`100.00`) | bound Decimal Role parsing exact string: `decimal.parse("100.00")`; scaled integer only under §5.6 |
| `Float` / `FloatLiteral` (`0.75f`) | `double` (`0.75`) |
| `nameof(Symbol)` | explicit owned `constexpr std::string_view SymbolName{"Symbol"}`; RTTI names are diagnostic/implementation-defined only |
| `this.module` / `this.behavior` | `std::source_location::current()` file/function diagnostics; stable identity uses explicit owned constants |
| `stack()` | `std::stacktrace::current()` when supported by the C++23 library; otherwise a bound diagnostic-adapter Role |
| `require cond else fail E` | `if (!cond) return std::unexpected(E{...});` for `std::expected` Contracts; throw only under declared exception policy |
| `ensure cond` | `if (!cond) return std::unexpected(PostconditionError{...});`; terminate/assert only for a proven programmer invariant |
| `step Name: { ... }` | inline statements in the enclosing function; keep the step name in the cognitive companion rather than a synthetic scope/comment |
| `retry(P) { ... } trap (E e) { ... }` | bounded loop matching typed expected/error or declared exception, applying policy backoff/cancellation through bound runtime Roles, then terminal branch |
| `emit Event(...) on ch` | `ch.emit(Event{...});` through the bound channel instance (`on ch` selects it; omitted = default routing); async/message channels use their bound Role and explicit failure/cancellation Contract |
| `test S binds M { verify ... }` (`scenario S refines m`) | test-runner case named `S` in `ConceptTest.cpp`, binding `M` and correlated to behavior `m`; runner macros remain borrowed syntax |
| `aspect Name { ... }` | owned decorator/middleware class or higher-order callable implementing a bound interception Role |
| `advice around b(...)` | typed wrapper preserving behavior `b`'s parameter/return/error/lifetime Contract |
| `proceed(...)` | invoke the bound target/next exactly once with perfect forwarding where ownership requires it |

## §7 Tests and Resources

### 7.1 Test Correlation

- Correlate tests to Concept Use/Test Cases (`test Name binds Module`) and mirror the Concept coordinate.
- Test positive postconditions, typed failures/exceptions, ownership/lifetime,
  cancellation, allocation/resource settlement, and terminal Events/Facts (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**: (1) **first choice:** integral execution with real components, runtime/platform harness, sanitizers/fuzzers, and real persistence/containers; (2) **second choice:** deterministic contract-locked fakes / wire fixtures at cold boundaries ($D = 22.0$); (3) **last choice (only when no option exists):** mocks/stubs — never make fields public or introduce interfaces solely for mocking.
- Compile/test relevant configurations, features, exception/RTTI policies,
  architectures, and ABI consumers.

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Concept-owned runtime/embedded asset | Mirrored Concept implementation coordinate through an owned loader/embedding Contract. |
| Concept-owned test fixture | Mirrored Concept coordinate under `test/.../fixtures`. |
| Collaborator wire fixture owned by the test | Consuming Concept fixture coordinate, preserving exact borrowed shape. |
| External IDL/configuration/schema/migration | Real generator/configuration/persistence owner. |
| Generated headers/sources | Generator/build owner; never hand-edited or copied as sovereign code. |
| Shared cross-Concept resource | Explicit shared owner established through a modular tradeoff; never an unowned `common/` folder. |

## §8 Migration and Mechanical Safety

- Do not perform big-bang legacy→modern C++, package-casing, module, ABI, or
  build-system migrations.
- Preserve include paths, namespace/type names, mangled/exported ABI, layout,
  serialization, generated contracts, macros, plugin registration, features, and
  external consumers until proven changeable.
- Treat case-only moves as atomic pointer migrations and verify case-sensitive
  filesystems, all build generators, packaging, and CI.
- Run formatting, strict compiler warnings, static analysis, compilation, tests,
  sanitizers, fuzzing, ABI/API checks, and Concept ↔ C++ pointers as risk demands.
- Verify public headers are self-contained and include-order independent.
- Preserve one sovereign home per identity; reachability comes from includes,
  namespaces/modules, targets, and pointers—not duplicated declarations.

## §9 Evaluation Checklist

Before accepting C++ design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] Include/source/test cells mirror the Concept coordinate and casing.
- [ ] Header/source/build projections preserve one semantic owner.
- [ ] The same-named sovereign form owns cohesive state and behavior.
- [ ] New interfaces, concepts, templates, libraries, Pimpls, newtypes, and public types passed a modular tradeoff.
- [ ] Borrowed contracts remain verbatim unless materially different.
- [ ] No technical-layer folder, `I*`/`Impl` reflex, utility gravity well, or anemic accessor shell was introduced.
- [ ] Ownership/lifetime/resource settlement is explicit and RAII-governed.
- [ ] Facts preserve regular value/invariant semantics.
- [ ] Recoverable failure policy is explicit; assertions/termination do not replace domain branches.
- [ ] Templates/compile-time machinery remain cognitively and build bounded.
- [ ] Unsafe/UB-prone operations are isolated and mechanically verified.
- [ ] Thread/coroutine lifecycle, cancellation, and synchronization are owned.
- [ ] Exact decimals do not use binary floating point.
- [ ] Public API/ABI, target/profile, case-sensitive, sanitizer, and framework checks pass.

## §10 Ratified Promotion Decisions

The Architect ratified these C++-specific refinements on 2026-09-19:

- **`CPPG-D1` — Exact Concept identity:** owned Concept directory, namespace,
  file stem, and sovereign type preserve exact `PascalCase`; borrowed names remain
  verbatim.
- **`CPPG-D2` — Primary mechanical form:** use the lowest-distance earned class,
  struct, enum class, namespace behavior set, or proven named module; no dummy class.
- **`CPPG-D3` — Role projection:** C++20 concept for compile-time structural
  capability; abstract class for earned runtime polymorphism; type erasure only
  with explicit cost/need.
- **`CPPG-D4` — Fact projection:** regular value/closed enum; aggregate only when
  no invariant exists, otherwise private invariant-preserving class/factory.
- **`CPPG-D5` — Semantic scalar identity:** earned strong newtype; `using`/`typedef`
  is never treated as nominal identity.
- **`CPPG-D6` — Resource ownership:** value/RAII first, unique ownership by
  default, shared ownership only for real shared lifetime, non-owning views with
  explicit lifetime.
- **`CPPG-D7` — Failure policy:** typed `std::expected` for recoverable Contract
  failures by default; exceptions only under a declared application/profile
  policy; assert/terminate only for programmer invariants.
- **`CPPG-D8` — Template discipline:** constrain semantic templates; CRTP/policies/
  metaprogramming/header-only/type-erasure boundaries require explicit measured
  benefit.
- **`CPPG-D9` — Unsafe/UB boundary:** smallest safe owned boundary with explicit
  ownership/lifetime/aliasing/alignment/thread proof and mechanical verification.
- **`CPPG-D10` — Supported profile:** ISO C++23 with portable headers as canonical;
  older/freestanding/modules/exceptions-off/RTTI-off profiles qualify mappings.
- **`CPPG-D11` — Concurrency/coroutines:** lifecycle-owned threads/tasks/stop
  tokens; runtime-specific coroutine task/executor stays behind a Role; no detach.
- **`CPPG-D12` — Exact decimals:** declared exact Decimal Contract; scaled integer
  only with an owned scale/rounding/overflow Contract; never binary float for `Dec`.
- **`CPPG-D13` — Owned identifier casing:** owned semantics preserve FLUID
  `PascalCase` / `lowerCamelCase`; ABI/FFI/generated/borrowed names remain verbatim.

These decisions are integrated into §§1–5. This section preserves the
ratification trace and does not duplicate the operative rules.

## §11 Provenance

This guideline is a fresh modern C++ projection derived from:

- the ratified Java, Python, TypeScript, Kotlin, and Rust guideline molds;
- current FLUID, Methodology, Modular Concept, Verification, and Document canon;
- the common FLUID construct spine in `FLUID_Pseudocode-protocol.md §5`;
- the living
  [`C++ Core Guidelines`](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
  and C++23 `std::expected` / `std::stacktrace` facilities.

The C++ translation table remains authoritative here.
`FLUID_Pseudocode-protocol.md §5` provides the reference index and an
evidence-derived generic cross-language table without duplicating C++ syntax.
