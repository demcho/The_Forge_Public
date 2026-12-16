# Naming Protocol — Event-Storming Distinction Naming & Escalation {#naming-protocol}
**Last_Synced:** 2026-12-08T08:45:00Z
> Owns the operational Naming & Escalation Protocol for modular abstractions (`Module`, `Concept`, `Behavior`, `Lens`, `Event`, `Fact`): the **Five-Tripwire Escalation**, **Event-Storming Deferred Naming Pipeline (`T2–T6`)**, **3-Tier Purge Filter**, **4-Rung Origination Ladder (`Native → Compose → Borrow → Creative / Figurative / New`)**, and **Homonym Check Verification**. Delegates static vocabulary definitions to `FLUID-glossary.md`, formal pseudocode EBNF to `FLUID_Pseudocode-protocol.md`, and DKR file/ID grammar to `Document-concept.md §1`.

### Complete Awareness Map
- **Governing Concepts (Parents):**
  - `FLUID-concept.md` — Constitutional guidelines, Lens Purity, Impl Naming, and `E = 1` Fractal Accounting.
  - `../Modular_Concept/Modular_Concept-concept.md` — Intent-as-Action Law (`§1.2`), Unified Module Ontology (`§1–§4`), and Cognitive Traps (`§8.6`).
  - `../Methodology/FLUID_SDLC-concept.md` — `T1–T7` FLUID SDLC lifecycle owner (`§4`); its `T5` Deferred Naming gate (`§4.2`) operationalizes this protocol.
- **Sibling Protocols & Vocabulary:**
  - `FLUID_Pseudocode-protocol.md` — Formal syntax for `lens`, `entity`, `fact`, `event`, `behavior`, and `Homonym Check` (`§2.2`).
  - `../FLUID-glossary.md` — Canonical `Concise Name`, `Gravity Well`, `Cognitive Black Hole`, and `INV-NAM` family registry.
  - `../Modular_Concept/Document/Document-concept.md` — Document suffix lenses, Designation Grammar (`§1`), and Abbreviation Discipline (`§1.2`).

**Authority:** Promoted from Research `202612080829-Naming_and_Reasoning_Alignment-research` (`INV-NAM-001`, `INV-NAM-002`, `FIND-CAT-001`; ratified 2026-12-08).

---

## §1 Intent

Make every domain distinction explicit in shared language (`Beings create themselves in and through language`) by preventing premature **Gravity-Well Bias** (`INV-MCC-012`), purging statistical infrastructure bloat, and giving both humans and LLMs a clear escalation path whenever a Concise Name is not immediately obvious.

---

## §2 Five-Tripwire Escalation (`INV-NAM-002`)

**Suspend intuitive naming immediately and run `§3–§4` whenever ANY tripwire fires:**
1. **Non-obvious / Collision:** No clean domain noun/verb emerges within seconds, or `2+` candidate names compete for the same boundary.
2. **Black-Hole / Babel Reflex:** Statistical fluency reaches for a Tier-1 Black Hole (`*Manager`, `*Service`, `*Impl`, `*Processor`, `*Util`, `*Helper`, `*Handler`, `*Executive`), a Tier-2 platform leak (`*Controller`, `*DTO`, `*Client`), or a decorative metaphor (`Oracle`, `Wizard`).
3. **New Durable Identity:** Creating any new `Module`, `Concept`, `Lens`, `File`, or `Package` (every proposed durable name stays **provisional until Architect ratification**).
4. **Homonym or Scale Clash:** One word carries two meanings across neighboring contexts, or the candidate belongs to the wrong zoom level (`L0–L5` **Trap of Absolute Scale** — e.g., gear verb for an ecosystem, or department noun for a leaf action).
5. **Failed Aloud / Intent Check:** Reading the interactions aloud sounds unnatural, or a 1-sentence Intent cannot cleanly evict what does *not* belong (`Modular_Concept-concept.md §1.2`).

---

## §3 Event-Storming Deferred Naming Pipeline (`T2–T5`, `INV-NAM-001`)

Never name before grouping behavior and declaring Intent. Trace the flow in strict order:

