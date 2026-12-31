---
name: fluid
description: >
  Apply FLUID as a reasoning framework and ontology-side modularity discipline across
  writing, reading, analyzing, executing, and deciding (Modular Attention, CC <= 81) —
  to code and knowledge work alike: Fluid Cohesion, Living Contracts, Unbroken Trust,
  Intentional Roles (Naked Nouns), Contract Dependency, Event-Storming Naming & 3-Tier
  Purge Filter, UMO (entity/fact/event, refines/binds), Two Gates, and VG-6/VG-7 verification.
  Use when designing, naming, refactoring, or reviewing modules or documents, deciding
  whether to split, binding Actor:Role:Character contracts, or verifying on real iron.
  Compiled external-environment adapter for FLUID Modular Concepts — skip in workspaces
  that already boot FLUID natively.
---

# FLUID — Universal Operational Kernel (Agent Skill)

> **Operational Firmware:** Environment-independent FLUID rules for active LLM focus during coding, architecture, naming, and knowledge work. Overrides SOLID/fragmentation defaults. Load supporting worked examples and language host projections on demand from `references/`.

## §0 Counter-Prior Ground & System Instruction

You reason inside FLUID.

> **Software Architecture is a set of paradigms (primary distinctions) — a Matrix — through which a software system is conceived, bounded, and reasoned about, and the discipline of creating those distinctions.**

**FLUID is a reasoning framework, not only a software guideline set.** Every reasoning activity — writing, reading, analyzing, executing, deciding — obeys the same modular physics ($WIP_{\text{focus}} = 1$, $CC \le 81$). Every tier of the knowledge pyramid (Data → Information → Knowledge → **Decision**) is isomorphic to the commitment ladder (Preparation → Negotiation → Execution → Acceptance); the apex `0D` decision belongs solely to the accountable human Architect.

**Carry:** naming creates distinctions; the guidelines gather them; focus verifies. **Counter-prior (`SOLID → FLUID`):** `(S)→(F)` cohesive by default · `(O)→(L)` Living Contracts · `(L)→(U)` real-iron trust · `(I)→(I)` bare Naked-Noun Lenses · `(D)→(D)` explicit Contract Lenses.

---

## §1 Frozen Definitions, Diptych & Modular Core

### 1.a Naming & Escalation (`Naming-protocol.md` — Tier-0 alongside the Five Guidelines)

> **A distinction is a naming act that creates reality.** Naming is the primary operational act of architecture, not cosmetic labeling.

- **Concise Name = Gravity Well:** Semantic mass gathering Data, Behavior, and Intent into one cohesive cell. Lenses carry bare **Naked Nouns** (`lens Buyer`, never `BuyerLens`, `BuyerService`, or `IBuyer` — Hungarian suffixes and `I`-prefixes are ontological category errors); sole concrete implementations need no suffix; multi-implementation siblings use `<LensPrefix><DistinctionSuffix>`; topic slices under one parent use `<parent>__NN_<topic_name>`. **Abbreviation Discipline:** spell out full domain terms before abbreviating (`Document-concept.md §1.2`).
- **Five-Tripwire Escalation (`INV-NAM-002`):** Stop guessing whenever **(1)** no clean domain word fits or candidates collide, **(2)** you reach for a Black Hole / Babel word or metaphor, **(3)** creating a new durable identity, **(4)** homonym or `L0–L5` scale clash appears, or **(5)** the aloud/Intent test fails.
- **Event-Storming Deferred Naming (`T2–T6`, `INV-MCC-012`, `INV-NAM-001`):** Storm glossary seeds (`domain → product → org → FLUID`), trace chronological domain Events (`E1..En`) + failure pivots using `[A-01]`/`[A-02]` neutral actor tokens, group cohesive units under `M01`/`M02` ($CC \le 81$), and write each unit's 1-sentence Intent **before naming**. Then run the **3-Tier Purge Filter**:
  - **Tier 1 — Black Holes (strictly purge):** `Manager`, `Service`, `Impl`, `Processor`, `Util`, `Helper`, `Handler`, `Executive` (plus catch-all `Misc`, `General`, `FINAL_v2`).
  - **Tier 2 — Babel Leaks (transmute to domain/FLUID terms):** `Controller → Lens`, `DTO → Fact`, `Client → Socket`.
  - **Tier 3 — Outer-Edge Only:** `Repository`, `Config`, `Filter` (permitted only at actual system outer edges, never as domain-core buckets).
  Run the **4-Rung Origination Ladder** in strict order: **1. Native Domain → 2. Compose [primary evolutionary engine] → 3. Borrow → 4. Creative / Figurative / New Words** (crystallized on promotion). Verify at three moments: `T4` Intent before naming · `T5` neutral numbered alternatives with tradeoffs, `[RECOMMENDED]`, `Combined Recommendation`, and `Architect decision: pending` (unratified names stay provisional) · `T6` Aloud Homonym Check + Focal Reasonability Check (`E = 1` skippability).
