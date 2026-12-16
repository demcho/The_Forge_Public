# Kotlin — FLUID Design Guideline
**Last_Synced:** 2026-09-20T00:42:02Z

> Project FLUID's language-agnostic modularity and Methodology into Kotlin/JVM
> without allowing Java-pattern inheritance, extension-function diffusion,
> coroutine topology, framework accidentals, or cosmetic contract translation to
> redefine Concept ownership.

## §1 Authority and Boundary

This guideline is a Kotlin host-language projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for the substrate-neutral grammar and construct spine.

It does not redefine those authorities. When this guideline conflicts with a
current governing Concept or protocol, the governing source wins and this
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply this guideline to Kotlin identities we own and intentionally forge.
- Preserve borrowed Java/Kotlin, library, generated client, JSON, database, REST,
  Android, and shared-model vocabulary exactly when contract fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic data
  class, wrapper, mapper, or typealias.
- Translate only when contracts materially differ, and localize that translation
  at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign
vocabulary that our system has promised to honor.

### 1.2 Supported Kotlin Profile

The deterministic targets in this guideline assume Kotlin 2.2 or newer, JVM 17 or
newer, and a compatible `kotlinx.coroutines` 1.11+ runtime. Kotlin/JVM is the
default host profile because the existing translation spine uses JVM contracts
(`BigDecimal`, `StackWalker`, Spring/AspectJ).

Kotlin Multiplatform, Android-constrained runtimes, JavaScript, Native, and Wasm
are qualified projections: declare the target/source set and replace JVM-only
mappings explicitly rather than silently treating them as universal Kotlin.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate mirrors
exactly.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md

Mechanical:
src/main/kotlin/<organizationRoot>/<relativeScope>/<Concept>/<Concept>.kt

Test:
src/test/kotlin/<organizationRoot>/<relativeScope>/<Concept>/<Concept>Test.kt

Concept-owned resources:
src/main/resources/<organizationRoot>/<relativeScope>/<Concept>/...
src/test/resources/<organizationRoot>/<relativeScope>/<Concept>/...
```

In mixed Java/Kotlin JVM projects, both source trees preserve the same package
coordinate. Kotlin declarations may share one source file when they belong to the
same Concept cell; file count does not define modularity.

### 2.1 Exact Concept Identity

- An owned Concept identity segment uses exact `PascalCase` for the package
  directory, package segment, source file, and sovereign type.
- Taxonomy, organization, and borrowed namespace segments retain their established
  spelling; this guideline does not authorize a global casing migration.
- This deliberately overrides Kotlin's conventional all-lowercase package rule
  for Concept-identity segments only, preserving the exact Twin Taxonomy mirror.
- Kotlin's UpperCamelCase source-file convention already aligns with the
  same-named primary Concept type.
- Case-only moves require case-sensitive verification because a case-insensitive
  workstation can hide failures that Linux CI will expose.

### 2.2 Colocation Means One Semantic Cell

The same Concept coordinate gathers the mechanical matter that changes and must
be verified together:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- Kotlin state, behavior, Roles, Facts, extensions, and owned adapters remain in
  the mirrored Concept package;
- tests and owned fixtures remain in their mirrored roots;
- external configuration, migrations, generated clients, and borrowed contracts
  remain with their physical owners and are linked rather than copied.

One Concept does not imply one file per Kotlin declaration. Multiple closely
related declarations in `Concept.kt` are encouraged when they remain cognitively
bounded and change together.

### 2.3 Embedded and Externalized Child Concepts

An embedded part remains in its parent's Concept package. A child receives a
nested mirrored coordinate only after it earns sovereign Concept identity and its
own companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md

Mechanical:
<organizationRoot>/<relativeScope>/<Parent>/<Child>/<Child>.kt
```

Externalization is an ownership decision, not a class/file-count preference.
Nested/private declarations remain valid embedded parts when independently
addressable ownership is not earned.

## §3 Kotlin Form Projection