1. **`T2` Linguistic Gate (Glossary Storming):** Ingest the glossary stack (`domain → product → organization → FLUID`) and capture native domain words before inventing abstractions.
2. **`T3–T4` Trace Intent & Group Behavior with Neutral Tokens (`[A-01]`, `M01`, `M02`):**
   - Storm atomic chronological domain Events (`E1..En`) and compensating failure pivots using **temporary neutral actor tokens (`[A-01]`, `[A-02]`)**.
   - Group events, state, and behaviors sharing intent, invariants, and rollback surface into candidate modules with **temporary neutral module tokens (`M01`, `M02`)** ($CC \le 81$), and write each unit's **1-sentence explicit Intent** (the eviction filter) *before* naming.
3. **`T5` Source Detection & 3-Tier Purge Filter:**
   - **Tier 1 — Fatal Black Holes (Purge immediately):** `Manager`, `Service`, `Impl`, `Processor`, `Util`, `Helper`, `Handler`, `Executive`.
   - **Tier 2 — Babel Tax / Platform Leaks (Transmute):** `Controller` $\to$ `Lens`, `DTO` $\to$ `Fact`, `Client` $\to$ `Socket`.
   - **Tier 3 — Outer-Boundary Anchors (Outer edge only):** `Repository`, `Config`, `Filter`.
4. **`T5` 4-Rung Name Origination Ladder (`INV-NAM-001` — Extraction & Language Evolution):**
   Once `M01`, `M02` and their 1-sentence Intent are fixed, originate the **Concise Name** (*Noun* for Module/Concept/Lens, *Verb* for Behavior) in strict priority:
   1. **Rung 1 — Native Domain:** Extract the exact word already used in the domain glossary stack.
   2. **Rung 2 — Compose (Primary Evolutionary Engine):** Combine existing domain words (`SalesOrder`, `StockReservation`, `ResearchFirewall`) and compose compositions. **Resolves the majority of non-obvious cases**, keeps semantic gravity inside the domain, preserves subtle distinctions across time, and naturally evolves the living language until new terms emerge.
   3. **Rung 3 — Borrow:** When Rungs 1–2 cannot distinguish the boundary cleanly, borrow a proven real-world noun from an adjacent domain (`Treasury`, `Admission`, `Logistics`).
   4. **Rung 4 — Creative / Figurative / New Words:** When Rungs 1–3 cannot name a genuinely novel distinction, coin a creative, figurative, or brand-new word — licensed as a figurative hook during exploration and crystallized into plain canonical terminology on promotion (`Vocabulary Phase Policy`).
5. **Scale, Lens Purity & Topic-Slice Discipline:**
   - Match semantic grain to the fractal level (`L0–L5`, `11-Vol_7-Modeling_Protocol.md:281-292`).
   - Lenses carry bare Concise Names (`lens Buyer`, never `BuyerLens`); sole concrete implementations need no suffix; multi-implementation siblings use `<LensPrefix><DistinctionSuffix>` (`FLUID-concept.md §1`).
   - Enumerated topic slices under one parent use `<parent>__NN_<topic_name>` (lowercase `snake_case`, `#NN` in human headings only).
   - **Abbreviation Discipline:** Spell out full domain terms before abbreviating (`Document-concept.md §1.2`).

---

## §4 Three Verification Moments & Ratification (`T4–T6`)

1. **Pre-Naming Gate (`T4` before `T5`):** Verify that each unit has a clear 1-sentence Intent and bounded cohesion (`CC ≤ 81`) *before* testing any name candidate.
2. **Provisional Alternatives Gate (`T5`):** Present numbered name & placement alternatives in neutral framing with FLUID tradeoff reasons, `[RECOMMENDED]` tag, `Combined Recommendation`, and **`Architect decision: pending`**. Every unratified name is provisional.
3. **Synthesis & Acoustic Proof (`T6`):** Walk the 1D behaviors and interactions aloud as a business dialogue between the named actors (**Homonym Check**, `FLUID_Pseudocode-protocol.md §2.2`), verify that the Concise Name + Contract Lens collapse cleanly to `E = 1` under the **Focal Reasonability Check** (`CC_focus ≤ 81`, Reader-Side Law skippability, `FLUID-concept.md §2.4.2`), and confirm comments state only non-obvious domain *Why* (zero restatement of signatures).
