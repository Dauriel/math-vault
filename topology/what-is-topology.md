---
tags: [topology, foundations, geometry, analysis]
connections: [analysis/continuity, algebra/groups, connections/algebra-meets-topology, topology/fundamental-group]
---

# What Is Topology?

> "Topology is the study of properties that don't change when you bend or stretch a space, but not when you tear it or glue it."
>
> This is the right intuition, but it's worth asking: *why should we care about those particular properties?*

---

## The Problem That Created Topology

Consider these questions:
- Is a coffee mug the same as a donut? (Yes — topologically. Both have one hole.)
- Can you comb a hairy sphere smoothly? (No — the hairy ball theorem.)
- If you have a map of a country, can you always color it with 4 colors so adjacent regions have different colors? (Yes, but this required 100 years to prove.)
- How many essentially different knots are there? (Infinitely many — and classifying them is still open.)

These questions have nothing to do with lengths, angles, or coordinates. They are about *structure* that survives radical deformation.

The core idea: two spaces are "the same" (homeomorphic) if one can be continuously deformed into the other — no tearing, no gluing. Properties preserved under such deformations are *topological invariants*.

Topology asks: **what remains when you throw away all metric information?**

---

## Why Topology Exists: The Problem with Metric Spaces

Analysis requires the notion of "closeness" to define limits, continuity, convergence. Metric spaces formalize this: d(x, y) is the distance between points.

But metrics carry too much information. The function f(x) = 2x is a homeomorphism R → R that doubles all distances. Topologically, the two "copies" of R are the same — a continuous bijection with continuous inverse exists. But metrically they're different.

More striking: the open interval (0,1) is homeomorphic to all of R. The function x ↦ tan(π(x - 1/2)) is a homeomorphism. So "the whole real line" and "a bounded interval" are topologically identical.

**What does topology keep?** Topology keeps exactly the information needed to define *continuity*. Nothing more.

The definition of a topology is precisely the minimum structure needed to make sense of continuous functions.

---

## Open Sets: The Right Primitive

Here is the key insight that makes topology work.

In a metric space, a set U is **open** if every point in U has a ball around it entirely contained in U. Continuity of f: X → Y means: the preimage of every open set is open.

Now look at that last sentence. Continuity is defined entirely in terms of open sets — *no distances appear*. This means we can define continuity on any space, as long as we specify which sets are "open."

A **topology** on X is a collection τ of subsets of X (called open sets) satisfying:
1. ∅ and X are open
2. Any union of open sets is open
3. Any *finite* intersection of open sets is open

A **topological space** is a set X with a topology τ.

**Why is the intersection condition finite?** Consider R with the standard topology. The intersection ∩_{n≥1} (-1/n, 1/n) = {0}, which is not open. Infinite intersections can collapse open sets to points.

**Different topologies on the same set give different notions of continuity.** The indiscrete topology (only ∅ and X are open) makes every function continuous. The discrete topology (every subset is open) makes only locally constant functions continuous. The usual topology on R gives the usual notion.

---

## Continuous Maps: The Morphisms

A function f: X → Y between topological spaces is **continuous** if for every open set V ⊆ Y, the preimage f⁻¹(V) is open in X.

This is the right definition because:
- In metric spaces, it recovers ε-δ continuity (prove it)
- It's preserved under composition: continuous ∘ continuous = continuous
- It makes topology into a category (objects = topological spaces, morphisms = continuous maps)

A **homeomorphism** is a continuous bijection with continuous inverse. Homeomorphic spaces are "the same" topologically.