| FLUID form | Preferred Kotlin projection | Qualification |
| :--- | :--- | :--- |
| Sovereign Concept / Stronghold | Same-named primary unit in `Concept.kt`: class, object, data class, interface, or top-level behavior set | Use the lowest-distance earned form; never add a dummy class. |
| Owned behavior | `lowerCamelCase` member or colocated top-level function | An extension is allowed only under §3.5 ownership rules. |
| Intentional Role | `interface Name`; `fun interface` for a genuinely single abstract behavior; abstract class only for earned shared state/lifecycle | A sole concrete class may itself play the Role. |
| Role implementation sibling | `<LensPrefix><DistinctionSuffix>` class/object | Distinction names defining behavior, provider identity, or physical backing; never generic `Impl`. |
| Immutable owned boundary Fact | `data class Name(val ...)` with immutable/normalized field types | `val` and `copy()` are shallow; mutable fields violate the Fact Contract. |
| Semantic scalar identity | `@JvmInline value class` with owned admission | `typealias` is not a new semantic type. |
| Invariant / admission / postcondition | Explicit checks in `init`, factory, or Concept interface | Null safety and static types do not validate platform/wire values. |
| Use/Test Case | Correlated JVM test in the mirrored Concept test scope | Test the Contract and postcondition, not generated/data-class mechanics. |
| Accidental mechanical part | `private`/`internal` declaration inside the Concept cell | Promote visibility or a package only when another Concept depends on its Contract. |

### 3.1 First-Choice Shape

Start with one cohesive owner in `Concept.kt`. Select the lowest-distance earned
form:

- cohesive stateful owner → `class Concept`;
- process/classloader-lifetime singleton policy/registry → `object Concept`;
- pure owned behavior set → top-level functions in `Concept.kt`;
- immutable Fact Concept → same-named `data class`;
- intentional Role Concept → same-named `interface`/`fun interface`.

Do not introduce an empty companion class beside a sufficient object, data class,
interface, or top-level behavior set. Keep related declarations together while
the file remains cognitively bounded; split only after an ownership tradeoff.

### 3.2 Roles: Interface, Fun Interface, or Abstract Class

- Use `interface Name` for ordinary intentional Roles.
- Use `fun interface` only when exactly one abstract behavior is the complete
  Contract and SAM/lambda interoperability is intentional.
- Use an abstract class only when shared owned state, protected behavior, or a
  nominal lifecycle is earned.
- Do not reproduce Java's interface-plus-`Impl` reflex; a sole concrete class may
  itself be the Role.

### 3.3 Facts: Data Classes Are Shallow

- Default owned Fact: `data class Name(val ...)` with all Contract fields in the
  primary constructor.
- `val` prevents property reassignment but not mutation of referenced collections
  or objects; admit immutable types or defensively normalize/copy mutable input.
- Generated `copy()` is shallow and shares referenced mutable objects.
- Avoid mutable body properties excluded from generated equality/hash/copy; they
  create a split Fact identity.
- Use a validating factory when construction must return a typed failure; use
  `init` when invalid construction is exceptional and cannot escape.

### 3.4 Semantic Scalar Identity

Kotlin `typealias` preserves the original type and does not prevent semantic
mixing. For owned scalar identities that must not interchange, use an
`@JvmInline value class` and centralize validation/construction in the owning
Concept. Do not wrap every primitive or borrowed value; earn the boundary from a
real invariant and translate once at admission.

### 3.5 Extension and Top-Level Function Ownership

Extension functions do not become members of the receiver and cannot own its
private state. They are resolved statically from the declared receiver type, not
virtually from runtime type. They belong to the Concept/package that declares
them.

- Keep universally owned extensions beside the owning Concept.
- Keep client-specific extensions with the client Concept, not the receiver.
- Never create generic `Extensions.kt`, `Utils.kt`, or `Helpers.kt` gravity wells.
- Do not use an extension to move behavior away from the Concept that owns its
  invariant merely for fluent syntax.
- Do not use extensions to simulate Role polymorphism or override behavior;
  declare an intentional Role/member when runtime dispatch is required.
- Top-level functions are valid owned behavior when no instance state/lifecycle
  exists; their source file and package still mirror the Concept coordinate.

### 3.6 Runtime Contracts, Nullability, and Platform Types

Kotlin's type system and null safety govern trusted Kotlin values, but do not
validate JSON, database rows, environment variables, reflection, Java platform
types, or unchecked casts.

