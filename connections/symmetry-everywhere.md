---
tags: [connections, symmetry, group-theory, physics, representation-theory, galois-theory]
connections: [algebra/groups, geometry/differential-geometry, geometry/fiber-bundles, connections/algebra-meets-topology]
---

# Symmetry Everywhere

> "The universe is not only queerer than we suppose, but queerer than we *can* suppose." — Haldane
>
> But mathematics is the one place where the strangeness can be made precise. And the language of symmetry is group theory.

The single most important concept unifying mathematics and physics is **symmetry**. Wherever you see structure, you find symmetry. Wherever you find symmetry, you find a group.

This file is a tour of how the same mathematical structure — the group — appears in radically different contexts, always measuring the same kind of thing: what stays the same.

---

## The Central Principle

**Noether's Theorem (informal)**: Every continuous symmetry of a physical system corresponds to a conserved quantity.

- Symmetry under time translation → Conservation of energy
- Symmetry under spatial translation → Conservation of momentum
- Symmetry under rotation → Conservation of angular momentum
- Symmetry under phase rotation (U(1)) → Conservation of electric charge

This is not a metaphor. Emmy Noether proved in 1915 that this is a theorem. Symmetry groups *are* conservation laws. The group tells you what is preserved.

---

## Symmetry in Algebra: Galois Theory

**The question**: When can a polynomial equation be solved by radicals?

**The answer**: When its Galois group is solvable.

Here is the story. Given a polynomial p(x) = x^n + a_{n-1}x^{n-1} + ... + a_0 with rational coefficients, its roots r₁, ..., r_n are algebraic numbers in some extension field K of Q.

The **Galois group** Gal(K/Q) is the group of field automorphisms of K that fix Q. These automorphisms permute the roots among themselves. The Galois group is the symmetry group of the roots.

**Key correspondences** (Galois correspondence):
- Subgroups of Gal(K/Q) ↔ Intermediate fields Q ⊆ F ⊆ K
- Normal subgroups ↔ Galois extensions
- Index [Gal:H] = [F:Q] (field degree = group index)

**Solvability by radicals**: A polynomial is solvable by radicals iff its Galois group is **solvable** — meaning it has a chain of subgroups {e} = G_n ◁ G_{n-1} ◁ ... ◁ G_0 = G where each quotient G_i/G_{i+1} is abelian.

- Degree 1, 2, 3, 4: Always solvable (Galois groups are subgroups of S_4, which is solvable)
- Degree 5 and above: The general polynomial has Galois group S_5, which is *not* solvable (it contains A_5, a simple group)

This is why there is no "quintic formula." The obstruction is algebraic-topological: A_5 ≅ the symmetry group of the icosahedron, and its simplicity is a fact about the icosahedron's geometry.

**The miracle**: The solvability of a polynomial — a question in number theory — is determined by the group theory of its symmetries — which is in turn determined by the geometry of a Platonic solid.

---

## Symmetry in Geometry: The Erlangen Programme

Klein's 1872 insight: **geometry = the study of properties invariant under a group of transformations**.

Different geometries correspond to different groups:

| Geometry | Group | Invariants |
|----------|-------|------------|
| Euclidean | Rigid motions (translations + rotations + reflections) | Distances, angles |
| Similarity | Similitudes (+ scalings) | Angles (not distances) |
| Affine | Affine transformations | Parallelism, area ratios |
| Projective | Projective transformations | Cross-ratio, collinearity |
| Hyperbolic | Möbius transformations preserving unit disk | Hyperbolic distances |
| Conformal | All angle-preserving maps (infinite-dimensional) | Angles locally |
| Symplectic | Symplectomorphisms | Volume in phase space |

This unifies all of classical geometry. When you change the group, you change the geometry. The "size" of the group (how many transformations) measures how "coarse" the geometry is — projective geometry sees less than Euclidean geometry because more transformations preserve its structure.

