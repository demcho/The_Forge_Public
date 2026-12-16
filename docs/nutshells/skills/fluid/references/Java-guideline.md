# Java — FLUID Design Guideline
**Last_Synced:** 2026-09-20T00:42:02Z

> Project FLUID's language-agnostic modularity and Methodology into Java and Spring without allowing conventional Java layering, framework accidentals, or cosmetic contract translation to redefine Concept ownership.

## §1 Authority and Boundary

This guideline is a Java host-language projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for deterministic Java translation.

It does not redefine those authorities. When this guideline conflicts with a
current governing Concept or protocol, the governing source wins and this
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply this guideline to Java identities we own and intentionally forge.
- Preserve borrowed Java, library, legacy, JSON, XML, database, REST, generated
  schema, and shared-model vocabulary exactly when contract fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic local
  DTO, wrapper, or mapper.
- Translate only when contracts materially differ, and localize that translation
  at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign
vocabulary that our system has promised to honor.

### 1.2 Supported Java Baseline

The deterministic targets in this guideline assume Java 17 or newer, matching
the Java 17+ row of the FLUID_Pseudocode-protocol §5 index. A project
constrained to an older borrowed runtime (Java 8 or 11) must declare that
constraint and select explicit backports or version-qualified translations;
it does not silently weaken this guideline.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate
mirrors exactly.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md

Mechanical:
src/main/java/<organizationRoot>/<relativeScope>/<Concept>/<Concept>.java

Test:
src/test/java/<organizationRoot>/<relativeScope>/<Concept>/<Concept>Test.java

Concept-owned resources:
src/main/resources/<organizationRoot>/<relativeScope>/<Concept>/...
src/test/resources/<organizationRoot>/<relativeScope>/<Concept>/...
```

Example:

```text
concepts/Concept/Concept-concept.md
src/main/java/okc/concepts/Concept/Concept.java
src/test/java/okc/concepts/Concept/ConceptTest.java
src/test/resources/okc/concepts/Concept/...
```

```java
package okc.concepts.Concept;

public final class Concept {
}
```

### 2.1 Exact Concept Identity

- An owned Concept identity segment uses exact `PascalCase`.
- The terminal Concept folder, Java package segment, sovereign Java type, test
  scope, and Concept-owned resource scope preserve that identity exactly.
- Taxonomy, organization, and borrowed namespace segments retain their
  established contract spelling; this guideline does not authorize a global
  casing migration.
- Do not introduce underscore-separated alternatives when a ratified
  `PascalCase` Concept identity exists.
- Case-only moves require case-sensitive verification because a
  case-insensitive workstation can hide failures that Linux CI will expose.

### 2.2 Colocation Means One Semantic Cell

The same Concept coordinate gathers the mechanical matter that changes and must
be verified together. Physical Markdown/Java adjacency is not required:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- Java behavior and state remain in the mirrored Concept package;
- tests and owned fixtures remain in their mirrored roots;
- external configuration, migrations, and borrowed contracts remain with their
  physical owners and are linked rather than copied.

One Concept does not imply one document per incidental Java class. Roles, Facts,
and mechanical parts remain owned by the Concept until a modular tradeoff earns
an independent Concept.

### 2.3 Embedded and Externalized Child Concepts

An embedded part remains in its parent's Concept cell. A child receives a
nested mirrored coordinate only after it earns sovereign Concept identity and
its own companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md

Mechanical:
<organizationRoot>/<relativeScope>/<Parent>/<Child>/<Child>.java
```

Externalization is an ownership decision, not a file-count preference. An
embedded Role, Fact, or mechanical part does not receive a child Concept
package merely because Java can express it as a separate type.

## §3 Java Form Projection

| FLUID form | Preferred Java projection | Qualification |
| :--- | :--- | :--- |
| Sovereign Concept / Stronghold | Same-named primary mechanical type in the same-named Concept package | Use the lowest-distance earned Java form: class for a stateful owner, record for an immutable Fact Concept, or interface for an intentional Role Concept. Never add a dummy class merely to satisfy naming symmetry. |
| Owned behavior | Cohesive instance method on shared class local scope | Do not extract a stateless helper merely to shorten a method. |
| Intentional Role | Concise Name interface when an independent Contract is earned | A sole concrete class may itself play the Role. |
| Role implementation sibling | `<LensPrefix><DistinctionSuffix>` | Distinction names the defining characteristic, provider identity, or physical backing; never generic `Impl`. |
| Immutable owned boundary Fact | Java `record` | Do not force borrowed models, JPA entities, mutable actors, or unsupported runtimes into records. |
| Invariant / admission / postcondition | Explicit validation at the Concept interface | Preserve positive domain meaning; do not scatter defensive checks through unrelated layers. |
| Use/Test Case | Correlated Java test in the mirrored Concept test scope | Test the Contract and postcondition, not incidental private structure. |
| Accidental mechanical part | Package-private type or private behavior inside the Concept cell | Promote visibility or a new package only when a Contract requires it. |