- Validate external/platform values once at the owning boundary.
- Avoid `!!`; narrow, fail with a named domain error, or model absence explicitly.
- Do not use `lateinit` to hide an unowned lifecycle; reserve it for framework
  construction constraints with explicit initialization proof.
- Preserve Java annotations and borrowed nullability Contracts verbatim; qualify
  uncertain platform values before owned behavior consumes them.

### 3.7 Public Surface

- Default mechanical accidentals to `private`; use `internal` only when the module
  is an intentional Contract boundary.
- Public declarations exist because another Concept depends on their Contract,
  not because Kotlin makes top-level declarations convenient.
- Avoid public mutable properties and unconstrained `var` Facts.
- Avoid wildcard imports and broad re-export facades that hide ownership.
- Companion objects are not utility containers; use them only for behavior owned
  by the Concept's type-level lifecycle (factories, constants, admission).

## §4 Kotlin Practices That Commonly Drift from FLUID

| Common Kotlin practice | FLUID failure | Guideline response |
| :--- | :--- | :--- |
| Java-style `service`, `controller`, `repository`, `dto`, `util` packages | Splits one Concept by technical layer | Package owned matter by Concept identity; retain borrowed/framework names only at real boundaries. |
| Interface plus `Impl` copied from Java | Speculative boundary and navigation | Introduce a Role only when contract-relative independence is earned. |
| `Extensions.kt` / generic top-level helpers | Behavior ownership becomes invisible | Place extensions/top-level behavior with their real owning Concept (§3.5). |
| Data class assumed deeply immutable | Mutable fields escape through shallow `val`/`copy()` | Admit immutable fields or defensively normalize (§3.3). |
| `typealias` used as semantic identity | Distinct domain values remain interchangeable | Use an earned value class (§3.4). |
| `!!`, unchecked casts, platform types trusted | Contracts fail at runtime outside the boundary | Validate/narrow once and emit named failures (§3.6). |
| Scope-function chains (`let`/`apply`/`also`/`run`) | Hide control flow and receiver identity | Use only when the receiver and result remain obvious; prefer explicit behavior steps. |
| Companion/object used as static utility bag | Creates global gravity well and hidden state | Keep only type-owned factories/constants; move unrelated behavior home. |
| Coroutine scope/dispatcher passed everywhere | Execution topology fragments the Concept | Bind scope and dispatcher at the lifecycle boundary (§5.5). |
| Sealed hierarchy for every variation | Type explosion disguised as exhaustiveness | Earn a closed sum type from a real finite domain. |
| Framework annotations deciding architecture | Spring/Ktor/Compose topology replaces Concepts | Design the Concept first; annotations serve its Contract. |
| Structural comments restating code | Duplicate signatures, hide domain detail | Comments explain domain rules and non-obvious constraints only. |

These are diagnostic warnings, not lexical bans. Borrowed Spring `Controller`,
Android `ViewModel`, generated DTO, or framework package remains valid when it
names a real external contract or earned boundary.

## §5 Framework and Runtime as an Accidental Boundary

Spring, Ktor, Android, Compose, JPA, Jackson, kotlinx.serialization, and
kotlinx.coroutines supply mechanical capabilities; they do not own domain
behavior.

Annotations, suspend boundaries, and framework base types may inhabit the
sovereign unit when they bind a lifecycle or boundary already owned by that
Concept. Extract a thin adapter only when isolation, independent lifecycle,
translation, or a separate proof surface earns it.

### 5.1 Dependency Wiring and JVM Interop

- Prefer visible constructor dependencies for stable collaborators.
- Avoid field injection, service locators, and import-time/global object wiring.
- Spring proxy/open-class requirements are framework accidentals; use configured
  compiler plugins or a thin earned boundary rather than making every Concept
  open by default.
- Preserve Java shared Contracts directly; do not wrap them solely for Kotlin
  aesthetics.

### 5.2 HTTP, Messaging, Android, and Compose

- Routes, controllers, listeners, serializers, composables, and Android lifecycle
  callbacks are boundary accidentals.
- Validate transport/UI form, bind the Concept Role, invoke owned behavior, and
  translate the terminal response/state.
