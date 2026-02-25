---
tags: [geometry, topology, physics, gauge-theory, stub]
connections: [geometry/differential-geometry, connections/algebra-meets-topology, connections/symmetry-everywhere]
---

# Fiber Bundles

*Stub — to be expanded. This is the mathematical foundation of gauge theory.*

## The Core Idea
A fiber bundle p: E → B is a space E (the "total space") that locally looks like B × F, but may be globally twisted.

- B: the base space
- F: the fiber (the "type" of thing sitting over each point)
- E: the total space

## The Three Key Examples

**Trivial bundle**: B × F → B (projection). No twisting.

**Möbius band**: S¹ × [0,1] / ~ → S¹. The interval fiber is "flipped" as you go around the circle. Can't be un-twisted.

**Tangent bundle TM → M**: Over each point p of a manifold, the fiber is the tangent space TₚM ≅ Rⁿ. The bundle is trivial iff the manifold is parallelizable (S¹, S³, S⁷, Lie groups are; S² is not — hairy ball theorem).

## Principal G-Bundles
The most important class: the fiber *is* a Lie group G, and G acts on the fiber by right multiplication.

- Gauge transformations = automorphisms of the principal bundle (maps preserving the G-action)
- Connections = equivariant horizontal distributions on E
- Curvature = the obstruction to flatness of the connection

In physics:
- U(1) bundle over spacetime: Electromagnetism. The connection is A_μ (electromagnetic potential), the curvature is F_μν (electromagnetic field).
- SU(2) bundle: weak force
- SU(3) bundle: strong force

## The Hopf Fibration
p: S³ → S² with fiber S¹. This is the unit sphere in C² → CP¹ ≅ S².

- Total space S³: 3-sphere (also the Lie group SU(2))
- Base S²: Riemann sphere
- Fiber S¹: circle

Any two fibers (circles in S³) are **linked** — they cannot be separated. This is the Hopf invariant = 1.

Appears in: Berry phase in quantum mechanics, magnetic monopoles, instantons, Penrose's spinor formalism.

## Characteristic Classes
Topological invariants of bundles. They live in the cohomology of the base:

- **Chern classes** c_i ∈ H^{2i}(B; Z): for complex vector bundles. c₁ of a line bundle is its "twist."
- **Pontryagin classes**: for real vector bundles
- **Stiefel-Whitney classes**: for real vector bundles, in mod 2 cohomology; w₁ detects orientability

**Chern-Weil theory**: Given a connection on a bundle, construct differential forms (using the curvature) that represent the characteristic classes. This is how curvature (a local/geometric thing) connects to cohomology (a global/topological thing).

The integral of the first Chern class over a surface equals the number of "monopoles" enclosed. This is the mathematical version of Dirac's quantization condition for magnetic charge.
