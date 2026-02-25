---
tags: [algebra, linear-algebra, foundations, geometry, physics]
connections: [algebra/groups, connections/fourier-analysis-everywhere, connections/symmetry-everywhere, geometry/differential-geometry]
---

# Linear Algebra: The Geometry of Linear Maps

> "Linear algebra is the study of the simplest kind of structure: flat structure. Flat is beautiful because it is tractable. It is interesting because everything locally is flat — if you zoom in far enough, any smooth manifold looks like ℝⁿ."

Linear algebra is the foundation of everything. Differential geometry (tangent spaces), representation theory (linear actions of groups), functional analysis (infinite-dimensional spaces), quantum mechanics (Hilbert spaces), numerical methods, machine learning — all rest on linear algebra.

But linear algebra is typically taught as matrix manipulation. The right perspective is **geometric**: linear algebra is the study of linear maps between vector spaces, understood through the geometry of transformations.

---

## The Right Way to Think About Vector Spaces

A **vector space** V over a field k is a set with:
- An abelian group structure (addition of vectors)
- Scalar multiplication by elements of k, satisfying distributivity

But the definition misses the point. The right way to think of a vector space is:
**A vector space is a geometric object, and its elements are arrows, not numbers.**

The point of choosing a basis {e₁, ..., e_n} is to *coordinatize* — to identify V with kⁿ for computational purposes. But the choice of basis is arbitrary, and deep facts about linear maps are *basis-independent*.

**Basis-independence as a heuristic**: If a statement about a linear map requires choosing a specific basis to prove, ask: is there a basis-free proof? The basis-free proof usually reveals the geometric content.

---

## Linear Maps: The Morphisms of Linear Algebra

A **linear map** T: V → W satisfies T(av + bw) = aT(v) + bT(w). These are the morphisms of the category Vect_k.

**Choosing bases**: Once you choose bases for V and W, every linear map is a matrix. But the matrix depends on the choice of bases. Two matrices A and B represent the same linear map iff B = P⁻¹AP for some invertible matrix P (change of basis).

**The intrinsic objects** (basis-free):
- kernel(T) = {v ∈ V : Tv = 0} — the "failure of injectivity"
- image(T) = {Tv : v ∈ V} — what T "sees"
- The rank-nullity theorem: dim(V) = dim(ker T) + dim(im T)

**The rank-nullity theorem is the First Isomorphism Theorem** for vector spaces: V/ker(T) ≅ im(T).

---

## The Dual Space and Duality

The **dual space** V* = Hom(V, k) consists of all linear maps V → k (linear functionals).

If V has basis {e₁, ..., e_n}, the **dual basis** {e¹, ..., eⁿ} (where e^i(e_j) = δ^i_j) gives a natural isomorphism V ≅ V*. But this isomorphism *depends on the choice of basis*.

The **double dual** V** is canonically isomorphic to V for finite-dimensional spaces: the map V → V**, v ↦ (φ ↦ φ(v)), is a natural isomorphism requiring no choices. This is the example that motivated Eilenberg and Mac Lane to invent category theory and natural transformations.

**Why duality matters**:
- A matrix A acts on column vectors (elements of V); its transpose Aᵀ acts on row vectors (elements of V*). Duality exchanges the two views.
- In differential geometry: tangent vectors live in TₚM; cotangent vectors (1-forms) live in T*ₚM. Integration is pairing between chains and cochains. Stokes' theorem is an instance of duality.
- In homology/cohomology: Poincaré duality for oriented compact manifolds says H_k(M) ≅ H^{n-k}(M). Cup product and cap product are instances of the pairing between cohomology and homology.
- In functional analysis: the dual of Lᵖ is L^q where 1/p + 1/q = 1. The Riesz representation theorem identifies the dual of a Hilbert space with itself.

---

## The Spectral Theorem: The Central Theorem of Linear Algebra

**The main question**: When can you choose a basis in which a linear map looks simple?

A map T: V → V is **diagonalizable** if there exists a basis of eigenvectors: Tv = λv for each basis vector v. In such a basis, T is represented by a diagonal matrix.