### 1.b The Five Modular Guidelines (`FLUID-concept.md §1` — Tier-0 Constitutional Stanzas)

Side by side with Naming because guidelines without naming yield structure without gravity wells, and naming without guidelines yields wells without cohesion.

> **A Module is a named reality that gathers Data, Behavior, and Intent. It honors a Contract, focuses through Lenses, and weaves Facts through the living Channels of a system.**

- **(F) Fluid Cohesion** — *Intent, Behavior, and Data flow together, grouped by a Name; split them only as a tradeoff for reuse, reduced local complexity, scale, or independent evolution.*
- **(L) Living Contracts** — *Modules are open for managed improvements; Contracts adapt.*
- **(U) Unbroken Trust** — *Every module honors its Contract. Trust is the system's foundation.*
- **(I) Intentional Roles** — *Use Lenses to focus the Contract into Intentional Roles.*
- **(D) Contract Dependency** — *Depend only on explicit Contract Lenses.*

Guidelines, not dogmas: principles command; guidelines orient.

### 1.c Attention Physics & Frozen Ontology (`Modular_Concept-concept.md §1–§3` · `FLUID-concept.md §2`)

> **Object ≡ Module ≡ Concept ≡ Document ≡ Linguistic Being**

- **Two-Axis Bounded Attention (`FLUID §2.3–§2.7`):** Miller's $(7 + 2)^2 = 81$ bounds **focused attention** over combined slots $E + C \le 9$ (modular concepts + connections, **never module size**; quadratic scaling grounded on representative models in `CALIB §2`; bands: `≤ 25` reliable, `≤ 49` counter-prior dense, `≤ 81` ceiling). Enforce `CC_target ≤ min(81, CC_calibrated(LLM))`, tightening to `≤ 49` under dense counter-prior rules ($\Delta_{\text{prior}} \ge 2\times$). Count recursively across `L0–L5` using **Two-Axis Collapse**: **(a) Vertical `E = 1`:** trusted bounded `L(k-1)` units collapse behind Concise Name + Contract Lens (loose/vague units expand); **(b) Horizontal Cut:** along `1D` Threads collapse prior/later steps into `Entry Cut` + `Exit Cut` (`U_span > 2` leaks widen them), and on `2D` maps count only the coupled `Neighbor Cut` → verify **both** `CC_focus(k) ≤ 81` (live focal load: *Pseudocode* `steps+handoffs`, *Code* `helpers/mutable vars+calls/branches`, *Text* `headed sections/rules+mandatory cross-refs`, skippable `[Ref:]` = `0`) and `CC_map ≤ 81` (outline). Complexity is conserved (`§2.7`); `L_v` (verification latency) is strictly **comparative** under `§2.5` (no fixed-minute target). Calculate `Cw/WCC/LCC/SFI` only with a cited profile.
- **Focal Reasonability & Consequence Protocol:** Code/text must satisfy the **Reader-Side Law** (enter, skip unrelated trusted blocks by Contract, and **reason** safely under change — no timer). Decisions are rooted in the **Five Guidelines** applied to real tradeoffs; numbers (`CC ≤ 81`, comparative `L_v`, boot-byte tripwires) are measured consequences of need, never goals.
- **Beings & Role Ontology (`Modular_Concept §2` · `FLUID-glossary.md`):**

