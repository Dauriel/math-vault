---
tags: [algebra, group-theory, symmetry, foundations]
connections: [topology/fundamental-group, connections/symmetry-everywhere, connections/algebra-meets-topology, geometry/differential-geometry]
---

# Groups

> "A group is just a monoid in which every element has an inverse."
>
> This sentence is true and nearly useless. The real question is: *why should we care about this structure?*

---

## Before the Definition: The Phenomenon

Consider the square. You can rotate it 90°, 180°, 270°, or 0°. You can flip it horizontally, vertically, or along either diagonal. That's 8 operations.

Notice:
- Doing two of these operations in sequence gives you another one of the 8. (Closure)
- The order matters: flip then rotate ≠ rotate then flip. (Non-commutativity)
- There's a "do nothing" operation. (Identity)
- Every operation can be undone. (Inverses)

This is a group. But this is also:

- The symmetries of a molecule that determine its spectral lines
- The structure of modular arithmetic
- The ways to permute the roots of a polynomial
- The fundamental group of a topological space
- The gauge symmetries of a physical field theory
- The automorphisms of a mathematical object

The group axioms are not arbitrary. They are the *minimum structure* that captures the idea of "reversible transformation." Every time you have a collection of reversible operations that you can compose, you have a group.

---

## Five Perspectives on Groups

### Perspective 1: Symmetry (The Original)

A symmetry of an object is a transformation that leaves the object looking the same. Galois (1832) realized that the symmetries of a polynomial's roots form a group, and this group determines whether the polynomial can be solved by radicals.

Klein (1872) made this precise: *geometry is the study of properties invariant under a group of transformations*. Euclidean geometry studies properties invariant under rigid motions (translations, rotations, reflections). Projective geometry studies properties invariant under projective transformations. This is the Erlangen Programme.

**The group is the geometry.** To change geometry, change the group.

### Perspective 2: The Abstract Structure

Strip away the geometric context. A group is a set G with a binary operation satisfying four axioms. This abstraction lets you prove theorems about *all* groups simultaneously.

But notice what the axioms say: you can always "undo" any operation (inverses), and the order of bracketing doesn't matter (associativity). This is exactly the structure of reversible computation.

### Perspective 3: Groups as Categories

A group is a category with one object, in which every morphism is invertible.

This sounds like category-theory mysticism, but it's quite concrete: think of the one object as a "state," and the group elements as "transitions." Composition of morphisms is multiplication. The identity morphism is the identity element. Every morphism being invertible means every transition can be undone.

This perspective makes group actions natural: a group action on a set X is a functor from G (as a category) to Set. It also connects groups to representation theory: a representation is a functor from G to the category of vector spaces.

### Perspective 4: Groups and Number Theory

The integers Z form a group under addition. So does Z/nZ (integers mod n). So does the multiplicative group (Z/nZ)* of units mod n.

This is not just an example — it's the *origin* of group theory. Lagrange, Gauss, and Euler were doing group theory before groups were defined, when they studied congruences and polynomial equations. The abstract definition came after the examples, as it always does.

Fermat's little theorem: if p is prime and gcd(a,p) = 1, then a^(p-1) ≡ 1 (mod p).

**Proof with group theory**: The elements {1, 2, ..., p-1} form a group under multiplication mod p, with order p-1. By Lagrange's theorem, the order of any element divides the group order. So the order of a divides p-1, meaning a^(p-1) = e = 1. ∎

The group structure made this *obvious*. Without groups, this required a clever direct argument.

### Perspective 5: Deck Transformations and Topology

A connected covering space p: X̃ → X has a group of "deck transformations" — homeomorphisms of X̃ that commute with p. For nice spaces, this group is exactly the fundamental group π₁(X).

This is how groups and topology are tied together. The fundamental group of a space measures how the space has "holes" by tracking the different ways loops can fail to be contractible. See [[topology/fundamental-group]] and [[connections/algebra-meets-topology]].

---

## The Definition (Now It Feels Natural)

A **group** is a set G together with a binary operation · : G × G → G satisfying:

1. **Associativity**: (a · b) · c = a · (b · c) for all a, b, c ∈ G
2. **Identity**: There exists e ∈ G such that e · a = a · e = a for all a ∈ G
3. **Inverses**: For each a ∈ G, there exists a⁻¹ ∈ G such that a · a⁻¹ = a⁻¹ · a = e

If additionally a · b = b · a for all a, b, then G is **abelian** (commutative).