### 3.1 First-Choice Shape

Start with one cohesive mutable owner. Keep owned state as named fields and
owned behaviors as instance methods so collaborating behaviors share local scope
without parameter tunneling. Select another fractal form only when independent
evolution, scale, isolation, reuse, or verification benefit earns the boundary.

The same-named primary mechanical type preserves Concept identity; it does not
predetermine the Java form. A Concept whose complete lowest-distance
mechanical realization is an immutable Fact may use a same-named `record`. A
Concept whose complete realization is an intentional Role may use a same-named
`interface`. Do not introduce an empty companion class beside a sufficient
record or interface.

### 3.2 Public Surface

- Default mechanical accidentals to package-private or private.
- Make a type public because another Concept depends on its Contract, not
  because the Java file exists.
- Do not create an interface and `Impl` pair by reflex.
- Do not create a wrapper solely to rename a borrowed contract.
- Avoid public setters that leak mutable internal state.

## §4 Java Practices That Commonly Drift from FLUID

| Common Java practice | FLUID failure | Guideline response |
| :--- | :--- | :--- |
| Packages named `service`, `controller`, `repository`, `dto`, `util`, or `helper` | Splits one Concept by technical layer or creates a generic gravity well | Package owned matter by Concept identity; retain borrowed/framework names only at their real boundary. |
| Anemic model plus external `Service` behavior | Separates Data from Behavior and hides Intent | Put owned behavior on the sovereign object unless a different owner is proven. |
| Interface plus `Impl` by default | Creates speculative boundaries and navigation | Introduce a Role only when contract-relative independence is earned; use a meaningful Distinction Suffix for siblings. |
| Small stateless helpers | Produces parameter tunneling and fragmented verification | Prefer instance behaviors, named local blocks, or package-private parts on shared local scope. |
| DTO → model → entity mapping chains | Creates Babel and duplicate contracts | Reuse shared models directly; map only material contract differences at the boundary. |
| Factory, builder, strategy, or visitor proliferation | Hides type explosion behind familiar patterns | Keep behavior in the Concept until variability or lifecycle earns another form. |
| Public classes by default | Exposes accidentals as Contracts | Minimize visibility; expose only intentional Roles and Facts. |
| Reflection/string-based naming | Breaks Twin Taxonomy under refactoring | Prefer typed references and `nameof`-equivalent mechanisms where available. |
| Structural comments and architectural slogans | Duplicates signatures and hides domain detail | Comments explain domain rules and non-obvious constraints only. |
| Framework annotations deciding ownership | Lets Spring topology replace domain structure | Design the Concept first; annotations serve its Contract. |

These are diagnostic warnings, not global lexical bans. A borrowed `Request`,
`Response`, `DTO`, `Repository`, or `Controller` remains valid when it names a
real external contract or earned boundary.

## §5 Spring as an Accidental Boundary

Spring supplies mechanical capabilities; it does not own domain behavior.

Spring annotations may inhabit the sovereign type when they bind lifecycle,
transactions, or a framework boundary already owned by that Concept. Prefer a
thin adapter only when framework isolation, independent lifecycle, contract
translation, or a separate proof surface earns an independent boundary. Do not
create an annotation-free wrapper or adapter merely to satisfy layering style.

### 5.1 Dependency Wiring

- Prefer visible constructor dependencies for stable collaborators.
- Do not use field injection or a hidden service locator.
- Do not create a handshake record merely to conceal an excessive collaborator
  count; first review Concept cohesion and the coordinator threshold.
- Dynamic collaborator binding is appropriate when the business turn genuinely
  selects a provider at runtime, not as a blanket replacement for dependency
  injection.

### 5.2 HTTP and Messaging

- HTTP endpoints, message listeners, serialization, and transport errors are
  boundary accidentals.
- Keep adapters thin: validate transport form, bind the Concept Role, invoke
  owned behavior, and translate the terminal response.
- A separate controller/listener may be earned when framework isolation,
  independent lifecycle, or contract translation justifies it.
- Never place owned business branching in a thin transport adapter.

### 5.3 Persistence

- Persistence is delegated behavior behind an intentional Role.
- JPA entities and repositories may retain framework-required forms and names.
- Do not distribute repository calls throughout the business narrative.
- Transactions settle at a declared boundary; remote calls and database locks
  do not become hidden interleavings inside pure evaluation.