- A composable or ViewModel owns presentation behavior only when a genuine
  presentation Concept is earned; UI framework types do not own domain rules.
- Preserve framework-reserved function names and signatures as borrowed contracts.

### 5.3 Persistence and Serialization

- Persistence is delegated behavior behind an intentional Role.
- JPA/ORM entities and serializers may retain framework-required forms, openness,
  constructors, annotations, and names.
- Do not distribute repository/session calls through the business narrative.
- Deserialize into untrusted boundary values, validate, then admit owned Facts.

### 5.4 Configuration and Secrets

- Configuration values are Facts supplied through an owned Contract.
- Environment/configuration payloads and Java property bindings require boundary
  validation despite Kotlin nullability declarations.
- Keep secrets outside committed configuration and fail closed for required
  assignments.

### 5.5 Coroutines and Structured Concurrency

- `suspend`, `Flow`, channels, dispatchers, and coroutine builders are execution
  mechanisms, not Concept boundaries.
- The lifecycle boundary owns a `CoroutineScope`; child work remains structured
  beneath that scope. Do not use `GlobalScope` for owned behavior.
- Preserve cancellation and rethrow `CancellationException`; a generic retry/trap
  must never consume cancellation as a business failure.
- Inject/select dispatchers at the boundary for blocking/CPU/IO work; do not make
  dispatcher choice part of pure domain behavior.
- Use `runBlocking` only at a true blocking entry/test boundary, never inside
  suspending owned behavior.

## §6 Deterministic Host Translation

This table replaces Kotlin's transitional column in
`FLUID_Pseudocode-protocol.md §5`. It maps every construct and defines
deterministic Kotlin/JVM syntax translation only; placement, casing,
ownership-bound naming, and framework accidentals are governed by §§1–5.

