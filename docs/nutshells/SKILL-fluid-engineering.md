---
name: fluid
description: >
  Apply FLUID modular cohesion — the ontology-side alternative to SOLID — to bound
  local complexity (CC <= 81), enable modular attention, and verify for the human
  first. Use when designing or reviewing modules, naming concepts, deciding whether
  to split code, managing an agentic session's context/memory, or judging whether an
  architecture is verifiable.
---

# FLUID in a Nutshell

**From defensive fragmentation to generative modular cohesion.**

*A self-contained, pragmatic primer and working model for an engineer — human or model. The key guidelines are stated up front as* **axioms**, *then applied with the instruments, gates, attention/recall disciplines, and real code. The* ***why****, the full proofs, and the deeper ontology live in the* **references**: *this document is the complete working model, not the full historical argument.*

> **Intent (self-contained working model).** Give a practitioner or agentic session the **complete working model** of FLUID — the five guidelines, the core vocabulary, the instruments (`D`, `CC`, `Lᵥ`), the Two Gates, modular attention, memory recall, the `CDLC` verification lifecycle, and worked code examples — in a single self-contained concept.
> **Audience:** engineers and agentic sessions who will apply FLUID directly to software architecture and code. *(For the general-audience, zero-code edition focused on human Knowledge Management, Document Editing, Project/SDLC Governance across `Jira + Confluence + Slack + Git Code`, and AI Collaboration, see `FLUID_KM-nutshell-concept.md`.)*
> **Depth:** self-contained primer — all foundational distinctions and operational rules are defined in-place so the document works when external references are unreachable.
> **Portability & Non-goals:** copy `FLUID-nutshell-concept.md` into any environment — a repo, a colleague's checkout, or an agent workspace — and it stands alone without the Forge loader, DKR hydration, or book assembler. When the FLUID canon is reachable, the *"Deeper reading"* pointers route to the full proofs (`01-FLUID_Manifesto.md`, `Appendix A`, the papers, and `FLUID-concept.md`); `scripts/project_nutshell_appendix.py` compiles this single owner into standalone `md`, `html`, `epub`, `pdf`, and `SKILL.md` deliverables.

---

## 0. The Fundamentals

*(Given here as axioms — the constitutional wording. Deepen them in the references; apply them everywhere below.)*

> **A module is a named reality that gathers Data, Behavior, and Intent, honors a Contract, focuses through Lenses, and weaves Facts through the living Channels of a system.**

Software is a living language, not masonry: treated as rigid bricks, it shatters under evolving realities. The five guidelines — remember them as **F L U I D**:

- **(F) Fluid Cohesion** — *Intent, Behavior, and Data flow together, grouped by a Name; split them only as a tradeoff for reuse, reduced local complexity, scale, or independent evolution.*
- **(L) Living Contracts** — *Modules are open for managed improvements; Contracts adapt.*
- **(U) Unbroken Trust** — *Every module honors its Contract. Trust is the system's foundation.*
- **(I) Intentional Roles** — *Use Lenses to focus the Contract into Intentional Roles.*
- **(D) Contract Dependency** — *Depend only on explicit Contract Lenses.*

**The word is the memory.** Cohesion keeps the cell whole; Living contracts let it grow; Unbroken trust is the foundation; Intentional roles focus it; Depend only on the Contract. Say the word **FLUID**, and the order comes with it.

**The bridge from what you already know — SOLID → FLUID:**

| SOLID (defensive · split by default) | FLUID (generative · cohesion by default) |
| :--- | :--- |
| (S) Single Responsibility | (F) Fluid Cohesion |
| (O) Open/Closed | (L) Living Contracts |
| (L) Liskov Substitution | (U) Unbroken Trust |
| (I) Interface Segregation | (I) Intentional Roles |
| (D) Dependency Inversion | (D) Contract Dependency |

> **Deeper reading:** the verbatim stanzas and their defense — `FLUID-concept.md §1`; the FLUID Manifesto, *The FLUID Guidelines for Modularity*.

---

## 1. The diagnosis: verification is now the bottleneck