**Projective geometry**: The projective plane RP² is the Euclidean plane plus a "line at infinity." Parallel lines meet at infinity. The group is PGL(3, R) ≅ GL(3, R) / (nonzero scalars).

Projective geometry is the natural home of homogeneous coordinates, perspective drawing, and projective algebraic varieties. It is "coarser" than Euclidean geometry — it doesn't see distances, only incidence.

---

## Symmetry in Physics: Gauge Theory

Modern physics is built on gauge symmetry. Here is the structure:

**Electromagnetism**: The gauge group is U(1), the circle group of complex numbers of modulus 1. Physically: you can multiply the wave function ψ by a phase e^{iθ} that depends on position and time, and the physics doesn't change. To make this local symmetry (different θ at each point) consistent, you need a **connection** (gauge field) — which is exactly the electromagnetic potential A_μ. The curvature of this connection is the electromagnetic field tensor F_μν.

**Yang-Mills theories**: Generalize to non-abelian gauge groups. The weak force uses SU(2), the strong force uses SU(3). The connection is a Lie-algebra-valued 1-form; the curvature is the field strength; matter fields transform in representations of the gauge group.

**The Standard Model gauge group**: U(1) × SU(2) × SU(3).

**General Relativity**: The "gauge symmetry" is diffeomorphism invariance — the freedom to relabel coordinates. The "gauge field" is the metric g_μν; the "curvature" is the Riemann tensor; Einstein's equations say the curvature equals the stress-energy tensor.

**The deep pattern**: In each case:
- A group G (the gauge group or symmetry group)
- A principal G-bundle over spacetime (the bundle of "frames" or "phases")
- A connection on the bundle (the gauge field / physical potential)
- The curvature of the connection (the field strength / electromagnetic field / Riemann tensor)

See [[geometry/fiber-bundles]] and [[geometry/differential-geometry]].

---

## Symmetry in Representation Theory

**The question**: If you have a group G acting on various mathematical objects, what are the simplest, most irreducible actions?

**A representation** of G is a group homomorphism G → GL(V) for some vector space V. The group acts on V by linear transformations. The study of all representations of G — and how they decompose into irreducible pieces — is **representation theory**.

Why care? Because:
1. Every object on which G acts (every G-set, G-module, etc.) decomposes into representations
2. The irreducible representations encode the "fundamental symmetries" of G
3. Representation theory classifies particles in physics (see below)
4. It connects group theory to linear algebra and analysis (Fourier analysis is representation theory)

**Schur's lemma**: A G-equivariant map between two irreducible representations is either zero or an isomorphism. This means irreducible representations are the "atoms" of representation theory.

**Characters**: The character χ_V(g) = tr(ρ(g)) (trace of the action of g in representation V) contains full information about the representation. Characters are class functions (constant on conjugacy classes), and the character table of G encodes everything.

**For finite groups**:
- Number of irreducible representations = number of conjugacy classes
- Sum of squares of dimensions = |G|

**Example — S_3**: Three conjugacy classes ({e}, {(12),(13),(23)}, {(123),(132)}), so three irreducible representations: the trivial (dimension 1), the sign (dimension 1), and the standard (dimension 2). Indeed 1² + 1² + 2² = 6 = |S_3|.

### Fourier Analysis as Representation Theory

Fourier analysis on the circle: functions f: S¹ → C decompose as f(θ) = Σ_{n∈Z} ĉ_n e^{inθ}.

This is exactly the **Peter-Weyl theorem** for S¹ = U(1): the irreducible representations of U(1) are the characters e^{inθ} for n ∈ Z, and L²(U(1)) decomposes as a direct sum of these representations.

More generally: for any compact group G, L²(G) decomposes as ⊕_V V ⊗ V* (sum over all irreducible representations V). This is why Fourier analysis on R^n, on the circle, on the torus, and on finite groups are all instances of the same theory.

**Non-abelian Fourier analysis**: For non-abelian groups, the "frequencies" are matrix-valued. The irreducible representations replace the exponentials e^{inθ}.

### Representations and Physics

