# TypeScript — FLUID Design Guideline
**Last_Synced:** 2026-09-20T00:42:02Z

> Project FLUID's language-agnostic modularity and Methodology into TypeScript
> without allowing structural typing, erased runtime types, UI/framework
> decomposition, or cosmetic contract translation to redefine Concept ownership.

## §1 Authority and Boundary

This guideline is a TypeScript host-language projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for the substrate-neutral grammar and construct spine.

It does not redefine those authorities. When this guideline conflicts with a
current governing Concept or protocol, the governing source wins and this
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply this guideline to TypeScript identities we own and intentionally forge.
- Preserve borrowed JavaScript, library, generated client, JSON, GraphQL,
  database, REST, browser, and shared-model vocabulary exactly when contract
  fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic local
  interface, DTO, wrapper, or mapper.
- Translate only when contracts materially differ, and localize that translation
  at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign
vocabulary that our system has promised to honor.

### 1.2 Supported TypeScript Baseline

The deterministic targets in this guideline assume TypeScript 5.9 or newer, strict
type checking, native ECMAScript modules, and an ES2022 semantic baseline.
Enable `strict`, `exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, and
`useUnknownInCatchVariables`. A project constrained by a borrowed browser,
runtime, CommonJS package, or generated toolchain must declare that constraint
and select explicit qualified mappings; it does not silently weaken this
guideline.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate mirrors
exactly at the Concept segment.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md

Mechanical (atomic ES module-as-Concept):
src/<organizationRoot>/<relativeScope>/<Concept>.ts

Mechanical (expanded package-as-Concept):
src/<organizationRoot>/<relativeScope>/<Concept>/Concept.ts
src/<organizationRoot>/<relativeScope>/<Concept>/<OwnedPart>.ts

Test:
test/<relativeScope>/<Concept>.test.ts
   (or test/<relativeScope>/<Concept>/<Concept>.test.ts for an expanded Concept)

Concept-owned resources:
src/<organizationRoot>/<relativeScope>/<Concept>/resources/...
test/<relativeScope>/<Concept>/fixtures/...
```

The cognitive side keeps a folder per Concept (DKR convention), while the
mechanical side projects the same `<Concept>` segment as either one atomic ES
module or one expanded package. The mirror holds at the segment name and casing,
not at the file/folder arity.

### 2.1 Exact Concept Identity

- An owned Concept identity segment uses exact `PascalCase` for its file,
  directory, and sovereign type: `Concept.ts`, `Concept/`, `class Concept`.
- Taxonomy, organization, and borrowed namespace segments retain their
  established spelling; this guideline does not authorize a global casing
  migration.
- This is an explicit FLUID identity rule, not a claim that TypeScript ecosystems
  universally prefer PascalCase filenames.
- Preserve TypeScript/JavaScript framework-required and borrowed names verbatim.
- Case-only moves require case-sensitive verification because a case-insensitive
  workstation can hide failures that Linux CI will expose.

### 2.2 Colocation Means One Semantic Cell

The same Concept coordinate gathers the mechanical matter that changes and must
be verified together:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- TypeScript behavior and state remain in the mirrored Concept module/package;
- tests and owned fixtures remain in their mirrored roots;
- external configuration, migrations, generated clients, and borrowed contracts
  remain with their physical owners and are linked rather than copied.

One Concept does not imply one document per incidental TypeScript symbol. Roles,
Facts, components, hooks, and mechanical parts remain owned by the Concept until
a modular tradeoff earns an independent Concept.

### 2.3 Atomic Module-to-Package Promotion

An atomic `Concept.ts` cannot own child modules or package resources. When a
Concept earns either, promote it to a directory in one pointer migration:

```text
Before:
<scope>/Concept.ts

After:
<scope>/Concept/Concept.ts
<scope>/Concept/<OwnedPart>.ts
<scope>/Concept/resources/...
<scope>/Concept/index.ts       (compatibility exports only, when required)
```

- Never retain both `Concept.ts` and `Concept/` as live sovereign homes.
- Move implementation into `Concept/Concept.ts`.
- Add `index.ts` only when concrete consumers require the prior directory import;
  keep it as an explicit compatibility export boundary, never a second owner or
  wildcard barrel.