Two crises frame the shift.

- **First Crisis (1968, Garmisch):** a battle against *scarcity* — humans couldn't write code fast enough. Answered by *Separation of Concerns*, which over fifty years drifted into dogmatic micro-fragmentation: SRP named cohesion but gave it no gate; SOLID codified the declaration; Microservices distributed the drift across network boundaries.
- **Second Crisis (2026):** in the era of AI code generation, *writing* is nearly free; *reading, contextualizing, and verifying* code across scattered files is the economic bottleneck. When logic is shattered across fifteen classes, neither human focal attention nor an LLM's attention matrix can hold the whole scene — context collapses into the **Partial Awareness Trap**.

> **The inversion.** SOLID taught us to split by default, blind to the fact that breaking a cohesive module is often far worse than keeping it whole. FLUID keeps cohesive context together so verification is immediate, cellular, and clear. We optimize for the **speed of proof, not the speed of typing**.

> **Deeper reading:** the FLUID Manifesto, *The Two Crises*; `Appendix M — The Second Software Crisis`.

---

## 2. The cure: modular cohesion & the cognitive traps firewall

Good software reads as a sovereign, syntax-sparse **Dialogue of Intent**: Data (owned state and immutable handshakes), Behavior (the Thread of Intent), and Intent (invariants plus emitted traces) united in a single cell, framework ceremony dissolving into plain domain speech. *(The five guidelines are stated in §0.)*

The guidelines are **orientations, not stone**. Principles command; guidelines orient. Architecture is the discipline of *reasoned tradeoffs* between the twin traps:
- **The Intent Vacuum (upstream root):** when a module or document omits a declared **Intent** at its boundary, membership has no test — enabling the **Seven Cognitive Traps** (*Fragmentation → Attention Dilution → Partial Awareness → Babel → Cognitive Black Hole → Google Trap → Superposition*).
- **Blind splitting** (reflexive micro-classes, `*Service`, `*Manager`, `*Util`, `*Helper`) → Fragmentation, Babel, and the Cognitive Black Hole.
- **Blind cohesion** (the God Class / **Modility**) → fails the 15-Minute Understandability Test; split only when licensed by the Two Gates (§5).

> **Deeper reading:** the FLUID Manifesto, *The Anatomy of a FLUID Module* (the `fluid` pseudocode); `Vol_1 — Cohesion Dialogues`.

---

## 3. Terms (self-contained glossary)

These are used throughout; each is defined here so this document stands alone.

- **Module ≡ Concept** — the sovereign, encapsulated domain being (e.g. `Account`, a `SalesOrder`, or a cohesive specification): Data + Behavior + Intent in shared local scope, behind a Contract. The words are interchangeable — *Concept* is the knowledge habit, *Module* the engineering habit — and name the same fractal unit (`Module ≡ Concept ≡ Modular_Concept`).
- **Contract** — the explicit, stable surface a module exposes and honors. Other modules depend on the Contract, never the internals.
- **Lens** — a *focused view* of a Contract for one intentional role. Where a Contract is the whole surface, a Lens is a projection: `Account` is an entity in `Vault` and a *lens* in `Checkout`. (A Lens is to an interface what a role is to a noun — it names *how* a module participates in one scene, not a new object. It is declared with the `lens` keyword: the `role` keyword is retired and `-Lens`/`-Service` suffixes are forbidden — the Naked Noun *is* the Lens.)
- **Fact** — an immutable handshake value passed between modules (a record, a DTO-free map). It is written once and read many; it never mutates in transit.
- **Channel** — the medium that bridges distance: the "wiring" through which Facts flow between modules (a call, a queue, a DB, a network). Inside one module there is no Channel (`D ≤ 0.5`); a Channel appears only once you cross a boundary, and its distance `D` is what makes crossing expensive.
- **Event** — a signal that awakens a reaction downstream.
- **Thread of Intent** — the behavior that carries a single coherent purpose end-to-end.
- **Modility** — the anti-pattern: an unstructured, un-encapsulated dumping ground with no domain gravity, leaking state. The opposite of a Cohesive Module (the "God Class").

