# A Mathematician's Working Vault

> "The purpose of abstracting is not to be vague, but to create a new semantic level in which one can be absolutely precise." — Edsger Dijkstra

This is not a textbook. Textbooks present mathematics as a finished edifice. This vault is about *how mathematicians actually think* — the struggle, the wrong turns, the moment when something finally clicks.

**Core conviction**: Mathematical intuition is not a gift. It is built by repeatedly seeing the same thing from different angles until the structure becomes inevitable.

---

## The Philosophy

Mathematics has a terrible pedagogy problem. Most books present:
1. Definition
2. Theorem
3. Proof
4. Example

This is the *reverse* of how mathematics is discovered and how understanding works. Real understanding runs:
1. A problem or phenomenon that demands explanation
2. Failed attempts that reveal *why* naive approaches break
3. The insight that resolves the tension
4. The definition as *crystallized* intuition
5. The theorem as something you could have guessed

Every file in this vault tries to run in that order.

---

## How to Use This Vault

**Read actively.** When a definition appears, stop and ask: "What would break if we weakened this condition?" When a theorem appears, try to prove it before reading the proof. When a connection is noted, chase it.

**Follow the links.** The `[[wikilinks]]` are not decorative. Mathematics is a graph, not a tree. The connections between fields are where the deepest understanding lives.

**Work the problems.** The problems here are not exercises in technique. They are chosen to force confrontations with the structure. A problem you cannot solve is more valuable than ten you can.

**Sit with confusion.** Confusion means you've identified a gap between what you expect and what's true. That gap is precisely the thing worth understanding.

---

## Map of This Vault

### Foundations & Philosophy
- [[philosophy/developing-intuition]] — How to build genuine mathematical understanding
- [[philosophy/the-unity-of-mathematics]] — Why mathematics is one subject, not many
- [[philosophy/proof-strategies]] — The toolkit of a mathematician (Tao/Hilbert's moves)

### Core Subjects

| Area | Files | Key Connections |
|------|-------|-----------------|
| **Algebra** | [[algebra/groups]], [[algebra/linear-algebra]], [[algebra/rings-and-fields]] | Symmetry, geometry, number theory |
| **Topology** | [[topology/what-is-topology]], [[topology/fundamental-group]] | Analysis, algebra, geometry |
| **Analysis** | [[analysis/complex-analysis]] | Topology, number theory, physics |
| **Number Theory** | [[number-theory/primes-and-riemann]] | Complex analysis, Fourier, L-functions |
| **Geometry** | [[geometry/differential-geometry]], [[geometry/fiber-bundles]] | Physics, topology, gauge theory |
| **Category Theory** | [[category-theory/categories]] | Everything — the language of unity |
| **Logic & Foundations** | [[logic/propositions-as-types]] | CS theory, algebra, topology (HoTT) |
| **CS Theory** | [[cs/computability]] | Logic, type theory |

### The Connections (Start Here If You Want to See the Big Picture)
- [[connections/symmetry-everywhere]] — Group theory as the language of structure
- [[connections/algebra-meets-topology]] — How algebra measures holes in space
- [[connections/fourier-analysis-everywhere]] — The master traveling tool (Tao's home field)
- [[connections/the-unreasonable-unity]] — The specific miracles: moonshine, Weil, Langlands, mirror symmetry
- [[connections/geometry-and-physics]] — Stub: differential geometry as the language of field theories
- [[connections/logic-and-computation]] — Stub: the Curry-Howard correspondence

### Problems
- [[problems/intuition-builders]] — Problems chosen to reveal structure, not test computation

---

## Learning Paths

### Path 1: The Algebraist's Road
`Groups` → `Rings & Fields` → `Linear Algebra (revisited)` → `Representation Theory` → `Algebraic Topology` → `Algebraic Geometry`

### Path 2: The Geometer's Road
`What is Topology?` → `Differential Geometry` → `Curvature` → `Fiber Bundles` → `Connections & Physics` → `Symplectic Geometry`

### Path 3: The Logician's Road
`Propositions as Types` → `Model Theory` → `Set Theory` → `Computability` → `Type Theory` → `Homotopy Type Theory`

### Path 4: The Unifier's Road (Recommended)
`Symmetry Everywhere` → `Groups` → `Topology` → `Fundamental Group` → `Algebra Meets Topology` → `Fiber Bundles`

### Path 5: The Analyst's Road (Tao's Path)
`Complex Analysis` → `Fourier Analysis Everywhere` → `Primes and Riemann` → `The Unreasonable Unity`

### Path 6: The Structuralist's Road (Hilbert's Path)
`Category Theory` → `Algebra (Groups, Rings)` → `Algebraic Topology` → `Algebra Meets Topology` → `The Unreasonable Unity`

---

## Recurring Themes

These ideas appear again and again across all of mathematics. When you notice them, you're seeing the structure:

- **Duality** — Almost every mathematical object has a dual. Understanding why reveals the shape of the theory.
- **Universal properties** — The "right" definition of something is usually the one with a universal property.
- **Functoriality** — Structure-preserving maps between structures. The morphism is as important as the object.
- **Exact sequences** — The algebra of how information is lost and preserved.
- **Compactness / finiteness principles** — Infinite things that behave like finite ones.
- **Linearization** — Approximating complex structure with linear structure. The foundation of calculus, differential geometry, and representation theory.

---

## A Note on Rigor

This vault does not sacrifice rigor — but it puts rigor in its place. A proof is not understanding. A proof is *evidence* that your understanding is correct. The goal is always to reach the point where the theorem feels *obvious* — then the proof is a formality.

When you can explain why something *must* be true before you write down the proof, you understand it.