- Verify public imports, generated declarations, and bundler resolution before
  and after the atomic move.

### 2.4 Embedded and Externalized Child Concepts

An embedded part remains in its parent's Concept module. A child receives a
nested mirrored coordinate only after it earns sovereign Concept identity and its
own companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md

Mechanical:
<organizationRoot>/<relativeScope>/<Parent>/<Child>.ts
   (or <Parent>/<Child>/ as an expanded package)
```

If the parent is still an atomic `Parent.ts`, externalizing a child first
promotes the parent through §2.3. Externalization is an ownership decision, not a
file-count or framework convention.

## §3 TypeScript Form Projection

| FLUID form | Preferred TypeScript projection | Qualification |
| :--- | :--- | :--- |
| Sovereign Concept / Stronghold | Same-named ES module or `class Concept` | Use the lowest-distance earned form; never add a dummy class beside a sufficient module, Fact type, or Role interface. |
| Owned behavior | `lowerCamelCase` method or exported function colocated with its owned state | Do not extract a stateless service/helper merely to shorten a function. |
| Intentional Role | `interface Name` for object-shaped Roles; type alias for union/callable Roles; abstract class only for earned shared lifecycle | A sole concrete class may itself play the Role. |
| Role implementation sibling | `<LensPrefix><DistinctionSuffix>` class/function | Distinction names defining behavior, provider identity, or physical backing; never generic `Impl`. |
| Immutable owned boundary Fact | `Readonly<{ ... }>` type admitted through a validating factory | `readonly` is compile-time and shallow; fields must be immutable/normalized. |
| Semantic scalar identity | Branded type admitted through an owned validating factory | Use only for owned semantically distinct values; borrowed contracts remain verbatim. |
| Invariant / admission / postcondition | Explicit runtime validation at the Concept interface | TypeScript types are erased and cannot validate untrusted runtime values. |
| Use/Test Case | Correlated test in the mirrored Concept test scope | Test the Contract and postcondition, not incidental private structure. |
| Accidental mechanical part | Unexported symbol inside the Concept cell | Export or create a module only when another Concept depends on its Contract. |

### 3.1 First-Choice Shape

Start with one cohesive owner. A TypeScript Concept may be one ES module of
functions/types when no per-instance state exists, or one `class Concept` when a
stateful lifecycle is owned.

Select the lowest-distance earned form:

- cohesive stateful owner → `class Concept`;
- pure owned behavior/procedure set → `Concept.ts` module of functions;
- immutable Fact Concept → same-named readonly type plus validating factory;
- intentional Role Concept → same-named interface/type alias.

Do not introduce an empty companion class beside a sufficient module, Fact, or
Role. Keep state and behavior colocated so collaboration does not become
parameter tunneling through services, hooks, or stores.

### 3.2 Roles: Interface, Type Alias, or Abstract Class

- Use `interface Name` for object-shaped intentional Roles consumed through
  structural conformance.
- Use a `type Name = ...` alias for discriminated unions or callable Roles that an
  interface cannot express cohesively.
- Use an abstract class only when shared owned state, protected behavior, or a
  nominal lifecycle is earned.
- Avoid ambient declaration merging for owned Roles; keep declarations in one
  authoritative module unless an external library contract requires augmentation.
- Do not create a Role plus a single `Impl` by reflex; a sole concrete class may
  itself be the Role.

### 3.3 Facts and Runtime Immutability

- Default owned Fact: `Readonly<{ ... }>` with `readonly` nested fields and a
  validating factory that normalizes mutable input.
- `Readonly<T>` and `readonly` are compile-time and shallow; mutable arrays,
  objects, maps, and sets must be copied into immutable forms at admission.
- `Object.freeze` is shallow and optional; use recursive freezing only when a
  runtime immutability Contract justifies its cost.
- A class is earned only when the Fact owns behavior or invariants that cannot be
  kept cohesive in its validating factory.
- Never wrap a borrowed wire/generated type merely to rename it.

### 3.4 Runtime Contracts After Type Erasure

TypeScript erases types from emitted JavaScript. A FLUID Contract therefore
becomes trustworthy through both:

- **Static:** `tsc --noEmit` under strict project settings;
- **Runtime:** parse/validate all untrusted JSON, storage, message, URL, form,
  environment, and external-library values at the owning boundary before they
  enter trusted Concept behavior.

The runtime schema implementation is a borrowed project choice (generated schema,
Zod, Valibot, io-ts, manual parser, or equivalent). Do not duplicate schemas at
multiple layers; one owner validates, and downstream Concepts consume the
validated Fact.

### 3.5 Structural Typing and Semantic Identity

TypeScript's structural compatibility can accept values that share shape but not
meaning. For owned semantic scalar identities that must not mix (for example,
`OrderId` and `MemberId`), use a private `unique symbol` brand plus a validating
factory. Use explicit discriminants for owned unions.

Do not brand borrowed wire values in place or wrap every primitive. Introduce a
brand only when semantic interchangeability would violate a domain invariant;
translate once at the ownership boundary.

### 3.6 Public Surface

- Module exports define the intentional public Contract; leave accidentals
  unexported.
- Avoid wildcard barrel exports. Use a bounded `index.ts` only as an explicit
  compatibility surface or package entry point.
- TypeScript `private` is primarily compile-time; use JavaScript `#private` only
  when runtime privacy is a real invariant and tooling supports it.
