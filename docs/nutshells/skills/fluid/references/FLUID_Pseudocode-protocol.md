# FLUID Pseudocode — Specification Protocol for Conceptual Models
**Last_Synced:** 2026-11-10T13:30:00Z
**Dialect_Version:** 2.2 (Linear Steps & First-Class Test Modules)
> Owns the formal syntax, EBNF grammar, Meyer DbC lifecycle, and Conceptual-Model specification rules for FLUID Pseudocode; delegates overarching modularity canon to `FLUID-concept.md` and document suffix typing to `Document-concept.md`.
> Content belongs here only when it specifies formal pseudo-code grammar, scenario testing constructs, or language translation tables.

### Complete Awareness Map
- **Governing Concept (Parent):**
  - `FLUID-concept.md` — Constitutional guidelines, modular cohesion, and distance physics.
- **Related Protocols & Concepts:**
  - `../Modular_Concept/Modular_Concept-concept.md` — Modular Fractal Abstractions, State/Fact/Event triad (§3), and `VG-6`/`VG-7` test execution (§7).
  - `../Methodology/Design/Java-guideline.md` — Java and Spring design, placement, naming, and framework-accidental projection.
  - `../Methodology/Design/Python-guideline.md` — Python design, placement, naming, and framework-accidental projection.
  - `../Methodology/Design/TypeScript-guideline.md` — TypeScript design, placement, naming, and framework-accidental projection.
  - `../Methodology/Design/Kotlin-guideline.md` — Kotlin/JVM design, placement, naming, and framework-accidental projection.
  - `../Methodology/Design/Rust-guideline.md` — Rust design, placement, naming, and runtime-accidental projection.
  - `../Methodology/Design/Cpp-guideline.md` — C++23 design, placement, naming, and runtime/build-accidental projection.
  - `../Modular_Concept/Document/Document-concept.md` — Code substrate binding and companion class molds.

**Authority:** Promoted from Research `202609141356-FLUID_Pseudocode_Cognitive_Specification_Dialect-research` (ratified 2026-09-14).

---

## §1 Intent

Establish an unambiguous, syntax-sparse, and substrate-neutral formal specification dialect that captures 100% of domain behavior, branch decisions, and invariants while abstracting away commodity framework mechanics.

> **Metabolic Migration Policy (`FLUID-concept.md §1.9.2` & `FLUID_SDLC-concept.md §4`):** FLUID Pseudocode v2.2 (`module`, `binds`, `refines`, `lens`, `entity`, `fact`, `event`, `behavior`, `step`, `test ... binds`) is the authoritative formal dialect for all new FLUID Concepts and VG-6 cognitive verifications. **Pseudo-Java** remains a valid transitional dialect for existing specifications; zero disruptive retroactive rewrites are mandated (`INV-SDLC-014`). Provenance: R5 (`202610091745`), R6 (`202610091923`), Linear Steps & Test Modules (`202610231245`).

---

## §2 Foundational Architecture & Ontological Model

1. **Module $\equiv$ Authoritative FLUID Concept:** A Module is the authoritative FLUID Concept itself (Level 4, $D = 1.5$), gathering Data, Behavior, and Intent. Context is not a distinct keyword or kind; every modular abstraction is a context.
2. **The Thread of Intent & Readable Code as a Runbook / Dramatic Dialogue (`INV-COD-004`):** A Module's `behavior` (and its host-language code projection) is an unbroken, linear **Thread of Intent** ($CC_{\text{focus}} \le 81, CC_{\text{map}} \le 81$, comparative $L_v$) that MUST read top-to-bottom like an executable Runbook — or, in our pedagogical theater metaphor, a **movie/theater script** (`Screenplay`) of a dialogue between **Actors** playing **Roles (`Lenses`)** inside a **Scene (`Modular_Concept`)**: (a) `require` sets the opening scene preconditions (`Entry Cut`); (b) named `step Name: { ... }` blocks ($D = 0.3, K_{\text{stack}} \le 2$) mark the sequential narrative beats; (c) collaborators are cast into Character slots by Role (`(character: Lens = actor)`) and exchange immutable `fact`s and `event`s across the boundary; (d) Concise Names carry 100% of the *What* (comments state only non-obvious domain *Why*, §2.11); and (e) reading the behavior aloud must pass the **Homonym Check** (`FLUID_SDLC-concept.md §4` `T6`) as a natural business dialogue.
3. **Owned Behaviors on Shared Local Scope vs. `## §9 Runbook` Projection (and `.fluid` Extension Reservation):** A Module's Dimension 2 is **Behavior**, authored directly as **Behaviors** (`behavior name(...) -> Type { ... }`) in `§3` of `<Name>-concept.md` (the 1D executable script) under ` ```fluid ` fences. When standalone specification files are earned (by complexity tradeoff or parser/runner tooling), they use the reserved **`.fluid`** file extension — never `.txt` and never a `-script.md` suffix — preparing cleanly for dropping "pseudocode" into directly runnable **FLUID scripts** (Author ruling 2026-12-13). Statements are deterministic instructions (`step`, `emit`, `yield`), while the semantically compressed directive surface in `## §9 Runbook` (`Intent + Required Dependencies + Execution Rules`, `Semantic_Compression-concept.md §2`) is the Concept's ambient **Runbook** projection.
4. **Living Lenses & Character Slot Binding:** Contract definitions are declared via `lens Name { ... }` — a focused affordance filter with zero internal state carrying required affordances (signature, no body), provided behaviors (body present, coordinator/query only), scoped constants (`val`), and scoped Sum Facts. Hungarian suffixes (e.g. `-Lens`) are decoupled. Variable parameter declaration or explicit bind acts as the sole architectural act of casting an incoming Actor into a Role (`(character: Lens = actor)`); `Role : Character = Lens : Slot`. Universal declaration-site contract keywords (`implements`/`plays`) are prohibited — the character slot *is* the role, and "role" is reserved exclusively for that collaboration vocabulary.
5. **Distinction Suffix (Impl Naming):** When a focused lens has one or more concrete implementations, each implementation is named `<LensPrefix><DistinctionSuffix>` — the DistinctionSuffix names the *defining characteristic* of that implementation (its role-bearing behavior, provider identity, or physical backing), **not** the transport/mechanism it happens to use and **not** the lifecycle events it emits. Siblings of the same lens share the lens prefix and sort lexicographically by distinction. When a class can itself be the intentional lens and is the sole concrete implementation of a lens whose name already encodes its own distinction, no suffix is appended — the class *is* the lens. This keeps focused lens names free of Hungarian notation while guaranteeing that no two implementation classes collide semantically and that each sibling is discoverable under its lens prefix.
6. **Decoupled Contract Lifecycle (Meyer DbC):** 
   - `invariant`: Authoritative object state health, checked on demand at cell boundaries. **Legal target: owned `entity` internal state of this module or enclosing module scope only.** Asserting on a behavior parameter or a borrowed collaborator is a *Ghost Invariant* and is prohibited (`INV-SFE-006`).
   - `require`: Admission guard before local-scope state mutates (at thread entry or pre-mutation step boundary). **Legal target: parameters and borrowed `lens` affordances.**
   - `ensure`: Resolution covenant before thread yield (supports `old(...)` expressions). **Legal target: owned `entity` internal state and the yielded value.** A covenant inspecting a borrowed collaborator's private state is a *Ghost Covenant*; the collaborator protects its own invariant (Tell-Don't-Ask).