---

## 4. The instruments

Three instruments make the guidelines measurable. Each is stated here as an *operation*, not a slogan.

### 4.1 Modular Distance Cost (`D`) — the price of a boundary

Every architectural choice carries a distance cost that prices **both** physical latency **and** cognitive boundary-crossing. The two are different currencies; the table lists them separately.

| Level | Construct | `D` | Physical latency (*proxy*) | Cognitive cost |
| :---: | :--- | :---: | :--- | :--- |
| 0–1 | Statement / Named Block | **0.1–0.3** | ~0.5–1 ns (register/L1) | trivial |
| 2 | **Cohesive Method** (shares its module's state) | **0.5** | ~5 ns | low |
| 3 | Stateless Helper / parameter tunneling | **1.0** | ~10 ns | **Stack Babel threshold** |
| 4 | **FLUID Concept** (in-memory stateful module) | **1.5** | ~100 ns | one bounded scene |
| 5 | Package / Framework boundary | **3.0** | ~1 µs | declaration crossing |
| 6 | Persistence hop | **5.0** | ~10 µs–1 ms | — |
| 7 | Remote network hop | **22.0** | ~0.5–50 ms | **Network Cliff** |

> **The Universal Rule of Distance:** *Maximize local coupling; minimize distant coupling.* Coupling is not the enemy — **distance prices coupling**. Inside the module (`D = 0.1–0.5`) coupling is nearly free: it's the cost of thinking together in one place. **Never cross the Network Cliff for code modularity** — use the network only for organizational sovereignty or physical scale. (The ~5,000,000× ratio between a local method and a worst-case network call is the physical teeth behind `D = 22`.)

> **Deeper reading:** the FLUID Manifesto, *Modular Distance Cost & The Tradeoff of Splitting*; `Appendix A — The Physics of Complexity`.

### 4.2 Cognitive Complexity (`CC`) — the focal-memory gate

`CC` measures the active **E**lements and **C**ollaborations a mind (or an LLM) must hold simultaneously to verify a unit.

**Counting protocol (operational).**
- **E (Elements):** every distinct thing you must hold active to understand or verify the unit — parameters, owned fields, local variables, invariants, control points.
- **C (Collaborations):** every interaction you must check *together* — parameter constraints, state↔behavior couplings, caller↔contract obligations, memo-key soundness.

**The score.** `CC = (E + C)²`. The square encodes that interactions are super-linear (the `2EC` cross-term a plain sum hides); for the *gate*, the operative number is the linear part — keep **`E + C`** under the ceiling.

**The ceiling & bands (given — apply them, don't re-litigate them).** A well-formed FLUID scene is a *chunked* reality, not a pile of raw items, so the human verification ceiling is **`E + C ≤ 9` ⟹ `CC ≤ 81`** (Miller 1956's 7±2 counted *chunks*; Cowan 2001's 4±1 is the raw-item floor — 81 is the outer perimeter of reliable reasoning). Operational bands: **`CC ≤ 25`** (`E + C ≤ 5`, reliable zone) · **`CC ≤ 49`** (`E + C ≤ 7`, counter-prior dense) · **`CC ≤ 81`** (`E + C ≤ 9`, human perimeter). In joint human-AI work, **the human is the lower bound**: **`CC_target ≤ min(81, CC_calibrated(LLM))`** — the model's higher ceiling never raises the human's 81.

**Why `CC_calibrated(LLM)` is orthogonal to public intelligence indexes (`K · P · R` Triad & Ghost-to-Shell Mapping).** Public leaderboards (`AAII`) mostly measure **Declarative Knowledge (`K`, facts/trivia)** and **Domain Pattern Templates (`P`, pre-trained MoE expert idioms at `Δ_prior = 1.0`)** — both of which a deterministic repository (RAG/RAC + canonical templates) supplies externally. What retrieval cannot supply is **Structural Reasoning (`R`)**: holding coupled `E + C` elements under counter-prior domain rules (`Δ_prior ∈ [2.0, 4.6]`) without state superposition. In FLUID's ontology, reasoning structure lives in the **Ghost (the Language Construct)** and routes the **Shell's (the LLM's)** hardware within its `CC_calibrated` ceiling: a **Concise Domain Name** routes MoE experts into coherent domain sub-circuits; **(F) Fluid Cohesion & (I)/(D) Lenses** bound active `K/V` attention keys within `CC ≤ 81`; and **named `step` blocks + emitted `Trace` (`C@t_k`)** reify intermediate state into tokens, resetting the model's fixed layer-depth budget every step.

> **Deeper reading:** `FLUID-concept.md §1.5, §2.4.1`; the FLUID Manifesto, *The Two Crises*; `Appendix A §4.4`; `Vol_2 — Physics Dialogues`.

### 4.3 Verification Latency (`Lᵥ`)

The total time and cognitive friction to prove a change preserves every contract and invariant. It is the metric that matters. We benchmark the speed of proof.

> **Deeper reading:** `Empirical_Evaluation_of_CC-paper` (`[F-CALIB]`); `Modular_Attention-paper` (`[F-MOD-ATTN]`).

---

## 5. The Two Gates (linked to the ladder)

Before extracting a Concept or splitting a boundary, verify both gates. The gates are the *only* licenses to raise `D`.

1. **Cohesion Gate** — has the mass exceeded focal limits? Can it no longer be held as one coherent unit? Operationally: has local `CC` breached the ceiling (`E + C > 9`)? *Breach ⟹ you must stay under `D ≤ 1.5`; do not let a Concept fatten past one bounded scene.*
2. **Reuse Gate** — does the capability demand **independent evolution or scale** (independent deployment, its own lifecycle, multi-team ownership)? *Breach ⟹ the only license to cross to `D ≥ 3` (package/framework), and never to the Network Cliff unless physical scale truly requires it.*

**Neither breached ⟹ no extraction. Default to embedding.**

Extraction is never free: you **convert cohesion load into coupling load**, and coupling is the dearer problem. DeMarco (1979) proved dividing cohesive elements *increases coupling and decreases readability* — **you pay twice**, once for the new boundary and once for every trace that crosses it. An extraction no gate justifies is not cleanliness; it is *Accidental Complexity*.

**The counter-weight & submodule abstraction (`E = 1`).** "Default to embedding" is not a license for a God Class (Modility). The clinical separator is the **15-Minute Understandability Test**: *can a competent engineer read the module and explain its business intent, rules, and boundaries in fifteen minutes at its own abstraction level?*
- **Why 15 minutes works at any scale (Local Complexity as the Enabler of Focused Attention):** Neither a human mind nor an AI model holds every raw detail of an entire enterprise application in focal attention at once. Bounded **local complexity** (`E + C ≤ 9`, `CC ≤ 81`) is the enabler of **focused attention (`Modular Attention`)** at the active zoom level because under the **Fractal Accounting Law**, every trusted submodule, companion document, or collaborator collapses behind its **Concise Name and Contract Lens into a single active element (`E = 1`)**. You **never** need to open or dive into a submodule's internal details to understand the module you are focusing on — or to understand the application's macro domain map in 15 minutes at the top zoom level. Yes → Cohesive Module, keep it whole. No → the Cohesion Gate is open.

**When the gate opens for scale, don't shatter the truth.** A Cohesive Module keeps exclusive authority over the *writes* — the one place a Fact is written — and scales by copying *reads* into unlimited read-only projections. You alter the Physical Projection, never the ownership of the Fact.

> **Deeper reading:** the FLUID Manifesto, *The First Choice: Keep It Together* and *The Two Frontiers of Attention*; `Vol_1 — Cohesion Dialogues` (Takeaway 1.5.1).

---

## 6. Modular Attention & Memory Recall (session discipline)

The same cognitive physics (`CC ≤ 81`, bounded `D`) governs how a human or agentic session manages its active context and memory across turns.

### 6.1 Modular Attention — how a session stays focused (`0D` Convergence Point)
- **One focus per turn (`0D` Modular Attention Focus):** keep the active working scene within `CC ≤ 81` (`1` Focused Commitment at a time; Warm/Parked Cohort `≤ 5`). Geometrically, **Modular Attention Focus is the `0D` Convergence Point** where the **`2D` Transcendental Field** (standing rules and contracts) and **`3D` Other Timelines (`Temporals`)** merge to govern the **`1D` Current Thread of Intent** (§10).
- **Kernel → Warm cohort → Focus:** keep the foundational kernel small and stable; load task-specific modules into the active Focus or Warm cohort JIT so the verified surface stays bounded.
- **Session Resume (Focused / Parked):** track each commitment with an explicit **Intent + Continuation surface**; when switching away (`unfocus`), collapse progress to a one-line intent and park; when returning (`focus`), rehydrate from the deterministic ledger.

### 6.2 Memory Recall — the linguistic being's discipline
- **Do not aim for perfect recall; aim for recoverable continuity.** Context windows compact and sessions restart; ungrounded memory drifts.
- **Grounded recall:** re-read the deterministic substrate (source files, git diff/status, commitment ledger) at ingress before acting.
- **Mark epistemic provenance:** distinguish what is `re-read` (verified against the file this turn), `recalled` (carried in session memory), or `inferred` (derived). **Silent inference presented as fact is the violation.**
- **Recovery over fidelity:** a partial reading that catches and corrects itself against the substrate passes; a fluent, unverified fabrication fails.

> **Deeper reading:** `Modular_Concept-concept.md §8.5` (Memory Recall Protocol & Conversation for Action); `Modular_Attention-paper`.

---

## 7. Module kinds (a taxonomy)

The guidelines richly define the **Concept**; the rest are easy to miss. Naming them prevents over-applying "Concept" everywhere.

| Kind | Role | May split? |
| :--- | :--- | :--- |
| **Concept** | sovereign domain being (Data + Behavior + Intent) | only through the Two Gates |
| **Contract** | the stable, explicit surface; the object of Depend-on-Contract | no — it is the anchor of trust |
| **Lens** | a focused role-projection of a Contract | yes — roles evolve independently |
| **Facade** | a thin dispatcher over implementations | keep thin; one delegator per implementation |
| **Strategy** | one interchangeable algorithm behind a Contract | yes — that is its whole point |
| **Verification Seam** | the harness that drives/compares implementations | independent by design |

**Facade and Strategy are not new kinds of being** — they are *roles* a Concept plays (a thin dispatcher; one interchangeable algorithm). This is the FLUID reframe of design patterns as **affordances / roles**, not mechanical suffixes: the domain noun is sovereign; the pattern is what the module *does* in one scene.

> **Deeper reading:** the Lexicon Glossary, *Pattern as a Role*; `FLUID-concept.md §1` (The Contract Lattice).

---

## 8. Worked example — the instruments on real code

Two worked challenges demonstrate every instrument above — the reference testbed for this document.

### 8.1 RainWaterFlow — the D-ladder and the granularity spectrum

*Intent:* water flows to a strictly-lower orthogonal neighbor; a cell reaches the ocean if it is on the shore or has a strictly-downhill path to the shore.

The same `reachesOcean` core was written three ways — a live **D-coefficient study**:

| Form | `D` | Readability | Machinery |
| :--- | :---: | :--- | :--- |
| inline `if`s per direction | 0.1–0.3 | medium | least |
| **named clauses** (`boolean up = …`) | ~0.3 | high | low |
| per-direction **methods** | 0.5 | highest | 4 methods |

The lesson the table predicts: **modularity is a spectrum, and attention is a resource you spend.** For a 5×5 puzzle the named-clause form gets ~95% of the readability at a fraction of the surface; the per-direction methods are slightly over-engineered *here* — but on a harder problem the same decomposition becomes the win. Decompose when a unit **earns its name** (non-obvious intent, reuse, or independent verification), not to decompose.

**The un-memoized DFS is itself a distance/complexity call.** The strictly-lower rule makes the flow graph a **DAG**, so the recursion can never cycle — termination is guaranteed by the data, not a visited set. That makes a memo unnecessary for *correctness*, but not for *time*: a cell reachable via K downhill paths re-explores its subtree K times.

| | Time | Memory |
| :--- | :--- | :--- |
| no memo (chosen) | O(# strictly-decreasing paths) — exponential worst case | O(rows·cols) stack |
| with memo (rejected here) | O(rows·cols) | O(rows·cols) |

We trade an exponential→polynomial time lever for a simpler single-purpose recursion, and accept it **because the island is fixed and small**. On a large, variable map the gate would open the other way.

### 8.2 RollTheDice — `D = 1.0 → 0.5`, `CC > 81 → < 81`, and the module taxonomy in action

*Intent:* count the ways `dice` dice with `faces` faces sum to `target`, mod 1e9+7.

**Before** — the memoized core was a 6-arg tunneling function:
`countMemoized(currentSum, nextDie, diceCount, faceCount, targetSum, memo)`.

- `D = 1.0` — textbook parameter tunneling (the Stack-Babel threshold).
- `E` ≈ 6 params + memo ≈ 7; `C` ≈ memo-key soundness coupling every param ≈ 4 → **`E + C ≈ 11` → `CC ≈ 121`, over the ceiling.**
- The naive and memoized cores duplicated the recurrence — the Thread of Intent written twice, a latent trust hazard.

**After** — extracted into the module taxonomy:

```
RollCounter            (Contract — the shared general surface: count(d, f, t))
RollTheDice            (Facade — reachability guard + one delegator each)
  ├─ RollCounterTopDown (Strategy: raw / memoized, one recurrence, memo = null-guard)
  └─ RollCounterBottomUp(Strategy: iterative tabulation)
Verification seam      (main-driven check/assertKnownCases over all three)
```

- The 6-arg tunneling collapses: `RollCounterTopDown` holds `dice/faces/target/memo` as instance state, and the core is `count(sum, die)` reading from `this`. **`D = 1.0 → 0.5`** (the D-table's endorsed "direct instance state, zero tunneling").
- Per-method `E ≈ 3`, `C ≈ 2` → **`E + C ≈ 5 → CC ≈ 25`, under the ceiling.**
- **One recurrence, written once.** The naive/memoized difference is a `null`-memo guard — the equivalence is *structural*, not asserted.
- **Three implementations, one Contract, one seam.** `RollCounterTopDown` (recursive+memo), `RollCounterBottomUp` (tabulation), and the naive path all satisfy `RollCounter` and agree on known cases. That convergence is **Iron Proof**: three independent correctness arguments (recursion-termination, row-rebuild, brute-force) meeting on the same numbers.

**Complexity, side by side:**

| Implementation | Time | Memory |
| :--- | :--- | :--- |
| naive top-down | O(faces^dice) | O(dice) |
| memoized top-down | O(dice·faces·target) | O(target·dice) |
| bottom-up | O(dice·faces·target) | **O(target)** — rolling array |

Same polynomial time for the two good ones; the differentiator is **memory** — tabulation reuses a row instead of holding every state.

---

## 9. The Verification Triad

Verification has three levers, and they are **coupled**, not independent. Write the cost as one function:

```
Lᵥ ≈ Σ (local-complexity cost per unit)  +  Σ (boundary/traversal cost)  +  (comment-drift risk)
       ↑ balanced local complexity         ↑ don't over-split            ↑ minimal comments
```

- **Balanced local complexity** minimizes the *per-unit* term without inflating the *boundary* term.
- **Minimal comments** minimizes the *drift* term.
- **Understanding** is not a third cost — it is the **success predicate**: the state where the verifier's mental model matches the code's behavior. It is both the *output* the other two produce and the *check* (the 15-minute test).

The chain: **balanced local complexity + code that speaks → understanding → verification.**

**The key insight — a comment is itself local complexity.** A comment is not free decoration: it is a *second source of truth* you must also read and keep in sync. That makes it part of local complexity (more to hold in mind) **and** a drift risk (a stale comment lies, and is worse than none). So "minimal comments" is a sub-rule of balanced local complexity, and good naming is how you get understanding *without* paying for comments. **A good name deletes a comment.**

**Operational rules.**
- *Balanced local complexity (enabler of focused attention)* — count `E + C` at the active zoom level (where trusted submodules and collaborator Lenses collapse to `E = 1` behind their Concise Names and Contracts, requiring zero dive into their internal details); `> 9` → group into local `step`/method blocks (`D = 0.3–0.5`) or split (Cohesion Gate); a trivial one-liner → don't extract (you'd pay coupling for clarity you didn't need). Extract only when a unit **earns its name**: non-obvious intent, reuse, or independent verification.
- *Readable, minimal comments* — comment **WHY / Intent / non-obvious constraints**, never WHAT (restating the code). Before writing one, ask: *would deleting it force the reader to re-derive or guess?* Yes → keep. No → name it or drop it.
- *Understanding* — the unit passes the 15-minute test at its own abstraction level (submodules treated as opaque `E = 1` contracts) and its contract fits in one sentence.

**The tensions to hold.**
- **Minimal ≠ zero.** A one-line "why" on a genuinely non-obvious constraint (e.g. *"prune target < dice → 0"*) lowers the reader's derivation cost — a net win, not a violation.
- **Judge readability at the scene level, not the line level.** Splitting into tiny helpers makes each line trivially readable but forces the verifier to trace across calls. A longer unit with great names often beats three tiny ones with indirection — it trades an expensive boundary crossing for a cheap local read.
- **Over-splitting for "readability" hurts verification.** It is the manifesto's "you pay twice": a cheap local read bought with an expensive boundary.
- **Guard Knowledge Density against The Density Inversion Trap (*Projection Usurpation*).** Optimize **Knowledge Density** (the ratio of intent-serving, verifiable value to total size/weight) alongside Readability (`Lᵥ ≤ 15 min`) and Modularity (Meyer's Five Criteria across the `Module ≡ Concept ≡ Modular_Concept` bridge). Every delivery format (1D Markdown, tables, 2D diagrams, slides, infographics, videos) has high-leverage use cases as a **subordinate delivery projection**, but never let an un-parseable format (image-only infographic, pasted screenshot of text, video-for-everything) or a derived projection (`View`, diagram, summary card) replace the parseable, high-density 1D authoritative model.

> **Deeper reading:** `Empirical_Evaluation_of_CC-paper` (`[F-CALIB]` §2–§3, the `WCC`/`LCC`/`SFI` family around `CC`); `Linguistic_Beings-paper` (`[F-BEINGS]` §3).

---

## 10. Verification strategy & The Concept Development Life Cycle (`CDLC`)

Because every software class, DKR specification, commitment (`-commitment.md`), and project (`-project.md`) is a `Modular_Concept`, FLUID unifies project delivery and software engineering into the **Concept Development Life Cycle (`CDLC` — the FLUID SDLC)**:
- **The `0D · 1D · 2D · 3D` Convergence Geometry of FLUID:**
  - **`1D` (Current Thread of Intent — The Active Timeline):** Time corresponds to the active thread (`behavior` script / `step Name:` blocks at `D = 0.3` / live turn sequence, bounded by Miller's `7 ± 2` / `CC ≤ 81`).
  - **`2D` (Transcendental Field — Rules the Current Thread):** Standing domain reality (`*-concept.md`, code modules, contracts, and invariants that govern the current `1D` thread simultaneously; folded by `(F)` Cohesion and `(I)/(D)` Lenses so raw `2D` coupling `CC = 16–25` never overwhelms attention).
  - **`3D` (Other Timelines — `Temporals`):** Other Threads of Intent (`-commitment.md`, `-research.md`, `-proposal.md`, `-project.md` — past explorations, deferred work, or parallel delegated threads) whose distilled decisions are projected and merged into the current thread.
  - **`0D` (Modular Attention Focus — The Instant of Convergence):** The zero-dimensional focal aperture (`Focus` / `Language Act` / immutable `Fact` `C@t_k` / `Concise Name` `E = 1` / `Knowledge_Seal`) where `3D` Temporal decisions merge into `2D` Transcendental rules to govern the `1D` current thread.
- **6-Flow Intake Router & RUP *Development Case* Tailoring:** Classify incoming work into *Service, Support/Fix, Change, Innovation/New Feature, Refactor, or Project*. Keep project and commitment sections embedded by default (`D = 0.5`); externalize companion documents (`D = 1.5`) only as an earned tradeoff for **Focusing (`CC ≤ 81`)** or **Different Document Lifecycles**.
- **Kanban WIP Limits as Macro Modular Attention:** Bound open Commitments in flight (`1` Focused `[T]` Commitment per Actor, Warm/Parked Cohort `≤ 5`; Critical/High `P5/P4` incidents preempt and park lower-priority WIP).
- **Dual-Substrate TDD (`VG-6` Cognitive Walk + `VG-7` Iron Proof):** Group behavior with neutral tokens before Deferred Concise Naming (`T1–T5`), walk `test Name binds Module` (`UC-*`) on 1D Pseudocode (`T6/VG-6`), and prove on **real iron** (`T7/VG-7`) — real collaborators, real persistence, real contract invariants — over mocks that verify hollow shells. A Cohesive Module keeps exclusive authority over the *writes* and exposes unlimited read projections; tests assert the real state delta and the emitted event traces, not a simulated double.

> **Deeper reading:** `Modular_Attention-paper` (Iron Proof / the Modular Test — real collaborators, no mocks).

---

## 11. The Epistemic Contract (graded evidence)

The claims here are not all of one kind; we grade them openly.

- **Self-Evident.** Generation is now nearly free, verification is not; fragmentation raises verification cost, cohesion lowers it. Argued from first principles, no statistics required. This is the substance.
- **Industry Evidence.** The decay of the craft is documented by independent sources, each backing one specific claim: Lientz & Swanson (1980) — maintenance dominates software cost (change/verify, not type, is the real cost); Albrecht (1979) — output should be measured by function (function points), not lines; DeMarco (1979) — dividing cohesive elements increases coupling and decreases readability (the "you pay twice" law); Meyer (1988) — five modularity criteria (`Decomposability`, `Composability`, `Understandability`, `Continuity`, `Protection`) bridged across `Module ≡ Concept`.
- **Early Tries.** The Forge's own measured collapses (agent-boot Cognitive Complexity ~150×; boot Verification Latency ~12.5× in tool-call count) are **n = 1** self-measurements — real, but single-system. They are shared *with the full replication protocol* so you can reproduce them.

> **Our formulas and thresholds are calibrated hypotheses, not dogmas. Test them on your own systems — your data overrides our claims.**

**Replication call-to-action.** The only way n = 1 becomes evidence is repetition. The calibration protocol (the counting harness for `CC` and `Lᵥ`) is published so you can run it on your system and submit your own delta. Replicate, refute, or refine — the framework is stronger with a hundred systems than with one.

> **Deeper reading (the n = 1 ledger + the harness):** the Forge companion papers — *Dynamic Knowledge Repository*, *Empirical Evaluation of CC* (`[F-CALIB]`), *LLM Hallucination → CC Management* — and the calibration entry point `forge_load.py --pulse`.

---

## 12. The five practitioner heuristics

1. **Keep together what changes together** — Data, Behavior, Intent to one named Concept.
2. **Measure verification, not typing** — the cost that matters is the time to read back and prove a change (`Lᵥ`, `CC`).
3. **Name from the domain, not the framework** — the name is the Gravity Well; the tool serves the distinction.
4. **Verify against reality, not replicas** — strike real iron, not mocks.
5. **Split only when it pays for itself** — the Two Gates decide; the default is embedding.

None of this is hard to understand. The difficulty — and the value — is the **discipline** of holding these basics under daily pressure: deadlines, habit, and the reflex to fragment.

---

*FLUID is not just a new way to write software; it is a new way to reason about software and shape it.*