| FLUID Pseudocode Construct | Kotlin/JVM Target |
| :--- | :--- |
| `module Name { ... }` | `class Name { ... }` for per-instance state; `object Name` for a process/classloader-lifetime singleton; otherwise top-level behaviors in `Name.kt` (§3.1) |
| `module Name binds P { ... }` | constructor-injected shared parent scope `class Name(private val p: P)` (composition; the retired `in C` header form) |
| `module Name refines P { ... }` | `class Name : P() { ... }` — single lineage; redefined members must preserve the inherited contract |
| `shared entity/fact` | `companion object` member — one copy on the declaring singleton; writes only through its behaviors |
| `bind x = X(cfg)` (instance bind) | `val x = X(cfg)` — a fresh owned cell |
| `bind x = X` (object bind) | `val x = X` — reference to the shared `object` singleton, not owned |
| `lens Name { ... }` | `interface Name { ... }`; `fun interface`/abstract class only under §3.2 conditions. Provided behaviors → interface methods with bodies |
| `entity Name(f1: T, ...)` | `class Name(private var f1: T, ...)` — private mutable state with methods defending the invariant; never a `data class` (shallow `val`/`copy()` violates the entity contract). Fields default mutable (`var`); a `val` field projects to `private val f1`. Consumers receive the `lens` interface |
| `behavior name(...) -> T` | `fun name(...): T { ... }`; add `suspend` only when the execution Contract can suspend |
| `fact Name(f1: T, ...)` | `data class Name(val f1: T, ...)`, with immutable/normalized fields (§3.3) — affordance-free snapshot; derived queries live in module behaviors or lens interface bodies, never on the data class |
| `event Name(f1: T, ...)` | `data class Name(val f1: T, ...)` published through the bound outbox/channel lens; a suspending channel uses `channel.send(...)` |
| `fact Status : Int = Approved = 200 \| ...` (Mapped Sum Fact) | `enum class Status(val code: Int) { APPROVED(200), DECLINED(402), TIMED_OUT(504) }` + fail-closed `companion object { fun fromCode(code: Int) }`; payload variants → `sealed interface AuthResult` with data classes; never persist ordinals |
| `{ k: v }` / `[ a, b ]` literals | `mapOf(...)`/`listOf(...)` projected into data classes at contract interfaces; kotlinx.serialization binds wire JSON directly into domain types — never DTO mirrors ($T = 0$) |
| `ref Name` (identity pointer) | identity reference + identity-tracked Jackson/kotlinx module (JSON-Ref `$ref`, CBOR Tag 28/29); concise variant name `"type"` discriminators via the sealed-class serializer — never FQCNs (polymorphic RCE vector prohibited), unknown variants fail closed |
| `.filter()` / `.map()` / `.find()` / `where` | stdlib `filter/map/find/sumOf` on the collection itself; `MutableList`/`MutableMap` mutate in place inside local scope under single-writer authority — `Sequence` pipelines are accidental adapter mechanics, never Contract |
| `Dec` / `DecLiteral` (`100.00`) | JVM `java.math.BigDecimal("100.00")`; non-JVM targets declare a qualified decimal Contract |
| `Float` / `FloatLiteral` (`0.75f`) | `Double` (`0.75`) |
| `nameof(Symbol)` | class/object `Symbol::class.simpleName ?: "Symbol"` or callable `::symbol.name` for diagnostics; stable identity uses an explicit owned constant |
| `this.module` / `this.behavior` | class/object `Name::class.simpleName` or a top-level module's explicit owned symbol / referenced callable `::name.name`; diagnostic names do not become stable IDs |
| `stack()` | JVM `StackWalker.getInstance().walk(...)`; non-JVM targets bind a runtime-adapter Role |
| `require cond else fail E` | `if (!cond) throw E(...)` |
| `ensure cond` | `if (!cond) throw PostconditionError(...)` with the violated Contract coordinate |
| `step Name: { ... }` | inline statements in the enclosing function; retain the step name in the cognitive companion rather than a structural scope/comment |
| `retry(P) { ... } trap (E e) { ... }` | bounded suspend loop using declared attempts and `delay(...)`; immediately rethrow `CancellationException`; execute terminal trap/rethrow after exhaustion |
| `emit Event(...) on ch` | `ch.emit(Event(...))` through the bound channel instance (`on ch` selects it; omitted = default routing); a suspending channel uses `ch.send(Event(...))` |
| `test S binds M { verify ... }` (`scenario S refines m`) | JVM test `@Nested inner class STest` binding `M` and correlated to behavior `m` |
| `aspect Name { ... }` | JVM/Spring `@Aspect @Component class Name`; non-Spring profiles use an earned higher-order interceptor Role |
| `advice around b(...)` | typed Around Advice/interceptor preserving behavior `b`'s signature |
| `proceed(...)` | `joinPoint.proceed(args)` for AspectJ; otherwise invoke the bound target once |

## §7 Tests and Resources

### 7.1 Test Correlation