- Avoid `any`, unchecked double assertions (`as unknown as T`), non-null `!`, and
  broad index signatures that erase the Contract.
- Treat `unknown` as the correct type for untrusted input until the boundary
  validates it.

### 3.7 Exact Decimal Semantics

JavaScript `number` is binary floating point and is not the FLUID `Dec` target.
Map owned general decimal values through a bound Decimal Role backed by the
project's approved arbitrary-precision decimal implementation, parsing from
strings. A bounded domain may use an explicitly scaled integer Fact when that
scale and arithmetic Contract are owned and proven. Preserve borrowed decimal
strings/numbers verbatim until the owning boundary converts them.

## §4 TypeScript Practices That Commonly Drift from FLUID

| Common TypeScript practice | FLUID failure | Guideline response |
| :--- | :--- | :--- |
| Folders named `services`, `controllers`, `models`, `types`, `dto`, `utils`, or `hooks` | Splits one Concept by technical layer or creates generic gravity wells | Package owned matter by Concept identity; retain borrowed/framework names only at their real boundary. |
| Interface → DTO → domain type duplication | Babel and cosmetic contracts | Reuse the authoritative shared type; translate only material differences once. |
| Structural shape treated as semantic identity | Allows distinct domain values to mix | Use owned brands/discriminants only where interchangeability violates an invariant. |
| Compile-time types trusted as runtime validation | Untrusted values enter owned behavior unchecked | Parse once at the owning boundary (§3.4). |
| `any`, non-null `!`, or broad type assertions | Silently erases the Contract | Start from `unknown`, narrow/validate, and justify unavoidable escape hatches. |
| Component, hook, store, and reducer split by framework pattern | Fragments one Concept across UI mechanics | Keep owned state/behavior in one Concept cell; presentation adapters remain thin. |
| Barrel-file re-export chains | Hide ownership and create cycles | Export directly from the owning Concept; use bounded entry points only. |
| Dependency-injection decorators deciding packages | Framework topology replaces domain structure | Design the Concept first; decorators serve its Contract. |
| One class/type per file by reflex | Creates file-count modularity and navigation | Keep embedded parts colocated until they earn independent identity. |
| Promise/Observable mechanics spread through domain logic | Execution topology fragments behavior | Settle async/reactive mechanics at the lifecycle boundary. |
| Generic event bus with untyped strings | Breaks Event identity and traceability | Publish typed Facts/Events through an intentional Role. |
| Comments restating types or functions | Duplicates signatures and hides domain detail | Comments explain domain rules and non-obvious constraints only. |

These are diagnostic warnings, not global lexical bans. Borrowed framework
`Controller`, generated `DTO`, API `types`, or React `hooks` remain valid when
they name a real external contract or earned boundary.

## §5 Framework and Runtime as an Accidental Boundary

React, Angular, Vue, NestJS, Express, Node.js, Deno, Bun, ORMs, bundlers, and
schema libraries supply mechanical capabilities; they do not own domain behavior.

Framework hooks/decorators may inhabit the sovereign unit when they bind a
lifecycle or boundary already owned by that Concept. Prefer a thin adapter only
when framework isolation, independent lifecycle, contract translation, or a
separate proof surface earns a boundary.

