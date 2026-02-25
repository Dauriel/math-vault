---
tags: [problems, practice, intuition]
---

# Problems That Build Intuition

> "The person who did not make mistakes did not make anything." — Unknown
>
> These problems are chosen not for computational difficulty, but for the structural insight they force.

Each problem here is worth spending real time on — not minutes but hours if necessary. The goal is not a solution but an understanding. When you finish, you should be able to explain *why* the answer has to be what it is.

---

## Meta-Advice

**Before solving**: Spend 5 minutes asking:
- What would the answer look like if it were trivially true?
- What would a counterexample look like?
- What is the key difficulty — where does the naive approach fail?

**After solving**: Ask:
- Was there a cleaner approach?
- What is the *one* idea that made this work?
- What weaker assumption would make this false?
- What stronger conclusion could this give?

---

## Section 1: Group Theory — Seeing Symmetry

**G1. The structure of Z/nZ × Z/mZ**
When is Z/nZ × Z/mZ cyclic? Prove that it's cyclic iff gcd(n, m) = 1. What is the product Z/6Z × Z/10Z isomorphic to? This problem is a theorem in disguise: the Chinese Remainder Theorem is a statement about groups.

**G2. The quaternion group Q_8 vs. D_4**
Both have order 8. List all subgroups of each. Show they are not isomorphic despite having the same order, the same number of elements of each order, and the same abelian quotients. What *is* the invariant that distinguishes them?
*(Hint: Look at the center and the quotient by the center.)*

**G3. Every group of order p² is abelian**
Let G be a group of order p² for a prime p. Show that the center Z(G) is non-trivial using the class equation: |G| = |Z(G)| + Σ |G|/|C(g)| (sum over representatives of non-central conjugacy classes). Conclude G is abelian.

**G4. Groups of order 6**
Prove there are exactly two groups of order 6, up to isomorphism: Z/6Z and S_3. Strategy: show any non-abelian group of order 6 has an element of order 2 and an element of order 3, then analyze how they interact.

**G5. The simplicity of A_5**
A_5 has no normal subgroups except {e} and A_5 itself. Prove this by:
1. Showing the conjugacy classes of A_5 have sizes 1, 15, 20, 12, 12
2. Noting that a normal subgroup is a union of conjugacy classes that includes {e}
3. Checking that no subset of {1, 15, 20, 12, 12} containing 1 sums to a divisor of 60 other than 1 and 60

Why does simplicity of A_5 imply the quintic has no solution by radicals? (Connect to Galois theory.)

**G6. Burnside / Pólya — Coloring Problems**
(a) How many distinct necklaces have 6 beads, each colored one of 3 colors? (Two necklaces are the same if one can be rotated to the other.)
(b) Same question, but also allowing reflections.
(c) How many distinct chemical compounds of formula C₄H₈ exist? (Model them as strings of 4 with replaceable hydrogens.)
Use Burnside's lemma: number of orbits = (1/|G|) Σ_{g∈G} |Fix(g)|.

---

## Section 2: Topology — Seeing Shape

**T1. The Topologist's Sine Curve**
Let S = {(x, sin(1/x)) : x > 0} and let X = S ∪ {(0,y) : -1 ≤ y ≤ 1}. Show:
(a) S is path-connected
(b) X is connected (X is the closure of S)
(c) X is not path-connected (this requires care — show no path can reach (0,0) from a point of S)

**T2. Homeomorphisms of Intervals**
(a) Show (0,1) ≅ (0,∞) ≅ R as topological spaces.
(b) Show [0,1] ≇ (0,1). What topological property distinguishes them?
(c) Show [0,1] ≅ [0,1] × [0,1]? (Surprising! Space-filling curves exist. But do they give homeomorphisms? Think carefully.)

**T3. The Invariance of Domain (special case)**
R is not homeomorphic to R². Prove this without using homology or the fundamental group. (Hint: removing a single point from R disconnects it; removing a single point from R² does not. Make this rigorous.)

**T4. Homotopy Equivalence vs. Homeomorphism**
The punctured plane R² \ {0} and the circle S¹ are homotopy equivalent (the circle is a deformation retract of the punctured plane), but not homeomorphic. Verify both claims. What topological invariant distinguishes them? What homotopy invariant does not?