- Correlate Kotlin tests to Concept Use/Test Cases (`test Name binds Module`) and mirror the package coordinate.
- Test positive, falsifiable postconditions, state deltas, and terminal Events/Facts (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Use `runTest`/test dispatchers for suspending behavior; prove cancellation and
  virtual-time semantics where relevant.
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**: (1) **first choice:** integral execution with real components, real Android/JVM harness, and real persistence/containers; (2) **second choice:** deterministic contract-locked fakes / wire fixtures at cold boundaries ($D = 22.0$); (3) **last choice (only when no option exists):** mocks/stubs — never shape production boundaries for mocks.

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Concept-owned JVM classpath resource | Mirrored Concept coordinate under `src/main/resources`. |
| Concept-owned test fixture | Mirrored Concept coordinate under `src/test/resources`. |
| Collaborator wire fixture owned by the test | Consuming Concept's test-resource coordinate, preserving exact borrowed shape. |
| Android/Compose resource | Android resource owner and qualifier structure; linked to the Concept rather than copied into package symmetry. |
| External configuration/migration | Configuration/persistence owner's canonical location. |
| Shared cross-Concept resource | Explicit shared owner established through a modular tradeoff; never an unowned `common/` folder. |

## §8 Migration and Mechanical Safety

- Do not perform big-bang Java→Kotlin or package-casing migrations.
- Preserve JVM binary names, Java callers, `@JvmName`/`@JvmStatic` surfaces,
  serialized names, reflection strings, Spring scanning, persistence metadata,
  source-set suffixes, and external consumers until proven changeable.
- Treat case-only package changes as atomic pointer migrations; verify on a
  case-sensitive filesystem/Linux CI.
- Verify Kotlin and Java compilation, tests, generated bytecode/API, reflection,
  framework discovery, serialization, coroutines, and Concept ↔ Kotlin pointers.
- In multiplatform projects, verify each source set and prevent duplicate JVM file
  facades with explicit platform suffixes where top-level declarations require it.
- Preserve one sovereign home per identity; reachability comes from pointers and
  package declarations, not copies or cosmetic wrappers.

## §9 Evaluation Checklist

Before accepting Kotlin design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] The Kotlin package/file mirrors the Concept coordinate and casing.
- [ ] The same-named sovereign unit owns cohesive state and behavior.
- [ ] New Roles, packages, value classes, extensions, and public types passed a modular tradeoff.
- [ ] Borrowed Java/Kotlin contracts remain verbatim unless materially different.
- [ ] No technical-layer package, `Impl` reflex, generic extension/helper, or companion-object gravity well was introduced.
- [ ] Facts contain immutable/normalized fields; shallow `val`/`copy()` is not mistaken for deep immutability.
- [ ] Platform/wire values are validated before owned behavior; `!!` does not replace admission.
- [ ] Extension/top-level behavior remains with its real owning Concept.
- [ ] Coroutine scope, cancellation, dispatcher, and retry semantics remain lifecycle-owned.
- [ ] Framework annotations/types remain subordinate to the Concept Contract.
- [ ] Tests and resources preserve ownership and source-set constraints.
- [ ] Case-sensitive, JVM interop, framework-discovery, and coroutine checks pass.

## §10 Ratified Promotion Decisions

The Architect ratified these Kotlin-specific refinements on 2026-09-19:

- **`KG-D1` — Exact Concept package identity:** owned Concept package, file, and
  type segments preserve exact `PascalCase`, overriding Kotlin's lowercase-package
  convention only for those segments.
- **`KG-D2` — Primary mechanical unit:** use the lowest-distance earned class,
  object, data class, interface, or top-level behavior set; no dummy class.
- **`KG-D3` — Role projection:** interface by default; `fun interface` only for a
  complete single-behavior Contract; abstract class only for earned state/lifecycle.
- **`KG-D4` — Fact projection:** data class with `val` immutable/normalized
  fields; acknowledge shallow copy and constructor/equality boundaries.
- **`KG-D5` — Semantic scalar identity:** use an earned inline value class;
  `typealias` is never treated as nominal identity.
- **`KG-D6` — Extension/top-level ownership:** extensions belong to their
  declaring Concept, never automatically to the receiver; no generic extension
  gravity wells or simulated Role polymorphism.
- **`KG-D7` — Runtime Contract:** validate platform types and untrusted boundary
  values explicitly; null safety does not replace admission; avoid `!!`.
- **`KG-D8` — Supported profile:** Kotlin 2.2+, JVM 17+, compatible coroutines
  1.11+ is the default; multiplatform/non-JVM targets declare qualified mappings.
- **`KG-D9` — Coroutine lifecycle:** structured concurrency, lifecycle-owned
  scope/dispatcher, cancellation preservation, and no `GlobalScope` for owned work.

These decisions are integrated into §§1–5. This section preserves the
ratification trace and does not duplicate the operative rules.

## §11 Provenance

This guideline is a fresh Kotlin projection derived from:

- the ratified Java, Python, and TypeScript guideline molds;
- current FLUID, Methodology, Modular Concept, Verification, and Document canon;
- the transitional Kotlin column in `FLUID_Pseudocode-protocol.md §5`;
- official Kotlin
  [`Coding conventions`](https://kotlinlang.org/docs/coding-conventions.html),
  [`Data classes`](https://kotlinlang.org/docs/data-classes.html), and
  [`Coroutines basics`](https://kotlinlang.org/docs/coroutines-basics.html)
  semantics.

This guideline replaces the protocol's former transitional Kotlin column; its
full translation table is authoritative here. `FLUID_Pseudocode-protocol.md §5`
provides the reference index and an evidence-derived generic cross-language table
without duplicating Kotlin syntax.