### 5.1 UI Components, Hooks, and State Stores

- A component is a presentation adapter unless it owns a genuine presentation
  Concept; JSX does not confer domain ownership.
- React/Vue/Angular state belongs with the Concept that owns its lifecycle. Do not
  split one Concept automatically into component + hook + store + service.
- Preserve framework-reserved names (`use*`, lifecycle hooks, component props)
  when they are borrowed contracts.
- Keep rendering and transport adaptation thin; owned domain branching remains in
  Concept behavior.

### 5.2 HTTP, Messaging, and Generated Clients

- Routes, controllers, serialization, fetch clients, and transport errors are
  boundary accidentals.
- Validate unknown input, bind the Concept Role, invoke owned behavior, and
  translate the terminal response.
- Keep generated clients/types authoritative within their borrowed boundary;
  never copy them into cosmetic local DTOs.

### 5.3 Persistence

- Persistence is delegated behavior behind an intentional Role.
- ORM entities and generated database types may retain framework-required forms.
- Do not distribute repository/client calls through the business narrative.
- Transactions settle at a declared boundary; network and storage effects do not
  become hidden interleavings inside pure evaluation.

### 5.4 Configuration and Secrets

- Configuration values are Facts supplied through an owned Contract.
- Environment variables and configuration payloads are untrusted runtime input;
  validate once at startup or the refresh boundary.
- Keep secret material outside committed configuration and browser bundles.
- Fail closed for required assignments.

### 5.5 Async, Promises, and Reactive Streams

- `Promise`, Observable, and event-loop mechanics are execution mechanisms, not
  by themselves Concept boundaries.
- Isolate remote awaits/retries/timeouts in explicit named steps at the boundary
  that owns the lifecycle.
- Preserve cancellation (`AbortSignal` or borrowed equivalent) when the caller's
  Contract owns it; do not hide orphan work behind fire-and-forget promises.
- Do not mix Promise and Observable abstractions without an earned translation
  boundary.

## §6 Deterministic Host Translation

This table is the TypeScript column of the FLUID construct spine owned by
`FLUID_Pseudocode-protocol.md §5`. It maps every construct and defines
deterministic syntax translation only; placement, casing, ownership-bound naming,
and framework accidentals are governed by §§1–5 above.