**Why associativity but not commutativity?** Composition of functions is associative but not commutative. Since groups model "composable reversible operations," associativity is natural (it says bracketing doesn't matter) while commutativity is special (order of operations matters in general).

**Why not require commutativity?** Because the most interesting groups — symmetric groups, matrix groups, fundamental groups — are non-abelian. Non-commutativity is where the interesting structure lives.

---

## The Key Examples

Work through these in order. Each one reveals something different.

### The Trivial Group {e}
The group with one element. Every property of groups holds trivially — it's the degenerate case. Use it to understand what conditions are non-trivial.

### Z under addition
The simplest infinite group. Every element is a power of 1 (additively: every integer is n·1 for some n). This makes Z the *free group on one generator* — meaning it has no relations beyond what the group axioms require. Any group element of infinite order generates a copy of Z.

### Z/nZ under addition
The integers mod n. This group has order n and is cyclic — generated by 1. It models "clock arithmetic." The subgroups of Z/nZ are exactly Z/dZ for each divisor d of n. This is a theorem about groups, but it is also a theorem about divisibility. The group structure connects them.

### S_n: The Symmetric Group
All permutations of {1, ..., n}, under composition. Order: n!. This is the *universal* finite group in a precise sense: every finite group embeds in some S_n (Cayley's theorem).

S_3 (order 6) is the smallest non-abelian group. Work out its multiplication table by hand.

S_n is also the symmetry group of an n-simplex. The alternating group A_n (even permutations) is a normal subgroup of index 2, and for n ≥ 5, A_n is simple — which is why degree-5 polynomials cannot be solved by radicals. (See [[connections/symmetry-everywhere]])

### D_n: The Dihedral Group
Symmetries of a regular n-gon. Order 2n. Generated by a rotation r (order n) and a reflection s (order 2) with relation srs⁻¹ = r⁻¹. Non-abelian for n ≥ 3.

D_n is the prototypical example of a semidirect product: D_n ≅ Z/nZ ⋊ Z/2Z.

### GL(n, F): The General Linear Group
Invertible n×n matrices over a field F, under multiplication. This is the symmetry group of an n-dimensional vector space — the group of all invertible linear transformations. Its subgroups are: SL(n,F) (det=1), O(n) (orthogonal, preserves inner product), SO(n) (orientation-preserving orthogonal), U(n) (unitary), etc.

These matrix groups are the groups of physics. SO(3) is the rotation group of 3-space, relevant to angular momentum. U(1) is the gauge group of electromagnetism. SU(2) × SU(2) × U(1) is (roughly) the Standard Model gauge group.

### π₁(X): The Fundamental Group
For a topological space X with basepoint x₀, the fundamental group consists of (homotopy classes of) loops based at x₀, composed by concatenation. This group detects holes: π₁(S¹) = Z (one hole, one way to wind around it), π₁(torus) = Z × Z (two independent directions), π₁(figure-eight) = free group on 2 generators. See [[topology/fundamental-group]].

---

## Group Homomorphisms: The Right Maps

A map f: G → H is a **group homomorphism** if f(ab) = f(a)f(b) for all a, b ∈ G.

This is the right notion of "structure-preserving map" for groups. It preserves the operation — so it preserves everything that can be expressed in terms of the operation.

Key observations:
- f(e_G) = e_H (identity maps to identity)
- f(a⁻¹) = f(a)⁻¹ (inverses map to inverses)
- The kernel ker(f) = {g : f(g) = e_H} is a subgroup of G, and is normal
- The image im(f) is a subgroup of H

**Why normal?** Because the kernel is exactly the "failure of injectivity" — the elements that collapse to e. For the quotient G/ker(f) to be a group, we need the cosets to multiply consistently, which requires normality. The First Isomorphism Theorem makes this precise: G/ker(f) ≅ im(f).

---

## The Three Fundamental Theorems

### Lagrange's Theorem
If H is a subgroup of a finite group G, then |H| divides |G|.

**Intuition**: H partitions G into cosets — translates gH — that all have the same size |H| and are disjoint. So |G| = [G:H] · |H| where [G:H] is the number of cosets.

**Consequence**: The order of any element divides |G|. (The element generates a cyclic subgroup.) So g^|G| = e for all g ∈ G.

### Cayley's Theorem
Every group G is isomorphic to a subgroup of the symmetric group on G.

**Proof**: Map g ∈ G to the permutation "left-multiply by g." This is a group homomorphism G → S_G, and it's injective because if gx = hx for all x then g = h. ∎

**What this means**: Groups are *exactly* the groups of permutations, with no more and no less structure. Abstract groups and concrete permutation groups are the same thing.

### The First Isomorphism Theorem
If f: G → H is a homomorphism, then G/ker(f) ≅ im(f).

**Intuition**: f identifies elements that map to the same place. The quotient G/ker(f) collapses exactly those identifications, giving a group isomorphic to f's image.

---

## Subgroups and Quotients: The Structure Theory

The subgroup structure of G is rich information about G.

**Normal subgroups** N ◁ G are those satisfying gNg⁻¹ = N for all g — equivalently, N is the kernel of some homomorphism. These are special because you can form the quotient group G/N, whose elements are cosets gN.

**Simple groups** have no normal subgroups except {e} and G itself. They are the "atoms" of group theory — every finite group can be built from simple groups by extensions (the Jordan-Hölder theorem). The classification of finite simple groups — completed in 2004 — is one of the greatest achievements in mathematics. It has 18 infinite families and 26 sporadic groups, the largest being the Monster group (order ≈ 8 × 10^53).

**The extension problem**: Given N ◁ G with G/N ≅ Q, can we recover G from N and Q? Almost never uniquely — there are many ways to build G from N and Q. Understanding extensions is a deep problem related to group cohomology.

---

## Group Actions: Where Groups Meet Other Objects

A **group action** of G on a set X is a homomorphism G → Sym(X) — each group element acts as a bijection on X, and composition of group elements corresponds to composition of bijections.

This is the fundamental way groups appear in mathematics: as symmetries of other things.

**Orbits and stabilizers**: The orbit of x is {g·x : g ∈ G}. The stabilizer of x is {g : g·x = x}. The Orbit-Stabilizer theorem says:
$$|G| = |Orb(x)| \cdot |Stab(x)|$$

This is Lagrange's theorem in action: the stabilizer is a subgroup, and the orbit is the set of cosets of the stabilizer.

**Key examples of group actions**:
- G acts on itself by left multiplication (Cayley's theorem)
- G acts on itself by conjugation: g·h = ghg⁻¹. The orbits are conjugacy classes, the stabilizers are centralizers.
- S_n acts on {1,...,n} by permuting. The stabilizer of k is S_{n-1}.
- GL(n,F) acts on F^n by matrix multiplication.
- The fundamental group acts on the fiber of a covering space.
- A Lie group acts on a manifold (the setting for differential geometry and mechanics).

**Burnside's lemma / Pólya enumeration**: The number of orbits equals the average number of fixed points: |X/G| = (1/|G|) Σ_{g∈G} |Fix(g)|. Used to count colorings, necklaces, chemical structures.

---

## The Road Forward

Groups are the beginning of a long thread:

- **Rings and fields**: What if you have two operations? [[algebra/rings-and-fields]]
- **Modules**: What if a ring acts on an abelian group? (Generalizes vector spaces)
- **Representation theory**: What if a group acts on a vector space? The characters of a group (traces of representation matrices) encode deep information. [[connections/symmetry-everywhere]]
- **Lie groups**: What if the group is also a manifold? This is the setting for continuous symmetries, fundamental to physics. [[geometry/differential-geometry]]
- **Algebraic topology**: The fundamental group and homology groups measure topological structure. [[connections/algebra-meets-topology]]
- **Galois theory**: The symmetry group of a polynomial's splitting field determines solvability by radicals.

---

## Problems That Build Intuition

1. **The center**: The center Z(G) = {g ∈ G : gh = hg ∀h} is always a normal abelian subgroup. Compute Z(S_n), Z(D_n), Z(GL(n,F)). What does it mean geometrically when the center is trivial?

2. **Conjugacy classes**: In S_n, two permutations are conjugate if and only if they have the same cycle type. Prove this. How many conjugacy classes does S_4 have? S_5?

3. **The quaternion group**: Q_8 = {±1, ±i, ±j, ±k} under quaternion multiplication. Show it has order 8. Find all subgroups. Is it isomorphic to D_4? Compare their structure — same order, very different character.

4. **p-groups**: A group of prime order p is cyclic. Prove it using Lagrange's theorem. Then: a group of order p² is abelian. (Hint: use the class equation and the fact that the center is nontrivial for p-groups.)

5. **The sign homomorphism**: S_n → {±1} sends each permutation to its sign. Every permutation can be written as a product of transpositions; the parity of the number of transpositions is well-defined. Why? What is the kernel?

6. **Classification**: All groups of order ≤ 7. For order 4: there are exactly two (Z/4Z and Z/2Z × Z/2Z). For order 6: there are exactly two (Z/6Z and S_3). How do you know these are not isomorphic?

7. **Non-abelian extension**: Is every extension of Z/2Z by Z/2Z abelian? Find all groups of order 4 by considering the extension problem.

8. **Burnside**: How many distinct necklaces can you make with 3 beads, each colored red or blue, if two necklaces are the same when one can be rotated to the other? How many if you also allow reflections?

---

*Connected to: [[connections/symmetry-everywhere]], [[topology/fundamental-group]], [[connections/algebra-meets-topology]], [[algebra/rings-and-fields]]*