7. **Unified Assertion Spectrum:** `invariant`, `require`, `ensure`, and `assert` are identical assertion primitives distinguished solely by lifecycle trigger scope.
8. **First-Class Test Modules (`test Name binds TargetModule`):** Under the Unified Module Ontology, tests are not an alien grammar construct. A test is a specialized modular context (`test Name binds TargetModule { ... verify ... }`) that inherits enclosing module scope, binds collaborators to concrete facts via lossless literals ($T = 0$), executes the target behavior, and verifies terminal outcomes and emitted event traces without synthetic reflection mocks. The retired `scenario ... refines` syntax is superseded.
9. **Convention Over Configuration:** The universal Channel family (`Telemetry`, `Outbox`, `Queue`) and default routing (Milestones $\to$ `telemetry`; Outcomes $\to$ `outbox` + `telemetry`) are pre-bound on the root `module Module` by convention.
10. **Cascading Scope (Hierarchical DRY):** Leaf modules inherit bindings, shared domain facts, enterprise policies, and global invariants from enclosing modules via `module M binds Parent { ... }` (absorbing `in`).
11. **Detail-Only Commenting Invariant:** Code and pseudocode comments MUST add necessary domain details, business rules, or non-obvious constraints. Comments MUST NOT reword method signatures or decorate code with architectural synonyms.
12. **Peer Behavior & Flat Scope Invariant:** Behaviors are declared strictly at the module level as peers sharing the module's local scope. Nested behavior declarations (`behavior` inside `behavior`) are prohibited to prevent hidden stack capture, variable shadowing, and unmeasured complexity ($CC \le 81$). Reusable subroutines are authored as peer behaviors on the module; local inline closures are bound via `val fn = (params) => expr` lambdas; and linear narrative chapters are structured using in-place `step Name: { ... }` blocks. Step blocks share the behavior's stack frame without block isolation—variables declared via `val` within a step remain in scope and reachable by downstream steps within that behavior, so any un-collapsed live `val`/`var` carried across steps widens the downstream **Entry Cut / Exit Cut** (`FLUID-concept.md §2.4.2`).
13. **Scoped Aliasing (Zero-Distance Disambiguation):** Local `alias Qualified.Type as LocalType` declared within an enclosing module resolves homonyms, namespace collisions, and legacy transitions at zero distance ($D = 0.1$) without Hungarian identifier prefixes.
14. **Language-Level Introspection (`nameof`, `stack()`):** Compile-time symbolic reflection (`nameof(Module.behavior)`) eliminates fragile magic strings in UCP CommandKeys and telemetry; `this.module` and `this.behavior` reify ambient coordinates; and `stack()` returns an immutable sequence of call frames (`CallFrame`) for 100% trace accountability.
15. **First-Class Typed Aspects (Unified `around` Advice):** Cross-cutting concerns are declared via `aspect Name` with explicit pointcuts (`pointcut P = [M.b]`) and typed `around` advice behaviors mimicking target signatures. Invoking `proceed(...)` forwards execution to the target. Modules declare aspect boundaries explicitly (`module M uses [Aspect]`) or attach at module boundaries (`attach Aspect to [M.b]`).
16. **The Named Block Module Invariant ($CC = (E + C)^2 \le 81$):** Within an unbroken behavior thread, Cognitive Complexity is governed by the universal formula $CC = (E + C)^2$. A module requires an explicit boundary and a Concise Name. An isolated statement is an elemental unit. A grouped, named block statement (`step Name: { ... }`) possesses an explicit boundary (`{ ... }`) and a Concise Name (`Name`), qualifying as a Level 1 Local Module ($D = 0.3$) that collapses its internal statements into a single active Element ($E = 1$) at the behavior zoom level iff it satisfies the six Module properties (identity, cohesion, boundary, contract with visible inputs/outputs, cognitive containment, and fractal form). Loose, un-bounded statements cannot collapse and each count as an active elemental module ($E = 1$).
17. **Control Flow as Coupling ($C$):** Control structures balance modular element collapse against control coupling ($C$): loops collapse collection cardinality into $E = 1$ coupled to loop control ($C_{\text{loop}} = 1$ or $2$); `if-else` branches introduce two branch modules coupled by 1 predicate ($E = 2, C = 1 \implies CC = 9$); multi-way `switch` counts $K$ named case modules coupled by 1 selector ($E = K, C = 1$). Bounded by Miller's human verification ceiling: $E + C \le 9 \implies CC \le 81$. Branching or switching over $\ge 9$ active units breaches the ceiling, prompting architectural evaluation of alternatives (e.g. decision maps, table-driven routing, or strategy polymorphism).
18. **The Network Cliff Isolation Law:** Remote network calls with retry/trap resilience ($D = 22.0$) MUST be encapsulated within an explicit named `step` block; loose network cliffs floating in behavior execution are prohibited.
19. **The State / Fact / Event Ontological Triad & Managed Mutations:** Three distinct kinds MUST NOT be conflated under one keyword:
    - `entity Name(...)`: **owned mutable internal state** — present tense $S(t)$, identity plus mutable attributes, defended by authoritative `invariant`. Declared only in the module that owns it. Declaring `entity TypeName(...)` introduces the singleton state instance `typeName` (lowerCamelCase) into the module's lexical scope, reachable directly by authoritative `invariant`s, behaviors, and step blocks (`typeName.field`). Under the **Managed Mutations Law** (`INV-UMO-004`), entity fields default to `var`; `val` is the explicit freeze marker for non-identity fields.
    - `fact Name(...)`: **immutable value record** — a deep-copy snapshot binding a point in time to module state; a timeless handshake carrying no temporal momentum. Admits arithmetic `OperatorExt` and Sum variants (`fact Status : Text = Active = "A" | Suspended = "S"`, §2.28); it declares **no affordances**, so no method may be invoked on a `fact` — a query method on a fact is an interface leak (**Fact Snapshot Law**). Derived values live as module peer behaviors or lens provided behaviors; collection queries (`.filter()`, `.isNotEmpty()`) are collection affordances, never fact affordances.
    - `event Name(...)`: **temporal transition signal** — past tense $\Delta S(t)$, emitted to a bound channel instance, carrying facts as payload and awakening downstream reaction.
    Borrowed mutability is never an `entity`: it is a `lens` over state owned elsewhere (**Role Relativity**). The same concept is an `entity` inside its owning module and a `lens` at every consuming interface — one name, two projections, zero mapping tables.