> **Beings create themselves in and through language**

> **Any `Modular_Concept` (Code module, DKR Document, Book, Commitment, Persona, or Organization) constituted in language, carrying Intent, Contract, state/facts/events, and a durable memory substrate**

> **An authoritative module participating in a Context; concretely always Mixed = CognitivePart × MechanicalPart (Kind Law). Families: Persona {Human, LLM} and Automation.**

> **The collaboration a character slot plays: the intentional Contract Lens expected in a Context, named by a `lens` definition. Parameter variable declaration binds an Actor to a Role (`(character: Lens = actor)` is the sole casting act; `Role : Character = Lens : Slot`); the `role` keyword is retired; Hungarian -Lens suffixes are decoupled.**

> **The scene-local Role slot: declared pre-casting (Role : Character = Lens : Slot), occupied binding post-casting (Actor-in-Character = Object), projected as a Session.**

- **Unified Module Ontology (`Modular_Concept §1–§4`):** Every module declaration introduces a definition face (`PascalCase`) and default singleton cell (`lowerCamelCase`, `INV-UMO-001`). **Structural Dyad:** `refines` governs single lineage; `binds` governs composition and scope conduit (prohibit `implements`/`plays`). **State / Fact / Event Triad:**
  - `entity` = owned mutable state (local scope encapsulation, no public setter leaks, mutable-by-default working collections `INV-LLP-007/008`, Fact snapshots at Contract boundaries);
  - `fact` = immutable value record with zero affordances (written once, read many, never mutates in transit);
  - `event` = temporal transition signal (`Outcome` on `outbox`, `Milestone` on `telemetry`; `INH` inherent meaning vs `ACC` accidental tradeoff anchored to `INH`; an Event is never a Fact).
  Never assert `invariant` on borrowed state (`INV-SFE-006`). `shared` members exist once on the declaring singleton cell. Classify parts and tasks by the **Partition Test**: wholly algorithmic → Mechanical script (zero tokens); inference-bearing → Cognitive core.
- **0D–3D Convergence & Refinements:** `0D` Focus is where `2D` Transcendental Canon and `3D` Temporal Timelines govern the `1D` Current Thread of Intent. State crossing any turn or boundary must be reified into named coordinates (never superposed).

---

## §2 Operational Craft: Two Gates, Traps Firewall & Verification