| FLUID Pseudocode Construct | TypeScript Target |
| :--- | :--- |
| `module Name { ... }` | `Name.ts` ES module; define `export class Name` only when the Concept owns per-instance state; promote through §2.3 for children/resources |
| `module Name binds P { ... }` | import `P`'s module scope and receive the shared parent scope by constructor injection (composition; the retired `in C` header form) |
| `module Name refines P { ... }` | `export class Name extends P { ... }` — single lineage; redefined members must preserve the inherited contract |
| `shared entity/fact` | `private static readonly` class member or module-scope `const` — one copy on the declaring singleton; writes only through its behaviors |
| `bind x = X(cfg)` (instance bind) | `const x = new X(cfg)` — a fresh owned cell |
| `bind x = X` (object bind) | `const x = X` — reference to the shared singleton export, not owned |
| `lens Name { ... }` | `export interface Name { ... }`; use type alias/abstract class only under §3.2 conditions. Provided behaviors → a shared abstract base or composed module functions (interfaces cannot carry bodies) |
| `entity Name(f1: T, ...)` | `export class Name { #f1: T; ... }` — private mutable fields with methods defending the invariant; never `Readonly<>`. Fields default mutable (`var`); a `val` field projects to `readonly #f1`. Consumers import the `lens` interface, not the entity class |
| `behavior name(...) -> T` | `name(...): T { ... }` method when using instance state; otherwise `export function name(...): T { ... }` |
| `fact Name(f1: T, ...)` | `export type Name = Readonly<{ readonly f1: T }>` admitted through `createName(...)` validation/normalization — affordance-free snapshot; derived queries live in module functions or the lens base, never on the Fact type |
| `event Name(f1: T, ...)` | `export type Name = Readonly<{ readonly f1: T }>` published through the bound outbox/channel lens; keep the domain name stable across wire, log, and test |
| `fact Status : Int = Approved = 200 \| ...` (Mapped Sum Fact) | `const Status = { Approved: 200, Declined: 402, TimedOut: 504 } as const` + union type with a fail-closed parse; payload variants → discriminated unions keyed by the concise variant name `"type"` field |
| `{ k: v }` / `[ a, b ]` literals | native object/array literals structurally typed against the Fact type; runtime validation at §3.3 contract interfaces projects the literal directly into the domain form — never a parallel DTO interface ($T = 0$) |
| `ref Name` (identity pointer) | object identity + cycle-tracked serialization emitting `$ref` (CBOR Tag 28/29 via codec libs); discriminators carry concise variant names — never classpaths/prototype names (RCE-style gadget deserialization prohibited), unknown variants fail closed |
| `.filter()` / `.map()` / `.find()` / `where` | native `Array.prototype.filter/map/find/reduce`; in-place `push/splice` inside owned module local scope under single-writer authority — lazy `Iterable` chains stay in mechanical adapters, never in Contracts |
| `Dec` / `DecLiteral` (`100.00`) | bound Decimal Role: `decimal.parse("100.00")`; scaled integer only under §3.7 |
| `Float` / `FloatLiteral` (`0.75f`) | `number` (`0.75`) |
| `nameof(Symbol)` | `Symbol.name` for diagnostics; stable external/Event identity uses an explicit typed literal owned by the Concept |
| `this.module` / `this.behavior` | `import.meta.url` / referenced behavior's `.name` for diagnostics; stable identity uses an explicit owned symbol |
| `stack()` | `new Error().stack ?? ""` for diagnostics; structured frames require a runtime-adapter Role |
| `require cond else fail E` | `if (!cond) throw new E(...)` |
| `ensure cond` | `if (!cond) throw new PostconditionError(...)`, where the owned error carries the violated Contract coordinate |
| `step Name: { ... }` | inline statements in the enclosing function; keep the step name in the cognitive companion rather than a structural comment/scope |
| `retry(P) { ... } trap (E e) { ... }` | bounded async loop using declared attempts/backoff, `await delay(...)`, typed catch narrowing, and terminal rethrow/branch |
| `emit Event(...) on ch` | `ch.emit(Event)` through the bound channel instance (`on ch` selects it; omitted = default routing) |
| `test S binds M { verify ... }` (`scenario S refines m`) | `test("S", async () => { ... })` in `<Concept>.test.ts`, binding `M` and correlated to behavior `m` |
| `aspect Name { ... }` | higher-order function `function Name(target) { return wrapped; }` or middleware object when lifecycle state is owned |
| `advice around b(...)` | typed wrapper that receives behavior `b`, preserves its parameter/return Contract, and invokes it once |
| `proceed(...)` | `return target(...args)` (or `await target(...args)` for an async behavior) |

TypeScript has no portable compile-time `nameof`, structured stack API, or
runtime type enforcement. The diagnostic/stable-identity distinction and runtime
boundaries above are part of the deterministic projection, not optional cleanup.

## §7 Tests and Resources

### 7.1 Test Correlation

- Correlate tests to Concept Use/Test Cases (`test Name binds Module`) and mirror the Concept coordinate.
- Use the project's owned runner (`node:test`, Vitest, Jest, or equivalent)
  without allowing runner conventions to own production structure.