### 5.4 Configuration and Refresh

- Configuration values are Facts supplied through an owned Contract.
- Spring properties, refresh annotations, and configuration clients are
  delivery mechanisms, not semantic owners.
- Keep secret material outside committed configuration.
- Fail closed for required assignments and make refresh boundaries explicit.

## §6 Deterministic Host Translation

This table is the Java column of the FLUID construct spine owned by
`FLUID_Pseudocode-protocol.md §5`. It maps every construct and defines
deterministic syntax translation only; placement, casing, ownership-bound
naming, and Spring accidentals are governed by §§1–5 above.

| FLUID Pseudocode Construct | Java 17+ Target |
| :--- | :--- |
| `module Name { ... }` | `public final class Name { ... }` |
| `module Name binds P { ... }` | class in `P`'s package/module scope with constructor-injected shared parent scope (composition; the retired `in C` header form) |
| `module Name refines P { ... }` | `public class Name extends P { ... }` — single lineage; redefined members must preserve the inherited contract |
| `shared entity/fact` | `private static final` field on the class — one copy on the declaring singleton; writes only through its behaviors |
| `bind x = X(cfg)` (instance bind) | `private final X x = new X(cfg);` or prototype-scoped bean — a fresh owned cell |
| `bind x = X` (object bind) | singleton-scoped bean injection or static reference — shared singleton, not owned |
| `lens Name { ... }` | `public interface Name { ... }` (Concise Name); provided behaviors → `default` methods; scoped Sum Facts/constants → interface members |
| `entity Name(f1: T, ...)` | `public class Name { private T f1; ... }` — identity-bearing mutable state colocated with the methods that defend its invariant; never a `record`, never a JPA-managed anemic bean. Fields default mutable (`var`); a `val` field projects to `private final T f1;`. Consumers receive a `lens` interface, not the entity type |
| `behavior name(...) -> T` | `public T name(...) { ... }` |
| `fact Name(f1: T, ...)` | `public record Name(T f1, ...) {}` — affordance-free snapshot; derived queries live in module behaviors or lens `default` methods, never on the record |
| `event Name(f1: T, ...)` | `public record Name(T f1, ...) {}` published through the bound outbox/channel lens; keep the domain name stable across wire, log, and test |
| `fact Status : Int = Approved = 200 \| ...` (Mapped Sum Fact) | `enum Status { APPROVED(200), DECLINED(402), TIMED_OUT(504) }` with an explicit wire-code field and fail-closed `fromCode(int)`; never persist `.ordinal()`; payload variants → `sealed interface` + records |
| `{ k: v }` / `[ a, b ]` literals | `Map.of(...)` / `List.of(...)` projected into records at contract interfaces; wire JSON binds directly into domain records — DTO classes and MapStruct mappers are prohibited ($T = 0$) |
| `ref Name` (identity pointer) | identity reference + identity-tracked cycle-safe codec (JSON-Ref `$ref`, CBOR Tag 28/29); polymorphic discriminators carry the concise variant name (`"type": "CreditCard"`) — `@JsonTypeInfo(use = Id.CLASS)` is prohibited (RCE vector), unknown variants fail closed |
| `.filter()` / `.map()` / `.find()` / `where` | Stream API is the accidental projection: `xs.stream().filter(p).map(f).toList()` — the entrance/exit tax stays inside mechanical adapters and never enters the domain Contract; local scope collections mutate in place (`ArrayList`) under single-writer authority |
| `Dec` / `DecLiteral` (`100.00`) | `java.math.BigDecimal` (`new BigDecimal("100.00")`) |
| `Float` / `FloatLiteral` (`0.75f`) | `double` (`0.75d`) |
| `nameof(Symbol)` | `Symbol.class.getSimpleName()` |
| `this.module` / `this.behavior` | enclosing class / method name |
| `stack()` | `StackWalker.getInstance().walk(...)` |
| `require cond else fail E` | `if (!cond) throw new E(...);` |
| `ensure cond` | explicit `if (!cond) throw new AssertionError(...);` for production postconditions |
| `step Name: { ... }` | inline statements in the enclosing method; keep the step name in the cognitive companion rather than a structural comment |
| `retry(P) { ... } trap (E e) { ... }` | Resilience4j `Decorators.ofSupplier(...)` using the declared retry policy and terminal exception branch |
| `emit Event(...) on ch` | `ch.publishEvent(new Event(...));` through the bound channel instance (`on ch` selects it; omitted = default routing) |
| `test S binds M { verify ... }` (`scenario S refines m`) | unit/integration test class or `@Nested class STest` binding `M` and verifying behavior `m` |
| `aspect Name { ... }` | `@Aspect @Component public class Name` |
| `advice around b(...)` | typed Around Advice interceptor for behavior `b` |
| `proceed(...)` | `joinPoint.proceed(args)` |

