---
name: fluid-km
description: >
  Apply FLUID and the Dynamic Knowledge Repository (DKR) to human and AI Knowledge
  Management, Document Editing, Requirements & Specifications, and Project/SDLC
  Governance (CDLC) across Jira, Confluence/Docs, Slack, and Git Code. Use when
  structuring documents, tailoring project ceremony (6-Flow Router), bounding focus
  to the 15-Minute Rule (CC <= 81), or melting temporal work into standing concepts.
---

# FLUID in a Nutshell — Knowledge, Projects, and AI Collaboration {#fluid-in-a-nutshell-knowledge-projects-and-ai-collaboration}

**From fragmented silos (`Jira + Confluence + Slack + Git Code`) to living, modular knowledge.**

*A self-contained, plain-language primer and working model for Project Managers, Product Managers, Business Analysts, Technical Writers, Operations Leaders, Executives, and Engineers who collaborate across the delivery lifecycle with AI tools. It delivers the core ideas of **FLUID** and **The Forge Dynamic Knowledge Repository (`DKR`)** without programming technicisms.*

> **Intent (self-contained working model for human & AI knowledge work).** Give any leader, specialist, or cross-functional team the complete working model of FLUID for **Knowledge Management, Document Editing, Requirements & Specifications, SDLC/Project Governance (`CDLC`), and AI Collaboration** in one readable document.
> **Audience:** Project Managers, Product Managers, Business Analysts, Knowledge Managers / Writers, Operations Leaders, Executives, and cross-functional teams using AI tools. *(For the code- and algorithm-focused engineering edition, see `FLUID-nutshell-concept.md`.)*
> **Portability:** Copy `FLUID_KM-nutshell-concept.md` into any team workspace, onboarding folder, or AI assistant project — it stands alone with zero external dependencies.

---

## 0. The Fundamentals: From `SOLID` Stone to `FLUID` Iron

For decades, organizations have managed projects, requirements, and documentation under a false metaphor: **Static Construction**. We talk about "building" specifications, "freezing" requirements, and "handing off" blueprints across departments as if knowledge were made of stone bricks.

Stone is **SOLID** — rigid, brittle, and never meant to evolve. Once a stone wall is mortared in place, changing it feels like demolition. To cope with constant change, teams reacted by shattering knowledge into thousands of tiny fragments: a Slack message here, a Jira ticket there, a Google Doc or Confluence page somewhere else, and source code in Git.

In **The Forge**, knowledge is a living language, and it behaves like **iron**, not stone:
- **At rest (cooled):** A well-forged document or agreement is solid, clear, and dependable — everyone can trust its boundary.
- **Under heat (reasoning & attention):** Iron is **ductile, malleable, and castable**. The **heat** we apply is **human and AI reasoning** — reading, understanding, and loading context into focus. Depending on how much heat we apply, we can warm a single module on the anvil to reshape a business rule, or melt an outdated process in the crucible and cast it into a new form.
- **From `SOLID` to `FLUID`:** We design documents, projects, and systems **built for managed change — built to evolve**. We stop optimizing for *easy typing* (generating more tickets, more pages, more AI text) and start optimizing for **easy thinking** (understanding and verifying truth in minutes).

### The Core Unit & The Five FLUID Guidelines

> **A Concept (Module) is a named reality that gathers Information (Data), Rules & Process (Behavior), and Purpose (Intent). It honors an Agreement (Contract), focuses through Role Views (Lenses), and weaves Verified Facts through the living Channels of an organization.**

Remember the five guidelines by the word **F L U I D**:

- **(F) Fluid Cohesion** — *Purpose (Intent), Process (Behavior), and Information (Data) flow together, grouped by a Name; split them into separate documents or teams only as a tradeoff for reuse, reduced local complexity, scale, or independent evolution.*
- **(L) Living Contracts** — *Concepts and documents are open for managed improvements; their external Agreements (Contracts) adapt explicitly.*
- **(U) Unbroken Trust** — *Every Concept honors its Agreement. What is written in the specification matches what actually happens in reality. Trust is the system's foundation.*
- **(I) Intentional Roles** — *Use Lenses (focused role views) so each specialty sees the exact slice of the Agreement it needs without duplicating the document.*
- **(D) Contract Dependency** — *Teams and workflows depend only on explicit Agreements, never on hidden assumptions or back-channel folklore.*

| Legacy Habit (`SOLID` · Split by Default) | Generative Discipline (`FLUID` · Cohesive by Default) |
| :--- | :--- |
| Scatter one business topic across 6 tools and 10 folders | **(F) Fluid Cohesion:** One Concept, One Home |
| Freeze specs in amber, or let wikis rot after launch | **(L) Living Contracts:** Evolve the standing Concept in place |
| Aspirational docs that never match what actually runs | **(U) Unbroken Trust:** Verify specs against real outcomes |
| Copy-paste separate docs for PMs, Legal, Ops, and Devs | **(I) Intentional Roles:** One truth viewed through Role Lenses |
| Rely on tribal knowledge and Slack back-channels | **(D) Contract Dependency:** Coordinate via explicit Agreements |