Not every map is diagonalizable. The obstruction is the **Jordan normal form**: every linear map over an algebraically closed field is similar to a block diagonal matrix where each block is λI + N (scalar + nilpotent). The nilpotent blocks represent "failures of diagonalizability."

**The Spectral Theorem for self-adjoint operators**: If V is a finite-dimensional real (or complex) inner product space and T = T* (T is self-adjoint / Hermitian), then:
1. All eigenvalues of T are real
2. Eigenvectors for different eigenvalues are orthogonal
3. V has an orthonormal basis of eigenvectors of T

In matrix language: every real symmetric matrix is orthogonally diagonalizable. Every Hermitian matrix is unitarily diagonalizable.

**Why self-adjointness is key**: T* is defined by ⟨Tu, v⟩ = ⟨u, T*v⟩. Self-adjoint means ⟨Tu, v⟩ = ⟨u, Tv⟩ — the inner product is "preserved" by T. This forces the eigenvalues to be real (proof: if Tv = λv, then λ||v||² = ⟨Tv, v⟩ = ⟨v, Tv⟩ = λ̄||v||², so λ = λ̄, hence λ ∈ ℝ).

**Physical importance**: In quantum mechanics, observable quantities are represented by self-adjoint operators (Hermitian matrices for finite systems). The eigenvalues are the possible measurement outcomes; the eigenvectors are the corresponding states. The spectral theorem guarantees these outcomes are real.

**The infinite-dimensional spectral theorem**: For compact self-adjoint operators on a Hilbert space, the same result holds. For unbounded self-adjoint operators (the typical case in quantum mechanics), the spectral theorem gives a "spectral measure" rather than discrete eigenvalues — the spectrum can be continuous. This is the mathematical foundation of quantum mechanics.

---

## Tensor Products: The Language of Multilinearity

Given vector spaces V and W, the **tensor product** V ⊗ W is the "universal bilinear space": bilinear maps V × W → U correspond to linear maps V ⊗ W → U.

**Construction**: V ⊗ W has basis {eᵢ ⊗ fⱼ} where {eᵢ} and {fⱼ} are bases of V and W. So dim(V ⊗ W) = dim V · dim W.

**Elements**: v ⊗ w = "tensor product of v and w." Not every element of V ⊗ W is of this form — there are "entangled" tensors Σᵢ vᵢ ⊗ wᵢ that are not simple tensors. This entanglement is exactly the quantum entanglement of quantum mechanics!

**Key examples and interpretations**:
- V ⊗ V* ≅ End(V) (the space of linear maps V → V)
- V* ⊗ V* = bilinear forms on V
- Symmetric and antisymmetric tensors: Sym²(V) = {bilinear symmetric forms on V*}, Λ²(V) = {antisymmetric bilinear forms on V*}
- The exterior algebra Λ*(V) = ⊕_k Λ^k(V): the algebra of differential forms

**Quantum mechanics**: A quantum system is a Hilbert space H. A composite system of two parts with Hilbert spaces H₁ and H₂ has Hilbert space H₁ ⊗ H₂. Entangled states are non-product elements — they cannot be written as ψ₁ ⊗ ψ₂.

**Tensor products of representations**: If V and W are representations of a group G (G acts linearly on each), then V ⊗ W is also a representation: g · (v ⊗ w) = (g·v) ⊗ (g·w). Decomposing V ⊗ W into irreducible representations is the "Clebsch-Gordan problem" — fundamental in quantum mechanics (how do you add angular momenta?).

---

## The Exterior Algebra: Orientation and Volume

The **exterior algebra** Λ*(V) = ⊕_{k=0}^{n} Λ^k(V) has:
- Λ⁰(V) = k (scalars)
- Λ¹(V) = V
- Λ^k(V) = k-th exterior power (alternating k-tensors)
- Λ^n(V) ≅ k (one-dimensional, if dim V = n)

The exterior product: v ∧ w = -w ∧ v (antisymmetric). In particular, v ∧ v = 0.

**Geometric interpretation**: v₁ ∧ ... ∧ v_k represents the oriented k-dimensional parallelepiped spanned by v₁, ..., v_k. Its "size" is the k-dimensional volume. Two k-tuples span the same oriented subspace iff they give proportional exterior products.