In quantum mechanics, the state space is a Hilbert space, and symmetries act as unitary operators. An **elementary particle** corresponds to an **irreducible unitary representation** of the symmetry group.

- **Spin**: Irreducible representations of SU(2) ≅ Sp(1) (the spin group, the double cover of SO(3)). Spin-j particles correspond to the (2j+1)-dimensional representation. Electrons have spin 1/2, photons spin 1, Higgs spin 0.

- **Particles in the Standard Model**: Classified by representations of U(1) × SU(2) × SU(3). Quarks transform in the fundamental representation of SU(3); gluons in the adjoint representation.

- **Wigner's theorem**: Every symmetry of quantum mechanics is a unitary or antiunitary operator. The full symmetry group of relativistic quantum mechanics is the **Poincaré group** (Lorentz transformations + translations). Its irreducible representations are classified by mass and spin — and these are *exactly* the possible kinds of elementary particles.

---

## Symmetry in Number Theory: L-functions and the Langlands Program

The deepest and most mysterious appearance of symmetry in mathematics.

**The classical story**: The Riemann zeta function ζ(s) = Σ n^{-s} has a functional equation relating ζ(s) to ζ(1-s). It has symmetry under s ↦ 1-s (up to a gamma function factor). This symmetry is connected to the additive Fourier transform on R.

More generally, **L-functions** associated to number-theoretic objects (Dirichlet characters, elliptic curves, modular forms) all satisfy functional equations — symmetries. These symmetries reflect the group-theoretic structure of the Galois group Gal(Q̄/Q) acting on various algebraic objects.

**The Langlands program** (1967-present): A vast web of conjectures connecting:
- Representations of Galois groups Gal(Q̄/Q) → GL(n) (arithmetic side)
- Automorphic representations of GL(n, A_Q) (analytic side)

These are related by the **Langlands correspondence**. The simplest case: Artin's conjecture for GL(1) is class field theory (proved). For GL(2), Langlands predicted that L-functions of 2-dimensional Galois representations are L-functions of automorphic forms — the Shimura-Taniyama conjecture. Wiles proved the special case needed for Fermat's Last Theorem (1995): every elliptic curve over Q is modular (automorphic).

The full Langlands program is far from proved, but it represents the deepest known symmetry structure in number theory: **the symmetry group of the algebraic numbers controls the harmonic analysis on adele groups**.

---

## The Unity: Why Symmetry Is Fundamental

Every mathematical object has its symmetry group. Two objects are "the same" if they are isomorphic — if there is a symmetry between them. The symmetry group of an object measures how "rigid" it is.

- A set of n elements: symmetry group S_n (any permutation)
- A vector space of dimension n: symmetry group GL(n, F) (any invertible linear map)
- A metric space: symmetry group = isometry group
- A field extension K/Q: Galois group Gal(K/Q)
- A topological space X: group of homeomorphisms Homeo(X)
- A smooth manifold M: group of diffeomorphisms Diff(M) (infinite-dimensional)
- A Riemannian manifold: isometry group (usually finite-dimensional)

The more symmetry, the more constrained and computable the object. A space with a transitive group action — a **homogeneous space** — is determined by a single point and its stabilizer group. The sphere S^n = SO(n+1) / SO(n). This reduction from geometry to group theory is enormously powerful.

**Klein's synthesis**: "Geometry is group theory." The geometry of a space *is* its group of symmetries. To classify geometric structures is to classify groups and their subgroups.

**The modern synthesis**: Category theory makes this precise. An object is "the same as" the category of all maps into it and out of it. Symmetry — the automorphisms of an object — is the group of maps from the object to itself. The Yoneda lemma says: an object is completely determined by its relationships to all other objects.

Symmetry is not just a useful tool. It is the deepest structure in mathematics.

---

*Connected to: [[algebra/groups]], [[geometry/differential-geometry]], [[geometry/fiber-bundles]], [[connections/algebra-meets-topology]], [[logic/propositions-as-types]] (via Galois/covering space correspondence)*