**T5. Compact Spaces**
(a) Show that a closed subset of a compact space is compact.
(b) Show that the continuous image of a compact space is compact.
(c) Deduce that a continuous injective map from a compact space to a Hausdorff space is an embedding (homeomorphism onto its image). This is the technical heart of why compact topological groups have nice representations.

**T6. Classification of Surfaces**
Every compact connected surface (without boundary) is homeomorphic to exactly one of: S², T_g (oriented surface of genus g ≥ 1), or N_k (non-orientable surface with k crosscaps). Verify:
- χ(T_g) = 2 - 2g, χ(N_k) = 2 - k
- T_1 is the torus, N_1 is the real projective plane, N_2 is the Klein bottle
- What is T_1 # T_1 (connected sum)? T_g is the connected sum of g tori.
- Why is the Klein bottle not embeddable in R³?

---

## Section 3: Analysis — The Right Epsilons

**A1. Uniform vs. Pointwise Continuity**
Consider f: (0,1) → R, f(x) = 1/x. Show f is continuous but not uniformly continuous. Now consider f: [1, ∞) → R, same function. Is it uniformly continuous? Why does the domain matter so fundamentally?

**A2. Open Mapping Theorem (Baby Version)**
A continuous bijection f: X → Y where X is compact and Y is Hausdorff is a homeomorphism. Prove this using compactness. Why does this fail if we drop the Hausdorff condition on Y? Find a counterexample.

**A3. The p-adic Numbers**
On Q, define the p-adic absolute value |x|_p = p^{-v_p(x)} where v_p(x) is the largest power of p dividing x (with |0|_p = 0). Verify this is an absolute value satisfying the *ultrametric inequality*: |x + y|_p ≤ max(|x|_p, |y|_p). Complete Q under this metric to get the p-adic numbers Q_p.
(a) In Q_2, show that the sequence 1, 1+2, 1+2+4, 1+2+4+8, ... converges. What is its limit?
(b) Show Q_p is totally disconnected.
(c) Show the unit ball Z_p (p-adic integers) is compact.

**A4. The Cantor Set**
Construct the Cantor set C ⊆ [0,1] by removing middle thirds. Show:
(a) C is compact, perfect (every point is a limit point), and nowhere dense.
(b) C has the same cardinality as [0,1].
(c) C is homeomorphic to {0,1}^ℕ (the product of countably many two-point discrete spaces).
The Cantor set is the universal compact metric space: every compact metric space is a continuous image of C (Alexandroff theorem).

---

## Section 4: Connections — Seeing the Same Thing Twice

**C1. The Fundamental Theorem of Galois Theory**
Consider the splitting field K of x⁴ - 2 over Q. Compute:
(a) [K:Q] (the degree of the extension)
(b) Gal(K/Q)
(c) All intermediate fields, and their corresponding subgroups under the Galois correspondence
(d) Which extensions of Q are normal? Which subgroups of Gal(K/Q) are normal?
Verify that the Galois correspondence reverses inclusions and that degree = index.