20. **Parallel State-Trace Cohesion Law:** Inside an authoritative cell, mutable internal state and the intent trace are **orthogonal parallel concerns**; neither subsumes the other. A terminal step advances owned state (`account.balance = ...`) **and** emits its `event` within one atomic local commitment (`INV-SFE-001`, `INV-SFE-005`). Replacing internal state with event replay starves admission guards ($D = 22.0$); replacing the trace with in-place overwrite produces temporal amnesia.
21. **The Module Singleton Law (Concept + Object Pair, `INV-UMO-001`):** Every module declaration introduces a definition face (PascalCase `Name`, the Concept) and a default object face (lowerCamelCase `name`, the singleton cell). An instance of a module is itself a module that binds the singleton and owns its attributes; `bind x = X(cfg)` desugars to an anonymous refinement module.
22. **The Structural Dyad (`refines` and `binds`, `INV-UMO-005`):** Structural relations between modules are strictly two: **`refines`** (lineage — single genome inheritance; inheritance as redefinition of what is bound) and **`binds`** (composition — absorbing `in`; containment *is* composition). Multiple module inheritance is prohibited.
23. **Kind Before Qualifier (`INV-UMO-003`):** Semantic distinctions are carried by concept kind (`entity`/`fact`/`event`/`lens`; `val`/`var`), never by modifier stacks. A qualifier keyword is admitted only when orthogonal to every kind (`shared` passes; `final`, `volatile`, `transient` fail).
24. **Shared Authority (`INV-UMO-008`):** `shared` members (entities, facts) exist once, on the declaring singleton cell. Every cell of the lineage refers to the same copy. Writes pass strictly through the declaring singleton's behaviors (single-writer authority).
25. **No Parallel Universes Law (`INV-UMO-002`):** Every architectural construct is expressible in the language itself: contexts, channels, and policies are modules or bindings — never bare keyword exceptions.
26. **Living Lens Law (`INV-LLP-001`):** A `lens` is a focused affordance filter with zero internal state. It declares **required affordances** (signatures without bodies), **provided helper behaviors** (bodies present — coordinator/query only, never mutating local state), scoped constants (`val`), and scoped Sum Facts. Lenses refine lenses fractally (`lens Gold refines Base`). Restricting contracts to pure signatures is prohibited; a lens may not declare `entity`.
27. **Character Slot Role Separation (`INV-LLP-002`):** The keyword `lens` names the contract filter; the character slot names the Role played in the collaboration (`Role : Character = Lens : Slot`). The `role` keyword is retired from the grammar; "role" survives solely as character-slot collaboration vocabulary.
28. **Mapped Sum Fact Law (`INV-LLP-003`):** A finite closed set of domain alternatives is an immutable `fact` using disjunction — payload variants carry variant-specific fields without `null` pollution (`fact AuthResult = Approved(code: Text) | Declined(reason: Text) | Timeout`), and scalar-mapped variants bridge symbolic Concise Names to physical storage scalars (`fact Status : Text = Active = "A" | Suspended = "S"`), with fail-closed reverse parsing. Dedicated `enum` classes and monomorphic `null` fields are prohibited.
29. **Lossless Map-to-Fact Projection Law (`INV-LLP-004`):** `{ k: v }` maps and `[ a, b ]` arrays are first-class literals isomorphic to JSON. A key-value map is structurally isomorphic to a Fact schema and projects directly into a Fact, Entity, or scenario lens actor at contract interfaces without intermediary DTO classes or reflection mappers ($T = 0$). Named argument lists and map literals are equivalent expressions.
30. **Tri-Substrate Graph & Cycle Law (`INV-LLP-005`):** Facts, Entities, and References transition deterministically across Code, String (JSON/JSON-Ref), and Binary (CBOR Tag 28/29). Bidirectional circular references are first-class via explicit `ref` identity pointers (`var peer: ref Node?`); identity-tracked serialization terminates in $O(V+E)$ without recursion overflow.
31. **Polymorphic Variant Discrimination (`INV-LLP-006`):** Polymorphic collections serialize concrete variants with the concise domain discriminator (`"type": "CreditCard"`). Fully-qualified classpaths (`Id.CLASS`) are prohibited — they are a remote-code-execution deserialization vector. Unknown variants fail closed.
32. **Mutable-by-Default Collection Physics (`INV-LLP-007`):** Collections within module local scope are mutable by default (`+=`, in-place updates, $D = 0.5$) under Local Scope Encapsulation and single-writer authority. Immutability is enforced at the Contract Interface via Fact snapshots, not by persistent tree copying inside working cells.
33. **Direct Collection Query Affordances (`INV-LLP-008`):** Pure query affordances (`.filter()`, `.map()`, `.find()`, `.sum()`, `.count`, comprehension loops `for x in xs where p`) exist natively on collections. Separate disposable pipeline abstractions (`Stream<T>`), entrance taxes (`.stream()`), and exit taxes (`.collect()`) are prohibited.