---

## 1. The Diagnosis: Why `Jira + Confluence + Slack + Git Code` Shatter Organizational Memory

### 1.1 The Two Crises of Knowledge Work
- **The First Crisis (Scarcity of Writing):** Decades ago, writing documents, drawing diagrams, and coding were slow and expensive. Organizations divided labor into narrow specialties (*Business Analysts write BRDs, PMs write Jira stories, Architects draw diagrams, Developers write code*).
- **The Second Crisis (2026 — Excess of Generation, Scarcity of Verification):** With generative AI, producing text, tickets, slide decks, and code is nearly instantaneous and practically free. **Reading, aligning, and verifying whether all those pieces actually agree is now the supreme economic bottleneck.**

### 1.2 The Four-Silo Fragmentation Trap (`Slack + Jira + Confluence + Git Code`)
Look at what happens to a single business topic — say, **Customer Refunds** — in a typical organization today. Its body is quartered across four disconnected tools owned by four different groups:

| The Tool Silo | Who Owns It | What It Actually Represents | Why It Fails When Disconnected |
| :--- | :--- | :--- | :--- |
| **1. `Slack` / Teams** *(Chat & Meetings)* | Everyone | **Ephemeral Stream** *(Live debate & quick questions)* | Crucial rule changes are agreed in a chat thread and buried under 500 messages within 48 hours. Chat has no lasting structure. |
| **2. `Jira` / Monday** *(Tickets & Backlogs)* | Project & Product Managers | **`3D` Temporal Work** *("What we are changing this week")* | Jira records *changes* (`User Stories`), not *standing truth*. After 60 tickets are marked `Done`, the business rules are scattered across 60 closed tickets. Nobody — human or AI — can read 60 chronological tickets to figure out what the refund policy is *today*. |
| **3. `Confluence` / Docs** *(Wikis & PRDs)* | Analysts, Writers & Architects | **`2D` Standing Specification** *("How the business works")* | Because the wiki lives in a separate universe from the tickets (`Jira`) and the running system (`Git`), **it freezes and rots within weeks**. Teams stop trusting the wiki because reality moved on three sprints ago. |
| **4. `Git Code`** *(Source Code & Tests)* | Software Engineers | **`1D` Executable Reality** *("What the machine actually does")* | The code runs in production, but stripped of the business *Why* (left behind in Slack, Jira, and Confluence), engineers are afraid to touch it — or AI coding tools guess the intent and break a hidden rule. |

> **The result:** *Everyone owns a tool; nobody owns the Concept.* When a leader asks, *"What are our exact rules for a partial refund right now?"*, the team has to hold a two-hour archaeological meeting across four tools just to reconstruct the answer.

---

## 2. The Cure: One Concept, One Home & The Cognitive Traps Firewall

FLUID resolves the four-silo crisis by organizing knowledge around **authoritative Concepts** inside a **Dynamic Knowledge Repository (`DKR`)** — where every concept has **one home**, one clear owner, and a governed lifecycle.

Before adding rules or tools, FLUID installs a firewall against the **Intent Vacuum** and the **Seven Cognitive Traps** that cause teams and AI tools to lose their way:

- **The Root Cause — The Intent Vacuum:** A document, meeting, project, or ticket that does not state its **explicit 1–2 sentence Purpose (Intent)** at the top. Without an explicit Intent, there is no membership test for what belongs inside it, so anything gets dumped in.
- **1. The Fragmentation Trap:** Believing that slicing a project or specification into 50 tiny pages/tickets makes it "clean" — ignoring that every split forces readers to jump across links and hold all the pieces in their head.
- **2. The Attention Dilution Trap:** Multitasking across 10 open projects at once, or drowning a reader (or AI prompt) in 40 pages of repetitive boilerplate so they miss the 3 sentences that actually matter.
- **3. The Partial Awareness Trap:** Reading only one local ticket or one section of a document and guessing the rest — causing "fixes" that silently break another team's workflow.
- **4. The Babel Trap:** Letting every department invent its own word for the same thing (*"Client"* in Sales, *"Account"* in Billing, *"User"* in IT, *"Subscriber"* in Legal), forcing endless translation meetings.
- **5. The Cognitive Black Hole:** Naming folders, documents, or teams with vague catch-all labels — `Misc`, `General`, `Operations_Helper`, `Process_v2_FINAL`, `Management` — that have zero boundary and swallow unrelated work until no one knows what lives inside.
- **6. The Buzzword / Google Trap:** Copying trendy industry rituals (rigid templates, bloated frameworks) without asking what problem they were originally invented to solve.
- **7. The Superposition Trap:** Allowing two documents (e.g., a Confluence page and a Google Doc, or a ticket and the code) to claim authority over the same topic at the same time — forcing people to guess which one is current.
- **Twin Trap — The Density Inversion Trap (*When Pretty Formats Usurp Truth*):** Replacing a clear, editable, high-density text specification with an image-only infographic, a pasted screenshot of text, a 45-minute video recording, or a slide deck — or letting a summary slide deck replace the authoritative specification as the source of truth. *Rule: Use slides, diagrams, and videos as derived projections to communicate, never as the master record.*