**C2. Covering Spaces and Subgroups**
The figure-eight has fundamental group F_2 = ⟨a, b⟩ (free group on 2 generators). To each subgroup of F_2, there corresponds a covering space of the figure-eight. Draw the covering spaces corresponding to:
(a) The trivial subgroup (the universal cover — it's an infinite tree)
(b) The subgroup ⟨a⟩ (generated by a)
(c) The normal subgroup ⟨a², b², aba⁻¹b⁻¹⟩ (the commutator subgroup — the covering space is...?)
How does the correspondence between subgroups and covering spaces parallel the Galois correspondence?

**C3. The Euler Characteristic as a Multiplicative Invariant**
If F → E → B is a fiber bundle with B, F, E compact, show (under appropriate conditions) that χ(E) = χ(F) · χ(B). Verify for:
(a) The trivial bundle S¹ × S¹ → S¹ (the torus fibering over the circle)
(b) The Hopf fibration S¹ → S³ → S²
(c) The tangent bundle... wait, the tangent bundle is not compact. What goes wrong?

**C4. Curry-Howard in Action**
Without consulting a proof:
(a) Write a Haskell function with type `(Either a b -> c) -> (a -> c, b -> c)`. What logical statement does this prove?
(b) Write a Haskell function with type `(a -> c, b -> c) -> (Either a b -> c)`. The existence of both means...?
(c) These two functions witness an isomorphism. Write it out as a logical equivalence.
(d) Can you write a function with type `((a -> b) -> a) -> a`? (This is Peirce's law. If you can't, why not?)

**C5. Symmetry as Invariant**
(a) The quadratic formula solves x² + bx + c = 0 using an expression in the coefficients. The Galois group of the generic degree-2 polynomial is S_2 = Z/2Z (which permutes the two roots). How does the formula reflect this symmetry?
(b) The cubic formula (Cardano) involves cube roots. The Galois group of the generic cubic is S_3. The resolvent cubic has Galois group A_3 = Z/3Z. What does the structure of Cardano's formula reveal about the group structure of S_3?
(c) Why does A_5 being simple mean the general quintic has no formula?

---

## Section 5: Hard Problems — Olympiad and Research Level

**H1. The Cauchy-Davenport Theorem**
If A, B ⊆ Z/pZ are non-empty (p prime), then |A + B| ≥ min(p, |A| + |B| - 1). This is a theorem about groups and arithmetic. Prove it using the following steps:
(a) Without loss of generality, assume B = {0, 1, ..., |B|-1} (reindex)
(b) Consider what "A + B" looks like when you add one element to B at a time
Or use the polynomial method (Combinatorial Nullstellensatz).

**H2. Topological Groups**
A topological group is a group with a topology where multiplication and inversion are continuous. Show:
(a) Every topological group is a homogeneous space (the map x ↦ gx is a homeomorphism for each g)
(b) A discrete normal subgroup of a connected topological group lies in the center
(c) The fundamental group of a topological group is abelian (Eckmann-Hilton argument)
Item (c) is a beautiful argument — find it, understand it, and then find where it appears in homotopy theory.

**H3. Brouwer's Fixed Point Theorem**
Every continuous map f: Dⁿ → Dⁿ (closed n-ball to itself) has a fixed point. Prove it for n = 2 using:
(a) The retraction approach: assume no fixed point, define a retraction Dⁿ → Sⁿ⁻¹, derive a contradiction using H_n
(b) The Sperner's lemma approach (elementary but clever — uses triangulations)
(c) Deduce the fundamental theorem of algebra from Brouwer's theorem (or prove FTA directly using the argument principle from complex analysis — trace the winding number).

**H4. The Sphere Packing Problem in Dimension 8**
In 2016, Maryna Viazovska proved that the E₈ lattice gives the densest packing of spheres in 8 dimensions. The key tool was a **magic function** — a radial function whose Fourier transform has the same zeros as the function itself. Research:
(a) What is the E₈ lattice? Why is it special (its relation to the exceptional Lie group E₈)?
(b) What is the Poisson summation formula and how does it constrain sphere packings?
(c) Why is 8 (and 24) special? (Hint: the kissing number problem and the Leech lattice)

**H5. The Probabilistic Method**
Show that for any graph G with n vertices and e edges, the chromatic number χ(G) satisfies χ(G) ≥ n²/(n² - 2e). Use the probabilistic method: assign each vertex a random color from {1,...,k} independently, bound the probability that all edges are properly colored, and derive a lower bound on k.
This technique — proving something exists by showing it has positive probability — is one of the most powerful non-constructive methods in combinatorics. Explore Erdős's original applications.

---

## Running List: Problems to Return To

These are harder and benefit from coming back after more background:

- Classify all finitely generated abelian groups (Structure Theorem for finitely generated abelian groups)
- Prove the Banach-Tarski paradox (or understand why it doesn't contradict physics)
- Compute the homology of real projective space RP^n using the CW structure
- Prove the Borsuk-Ulam theorem in full generality
- Understand why π₃(S²) = Z (the Hopf invariant, Hopf fibration)
- Prove Dirichlet's theorem: there are infinitely many primes in any arithmetic progression a, a+d, a+2d, ... with gcd(a,d) = 1 (uses L-functions)
- Understand the proof of the four-color theorem well enough to explain why computers were needed (reducibility and unavoidability)
- Read Thurston's "On Proof and Progress in Mathematics" and write a reflection

---

*See also: [[philosophy/developing-intuition]], and the problem sections in each topic file.*