---

## §3 Formal Grammar (EBNF)

```ebnf
(* ========================================================================= *)
(* FLUID PSEUDOCODE FORMAL GRAMMAR                                          *)
(* ========================================================================= *)

(* --- Lexical Terminals --- *)
PascalCaseIdent  ::= [A-Z][a-zA-Z0-9_]*
CamelCaseIdent   ::= [a-z][a-zA-Z0-9_]*
Identifier       ::= PascalCaseIdent | CamelCaseIdent
StringLiteral    ::= '"' [^"\\]* '"'
IntLiteral       ::= [0-9]+
DecLiteral       ::= [0-9]+ ("." [0-9]+)? ("e" | "E") [+-]? [0-9]+ [dD]
                   | [0-9]+ ("." [0-9]+)? [dD]
                   | [0-9]+ "." [0-9]+
FloatLiteral     ::= [0-9]+ ("." [0-9]+)? [fF]
                   | [0-9]+ ("." [0-9]+)? ("e" | "E") [+-]? [0-9]+ [fF]?
DurationLiteral  ::= [0-9]+ ("ms" | "s" | "m" | "h" | "d")

(* --- Primitive Lattice --- *)
PrimitiveType    ::= "Truth" | "Text" | "Int" | "Dec" | "Float"
                   | "Date" | "Instant" | "Duration" | "Id" | "Void"

TypeRef          ::= PrimitiveType
                   | PascalCaseIdent
                   | PascalCaseIdent "[" TypeRef "]"
                   | "ref" PascalCaseIdent                (* identity pointer — cycle-safe across substrates (INV-LLP-005) *)
                   | TypeRef "[]"
                   | "Seq" "[" TypeRef "]"
                   | "Map" "[" TypeRef "," TypeRef "]"
                   | TypeRef "?"

(* --- Top-Level Declarations --- *)
CompilationUnit  ::= ModuleDecl | AspectDecl | TestDecl

ModuleDecl       ::= "module" PascalCaseIdent ( "binds" PascalCaseIdent )? ( "refines" PascalCaseIdent )? ( "uses" "[" AspectList "]" )? "{" ModuleMember* "}"
AspectList       ::= PascalCaseIdent ( "," PascalCaseIdent )*

ModuleMember     ::= InvariantStmt
                   | LensDecl
                   | EntityDecl
                   | FactDecl
                   | EventDecl
                   | BehaviorDecl
                   | TestDecl
                   | AliasDecl
                   | AttachDecl
                   | ModuleDecl
                   | BindStmt
                   | "shared" ( EntityDecl | FactDecl )

InvariantStmt    ::= "invariant" Expr

(* --- Aliasing & Attachment --- *)
AliasDecl        ::= "alias" QualifiedIdent "as" PascalCaseIdent
QualifiedIdent   ::= PascalCaseIdent ( "." PascalCaseIdent )*
AttachDecl       ::= "attach" PascalCaseIdent "to" "[" PointcutTargetList "]"

(* --- Aspects & Pointcuts --- *)
AspectDecl       ::= "aspect" PascalCaseIdent ( "binds" PascalCaseIdent )? "{" AspectMember* "}"
AspectMember     ::= PointcutDecl | AdviceDecl | InvariantStmt
PointcutDecl     ::= "pointcut" PascalCaseIdent "=" "[" PointcutTargetList "]"
PointcutTargetList ::= PointcutTarget ( "," PointcutTarget )*
PointcutTarget   ::= PascalCaseIdent "." ( CamelCaseIdent | "*" )

AdviceDecl       ::= "advice" "around" CamelCaseIdent "(" ParameterList? ")" ( "->" TypeRef )? "{" BehaviorBody "}"

(* --- Living Lenses, Owned State, Facts & Events --- *)
(* Lens: focused affordance filter, zero internal state (INV-LLP-001). Absence of a body
   marks a required affordance; presence of a body marks a provided behavior
   (coordinator/query only). Scoped `val` constants and scoped Sum Facts are legal
   LensMembers; `entity` is not. *)
LensDecl         ::= "lens" PascalCaseIdent ( "refines" PascalCaseIdent )? "{" LensMember* "}"
LensMember       ::= LensAffordance | BehaviorDecl | ValDecl | FactDecl
LensAffordance   ::= CamelCaseIdent "(" ParameterList? ")" ( "->" TypeRef )?

(* Owned mutable internal state: the ONLY legal target of a sovereign `invariant` *)
EntityDecl       ::= "entity" PascalCaseIdent "(" EntityFieldList? ")"
EntityFieldList  ::= EntityField ("," EntityField)*
EntityField      ::= ( "val" | "var" )? CamelCaseIdent ":" TypeRef

(* Immutable value record — a deep-copy snapshot; a timeless handshake.
   Arithmetic operators and Sum variants only; NO affordances (Fact Snapshot Law).
   Sum Facts bridge symbolic Concise Names to payload shapes and/or wire scalars (INV-LLP-003):
     fact Status : Text = Active = "A" | Suspended = "S"
     fact AuthResult = Approved(code: Text) | Declined(reason: Text) | Timeout *)
FactDecl         ::= "fact" PascalCaseIdent ( "(" FactFieldList? ")" )?
                     ( ":" PrimitiveType )?
                     ( "=" FactVariantList )?
                     OperatorExt?
FactFieldList    ::= FactField ("," FactField)*
FactField        ::= CamelCaseIdent ":" TypeRef ( "=" Literal )?
FactVariantList  ::= FactVariant ( "|" FactVariant )*
FactVariant      ::= PascalCaseIdent ( "(" FactFieldList? ")" )? ( "=" Literal )?
OperatorExt      ::= "over" "{" OperatorDef ("," OperatorDef)* "}"
OperatorDef      ::= ("+" | "-" | "*" | "/") ( "by" TypeRef )?

(* Temporal transition signal emitted to a channel; awakens downstream reaction *)
EventDecl        ::= "event" PascalCaseIdent "(" FactFieldList? ")"

(* --- Module Behaviors --- *)
BehaviorDecl     ::= "behavior" CamelCaseIdent ( "refines" BehaviorRef )? "(" ParameterList? ")" ( "->" TypeRef )? "{" BehaviorBody "}"
BehaviorRef      ::= ( PascalCaseIdent "." )? CamelCaseIdent

ParameterList    ::= Parameter ("," Parameter)*
Parameter        ::= CamelCaseIdent ":" TypeRef

BehaviorBody     ::= Statement*

Statement        ::= ValDecl
                   | VarDecl
                   | AssignStmt
                   | RequireStmt
                   | EnsureStmt
                   | StepStmt
                   | EmitStmt
                   | YieldStmt
                   | ProceedStmt
                   | ForStmt
                   | WhileStmt
                   | SwitchStmt
                   | AttemptTrapStmt
                   | CallStmt
                   | Expr

ValDecl          ::= "val" CamelCaseIdent ( ":" TypeRef )? "=" Expr
VarDecl          ::= "var" CamelCaseIdent ( ":" TypeRef )? "=" Expr
AssignStmt       ::= ( Identifier | MemberAccessExpr ) "=" Expr
RequireStmt      ::= "require" Expr ( "else" "fail" ( PascalCaseIdent "(" ArgumentList? ")" | StringLiteral ) )?
EnsureStmt       ::= "ensure" Expr
StepStmt         ::= "step" ( PascalCaseIdent | CamelCaseIdent | StringLiteral ) ":" ( "{" Statement* "}" | Statement+ )
ForStmt          ::= "for" CamelCaseIdent "in" Expr ( "where" Expr )? "{" Statement* "}"
WhileStmt        ::= "while" Expr "{" Statement* "}"
SwitchStmt       ::= "switch" Expr "{" CaseClause+ DefaultClause? "}"
CaseClause       ::= "case" ( PascalCaseIdent | Literal ) ":" ( "{" Statement* "}" | Statement )
DefaultClause    ::= "default" ":" ( "{" Statement* "}" | Statement )
AttemptTrapStmt  ::= "attempt" "{" Statement* "}"
                     ( "trap" "(" PascalCaseIdent ( CamelCaseIdent )? ")" "{" Statement* "}" )+
EmitStmt         ::= "emit" PascalCaseIdent ( "(" ArgumentList? ")" )? ( "on" ChannelTarget )?
ChannelTarget    ::= CamelCaseIdent | "[" CamelCaseIdent ("," CamelCaseIdent)* "]"
YieldStmt        ::= "yield" Expr
ProceedStmt      ::= ( "val" CamelCaseIdent "=" )? "proceed" "(" ArgumentList? ")"
CallStmt         ::= Expr "." CamelCaseIdent "(" ArgumentList? ")"

(* --- Expressions & Resilience --- *)
Expr             ::= LogicalOrExpr
LogicalOrExpr    ::= LogicalAndExpr ( "or" LogicalAndExpr )*
LogicalAndExpr   ::= EqualityExpr ( "and" EqualityExpr )*
EqualityExpr     ::= RelationalExpr ( ( "==" | "!=" ) RelationalExpr )*
RelationalExpr   ::= AdditiveExpr ( ( "<" | "<=" | ">" | ">=" ) AdditiveExpr )*
AdditiveExpr     ::= MultiplicativeExpr ( ( "+" | "-" ) MultiplicativeExpr )*
MultiplicativeExpr ::= UnaryExpr ( ( "*" | "/" ) UnaryExpr )*

UnaryExpr        ::= "not" UnaryExpr | "-" UnaryExpr | PrimaryExpr

PrimaryExpr      ::= Literal
                   | NameOfExpr
                   | AmbientContextExpr
                   | StackIntrospectExpr
                   | DynamicResolveExpr
                   | OldExpr
                   | RetryTrapExpr
                   | IfExpr
                   | LambdaExpr
                   | CallExpr
                   | MemberAccessExpr
                   | Identifier
                   | "(" Expr ")"

NameOfExpr          ::= "nameof" "(" SymbolPath ")"
SymbolPath          ::= PascalCaseIdent ( "." CamelCaseIdent )? | CamelCaseIdent
AmbientContextExpr  ::= "this" "." ( "module" | "behavior" | "line" )
StackIntrospectExpr ::= "stack" "(" ")"
DynamicResolveExpr  ::= "resolveRole" "(" Expr ")"

OldExpr          ::= "old" "(" Expr ")"
RetryTrapExpr    ::= "retry" "(" ( PascalCaseIdent | CamelCaseIdent ) ")" "{" Statement* "}" 
                     ( "trap" "(" PascalCaseIdent ( CamelCaseIdent )? ")" "{" Statement* "}" )?

IfExpr           ::= "if" Expr ( "{" Statement* "}" | YieldStmt )
                     ( "else" ( "{" Statement* "}" | YieldStmt | IfExpr ) )?

LambdaExpr       ::= ( CamelCaseIdent | "(" ParameterList? ")" ) "=>" ( Expr | "{" Statement* "}" )
CallExpr         ::= ( Identifier | MemberAccessExpr ) "(" ArgumentList? ")"
ArgumentList     ::= Argument ("," Argument)*
Argument         ::= ( CamelCaseIdent ":" )? Expr
MemberAccessExpr ::= PrimaryExpr "." CamelCaseIdent

(* --- First-Class JSON-Isomorphic Literals (INV-LLP-004) --- *)
(* Lossless projection: a MapLiteral passed to a Fact, Entity, or Lens name projects
   directly into that kind at the contract interface — Item({ sku: "B", price: 9.0 }) is
   equivalent to Item(sku: "B", price: 9.0). Projected into a Lens, the map binds a
   scenario actor whose required affordances return the mapped constants. No DTO
   layer, no reflection mappers. *)
ArrayLiteral     ::= "[" ( Expr ( "," Expr )* )? "]"
MapLiteral       ::= "{" ( MapEntry ( "," MapEntry )* )? "}"
MapEntry         ::= ( StringLiteral | Identifier ) ":" Expr

Literal          ::= IntLiteral | DecLiteral | FloatLiteral | DurationLiteral
                   | StringLiteral | ArrayLiteral | MapLiteral
                   | "true" | "false" | "null" | "now()"

(* --- Native Collection & Substrate Affordances (semantic registry) --- *)
(* Collections are mutable by default in local scope (+=, in-place; INV-LLP-007).
   Pure queries are native MemberAccessExpr calls (INV-LLP-008):
     .filter(pred)  .map(fn)  .find(pred)  .sum(fn)  .count  .isEmpty()  .isNotEmpty()
   Comprehension filter: for x in xs where pred { ... }. Stream-style wrappers,
   entrance taxes (.stream()) and exit taxes (.collect()) are prohibited.
   Substrate transitions (INV-LLP-005): x.toJson(), x.toBinary(), Type.from(payload) —
   identity-tracked, cycle-safe ($ref / CBOR Tag 28/29), O(V+E) termination.
   Polymorphic payloads discriminate by concise variant name ("type": "CreditCard");
   FQCN discriminators are prohibited (INV-LLP-006). *)

(* --- Test Modules, Binds & Verification Blocks --- *)
TestDecl         ::= "test" PascalCaseIdent "binds" PascalCaseIdent "{" TestMember* "}"
                   | ScenarioDecl                                 (* transitional legacy compatibility *)
TestMember       ::= BindStmt | ValDecl | VerifyBlock
VerifyBlock      ::= "verify" ( CallExpr )? "{" AssertStmt* "}"

ScenarioDecl     ::= "scenario" PascalCaseIdent "refines" CamelCaseIdent "{" ScenarioMember* "}"
ScenarioMember   ::= BindStmt | PostBlock
BindStmt         ::= "bind" CamelCaseIdent ( ":" TypeRef )? "=" Expr
                   | "bind" CamelCaseIdent "=" PascalCaseIdent
                   | "bind" CamelCaseIdent "=" PascalCaseIdent "(" ArgumentList? ")"
                   | "bind" CamelCaseIdent "=" PascalCaseIdent "{" InlineMember* "}"
InlineMember     ::= InlineLensImpl | EntityDecl | BindStmt
InlineLensImpl   ::= CamelCaseIdent "(" ParameterList? ")" ( "=>" Expr | "=>" "fail" "with" PascalCaseIdent ( "(" ArgumentList? ")" )? )

PostBlock        ::= "post" "{" AssertStmt* "}"
AssertStmt       ::= "assert" Expr
                   | "assert" "emitted" PascalCaseIdent ( "(" ArgumentList? ")" )? ( "on" ChannelTarget )?
                   | "assert" "not" "emitted" PascalCaseIdent ( "on" ChannelTarget )?
                   | "assert" "failed" "with" PascalCaseIdent
```

