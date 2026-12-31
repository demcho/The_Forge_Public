# Design Spine — Shared Host-Language Specialization Core

**Last_Synced:** 2026-12-28T00:00:00Z

> The single shared owner of the host-language guideline spine (ruling F1 = A,
> `INV-FRAG-005`). Each host guideline (`Java`, `Python`, `TypeScript`, `Kotlin`,
> `Rust`, `Cpp`) points here for the shared core and keeps its own `§1.2` baseline,
> `§2` path projection, `§3` form projection, `§4` drift practices, `§5` framework
> boundary, `§6` deterministic translation table, `§9` host checklist, and `§10`
> host decisions.

## §1 Authority and Boundary

Every host-language design guideline is a **Specialized Concept** (Scoped-Authoritative, `Dynamic_Knowledge_Repository-concept.md §1.1`, `INV-OWN-003/005`) — not a projection. It specializes:

- `FLUID-concept.md` for cohesion, Contracts, Fractal Menu choices, and modular tradeoffs;
- `Modular_Concept-concept.md` for Concepts, Roles, Facts, companion implementations, proof-substrate selection (§7); naming, placement, design, and bounded execution belong to `FLUID_SDLC-concept.md §4`;
- `FLUID_Pseudocode-protocol.md` for the substrate-neutral grammar and construct spine (the host translation table lives in the host guideline's `§6`).

It does not redefine those authorities. When a host guideline conflicts with a
current governing Concept or protocol, the governing source wins and that
guideline requires refinement.

### 1.1 Ownership Boundary

FLUID naming authority stops at the ownership boundary.

- Apply the host guideline to identities we own and intentionally forge; preserve borrowed host, library, legacy, generated, and shared-model vocabulary exactly when contract fidelity requires it.
- Prefer direct use of an authoritative shared contract over a cosmetic local wrapper, DTO, mapper, or conversion chain.
- Translate only when contracts materially differ, and localize that translation at the boundary that owns the difference.

The objective is Babel collapse: remove redundant translation, not foreign vocabulary that our system has promised to honor.

### 1.2 Host Extensions (in the host guideline)

Each host guideline keeps its own `§1.2` supported baseline/profile, its `§2` mechanical path projection, its `§3` form projection, its `§4` common drift practices, its `§5` framework-as-accidental-boundary rules, its `§6` deterministic translation table, its `§7` host test/resource specifics, its `§9` host checklist additions, and its `§10` ratified host decisions.

## §2 Twin Taxonomy and Companion Structure

Every sovereign FLUID Concept has aligned cognitive and mechanical substrates.
The roots remain physically separate; their relative semantic coordinate mirrors
exactly at the Concept segment.

```text
Cognitive:
<dkr>/concepts/<relativeScope>/<Concept>/<Concept>-concept.md
```

Each host guideline's `§2` supplies its mechanical, test, and resource path
projection; the cognitive root above is shared.

### 2.1 Exact Concept Identity (shared core)

- An owned Concept identity segment uses exact `PascalCase` for the mechanical file/package/directory segment and the sovereign type.
- Taxonomy, organization, and borrowed namespace segments retain their established spelling; a host guideline does not authorize a global casing migration.
- Case-only moves require case-sensitive verification because a case-insensitive workstation can hide failures that Linux CI will expose.

### 2.2 Colocation Means One Semantic Cell (shared core)

The same Concept coordinate gathers the mechanical matter that changes and must be
verified together:

- cognitive behavior and intent remain in `<Concept>-concept.md`;
- host behavior and state remain in the mirrored Concept cell (the host `§2` path projection);
- tests and owned fixtures remain in their mirrored roots;
- external configuration, migrations, and borrowed contracts remain with their physical owners and are linked rather than copied.

One Concept does not imply one document/file per incidental host symbol. Roles,
Facts, and mechanical parts remain owned by the Concept cell until a modular
tradeoff earns an independent Concept.

### 2.3 Embedded and Externalized Child Concepts (shared core)

An embedded part remains in its parent's Concept cell. A child receives a nested
mirrored coordinate only after it earns sovereign Concept identity and its own
companion document:

```text
Cognitive:
<relativeScope>/<Parent>/<Child>/<Child>-concept.md
```

Externalization is an ownership decision, not a file-count preference; the host
`§2` supplies the mechanical path for the child.

## §7 Tests and Resources (shared core)

### 7.1 Test Correlation

- Correlate host tests to Concept Test Cases (`test Name binds Module`) and mirror the Concept coordinate (host `§2` path projection).
- Test positive, falsifiable postconditions, state deltas, and terminal Events/Facts (`Verification = Execution + Assertions`, `Modular_Concept-concept.md §7`).
- Enforce the **Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`)**:
  1. **First choice:** Integral execution with real components, real owned collaborators, and real persistence/containers from the real entry point.
  2. **Second choice:** Deterministic contract-locked fakes / wire fixtures at cold or non-idempotent boundaries ($D = 22.0$).
  3. **Last choice (only when no option exists):** mocks / stubs — never shape production boundaries solely to make mocking easy, and report the proof level honestly via the Verdict Vocabulary (`PASS_LOGIC` vs. `PASS_ENVIRONMENT_VERIFIED`).

### 7.2 Resource Ownership

| Resource | Placement |
| :--- | :--- |
| Shared cross-Concept resource | Explicit shared owner established through a modular tradeoff; never an unowned `common/` folder. |

Resource symmetry follows ownership. Do not duplicate an external source merely to
make directory trees look identical. Host-specific resource rows live in the host
guideline `§7.2`.

## §8 Migration and Mechanical Safety (shared core)

- Do not perform big-bang module/package/casing migrations.
- Preserve host-visible names, serialized names, entry points, plugin/framework discovery, and external consumers until a migration proves they can change.
- Use aliases or compatibility re-exports only for concrete shipped consumers, persisted data, or framework constraints; remove them through a bounded plan.
- Treat case-only module/package changes as atomic pointer migrations; verify on a case-sensitive filesystem or Linux CI.
- Preserve one sovereign home per identity; reachability comes from pointers, not copies or symlinks.

Host-specific migration checks live in the host guideline `§8`.

## §9 Evaluation Checklist (shared core)

Before accepting a host design:

- [ ] The Concept companion contains runnable owned behavior and intent.
- [ ] The same-named sovereign unit owns cohesive state and behavior.
- [ ] New Roles, modules, and public symbols passed a modular tradeoff.
- [ ] Borrowed contracts remain verbatim unless a material difference requires translation.
- [ ] No technical-layer module fragments one Concept.
- [ ] Tests and owned resources mirror the Concept coordinate.

Host-specific checklist items live in the host guideline `§9`.

## §10 Ratified Promotion Decisions (shared note)

Each host guideline's `§10` preserves its host-specific ratification trace and does
not duplicate the operative rules; the shared spine keeps the same
"ratification trace and does not duplicate the operative rules" discipline.

## §11 Provenance (shared note)

This spine is the coalesced shared core of the six host guidelines per ruling
F1 = A (`202612280744-…` research §4.5; `INV-FRAG-002`, `INV-FRAG-005`). Per-host
provenance remains in each host guideline's `§11`; the `FLUID_Pseudocode-protocol.md §5`
construct spine provides the reference index and the per-host `§6` translation tables
remain authoritative in the host files.