- Test positive, falsifiable postconditions, terminal Events/Facts, and runtime parsers with unknown/malformed payloads (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**: (1) **first choice:** integral execution with real components, real runtime/browser harness, and real persistence/containers; (2) **second choice:** deterministic contract-locked fakes / wire fixtures at cold boundaries ($D = 22.0$); (3) **last choice (only when no option exists):** mocks/stubs — never shape production boundaries for mocks.

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Concept-owned runtime asset | Mirrored expanded Concept coordinate when bundler/runtime ownership supports it. |
| Concept-owned test fixture | Mirrored Concept coordinate under `test/.../fixtures`. |
| Collaborator wire fixture owned by the test | Consuming Concept's fixture coordinate, preserving exact borrowed shape. |
| External configuration/schema | Configuration/schema owner's repository and semantic scope. |
| Database migration | Persistence owner's canonical migration tree. |
| Shared cross-Concept asset | Explicit shared owner established through a modular tradeoff; never an unowned `common/` folder. |

Resource symmetry follows ownership. Do not copy generated clients, public assets,
or external schemas merely to make directory trees look identical.

## §8 Migration and Mechanical Safety

- Do not perform big-bang module/package or CJS/ESM migrations.
- Preserve import specifiers, package exports, generated declaration paths,
  serialized property names, runtime schemas, route names, reflection strings,
  bundler aliases, and external consumers until a migration proves they can
  change.
- Use compatibility exports only for concrete shipped consumers; remove them
  through a bounded plan.
- Treat case-only path changes as atomic pointer migrations and verify on a
  case-sensitive filesystem/Linux CI.
- Verify `tsc --noEmit`, tests, runtime parsers, package/bundler resolution,
  framework discovery, generated declarations, and Concept ↔ TypeScript pointers.
- Preserve one sovereign home per identity; reachability comes from explicit
  imports/exports and pointers, not duplicated type declarations.

## §9 Evaluation Checklist

Before accepting TypeScript design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] The TypeScript module/package mirrors the Concept coordinate and casing.
- [ ] The same-named sovereign unit owns cohesive state and behavior.
- [ ] Atomic module-to-package promotion preserves one home and public imports.
- [ ] New Roles, modules, exports, brands, and public types passed a modular tradeoff.
- [ ] Borrowed contracts remain verbatim unless a material difference requires translation.
- [ ] No technical-layer folder fragments one Concept.
- [ ] No interface/DTO duplication, generic service/helper, barrel maze, or `Impl` reflex was introduced.
- [ ] Strict compile checks and runtime contract validation jointly enforce Contracts.
- [ ] Structural compatibility cannot mix owned semantic identities incorrectly.
- [ ] Decimal values do not rely on binary `number` where exactness is required.
- [ ] Framework hooks/components remain subordinate to the Concept Contract.
- [ ] Tests and owned resources mirror the Concept coordinate.
- [ ] Case-sensitive, ESM/CJS, bundler, and framework-discovery checks pass.

## §10 Ratified Promotion Decisions

The Architect ratified these TypeScript-specific refinements on 2026-09-19:

- **`TSG-D1` — Exact Concept identity:** owned Concept files, directories, and
  types preserve exact `PascalCase`; taxonomy and borrowed names remain verbatim.
- **`TSG-D2` — Primary mechanical unit:** use the lowest-distance earned ES
  module, class, readonly Fact, or Role; no dummy class.
- **`TSG-D3` — Role projection:** interface for object Roles, type alias for
  union/callable Roles, abstract class only for earned shared state/lifecycle.
- **`TSG-D4` — Fact projection:** readonly type plus validating factory;
  normalize mutable fields because readonly/freeze are shallow.
- **`TSG-D5` — Runtime Contract:** strict `tsc` plus one runtime parser at every
  untrusted boundary; downstream behavior consumes validated Facts.
- **`TSG-D6` — Semantic nominality:** use private-symbol brands/discriminants
  only for owned identities whose structural interchangeability violates an
  invariant; borrowed values remain unwrapped until admission.
- **`TSG-D7` — Supported baseline:** TypeScript 5.9+, strict settings, native
  ESM, and ES2022 semantics; constrained borrowed runtimes declare qualified
  mappings.
- **`TSG-D8` — Exact decimals:** general `Dec` uses a declared arbitrary-
  precision Decimal Contract parsed from strings; scaled integers require a
  bounded domain-owned scale Contract; binary `number` is not `Dec`.

These decisions are integrated into §§1–3. This section preserves the
ratification trace and does not duplicate the operative rules.

## §11 Provenance

This guideline is a fresh TypeScript projection derived from:

- the ratified Java and Python guideline molds;
- current FLUID, Methodology, Modular Concept, Verification, and Document canon;
- the `FLUID_Pseudocode-protocol.md §5` construct spine;
- official TypeScript Handbook
  [`Type Compatibility`](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
  and [`Everyday Types`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
  semantics.

There is no recovered legacy TypeScript specialty. The trap matrix and form
projection are derived from current canon and characteristic TypeScript/JavaScript
semantics. The TypeScript translation table remains authoritative here;
`FLUID_Pseudocode-protocol.md §5` provides the reference index and an
evidence-derived generic cross-language table without duplicating TypeScript syntax.