---

## §4 The Canonical Reference Behavior Specification

```fluid
module RetailCommerce {
    bind paymentGatewayPolicy = Policy({
        retry: 3,
        backoff: exponential(200ms),
        on: [NetworkTimeout, GatewayTimeout]
    })
}

module SalesOrder binds RetailCommerce {

    lens Inventory {
        reserveItems(orderLines: OrderLine[]) -> StockReservation
        cancelReservation(reservation: StockReservation)
    }

    lens Treasury {
        authorizePayment(orderId: Id, amount: Dec, method: PaymentMethod) -> PaymentAuthorization
    }

    fact OrderLine(sku: Text, quantity: Int, unitPrice: Dec)
    fact StockReservation(id: Id, expiresAt: Instant)
    fact PaymentAuthorization(code: Text, amount: Dec)
    fact ConfirmedOrder(id: Id, customerId: Id, items: OrderLine[], total: Dec, placedAt: Instant)

    event StockReserved(orderId: Id, reservationId: Id)
    event PaymentAuthorized(orderId: Id, authCode: Text, amount: Dec)
    event StockHoldReleased(orderId: Id, reservationId: Id, reason: Text)
    event OrderConfirmed(order: ConfirmedOrder)

    behavior placeOrder(
        customerId: Id,
        orderLines: OrderLine[],
        paymentMethod: PaymentMethod,
        inventory: Inventory,
        treasury: Treasury
    ) -> ConfirmedOrder {

        require orderLines.isNotEmpty() else fail "Cannot place empty order"
        require paymentMethod.isValid() else fail "Payment method invalid"

        val orderId = mintOrderId()
        val orderTotal = orderLines.sum(line => line.quantity * line.unitPrice)

        step ReserveStock:
        val reservation = inventory.reserveItems(orderLines)
        emit StockReserved(orderId, reservation.id)

        step AuthorizePayment:
        val authorization = retry(paymentGatewayPolicy) {
            treasury.authorizePayment(orderId, orderTotal, paymentMethod)
        } trap (GatewayTimeout error) {
            inventory.cancelReservation(reservation)
            emit StockHoldReleased(orderId, reservation.id, reason: "Payment gateway timeout")
            fail TreasuryUnavailable("Payment processor unreachable", cause: error)
        }
        emit PaymentAuthorized(orderId, authorization.code, orderTotal)

        step ConfirmOrder:
        val confirmedOrder = ConfirmedOrder(orderId, customerId, orderLines, orderTotal, placedAt: now())
        emit OrderConfirmed(confirmedOrder)

        ensure confirmedOrder.id == orderId
        ensure confirmedOrder.total == orderTotal
        yield confirmedOrder
    }
}

test PlaceOrderHappyPath binds SalesOrder {
    bind inventory = Inventory({
        reserveItems: { id: "RES-101", expiresAt: now() + 15m }
    })
    bind treasury = Treasury({
        authorizePayment: { code: "AUTH-88", amount: 150.00 }
    })

    val lines = [{ sku: "BOOK-FLUID", quantity: 1, unitPrice: 150.00 }]
    val card = { type: "CARD", token: "tok_visa_valid" }

    verify placeOrder("CUST-42", lines, card, inventory, treasury) {
        assert confirmedOrder.id.isNotEmpty()
        assert confirmedOrder.total == 150.00
        assert emitted StockReserved(reservationId: "RES-101")
        assert emitted PaymentAuthorized(authCode: "AUTH-88")
        assert emitted OrderConfirmed(orderId: confirmedOrder.id)
    }
}

test PlaceOrderGatewayTimeoutRecovery binds SalesOrder {
    bind inventory = Inventory({
        reserveItems: { id: "RES-101", expiresAt: now() + 15m },
        cancelReservation: { }
    })
    bind treasury = Treasury {
        authorizePayment(...) => fail with GatewayTimeout("Network cliff timed out")
    }

    val lines = [{ sku: "BOOK-FLUID", quantity: 1, unitPrice: 150.00 }]
    val card = { type: "CARD", token: "tok_visa_valid" }

    verify placeOrder("CUST-42", lines, card, inventory, treasury) {
        assert failed with TreasuryUnavailable
        assert emitted StockHoldReleased(reason: "Payment gateway timeout")
    }
}
```