## §7 Tests and Resources

### 7.1 Test Correlation

- Correlate Java tests to Concept Use/Test Cases (`test Name binds Module`) and mirror the Concept package coordinate under `src/test/java`.
- Test positive, falsifiable postconditions, state deltas, and terminal Events/Facts (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**:
  1. **First choice:** Integral execution with real components, real owned collaborators, and real persistence/containers from the real entry point.
  2. **Second choice:** Deterministic contract-locked fakes / wire fixtures at cold or non-idempotent boundaries ($D = 22.0$).
  3. **Last choice (only when no option exists):** Mocks / stubs — never shape production boundaries solely to make mocking easy, and report the proof level honestly via the Verdict Vocabulary (`PASS_LOGIC` vs. `PASS_ENVIRONMENT_VERIFIED`).

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Concept-owned classpath resource | Mirrored Concept coordinate under `src/main/resources`. |
| Concept-owned test fixture | Mirrored Concept coordinate under `src/test/resources`. |
| Collaborator wire fixture owned by the test | Consuming Concept's test-resource coordinate, preserving the collaborator's exact contract shape. |
| External Git configuration | Configuration repository and semantic scope owned by that delivery system. |
| Liquibase or database migration | Persistence owner's canonical changelog. |
| Shared cross-Concept resource | Explicit shared owner established through a modular tradeoff; never an unowned `common/` folder. |

Resource symmetry follows ownership. Do not duplicate an external source merely
to make directory trees look identical.

## §8 Migration and Mechanical Safety

- Do not perform big-bang package migrations.
- Preserve public imports, serialized names, reflection strings, component
  scanning, persistence metadata, and external consumers until a migration
  proves they can change.
- Use aliases or compatibility bridges only for concrete shipped consumers,
  persisted data, or framework constraints; remove them through a bounded plan.
- Treat case-only package changes as atomic pointer migrations.
- Verify on a case-sensitive filesystem or Linux CI.
- Verify compilation, tests, reflection, component scanning, serialization,
  configuration binding, and bidirectional Concept ↔ Java pointers.
- Preserve one sovereign home per identity; reachability comes from pointers,
  not copies or symlinks.

## §9 Evaluation Checklist

Before accepting Java/Spring design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] The Java cell mirrors the Concept coordinate and exact Concept casing.
- [ ] The same-named sovereign type owns cohesive state and behavior.
- [ ] New Roles, packages, and public types passed a modular tradeoff.
- [ ] Borrowed contracts remain verbatim unless a material difference requires translation.
- [ ] No technical-layer package fragments one Concept.
- [ ] No default `Impl`, anemic `Service`, or generic utility gravity well was introduced.
- [ ] Spring annotations remain subordinate to the Concept Contract.
- [ ] Tests and owned resources mirror the Concept coordinate.
- [ ] External resources remain with their real owner.
- [ ] Case-sensitive and framework-discovery checks pass.

## §10 Ratified Promotion Decisions

The Architect ratified these Java-specific refinements on 2026-09-19:

- **`JG-D1` — Same-named primary type:** the primary type may be a class,
  record, or interface according to the Concept's lowest-distance earned form;
  no dummy class is required.
- **`JG-D2` — Nested Concept coordinates:** embedded parts remain in the
  parent cell; an externalized sovereign child mirrors as
  `<Parent>/<Child>/<Child>.java`.
- **`JG-D3` — Spring annotations:** annotations may remain on the sovereign
  type when they bind its existing lifecycle or boundary; a thin adapter is
  extracted only when an independent boundary is earned.

These decisions are integrated into §§2, 3, and 5. This section preserves the
ratification trace and does not duplicate the operative rules.

## §11 Provenance

This guideline recovers and refines:

- `Specialty-Design-Java_Spring.md`;
- `Java-guideline-axiomatic.md`;
- the retired `Java-concept.md`;
- the Twin Taxonomy analysis;
- current FLUID, Methodology, Modular Concept, Verification, and Document canon.

Historical sources are provenance, not authority. Their mandatory `Lens`
suffix, blanket controller prohibition, universal record rule, injection ban,
named-block comment syntax, and universal mock ban are not carried forward.

The Java translation table remains authoritative here.
`FLUID_Pseudocode-protocol.md §5` provides the reference index and an
evidence-derived generic cross-language table without duplicating Java syntax.