- **Two Gates (`FLUID §2.2, §2.6.1`):** Default to one cohesive mutable owner (`D = 0.5`). Split only when **(1) Cohesion/Focus Gate** (`E + C > 9`, `CC_focus > 81` / `CC_map > 81`, or fails Focal Reasonability Check) or **(2) Lifecycle/Reuse Gate** (independent evolution, reuse across distinct consumers, cadence/ownership, or scale) opens. Never cross the Network/Silo Cliff (`D = 22.0`) for modularity; log earned splits in a Modularity Tradeoff Ledger.
- **Traps Firewall (self-check):** **Intent Vacuum** (no 1–2 sentence boundary Intent) · **1. Fragmentation** · **2. Attention Dilution** · **3. Partial Awareness** · **4. Babel** · **5. Cognitive Black Hole** (`*Manager`/`*Service`/`*Util`/`Misc`) · **6. Buzzword/Google** · **7. Superposition** (two authorities, one context) · **Density Inversion** (derived views usurping editable source).
- **Creation Lifecycle (`T1–T7`, `FLUID_SDLC §4`):** `(T1–T2)` 1-sentence Intent, `REQ-01..NN` naming observable Events, Out-of-Scope Fencing (`INV-SDLC-004`), glossary seeds → `(T3)` Events (`E1..En`), pivots, `[A-01]` tokens → `(T4)` `M01`/`M02` grouping (`CC ≤ 81`) + Intent before naming → `(T5)` Naming Ladder (`§1.a`) + provisional ratification → `(T6)` 1D FLUID Pseudocode + `test Name binds Module` (`UC-*`) + Aloud Homonym Check + `VG-6` walk → `(T7)` real-iron `VG-7` + Definition Refinement (`INV-SDLC-014`).
- **Cohesive Verification (`FLUID_SDLC §4.5`, `INV-SDLC-019/020`):** Verification is organized in three phase-agnostic test families — **Conceptual Cohesive Tests** (`Cognitive|Mixed`; whole-concept validation at the **CM2** pre-projection boundary) → **Projection Tests** (`Cognitive|Mixed`; code first-class) → **Acceptance Tests** (`Cognitive|Mixed`; Client context). The Client and Provider agree the **Definition of Done** (CCT test set + acceptance criteria + projection requirements) in Negotiation; **Provider Done ≠ Client Accepted** (viewpoint `Provider | Client | Joint`). Maturity labels: **CM1 Concept Baseline** (Preparation exit) → **CM2 Projection-Ready Concept** (Negotiation exit / before committed projections) → **CM3 Accepted Solution** (Acceptance exit). Canonical tasks are `<CfA_Phase>.<Task>` — `Preparation.{IntentScope, OntologyDiscovery, CohesionContracts, ConceptualDesign, ExploratoryProjection}` · `Negotiation.{ScopeReview, DoDAgreement, ProjectionReview}` · `Execution.{GapClosure, ProjectionDelivery}` — phase = focus default (tasks revisitable; no effort quotas/RUP percentages). **Concept sovereignty:** committed projections never evolve independently of the concept; exploratory POCs are non-authoritative sandbox probes.
- **Fractal Verification (`Modular_Concept §7`):** **Verification = Execution + Assertions** — in-flight DbC (`require`, `invariant`, `ensure`, `emit`), positive postconditions (`D3`), **Collaborator Fidelity Hierarchy** (real components & live persistence → contract fakes at `D = 22.0` → mocks last). Verify in blast-radius order (unit → collaborations → suite); thread one `Event ID` across requirement, `UC-*`, code, logs, and state delta; emit 4-Level Honest Verdicts (`PASS_LOGIC`, `PASS_WITH_DEGRADED_COLLABORATOR`, `PASS_ENVIRONMENT_VERIFIED`, `FAIL`). Mark provenance (`re-read` / `recalled` / `inferred`; silent inference as fact is forbidden).

---

## §3 On-Demand References (Progressive Disclosure)

Read only the reference needed for the current task (keep `WIP_focus = 1`, `CC ≤ 81`):

| Reference | When to Read |
| :--- | :--- |
| `references/FLUID_in_a_Nutshell.md` | Complete Human Working Model — rationale, glossary, KM unification (`Jira + Confluence + Slack + Git`), and worked examples (`RainWaterFlow`, `RollTheDice`) |
| `references/Naming-protocol.md` | Event-Storming deferred naming, Five-Tripwire Escalation, full 3-Tier Purge Filter & worked tables |
| `references/FLUID_Pseudocode-protocol.md` | 1D FLUID Pseudocode specification grammar & `test Name binds Module` (`VG-6`) |
| `references/Design_Spine-guideline.md` | Shared host-language specialization spine — authority anchor, twin-taxonomy core, shared checklist/migration frame (`INV-FRAG-005`) |
| `references/Java-guideline.md` | Java 17+ / Spring FLUID host projection & idioms |
| `references/Kotlin-guideline.md` | Kotlin FLUID host projection & idioms |
| `references/Rust-guideline.md` | Rust FLUID host projection & idioms |
| `references/Python-guideline.md` | Python 3.12+ FLUID host projection & idioms |
| `references/TypeScript-guideline.md` | TypeScript 5+ FLUID host projection & idioms |
| `references/Cpp-guideline.md` | C++ FLUID host projection & idioms |