---

## §5 Host Translation Guideline Index

This protocol owns the substrate-neutral construct spine and requires every
promoted host-language guideline to provide one complete deterministic
translation table over that spine. The language guideline owns its mappings,
placement, casing, contract-fidelity rules, and framework accidentals; this
protocol owns reachability, cross-language completeness, and evidence-derived
generic translation recommendations.

| Language | Canonical Guideline | Translation Table |
| :--- | :--- | :--- |
| Java 17+ | `Java-guideline.md` | §6 Deterministic Host Translation |
| Python 3.11+ | `Python-guideline.md` | §6 Deterministic Host Translation |
| TypeScript 5.9+ | `TypeScript-guideline.md` | §6 Deterministic Host Translation |
| Kotlin 2.2+ / JVM 17+ | `Kotlin-guideline.md` | §6 Deterministic Host Translation |
| Rust 1.85+ / Edition 2024 | `Rust-guideline.md` | §6 Deterministic Host Translation |
| C++23 | `Cpp-guideline.md` | §6 Deterministic Host Translation |

Do not add a new language column here. Forge that language's guideline and table,
then add one reference row above.

### 5.1 Generic Cross-Language Translation Recommendations

The six authoritative language tables demonstrate the following common
recommendations. This table is a host-independent projection invariant, not a
replacement for concrete syntax: a mechanical implementation MUST follow its
language guideline above and use this table only to preserve shared intent.