---

## 3. Plain-Language Glossary (Self-Contained)

- **Concept (`Module ≡ Concept`)** — Any named, bounded reality the organization cares about: a business capability (`OrderFulfillment`), a policy (`CustomerRefunds`), a product (`RetailCommerce`), a project, or a software module. In FLUID, a Concept Document and a Software Module are two views of the **exact same thing**.
- **DKR (Dynamic Knowledge Repository)** — The living, version-controlled knowledge ecosystem where Concepts, Projects, and Commitments live together so humans and AI always read the same single source of truth.
- **Intent** — The explicit 1–2 sentence statement of *Why* a Concept, document, or project exists and what goal it fulfills. Any paragraph or task that does not serve the Intent is evicted.
- **Contract (Agreement)** — The clear promise a Concept makes to the rest of the organization (what inputs it expects, what rules it guarantees, and what outcomes it produces).
- **Lens (Role View)** — A focused view of a Concept tailored for a specific role (e.g., an *Executive Summary Lens*, a *Product Requirements Lens*, an *Operations Runbook Lens*, or an *Engineering Lens*) inside or projected from the same authoritative source.
- **Fact vs. Event** — A **Fact** is an immutable piece of information (e.g., a confirmed receipt, an approved budget). An **Event** is a named moment when something important happened (`OrderPlaced`, `PaymentRejected`, `PolicyRatified`).
- **Commitment** — A bounded, time-boxed work agreement (`Preparation → Negotiation → Execution → Acceptance`) that manages *one specific change* from request to verified completion.
- **Project** — A higher-level temporal container coordinating multiple Commitments and milestones toward a shared delivery vision.
- **Dumpster Doc (`Modility`)** — The anti-pattern: an oversized, unstructured document or folder with a vague name and no clear Intent, mixing temporary meeting notes with permanent rules.

---

## 4. The Three Practical Instruments (Zero Code Math)

You do not need complex equations to measure whether your documentation and project structure are healthy. Three simple instruments govern everything:

### 4.1 Collaboration & Document Distance (`D`) — The Price of Jumping Around
Every time a person (or an AI assistant) has to jump to another place to understand a decision, they pay a **Distance Cost (`D`)**:

| Level | Where the Information Lives | Distance (`D`) | Human & AI Friction |
| :---: | :--- | :---: | :--- |
| **1** | **Inside the same section / table** | **`0.1 – 0.3`** | Effortless — seen in a single glance |
| **2** | **Another section of the same Concept Document** | **`0.5`** | **Ideal Cohesive Home** — one scroll/search away |
| **3** | **Cross-referencing 5 fragmented micro-docs** | **`1.0`** | **Fragmentation Tax** — losing the thread of thought |
| **4** | **A linked companion document in the same folder** | **`1.5`** | Clean modular boundary when a topic is genuinely large |
| **5** | **Another department's folder / vocabulary** | **`3.0`** | Requires translating terms and context |
| **6** | **An archive / external database lookup** | **`5.0`** | Context switch |
| **7** | **Across separate silos (`Slack ↔ Jira ↔ Wiki ↔ Git`)** | **`22.0`** | **The Silo Cliff** — hours or days of meetings to reconcile |

> **The Rule of Distance:** Keep things that are reasoned about together in the **same Concept Document (`D = 0.5`)**. Never scatter one business decision across the Silo Cliff (`D = 22.0`) when it can live in one cohesive home.