**Determinant**: The determinant is the unique alternating multilinear map V^n → k with det(e₁, ..., e_n) = 1. In exterior algebra: det(v₁, ..., v_n) is the coefficient when v₁ ∧ ... ∧ v_n = det · e₁ ∧ ... ∧ e_n.

**Differential forms**: On a manifold M, Ω^k(M) = smooth sections of Λ^k(T*M). These are the k-forms: things you integrate over k-dimensional submanifolds. The exterior derivative d: Ω^k → Ω^{k+1} satisfies d² = 0 (the crucial identity!), giving de Rham cohomology. Stokes' theorem: ∫_∂M ω = ∫_M dω.

---

## Singular Value Decomposition: The Structure of All Matrices

Every m×n matrix A can be written as:
$$A = U \Sigma V^T$$
where U is m×m orthogonal, V is n×n orthogonal, and Σ is m×n diagonal (singular values σ₁ ≥ σ₂ ≥ ... ≥ 0).

**Interpretation**: A linear map V → W (after choosing orthonormal bases) is:
1. Rotate in V (apply V^T)
2. Scale along coordinate axes (apply Σ)
3. Rotate in W (apply U)

Every linear map is just scaling + rotation. The singular values tell you "how much stretching" in each direction.

**Applications**:
- **Low-rank approximation**: The best rank-k approximation to A (in Frobenius norm) is U_k Σ_k V_k^T (keep the k largest singular values). This is the foundation of PCA, image compression, recommendation systems.
- **Pseudoinverse**: A⁺ = VΣ⁺U^T gives the least-squares solution to Ax = b: x = A⁺b minimizes ||Ax - b||.
- **Condition number**: σ₁/σ_n measures how "sensitive" the linear system Ax = b is to perturbations. Large condition number = numerically unstable.

---

## Eigenvalues and the Characteristic Polynomial

The **characteristic polynomial** of a matrix A is det(xI - A) = (x - λ₁)^{m₁} ··· (x - λ_k)^{m_k}.

Over an algebraically closed field (like ℂ), this factors completely. Over ℝ, it may have complex roots — the matrix has no real eigenvectors for those eigenvalues. (Example: rotation by π/2 in ℝ².)

**Jordan normal form**: Over ℂ, every matrix is similar to a Jordan matrix: diagonal blocks of the form:
$$J_\lambda = \begin{pmatrix} \lambda & 1 & & \\ & \lambda & 1 & \\ & & \ddots & 1 \\ & & & \lambda \end{pmatrix}$$

The Jordan blocks capture the "generalized eigenvectors" — vectors v where (A-λI)^k v = 0 for some k > 1.

**Why it matters**: The Jordan form classifies linear maps over algebraically closed fields up to conjugacy. Two matrices are conjugate iff they have the same Jordan form. This is the classification theorem for finitely generated modules over k[x] (the ring of polynomials) — since a matrix A on V makes V into a k[x]-module via x·v = Av.

---

## Linear Algebra in Infinite Dimensions: Functional Analysis

Much of analysis is "linear algebra in infinite dimensions." The key ideas survive, but the theory becomes richer and harder.

**Banach spaces**: Complete normed vector spaces. Key examples: Lᵖ(μ), C(K), Sobolev spaces H^k.

**Hilbert spaces**: Complete inner product spaces. The "best" infinite-dimensional spaces for analysis — they have an orthonormal basis (possibly uncountable), a spectral theorem for self-adjoint operators, and a version of the Riesz representation theorem.

**Bounded operators**: T: H → H with ||T|| = sup_{||v||=1} ||Tv|| < ∞. The norm makes the space of bounded operators B(H) into a Banach algebra (C*-algebra structure with T ↦ T*).

**Compact operators**: The analogue of finite-rank maps — they map bounded sets to precompact sets. The spectral theorem holds for compact self-adjoint operators: H decomposes into eigenspaces, with eigenvalues forming a sequence → 0.

**The Fredholm alternative**: For compact T and any λ ≠ 0: either (λI - T) is invertible, or it has a finite-dimensional kernel and cokernel of the same dimension. This is the infinite-dimensional version of rank-nullity.