**Synthesis and revalidation contract:**

1. A generic recommendation requires compatible evidence from every promoted
   language guideline in the index.
2. Generic rows describe shared intent and decision axes; they never copy one
   host's syntax or average incompatible mechanisms.
3. When hosts differ, the generic row names the decision the host must make and
   leaves the concrete choice to the language guideline.
4. The language guideline is authoritative for syntax, casing, placement,
   ownership representation, runtime/framework mechanics, and exceptions.
5. Every language guideline maps the exact complete construct spine. Adding a
   promoted language requires row-by-row revalidation of this table; incompatible
   new evidence refines the generic recommendation rather than rewriting a valid
   language-specific mapping.
6. A missing construct, silent language exception, or host-specific token in the
   generic columns fails cross-language completeness.

| FLUID Pseudocode Construct | Common Cross-Language Recommendation | Language-Specific Decision |
| :--- | :--- | :--- |
| `module Name { ... }` | One same-named cohesive mechanical unit at the mirrored Concept coordinate carrying a (Concept + Object) Pair (definition face + singleton instance handle) | Select the host's lowest-distance stateful type, module/namespace behavior set, Fact, or Role form; never add a dummy owner. |
| `module Name binds Parent` | Composition and scope conduit inheriting parent bindings and shared scope | Select host module import, composition reference, or DI container wiring. |
| `module Name refines Parent` | Single lineage genome specialization inheriting definition and behaviors | Select host class inheritance, trait extension, or prototype derivation. |
| `shared entity / fact` | Definition-scope member living once on the declaring Concept singleton | Select host `static` field, companion object member, or module-level variable. |
| `bind x = Concept(cfg)` | Named instance bind owning fresh internal state | Select host prototype instantiation, factory call, or prototype-scoped bean. |
| `bind x = Concept` | Named object bind adopting the shared singleton cell | Select host singleton injection, static reference, or singleton-scoped bean. |
| `lens Name { ... }` | One named Contract mechanism owned by the consuming Concept; required affordances and provided behaviors travel together | Select structural/nominal and static/runtime dispatch deliberately; do not create Lens/`Impl` pairs reflexively. Provided behaviors project onto the host's default-method mechanism (Java/Kotlin interface bodies, Rust trait defaults); hosts without one select the guideline's ruled fallback. Character slot binding occurs at parameter/bind declaration. |
| `entity Name(f1: T, ...)` | One owned mutable state type colocated with the sovereign `invariant` that defends it; fields default to `var`, with `val` for explicit freeze | Use the host's identity-bearing stateful type (aggregate/root); never project an `entity` onto an immutable record, and never expose its fields across a module boundary — consumers receive a `lens`. |
| `behavior name(...) -> T` | One owned callable colocated with the state/invariant it governs | Preserve the ratified behavior identity/signature and choose instance/module/free form from state ownership. |
| `fact Name(f1: T, ...)` | One named value-oriented Fact admitted through its invariant boundary; an affordance-free deep-copy snapshot | Use the host's immutable/readonly/value form; account explicitly for shallow mutability and borrowed wire forms. A `fact` carries no affordances — never project it onto a type whose methods are invoked; derived queries live as module behaviors or lens provided behaviors. |
| `fact Name : P = V1 = s1 \| V2 = s2` | Mapped Sum Fact: closed alternatives bridging symbolic Concise Names to wire/storage scalars with fail-closed reverse parsing | Select the host's enum/sum type with explicit scalar mapping; never persist ordinals, never boilerplate a class-based enum, never pollute variants with monomorphic `null` payloads. |
| `{ k: v }` / `[ a, b ]` | First-class JSON-isomorphic literals; maps project directly into Fact/Entity/Lens schemas at contract interfaces ($T = 0$) | Select the host's native literal or immutable factory form; DTO classes and reflection mappers for wire data are prohibited. |
| `ref Name` | Identity pointer preserving bidirectional cycles across Code/String/Binary substrates | Select the host's identity reference with cycle-safe serialization (identity-tracked `$ref`, CBOR Tag 28/29, $O(V+E)$); never sever graph navigation, never recurse untracked. |
| `.filter()` / `.map()` / `.find()` / `.sum()` | Pure query affordances native to collections; comprehension `for x in xs where p` | Project onto the host's idiomatic query mechanism; preserve in-scope mutability and return the host's live collection form — entrance/exit pipeline taxes are accidental, never contractual. |
| `event Name(f1: T, ...)` | One named temporal transition signal delivered through a bound channel Role | Use the host's immutable event/message record; keep the domain name stable across wire, log, and test. Never collapse an `event` into the `fact` type it carries. |
| `Dec` / `DecLiteral` (`100.00`) | Exact decimal Contract constructed from representation-preserving input | Never map `Dec` to binary float; select the language's approved decimal implementation or proven scaled-integer Fact. |
| `Float` / `FloatLiteral` (`0.75f`) | Native binary floating-point type | Preserve that `Float` is approximate and distinct from `Dec`. |
| `nameof(Symbol)` | Host symbolic-name facility for diagnostics | Stable Event/external identity uses an explicit owned symbol when reflection, mangling, or minification is unstable. |
| `this.module` / `this.behavior` | Host source/reflection coordinate for diagnostics | Use explicit owned symbols for stable cross-substrate identity when runtime names are absent or unstable. |
| `stack()` | Host diagnostic stack/backtrace facility behind a runtime adapter when needed | Stack shape is diagnostic and runtime-specific; never make it a domain decision axis. |
| `require cond else fail E` | Explicit admission branch producing the declared typed failure before owned work proceeds | Use the host's exception/error/`Result` mechanism; preserve failure meaning rather than assertions or generic codes. |
| `ensure cond` | Explicit terminal postcondition branch producing a named Contract failure | Do not rely on assertions that disappear in production; reserve panic/termination for proven programmer invariants. |
| `step Name: { ... }` | Same-frame inline statements in the enclosing behavior | Keep the step identity in the cognitive companion unless the host has a native named block that preserves scope/lifetime semantics exactly. |
| `retry(P) { ... } trap (E e) { ... }` | Bounded retry using the declared policy, typed failure branch, and terminal outcome | Preserve cancellation, sync/async behavior, backoff, timeout, and Network Cliff isolation through host/runtime Roles. |
| `emit Event(...) on ch` | Emit one typed Event through a bound channel instance | Preserve Event identity and delivery failure semantics; runtime transport remains accidental. |
| `test S binds M { verify ... }` (`scenario S refines m`) | Host-native test subcontext binding `M` and verifying behavior `m` | Use the project's test runner without letting runner syntax own production design; follow the Collaborator Fidelity Hierarchy (`Modular_Concept-concept.md §7.1`: integral real components first, contract-locked fakes second, mocks last). |
| `aspect Name { ... }` | Owned interceptor/decorator/middleware unit around declared behavior points | Select the host/framework mechanism; the aspect remains accidental and cannot own domain branching. |
| `advice around b(...)` | Typed wrapper preserving behavior `b`'s input, output, error, ownership, and async Contract | Preserve exactly-once continuation unless the Contract explicitly states otherwise. |
| `proceed(...)` | Invoke the bound next/target exactly once with host-correct argument, ownership, async, and error propagation | Do not duplicate, swallow, or detach the continuation. |