### 4.2 The Focal Attention Limit (`7 ± 2` Items / `CC ≤ 81`) & The 15-Minute Rule
Cognitive science (George Miller, 1956; Nelson Cowan, 2001) and our benchmarks across 13 modern AI language models (Run 8) prove the exact same law:
- **Neither a human mind nor an AI model can hold more than about `5 to 9` interacting concepts, rules, or cross-references in focal attention at the same time** (a **Cognitive Complexity** ceiling of `9 × 9 = 81`).
- When a document or project forces a reader to juggle 15 interacting pieces at once, both humans and AI suffer **context collapse** — forgetting constraints, contradicting earlier rules, or hallucinating.
- **The Practical Thermometer — The 15-Minute Understandability Test:**
  > *Can a competent colleague (who knows the business domain, but hasn't read this specific document or module before) read the Concept Document and explain its purpose, rules, and boundaries in **15 minutes or less** at its own abstraction level?*
  - **Yes** $\longrightarrow$ The Concept is cohesive and well-bounded. Keep it whole!
  - **No** $\longrightarrow$ It has breached the focal attention limit. Simplify the prose, or split out a focused sub-concept using the Two Gates (§5).
- **Why 15 Minutes Works for Whole Projects and Applications (Local Complexity & Submodule Abstraction):**
  Neither a human mind nor an AI model can hold every raw detail of an entire enterprise application or company project in mind at once. The 15-Minute Rule does **not** mean reading every detail of a massive system in 15 minutes — it means keeping **Local Complexity** bounded at the level you are currently focusing on:
  1. **Local Complexity Enables Focused Attention:** By keeping each document or module within `5 to 9` interacting parts (`CC ≤ 81`), your **focused attention** can understand the active unit completely in **15 minutes or less**.
  2. **Submodules Abstract Behind Their Name (`1 Item Each`):** Any sub-module, sub-project, or specialist companion document is represented at the parent level by its **Concise Name and a 1–2 line Contract summary** (what it promises, not how it works internally). While focusing on the current document, each submodule counts as **1 trusted building block** — you **never** need to open or dive into submodule details to understand the module in front of you.
  3. **Zooming Across Any Scale in 15-Minute Steps:** At the top level of an application or project, focused attention understands the whole system map in 15 minutes because its `5 to 9` major domains are abstracted by name and contract. When you zoom into one domain module, you understand *that* module in 15 minutes because *its* sub-parts are likewise abstracted.

### 4.3 Verification Time (`Lᵥ`) & Knowledge Density
- **Verification Time (`Lᵥ`)** is the time it takes a reviewer, manager, or partner to **prove** that a proposed change is complete, accurate, and doesn't break existing agreements. We optimize every document and project to minimize Verification Time.
- **Knowledge Density** is the ratio of *clear, actionable, verifiable meaning* to *total word count*. A 3-page specification where every sentence states a real rule or scenario has **high Knowledge Density**; a 30-page AI-generated document filled with corporate filler has **toxic Knowledge Density**.
- **Why Redundant Notes Hurt:** Every duplicate summary or restatement you keep in a second place is *not* free — it is a second thing people must read and a future lie waiting to happen the day one copy is updated and the other is forgotten.

---

## 5. The Two Gates: When to Keep One Document vs. When to Split

In common practice, teams either dump everything into one 80-page monster file, or split every paragraph into a separate wiki page or Jira ticket. FLUID replaces guesswork with **The Two Gates**.

**The First Choice is always: Keep It Together (`D = 0.5`).**
Split a Concept Document or a Project into separate companion files *only* when at least one of these two gates opens:

1. **Gate 1 — The Focus Gate (The 15-Minute / Attention Gate):**
   Has the document grown so dense (`> 9` interacting parts) that a colleague or AI partner can no longer read and hold it in mind within **15 minutes**?
   *If yes $\longrightarrow$ extract a well-named companion document in the same folder (`D = 1.5`) and leave a 2-line summary link in the parent.*
2. **Gate 2 — The Lifecycle & Ownership Gate:**
   Does a part of the document change on a **completely different schedule** or belong to a **different owner/purpose**?
   *Example:* A 2-week **Project Plan / Change Ticket** changes daily during execution and then closes forever (**Temporal**), whereas the **Refund Policy Specification** stands for years (**Transcendental**). Because their lifecycles differ, the temporary change lives in a **Commitment** while the permanent rules live in the **Concept**.

**If neither gate is open: do not split.** Tom DeMarco's Law (1979) holds for documents just as it holds for code: *splitting cohesive material never removes complexity — it only converts reading clarity into cross-document jumping, and you pay twice.*

---

## 6. Governing Knowledge-Time (`0D · 1D · 2D · 3D`) & Collaborating with AI

### 6.1 The Four Dimensions of Knowledge-Time (Ending Ticket Graveyards & Wiki Rot)
The deepest breakthrough of the Forge DKR is separating **how long knowledge lives** so that temporary work never pollutes permanent truth — and permanent truth never rots:

| Dimension | What It Is | Real-World Examples (`Slack / Jira / Wiki / Git`) | Lifecycle Rule |
| :---: | :--- | :--- | :--- |
| **`Ephemeral`** *(Scratchpad)* | Live brainstorming, rough notes, and turn-by-turn checklists | A **Slack** discussion, a whiteboard sketch, an AI chat scratchpad | **Dies when the session ends.** Never treat a chat log as official documentation; either promote the decision into a Commitment or let it go. |
| **`3D` — Temporal** *(Managing a Change)* | Bounded work packages that exist **only to carry out a specific change** in a specific timeframe | What **Jira** tries to be: a **Project (`-project.md`)**, a **Commitment (`-commitment.md`)**, a **Proposal**, an **Incident Report (`-issue.md`)**, or a **Research (`-research.md`)** | **Phased & Meltable.** Groups the request, options weighed, task list (`TSK-01..NN`), and proof. Once the change is accepted, its new rules **melt upward** into `2D` Standing Truth, and the Commitment is sealed as historical record. |
| **`2D` — Standing Truth** *(Transcendental Canon)* | Authoritative definitions of **how the business and system work right now** | What **Confluence / Docs** wished it were: a **Concept Specification (`-concept.md`)**, a **Product Container (`-product.md`)**, a **Glossary**, or an **Operations Runbook** | **Standing & Always Current.** Contains zero "to-do" lists or dated ticket chatter. Heated and updated in place whenever a `3D` Commitment melts into it. |
| **`1D` — Active Thread & `0D` Focus** | The single step being executed and verified **right now** | The live workflow script + the **atomic Git commit (`0D`)** that locks the updated `2D` Concept, the `1D` Code, and the `3D` Commitment history together at one exact moment | **One Focus at a Time (`WIP = 1`).** At the `0D` convergence point, the specification and reality are locked together with **zero temporal amnesia**. |

> **The Upward Melt (How Jira + Confluence + Slack + Git Finally Unite):**
> 1. A question starts in **`Slack`** (*Ephemeral*).
> 2. When the team decides to act, it becomes a bounded **`3D` Commitment** (replacing fragmented Jira tickets).
> 3. During execution, the team heats the **`2D` Standing Concept** (replacing stale Confluence pages) and the **`1D` Code/Process** in **`Git`**, updating both together.
> 4. When verified and accepted, the new truth lives permanently in the **`2D` Concept** (`≤ 15 minutes` to read), while the **`0D` Git Commit** links the exact history of *why* it changed. Nobody ever has to dig through 100 closed tickets again!

#### 6.1.1 Living Documents (*Mutable Present*) vs. Sealed Records (*Immutable History*) & Cohesive Reader Lenses
Traditional documentation systems fail because they choose only one extreme: either **everything is mutable** (a wiki where pages are overwritten with no transaction record), or **everything is frozen** (400 closed Jira tickets or ADR files that force readers to piece together what is true today).

Aligning with **DAMA-DMBOK2 (*Data Management Body of Knowledge*, 2nd Ed., ISBN `9781634622349`, Ch. 9 *Document vs. Record*)** and software engineering's *Docs-as-Code* pipeline, FLUID maintains **both rails at once**:

| Document Class | Mutability & Tense | DAMA-DMBOK2 & FLUID Role |
| :--- | :--- | :--- |
| **1. `2D` Standing Concept (`-concept.md`, `-product.md`)** | **Controlled Mutable (*Living Present*)** | **DAMA Working Document / FLUID `Entity`:** Always reflects *how the domain works today* in $\le 15\text{ min}$. Updated in-place *only* when an authorized `3D` Commitment melts into it. **GitHub** is the Single Source of Truth (SSOT); **Confluence** and **SharePoint** receive automated, read-only projections stamped with the commit version. |
| **2. `3D` Closed Commitment / Test / Research (`temporals/`)** | **Permanently Immutable (*Sealed Past*)** | **DAMA `Record` / FLUID `Fact` + `Event` Trace:** The moment a `3D` Commitment is verified and sealed at a **`0D` Git Commit SHA**, it freezes forever into an **immutable Record** of *who* approved *what* and *why* (governed by retention schedules and legal holds). It is excluded from everyday active search so it never clutters working memory, yet 100% auditable on demand. |
| **3. Four Reader Lenses in One File (*Cohesive Diátaxis*, `D = 0.5`)** | **One Cohesive Owner** | Standard *Docs-as-Code* often splits one topic across 4 separate *Diátaxis* folder trees (`explanation/`, `reference/`, `howto/`, `tutorials/`), causing 3 of the 4 files to rot. FLUID keeps all four reader needs as **internal Role Lenses inside one `-concept.md`**: `> Intent + §1–§2` (*Explanation: Why*), `§3–§8` (*Reference Rules: What*), `## §9 Runbook` (*How-To Steps: How*), and `-nutshell` primers (*Onboarding*). |

### 6.2 How to Use AI Tools for Knowledge & Projects (*Composed Intelligence*)
Why do AI assistants so often produce 20 pages of generic corporate fluff, hallucinate non-existent policies, or agree with bad ideas (sycophancy)?
1. **Leaderboards Measure Trivia (`K`) and Templates (`P`), Not Reasoning (`R`):** AI models know millions of facts (`K`) and standard document templates (`P`), which makes them sound fluent. But their ability to reason through *your organization's specific, custom rules* (`R`) hits the **exact same `7 ± 2` focal wall as a human mind**.
2. **How FLUID + the DKR Make AI Reliable (*Composed Intelligence = Human + AI + DKR*):**
   - **Focus on One Task at a Time (`Modular Attention`):** Never ask an AI to "redesign our whole project and write all 12 specs in one prompt." Bind the session to **one active Commitment and one primary Task (`TSK-NN`)** within the 15-Minute budget.
   - **The DKR Is the Memory Bedrock (*Grounded Recall*):** AI models do not remember yesterday's session. At the start of a work turn, have the AI **re-read** the authoritative `2D` Concept Document and the active `3D` Commitment.
   - **Mark Provenance (*Re-Read vs. Inferred*):** Require the AI (and team members) to distinguish what was **re-read directly from the document** vs. what was **recalled from memory** vs. what is **inferred / proposed**. Silent guessing presented as fact is forbidden.
   - **Human Ratification (*The Speech-Act Loop*):** AI can draft options, audit for contradictions, and compress text, but **only the accountable Human Leader can ratify an Agreement**. Every collaboration follows four clear phases (from Fernando Flores's *Conversations for Action*):
     $$\textbf{1. Preparation (Request)} \;\longrightarrow\; \textbf{2. Negotiation (Offer \& Agree)} \;\longrightarrow\; \textbf{3. Execution (Promise \& Advance)} \;\longrightarrow\; \textbf{4. Acceptance (Verify \& Accept)}$$
     *Rule: Never start executing or editing standing rules while you are still in Preparation or Negotiation!*

---

## 7. Solving SDLC & Ownership Friction: Who Owns What, How to Tune the Process, and How to Write Specs

### 7.1 Who Owns the SDLC and Knowledge Management?
In FLUID, there is no split between "the people who manage requirements," "the people who write documentation," and "the people who build the solution." Everyone works on the **Concept Lifecycle (`CDLC` — the Concept / Solution Development Life Cycle)**.

Every Project or Product defines **Six Clear Leadership Roles** (in a small team, one or two people may wear multiple hats; in a large enterprise, they are distinct specialists — but every role is explicitly named at the top of the Project):

| Role | What They Own & Ratify |
| :--- | :--- |
| **1. Product Leader** | Owns the **Why**, business value, scope boundaries, and ratifies **Requirements** & final **Acceptance**. |
| **2. Architecture / Knowledge Leader** *(DAMA Parallel: **Knowledge Architect** & **Knowledge Manager**)* | Following **DAMA-DMBOK2** (*Data Architect / Data Steward*), the **Knowledge Architect** designs the Concept Boundaries, Ontology, and Glossary (`Concise Names`), while the **Knowledge Manager** stewards the GitHub Single Source of Truth (SSOT), ratifies multi-document Pull Requests, and governs read-only Confluence/SharePoint projections (superseding container-only roles like *Webmaster*, *Confluence Space Admin*, or *SharePoint Site Owner*). |
| **3. Project / Flow Leader** | Owns the **6-Flow Intake Routing**, **Kanban WIP Limits** (`1` active focus per actor), milestone pacing, and unblocking. |
| **4. Execution / Development Leader** | Owns turning the agreed Concept specification into working reality (processes, documents, or code). |
| **5. Verification / Quality Leader** | Owns the **Conditions of Satisfaction** and proves that the result works on real cases and real data (not wishful thinking). |
| **6. Operations Leader** | Owns operational readiness, runbooks, safety limits, and **co-signs Release Authorization** alongside the Product Leader. |

### 7.2 How to Tune the Process Without Bureaucracy (*The 6-Flow Router & Tailored Development Case*)
Why do teams rebel against project management? Because a rigid PMO forces a 2-hour text fix through the same 10-document ceremony as a 6-month product launch!

At intake, the Project/Flow Leader classifies every incoming request into **one of Six Flows**, and scales the artifacts accordingly (**The Tailored *Development Case***):

| Flow Type | When to Use It | Required Artifacts (Zero Extra Bureaucracy) |
| :--- | :--- | :--- |
| **1. Service Request** | Routine, already-defined operation | **0 new docs** — follow the existing Runbook and log completion. |
| **2. Support / Incident Fix** | Something broke in production | **1 Issue Note (`-issue.md`)** — 5-step root-cause check + fix + test. |
| **3. Small Change** | Clear, bounded tweak to an existing rule (`≤ 15 min` scope) | **1 Task / Commitment** — update the standing `-concept.md` + verify. |
| **4. Improvement / Refactor** | Cleaning up a messy document or workflow without changing external rules | **1 Commitment** — reorganize/simplify so it passes the 15-Minute Test. |
| **5. Innovation / New Capability** | New idea whose value, scope, or design needs evaluation | **Proposal** (options + tradeoffs) $\to$ **Agree** $\to$ **Commitment** $\to$ new **Concept**. |
| **6. Full Project** | Multi-milestone initiative coordinating multiple roles/teams | **1 Cohesive Project Document (`-project.md`)** holding Vision, Roles, Architecture Overview, Milestone Kanban Board, and Release Sign-off in one file by default (splitting out companions *only* when a section exceeds the 15-Minute Rule!). |

> **Kanban WIP Discipline (Macro Modular Attention):** Each person or AI session holds **1 Focused Commitment (`[T]`)** at a time (and at most `≤ 5` parked/warm items). If a critical production emergency (`Priority 5 / 4`) arrives, it explicitly **parks** the current task with a 1-line resume note rather than forcing chaotic multitasking.

### 7.3 The 7-Step Clarity Sequence (`T1 → T7`) for Writing Requirements & Specifications
When creating or overhauling a business process or specification — especially with an AI partner — follow these **seven steps in order**. Skipping ahead (especially picking names or folder structures before knowing what actually happens) is the #1 cause of confused specifications:

1. **Step 1 — Capture the Story Brief & Traceable Requirements (`T1`):**
   Write the **Goal** in one sentence and list the concrete user/business stories. Every requirement (`REQ-01..NN`) must name the **observable Event** that proves it was fulfilled. *(Prevents the Intent Vacuum.)*
2. **Step 2 — Preserve the Native Words (`T2 — Glossary Storming`):**
   Write down the exact words domain experts and customers use, and translate vague IT/corporate labels into real-world business roles (e.g., replace *"Payment Gateway Processor"* with **"Treasury"**; replace *"Inbound Request Handler"* with **"Admissions"**). *(Prevents the Babel Trap.)*
3. **Step 3 — Map the Events & Failure Pivots Using Neutral Placeholders (`T3`):**
   List what happens step by step in chronological order (`Event 1 → Event 2 → Event 3`). For every step, ask: **"What if this fails, and how do we recover?"** While mapping, use temporary neutral placeholders (`Actor A`, `Actor B`) so no one argues about department turf or software systems too early. *(Prevents Premature Bias.)*
4. **Step 4 — Group What Changes Together into 15-Minute Units (`T4`):**
   Group the steps, rules, and information that serve the **same single goal** into candidate modules (`Group M01`, `Group M02`), checking that each group can be understood in **15 minutes**. *(Prevents Fragmentation.)*
5. **Step 5 — Give Each Unit a Concise Name (`T5 — Gravity-Well Naming`):**
   Only *after* a group's purpose and rules are clear, replace `Group M01` with a **Concise Name** — a specific noun with semantic gravity (`RefundLedger`, `CustomerOnboarding`). **Strictly ban Black Hole words:** `Manager`, `Service`, `Processor`, `Helper`, `Util`, `Misc`, `General`.
6. **Step 6 — Write the Linear Script & Run the Aloud Homonym Check (`T6`):**
   Write the process from top to bottom as a clean, readable script of steps, rules, and agreements. Then **read it aloud as a dialogue**: if the same word is used with two different meanings in two places, fix the name immediately. *(Prevents Ambiguity & Density Inversion.)*
7. **Step 7 — Verify Against Real Scenarios (`T7`):**
   Walk concrete test scenarios (both happy paths and failure cases) against the specification and real outcomes before declaring the work accepted. *(Guarantees Unbroken Trust.)*

---

## 8. Two Worked Examples (Zero Code)

### 8.1 Worked Example 1: Unifying `Jira + Confluence + Slack + Git Code` on a Real Initiative
**The Scenario:** A company wants to launch an **Automated Instant Refund** capability for loyal customers.

- **How It Failed Before (`The 4-Silo Mess`):**
  - In **`Slack`**, the VP of Support and a Product Manager debated whether instant refunds apply to orders over `$200` or `$500`. They agreed on `$250` in a thread, which scrolled away.
  - In **`Jira`**, the PM created 18 separate tickets (`REF-101` through `REF-118`) spread across three sprints. `REF-104` said `$200`; `REF-112` (two weeks later) said `$250`.
  - In **`Confluence`**, a Business Analyst wrote a page titled *"Refunds_Process_v2_Draft"* six months ago that still says all refunds require manual manager approval.
  - In **`Git Code`**, a developer read `REF-104`, coded `$200` inside a 2,000-line `OrderManagerService`, and shipped it. Two months later, neither Support, Product, nor their AI assistant knows why customers between `$200` and `$250` are being rejected.

- **How It Works in FLUID + The Forge DKR (`One Concept, One Lifecycle`):**
  1. **Intake (`6-Flow Router`):** The Project/Flow Leader classifies the initiative as a **Bounded Change / Feature Commitment** (`20261115-Instant_Loyalty_Refund-commitment.md`) linked to the standing **`CustomerRefunds-concept.md`**.
  2. **Negotiation (`Slack → Commitment`):** The `$250` threshold and fraud-check failure pivot are proposed in Slack, **ratified (`Agree`)** by the Product Leader, and written directly into the Commitment's **Conditions of Satisfaction (`SC-01`)**.
  3. **Execution & The Upward Melt (`Jira + Confluence + Git United`):**
     - Instead of leaving the rule in a closed ticket, the team heats **`CustomerRefunds-concept.md`** on the anvil and updates the standing **Instant Refund Rule** and its **Verification Scenarios** in place (`D = 0.5`).
     - If business stakeholders prefer reviewing in **Google Docs or Confluence**, the document is exported as a **review-gated projection**, approved via a signed **Slack** review card, merged into the canonical Git-backed `CustomerRefunds-concept.md`, and locked/watermarked so the wiki never drifts from Git.
     - The engineer updates the `CustomerRefunds` code module in the **same Git branch and commit** (`0D` anchor), verified against the exact `$250` scenario (`VG-6` walkthrough + `VG-7` real test).
  4. **The Outcome:** Six months later, anyone (human or AI) who asks *"How do instant refunds work?"* reads **one 10-minute document** (`CustomerRefunds-concept.md`) that is 100% in sync with production — and if they want to know *when and why* `$250` was chosen, the `0D` commit link opens the sealed Commitment from November 15.

---

### 8.2 Worked Example 2: Co-Editing a Bloated Document with an AI Partner
**The Scenario:** An Operations Lead inherits a 35-page Word/Confluence document named **`Operations_Management_And_General_Procedures_FINAL_v4`**. Nobody reads it, new hires make mistakes every week, and when the team feeds it to an AI assistant, the AI gives contradictory answers.

- **Step 1 — Diagnose the Traps:**
  - **Black Hole Name:** `"Operations_Management_And_General_Procedures"` has zero semantic boundary, so five years of unrelated rules were dumped into it (**Dumpster Doc**).
  - **Intent Vacuum & Attention Breach:** There is no stated Purpose at the top, and it mixes **4 unrelated topics** (*Warehouse Receiving*, *Vendor Invoicing*, *Damaged Goods Returns*, and *2023 Holiday Shift Schedules*), totaling `> 25` interacting rules — far above the **15-Minute / `CC ≤ 81` limit**.
- **Step 2 — Apply the Two Gates & Gravity-Well Naming (`T4 → T5`):**
  - Working with the AI partner on **one focus at a time**, the Operations Lead evicts the expired 2023 shift schedules (dead temporal residue) and opens **Gate 1 (Focus Gate)** and **Gate 2 (Ownership Gate)** to split the Dumpster Doc into **three cohesive Concept Documents**, each named with a real-world **Gravity Well**:
    1. `WarehouseReceiving-concept.md` *(Intent: Verify and record inbound physical stock against purchase orders.)*
    2. `VendorSettlement-concept.md` *(Intent: Authorize and settle verified vendor invoices.)*
    3. `DamagedReturns-concept.md` *(Intent: Inspect, credit, and restock or scrap damaged customer returns.)*
- **Step 3 — Enforce High Knowledge Density & Grounded AI Recall (`T6 → T7`):**
  - For each Concept, the AI partner is instructed to:
    1. **Re-read** the raw paragraphs and extract only the active rules, exceptions, and verification checks (stripping 20 pages of repetitive filler down to **3 high-density pages per Concept**).
    2. **Mark provenance** on every rule (`[Re-read from §4.2]` vs. `[Gap detected: what happens if a vendor invoice exceeds the PO by >5%?]`).
    3. Walk the **Aloud Homonym Check** — discovering that *"Receipt"* meant a *physical dock slip* in Receiving but a *bank wire confirmation* in Vendor Settlement, and renaming them **`DockReceipt`** and **`PaymentConfirmation`**.
- **The Outcome:** Each of the three new Concept Documents can be read and verified by a human or AI in **under 10 minutes**. New hires onboard in an afternoon, and the AI assistant answers policy questions with 100% accuracy because its context is bounded, cohesive, and free of contradictions.

---

## 9. The Five Everyday Habits of a FLUID Team

1. **One Concept, One Home** — Organize knowledge by domain Concept (`CustomerRefunds`), never by tool silo or catch-all folders (`Misc`, `General`, `v2_FINAL`).
2. **State the Intent at the Door** — Every document, project, and meeting begins with a 1–2 sentence Purpose. If an item doesn't serve that Purpose, evict it.
3. **Separate "Work in Progress" (`3D` Tickets) from "Standing Truth" (`2D` Concepts)** — Use Commitments to manage changes, and **melt** verified changes upward into the standing Concept Document so no one ever has to excavate closed tickets.
4. **Protect the 15-Minute Focus Budget** — Keep documents readable in 15 minutes (`≤ 7–9` interacting rules), work on **one focused task at a time (`WIP = 1`)**, and split documents *only* when the Two Gates open.
5. **Re-Read the Bedrock; Humans Ratify** — Have AI partners re-read the standing Concept before acting, mark what is *re-read* vs. *inferred*, keep high Knowledge Density (never let slides or screenshots replace editable text), and require human ratification on every Agreement.

---

*FLUID is not just a way to build software; it is a way for humans and AI to think, agree, and evolve knowledge together without losing their minds.*