**Warning**: A continuous bijection is not necessarily a homeomorphism. Example: [0, 1) → S¹ mapping t ↦ e^{2πit} is a continuous bijection but not a homeomorphism — the inverse is not continuous. (Try to see why: points near 0 from the left don't have a continuous preimage.)

---

## The Three Great Topological Properties

These three properties are the first tools for distinguishing topological spaces.

### 1. Connectedness

A space X is **connected** if it cannot be written as a disjoint union of two non-empty open sets.

**Intuition**: Connected means "in one piece." If you could separate X into two disjoint open parts, the space "falls apart."

**Path-connectedness** is often easier to work with: X is path-connected if any two points can be joined by a continuous path. Path-connected implies connected; the converse fails (there exist connected spaces that are not path-connected, like the "topologist's sine curve").

**The key theorem**: The continuous image of a connected set is connected. This is why the intermediate value theorem works — [a,b] is connected, so a continuous function can't jump from f(a) to f(b) without hitting every value in between.

### 2. Compactness

A space X is **compact** if every open cover has a finite subcover.

**An open cover** of X is a collection of open sets whose union is X. **Compact** means: however you cover X with open sets, you can always find finitely many of them that still cover X.

**Why this is the right definition**: Compactness captures "finite-ness" in a topological sense. In a compact space, you can always reduce infinite data to finite data.

In metric spaces, compactness is equivalent to: closed and bounded (Heine-Borel), or equivalently: every sequence has a convergent subsequence. The closed interval [a,b] is compact; the open interval (a,b) and the real line R are not.

**The key theorem**: A continuous function on a compact space attains its maximum and minimum. This is why calculus optimization works on closed bounded domains but can fail on open ones.

**The key technique**: To prove something holds for all points of a space, cover the space with open sets on each of which the thing is easy to prove, then extract a finite subcover.

### 3. Separation Axioms (Hausdorff and Friends)

A space is **Hausdorff** (T2) if any two distinct points can be separated by disjoint open sets: for x ≠ y, there exist open U ∋ x and V ∋ y with U ∩ V = ∅.

**Why we want this**: In a non-Hausdorff space, limits are not unique — a sequence can converge to multiple points simultaneously. Almost every space encountered in practice is Hausdorff. The Zariski topology (from algebraic geometry) is the main counterexample, and its non-Hausdorff nature reflects genuine geometry.

The hierarchy T0 ⊂ T1 ⊂ T2 (Hausdorff) ⊂ T3 (regular) ⊂ T4 (normal) ⊂ ... measures how well you can separate points and sets.

---

## Constructing New Spaces from Old

### Subspaces
Any subset A ⊆ X inherits a topology: the open sets of A are {U ∩ A : U open in X}.

### Product Spaces
X × Y has the product topology: the smallest topology making both projections continuous. Open sets are generated by "boxes" U × V with U open in X, V open in Y.

**Important**: The product of infinitely many spaces uses the *Tychonoff topology*, which takes the same "open in finitely many coordinates" approach. The Tychonoff theorem — the product of any collection of compact spaces is compact — is equivalent to the Axiom of Choice, which gives some sense of its depth.

### Quotient Spaces
Given X and an equivalence relation ~, the quotient X/~ has the quotient topology: U ⊆ X/~ is open iff its preimage in X is open. This is the topology that makes the quotient map continuous.

**Examples**:
- S¹ = [0,1] / (0 ~ 1): identify the two endpoints of an interval.
- T² = [0,1]² / (edges identified): the torus.
- RP² = S² / (antipodal identification): the real projective plane.
- CW complexes: spaces built by attaching cells. The fundamental setting for algebraic topology.

---

## Topological Invariants: How to Distinguish Spaces

Two homeomorphic spaces have the same topological invariants. So if the invariants differ, the spaces are not homeomorphic.

**Connectedness and compactness** are basic invariants: (0,1) ≇ [0,1] (one is compact, the other isn't), (0,1) ≇ (0,1) ∪ (2,3) (one is connected, the other isn't).

**Dimension** (properly defined): R^n ≇ R^m for n ≠ m. This is obvious intuitively but surprisingly hard to prove — it requires either the invariance of domain theorem or homology. Brouwer proved it in 1910.

**The Euler characteristic**: χ = V - E + F (vertices minus edges plus faces) for a polyhedron. For a sphere: χ = 2. For a torus: χ = 0. For a surface of genus g: χ = 2 - 2g. This is a topological invariant — it doesn't change if you triangulate differently or deform the surface.

**Homotopy groups π_n(X)**: Groups that measure how n-dimensional spheres can map into X. The fundamental group π₁ is the most basic. See [[topology/fundamental-group]].

**Homology groups H_n(X)**: Abelian groups that count n-dimensional holes. H₀ counts connected components. H₁ (roughly) counts 1-dimensional holes (loops that can't be contracted). H₂ counts 2-dimensional holes (voids enclosed by surfaces). See [[connections/algebra-meets-topology]].

---

## The Hairy Ball Theorem

You cannot comb a hairy sphere without creating a cowlick.

More precisely: there is no continuous nowhere-zero vector field on S². (But there is one on S¹ — just point all vectors in the direction of increasing angle.)

**Why does this follow from topology?** The Euler characteristic of S² is 2 ≠ 0. By the Poincaré-Hopf theorem, the sum of indices of zeros of a vector field on a compact surface equals the Euler characteristic. If there are no zeros, that sum is 0 — contradicting χ(S²) = 2.

**Physical consequences**: The Earth always has at least one point with zero horizontal wind. There is always a point on the surface of the Sun where the magnetic field is vertical.

---

## Compactness: The Deeper Story

Compactness appears everywhere and in different guises:
- Finite sets are compact (trivially)
- Closed bounded subsets of R^n are compact (Heine-Borel)
- Continuous image of compact = compact
- Compact Hausdorff spaces are "like" closed bounded subsets of R^n in many ways

**The correct intuition**: Compact spaces behave like *finite sets* from many analytic and algebraic perspectives. For example:
- Continuous functions on compact spaces are uniformly continuous (not just pointwise)
- A compact Hausdorff space is "the same" as a maximal ideal space of C(X) (Gelfand duality — a connection to algebra)
- Profinite groups (compact, totally disconnected groups) are inverse limits of finite groups — "infinite groups that behave finitely"

**A recurring theme**: Compactness is how you get from local to global. You prove something locally (on small open sets) and compactness gives you the global conclusion.

---

## Topology vs. Geometry

Topology and geometry study spaces, but with different equivalences:
- **Topology**: homeomorphism (continuous bijection with continuous inverse)
- **Geometry**: isometry (distance-preserving bijection), or diffeomorphism (smooth bijection)

A square and a circle are homeomorphic (both are topological copies of S¹) but not isometric. A coffee mug and a torus are homeomorphic but not isometric to any standard surface.

Topology is the "coarser" equivalence — it sees less. But what it sees is more fundamental. You need to understand the topology before you can discuss the geometry.

Differential geometry sits between: it studies smooth manifolds with extra structure (metric, connection, curvature). See [[geometry/differential-geometry]].

---

## The Road Forward

- **Fundamental group** [[topology/fundamental-group]]: The first invariant that uses algebra to detect topology
- **Covering spaces**: The connection between fundamental groups and "unrolling" spaces
- **Homology** [[connections/algebra-meets-topology]]: Systematic algebra for detecting holes
- **Manifolds**: Spaces that look locally like R^n — the setting for differential geometry and physics
- **Fiber bundles** [[geometry/fiber-bundles]]: The fundamental structure of gauge theories
- **Homotopy theory**: The deep structure underlying all of algebraic topology

---

## Problems That Build Intuition

1. **Homeomorphisms are not obvious**: Show that (0,1) ≅ R (find an explicit homeomorphism). Show that any open interval (a,b) ≅ R. Show that R^n with any point removed is homeomorphic to S^{n-1} × R (or equivalently, to R^n with any other point removed).

2. **Subspace topology can be surprising**: The rationals Q with the subspace topology from R. Is Q connected? Compact? Hausdorff? Compare with the "same" set with the discrete topology.

3. **Quotients can be wild**: Consider R with the equivalence relation x ~ y iff x - y ∈ Q. What does the quotient R/Q look like topologically? (Spoiler: it's terrible — not Hausdorff, not even T1.)

4. **The topologist's sine curve**: Let X = {(x, sin(1/x)) : x > 0} ∪ {(0, y) : -1 ≤ y ≤ 1}. Show X is connected but not path-connected. This is the canonical example of why path-connectedness is strictly stronger.

5. **Compactness in practice**: Why does a continuous function on a closed bounded interval attain its maximum? Write out the proof carefully using open covers.

6. **The tube lemma**: If X is compact and U is an open set in X × Y containing X × {y₀}, then U contains a "tube" X × V for some open V ∋ y₀. Prove this. This lemma underlies many arguments in topology.

7. **Euler characteristic via maps**: Compute χ for a torus, a Klein bottle, a sphere with g handles, and a sphere with k crosscaps. What's the relationship to orientability?

8. **Compactification**: The one-point compactification of R is S¹. The one-point compactification of R² is S². The one-point compactification of C is the Riemann sphere ℂ ∪ {∞}. Work out why these are correct and what "one-point compactification" means formally.

---

*Connected to: [[analysis/continuity]], [[topology/fundamental-group]], [[connections/algebra-meets-topology]], [[geometry/differential-geometry]]*