**Spectral theory**: For non-compact operators (differential operators, Schrödinger operators), the spectrum can be continuous. The "essential spectrum" vs "discrete spectrum" distinction is crucial in quantum mechanics.

---

## Connections to Other Fields

### Representation Theory
Representation theory is linear algebra done equivariantly. A representation is a vector space V with a group action G × V → V by linear maps. Decomposing V into irreducible representations is simultaneous diagonalization of the group action.

The irreducible representations of a compact group G correspond to the "pure frequencies" in L²(G) (Peter-Weyl theorem) — this is Fourier analysis as linear algebra. See [[connections/fourier-analysis-everywhere]].

### Differential Geometry
At each point p of a manifold M, the tangent space TₚM is a vector space. The tangent bundle TM is a vector bundle (a family of vector spaces parametrized by M). Connections, curvature, and parallel transport are all linear-algebraic concepts applied fiberwise.

The Riemann tensor is a (1,3)-tensor — an element of T^* ⊗ T^* ⊗ T^* ⊗ T at each point. Einstein's equations are tensor equations. See [[geometry/differential-geometry]].

### Quantum Mechanics
States are unit vectors in a Hilbert space H. Observables are self-adjoint operators A on H. The measurement axiom: measuring A on state |ψ⟩ gives eigenvalue λ_n with probability |⟨λ_n|ψ⟩|². The expected value is ⟨ψ|A|ψ⟩. Time evolution: |ψ(t)⟩ = e^{-iHt/ħ}|ψ(0)⟩ (the unitary group generated by the Hamiltonian H).

Linear algebra is not merely a tool in quantum mechanics — quantum mechanics *is* the linear algebra of Hilbert spaces.

---

## Problems That Build Intuition

1. **Dual maps**: Let T: V → W be a linear map. Define the dual map T*: W* → V* by (T*φ)(v) = φ(Tv). Show T** = T under the identification V ≅ V**. Show rank(T) = rank(T*). What is the relationship between ker(T) and im(T*)?

2. **Tensor products in quantum mechanics**: Consider two qubits (spin-1/2 particles): H₁ = H₂ = ℂ². The state space is ℂ² ⊗ ℂ². The Bell states: |Φ+⟩ = (|00⟩ + |11⟩)/√2. Show this is not a product state (not of the form |ψ₁⟩ ⊗ |ψ₂⟩). This entanglement is the resource for quantum teleportation.

3. **Jordan form**: Find the Jordan form of A = [[3,1],[0,3]] and B = [[3,0],[0,3]]. Both have eigenvalue 3 with algebraic multiplicity 2. Why are they different? What is the difference geometrically?

4. **SVD and image compression**: Take an m×n matrix A representing an image (pixel values). The SVD A = UΣV^T. Compute the rank-k approximation A_k = UΣ_kV^T (keep k largest singular values). How does the quality of the approximation depend on k? When does it look "good enough"?

5. **Exterior algebra and determinants**: Prove that det(AB) = det(A)det(B) using the exterior algebra characterization of the determinant (as the unique alternating multilinear function of the columns that equals 1 on the identity). The proof is two lines.

6. **The spectral theorem in action**: Show that the matrix [[2,1],[1,2]] is symmetric (self-adjoint over ℝ) and find its eigenvalues and eigenvectors. Verify the eigenvectors are orthogonal. Express any vector in ℝ² in the eigenvector basis.

7. **Spectral theorem for compact operators**: Consider the integral operator (Tf)(x) = ∫₀¹ K(x,y)f(y)dy on L²([0,1]) with K(x,y) = K(y,x) (symmetric kernel). This is a compact self-adjoint operator. State the spectral theorem for T. What are the eigenfunctions of T when K(x,y) = min(x,y)?

8. **Representation theory via linear algebra**: The symmetric group S₃ has 3 irreducible representations (over ℂ): the trivial, the sign, and the standard (2-dimensional). Decompose the representation of S₃ acting on ℂ³ by permuting coordinates (the "permutation representation") into irreducibles. Which irreducibles appear?

---

*Connected to: [[algebra/groups]], [[connections/fourier-analysis-everywhere]], [[connections/symmetry-everywhere]], [[geometry/differential-geometry]]*
