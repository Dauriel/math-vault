---
tags: [philosophy, proof-techniques, problem-solving, heuristics]
connections: [philosophy/developing-intuition, philosophy/the-unity-of-mathematics]
---

# Proof Strategies: The Toolkit of a Mathematician

> "You have to know everything there is to know about the simple things. If you don't know them deeply, you can't use them." — Terence Tao (paraphrase)

Hilbert and Tao don't just know more theorems. They have a richer toolkit of moves, and they recognize more quickly which move applies in a given situation. This file catalogs the fundamental proof strategies and the heuristics for when to apply them.

This is not a list of techniques to memorize. It is a **map of mathematical moves** — a guide to what kinds of thinking to try when stuck.

---

## Meta-Principle: The Move Toolkit

When stuck on a problem, cycle through:
1. **Change representation** — translate to a different language
2. **Change scale** — zoom in (local) or out (global)
3. **Add structure** — impose extra constraints and see if the problem becomes tractable
4. **Remove structure** — find a weaker version that still captures the key difficulty
5. **Find the right abstraction level** — often neither too concrete nor too abstract
6. **Find the invariant** — what quantity is preserved?
7. **Dualize** — view from the other side

---

## Strategy 1: Induction and Its Variants

**Classical induction**: Prove P(0); assume P(n), prove P(n+1). This is the default for combinatorial and discrete problems.

**Strong induction**: Assume P(k) for all k < n, prove P(n). Better when the inductive step needs more history.

**Structural induction**: For inductively defined objects (trees, terms, proofs): prove the base case; assume true for "sub-objects," prove for the object. Used in logic, type theory, combinatorics.

**Infinite descent** (Fermat): Assume a solution exists, derive a "smaller" solution. This gives an infinite decreasing sequence, contradicting well-ordering. Classic use: √2 is irrational.

**When to use induction**: When the problem has a recursive structure. When you can see how n+1 "contains" n. When there's a natural measure of "complexity" that decreases.

**The hard part of induction is always the inductive hypothesis**: You must figure out not just *what* to prove by induction, but *which* stronger statement to prove. Often the obvious statement has an inductive step that fails, but a strengthened version goes through. "Strengthen the hypothesis" is one of the most productive moves in induction.

---

## Strategy 2: Contradiction and Contrapositive

**Proof by contradiction**: Assume ¬P, derive a contradiction. The contradiction shows ¬P is false, so P is true.

**Contrapositive**: To prove P → Q, prove ¬Q → ¬P (which is logically equivalent).

**When to use contradiction**: When the negation of the conclusion has strong consequences. Classic example: "√2 is irrational." Assume it's rational; write it as p/q in lowest terms; derive that p and q are both even, contradiction.

**The subtle point**: Not every proof by contradiction is necessary. Sometimes you can convert to a direct proof by finding the right intermediate lemma. Ask: "Is the contradiction doing real work, or am I just hiding a direct argument inside a contradiction shell?"

**Contrapositive vs. contradiction**: Prefer contrapositive when the converse (not-conclusion → not-hypothesis) is natural. Contradiction is needed when there's no clear "positive thing to prove" — when the existence of any counterexample is itself the contradiction.

---

## Strategy 3: Compactness / Finiteness Arguments

**Compactness in topology**: A property holds globally if it holds locally on a finite subcover.

**Compactness in logic (model theory)**: An infinite set of sentences has a model iff every finite subset does. Used to transfer results from finite to infinite structures (or to construct non-standard models).

**Pigeonhole principle**: n+1 objects in n boxes → some box has ≥ 2 objects. Trivial statement; profound applications.

**The Bolzano-Weierstrass theorem**: Every bounded sequence in ℝⁿ has a convergent subsequence. Compactness in analysis.

**When to use compactness**: When you need to pass from local to global. When you need to extract a limit point from a sequence. When you need finitary structure from infinitary hypotheses.

**The standard move**: Cover your space with open sets on each of which some property is easy to verify. Extract a finite subcover. Use the finite case to get the global result.

**Tychonoff's theorem** (product of compact spaces is compact) is surprisingly powerful: it implies the ultrafilter lemma, Zorn's lemma (and hence axiom of choice), and many nonstandard analysis results.

---

## Strategy 4: Probabilistic Arguments

**The probabilistic method** (Erdős): To show an object with property P exists, construct a random object and show Pr[P holds] > 0.

The random object doesn't need to be specified — you just need any probability distribution where the expected number of "bad" events is less than 1.

**The basic template**:
1. Define a random process on the object space
2. Compute E[number of bad events] < 1 (or better: compute Pr[bad] < 1)
3. Conclude a good object exists

**Classic applications**:
- Ramsey theory lower bounds: Random 2-coloring of K_n edges → expected # monochromatic K_k subgraphs < 1 for n ≈ 2^{k/2}
- Graph theory: Random graphs have surprising properties (Erdős-Rényi)
- Combinatorics: Constructing objects with desired properties by randomized algorithms

**Lovász Local Lemma**: If "bad events" A₁, ..., A_k have small individual probability and each depends on few others, then Pr[no A_i occurs] > 0. More refined than just bounding expectation.

**The probabilistic method via second moment**: If E[X] > 0 and E[X²] ≤ cE[X]² for some constant c, then Pr[X > 0] ≥ 1/c. Ensures the object not only exists but is "common."

**When to use probability**: When you can't construct an explicit example but need to show existence. When you want to show a random structure has a property "with high probability."

---

## Strategy 5: Counting / Bijections / Double Counting

**Bijective proof**: Show |A| = |B| by constructing an explicit bijection. Often more illuminating than computing |A| and |B| separately.

**Double counting**: Count the same quantity two ways. If you can compute |S| in two different ways, you get an identity. Classic: the number of edges in a bipartite graph counted from each side.

**Generating functions**: Encode a sequence (a_n) as the power series f(x) = Σ a_n xⁿ. Product of generating functions encodes convolution; algebra of generating functions encodes combinatorial identities. See [[connections/fourier-analysis-everywhere]] for the analytic perspective.

**Inclusion-exclusion**: |A₁ ∪ ... ∪ A_k| = Σ|A_i| - Σ|A_i ∩ A_j| + ... The Möbius function in number theory is inclusion-exclusion for posets (Möbius inversion formula).

**Binomial theorem**: (1+x)^n = Σ C(n,k) x^k. This is a generating function identity. The algebraic proof (expand the product) and the combinatorial proof (count subsets) illuminate different aspects.

---

## Strategy 6: Continuity / Intermediate Value / Connectedness

**Intermediate value theorem**: A continuous function on [a,b] attains every value between f(a) and f(b). In topology: the continuous image of a connected space is connected.

**When to use**: To prove existence of a solution to f(x) = c by showing f takes values on both sides of c. Classic: every odd-degree polynomial has a real root. The game-theoretic "hot game" has a stable strategy.

**The topological version**: A connected topological space cannot be split into two disjoint non-empty open sets. If f: X → {0,1} is continuous, it must be constant.

**Degree theory**: A continuous map f: Sⁿ → Sⁿ has a degree (winding number in 1D; generalization in higher dimensions). This degree is preserved under homotopy. If deg(f) ≠ deg(g), they are not homotopic. Used to prove Brouwer fixed-point theorem, Borsuk-Ulam theorem, hairy ball theorem.

**Fixed-point theorems**:
- Brouwer: f: Dⁿ → Dⁿ continuous → f has a fixed point
- Banach: f: X → X a contraction on a complete metric space → f has a unique fixed point
- Schauder: f: K → K continuous, K compact convex in a Banach space → f has a fixed point
These are the "existence theorems" of analysis and applied mathematics.

---

## Strategy 7: Algebraization / Invariants

**Find an invariant**: A quantity that doesn't change under the allowed operations. If you can reach state A from state B only via these operations, and your invariant takes different values on A and B, then A is not reachable from B.

**Coloring arguments**: A special case of invariants. Color the elements; show the operation preserves some coloring property; conclude impossibility.

**Monovariant**: A quantity that changes monotonically (always increases or always decreases). If a process continues forever, the monovariant grows without bound — contradiction if bounded.

**Algebraization**: Translate the problem into algebra. Can you encode the problem as a linear algebra problem? A polynomial identity? A group-theoretic statement?

**Characteristic polynomial / minimal polynomial**: For a linear map, the characteristic polynomial encodes eigenvalues (algebraic multiplicities). The minimal polynomial is the smallest polynomial killing the map. Cayley-Hamilton: the characteristic polynomial kills the map (p(A) = 0).

**The polynomial method** (Croot-Lev-Pach, Ellenberg-Gijswijt): Encode combinatorial sets as polynomials; use the "polynomial method" to bound their size. Recent breakthrough in cap-set problem: upper bound on the size of a set in 𝔽₃ⁿ with no 3-term arithmetic progression.

---

## Strategy 8: Linearization and Perturbation

**Linearization**: A nonlinear problem near a solution often looks linear. Use the Jacobian matrix (or derivative) to understand local behavior. If the linearization is well-behaved, the implicit function theorem often gives the solution.

**Taylor expansion**: f(x+h) = f(x) + f'(x)h + (1/2)f''(x)h² + ... . The leading-order term is the linear part; higher terms are corrections. Many hard problems are solvable "to first order" with the corrections bounded.

**Perturbation theory**: If T = T₀ + εT₁ (a small perturbation of a well-understood operator), expand the solution as x = x₀ + εx₁ + ε²x₂ + ... and solve order by order. Works when the "unperturbed" problem is exactly solvable. Foundation of quantum perturbation theory, KAM theory, etc.

**KAM theorem**: For nearly-integrable Hamiltonian systems (small perturbation of an integrable system), most invariant tori survive. The key: Diophantine conditions on the frequencies prevent resonances that would destroy the tori.

**Spectral perturbation**: If A(ε) = A₀ + εA₁ + ..., the eigenvalues λ(ε) and eigenvectors v(ε) can often be expanded as power series in ε (when eigenvalues are simple; more subtle for degenerate cases).

---

## Strategy 9: Duality

**Mathematical duality** is pervasive. Every time you see a construction, ask: what is the dual?

**Key dualities**:
- Vector spaces: V and V* = Hom(V, k); double dual V** ≅ V
- Homology and cohomology: Poincaré duality H_k(M) ≅ H^{n-k}(M) for closed oriented n-manifolds
- Fourier duality: functions on G and functions on Ĝ are interchanged by the Fourier transform
- Projective duality: points and hyperplanes in projective space are dual
- Pontryagin duality: a locally compact abelian group G and its character group Ĝ
- Electric-magnetic duality (Montonen-Olive, S-duality): exchange gauge group G and its Langlands dual G^∨
- Mirror symmetry: exchange symplectic and complex geometry

**Using duality in proofs**: Sometimes proving the dual statement is easier, and then you transfer back. A surjective map A: V → W is dual to an injective map A*: W* → V*. A problem about points (direct) might be easier as a problem about hyperplanes (projective dual).

---

## Strategy 10: Functoriality / Universal Properties

**Functoriality as a proof technique**: If you have a functor F: C → D, any structural fact in C translates to D. For example: if X and Y are not homeomorphic, and you have a functor F: Top → Grp, then F(X) and F(Y) might not be isomorphic — giving a proof of non-homeomorphism.

**Universal property**: If you characterize an object by a universal property, you get the object's maps for free. Once you know the product A × B satisfies Hom(C, A×B) ≅ Hom(C,A)×Hom(C,B), you know how to define maps into it.

**When two things have the same universal property**: They are canonically isomorphic. This is a complete proof of isomorphism — no computation needed.

**Adjoint functors as shortcuts**: If F ⊣ G, then Hom(FA, B) ≅ Hom(A, GB). You can move F from one side to G on the other. Many proofs become one-line applications of an adjunction.

---

## Strategy 11: Tao's Approach — Decomposition and Approximation

Terence Tao has articulated a general approach to hard analytic problems:

### Decomposition
Split the problem into "structured" and "pseudorandom" parts. The structured part is handled by algebra or number theory; the pseudorandom part is handled by analytic bounds.

**Example (Green-Tao)**: Primes = structured (relate to arithmetic progressions) + pseudorandom (relative to the "W-trick" smooth set). The pseudorandom part is bounded by Gowers norms; the structured part is the Furstenberg-Szemerédi theorem.

### The Uncertainty Principle as a Guide
There is always a tension between:
- **Localization in physical space** (knowing where things are)
- **Localization in frequency space** (knowing what frequencies are present)

When a function is concentrated (in either space or frequency), you can say a lot about it. The hard case is when it's not concentrated. Understanding the "uncertainty principle" for your specific problem often reveals the right decomposition.

### Dyadic / Littlewood-Paley Decomposition
Decompose a function into "frequency blocks" f = Σ_j f_j where f_j contains only frequencies in [2^j, 2^{j+1}]. Each block behaves like a simple oscillation at scale 2^j. Sum up the estimates for each block.

This is the foundation of modern harmonic analysis and PDEs. It replaces a single hard estimate with many easier estimates (one per frequency scale).

### The "T T*" argument
To estimate a linear operator T: X → Y, note ||T||² = ||TT*|| (where T* is the adjoint). If TT* is easier to understand (e.g., has a nice kernel), this reduces the problem.

---

## The Hilbert Perspective: Formalization and Rigorization

Hilbert's approach to any subject:
1. **Find the right axioms**: What is the minimal set of assumptions that makes the theory work?
2. **Prove the consistency and completeness of the axioms**: Do the axioms lead to contradiction? Do they determine everything?
3. **Find the invariants and canonical forms**: What data classifies objects up to isomorphism?
4. **Build the theory on the axioms alone**: Avoid appeals to intuition that go beyond the axioms

The Hilbert program (broadly construed) produced:
- Axiomatic geometry (Hilbert's Grundlagen der Geometrie): the geometry of the Greeks made rigorous
- Hilbert spaces: the right infinite-dimensional generalization of inner product spaces
- Hilbert problems: 23 questions that defined 20th century mathematics
- The formalist philosophy: all mathematics should be derivable from precise axioms by mechanical rules

Even though Gödel's incompleteness theorems showed the full Hilbert program was impossible, the *approach* — make everything precise, find the right axioms — transformed mathematics.

---

## Specific Heuristics for Hard Problems

**"Just compute"**: Sometimes the answer is just grinding. Compute small cases, compute the first few terms of a series, write out the definition explicitly. Computation reveals structure that was invisible abstractly.

**"Work in the generic case"**: Hard problems often fail only for "special" inputs. Work in a setting where special coincidences don't occur; then handle the special cases separately.

**"Reduce the number of parameters"**: A problem with n parameters is harder than one with n-1. See if you can normalize, reduce, or quotient out some parameters.

**"Find the right variables"**: Many hard integrals become trivial with the right substitution. Many hard differential equations become simple with the right change of coordinates. Much of the work in a problem is finding the right representation.

**"What is the bottleneck?"**: In most proofs, one step is the hard step and the rest is bookkeeping. Identify the hard step early. Don't optimize the easy steps before cracking the hard one.

**"What would be needed?"**: If you can't prove X directly, ask: what lemma would make X easy? Often the lemma is provable, or is a known result, or clarifies exactly where the difficulty lies.

**"Symmetrize"**: If a problem has almost-symmetry (it nearly doesn't depend on some parameter), average over that parameter to create exact symmetry, then solve the symmetric version.

**"Pass to a subsequence"**: In analysis, if you can't make the whole sequence work, extract a subsequence with better properties (convergence, boundedness). Often the subsequence is enough.

---

## Warning: Non-Strategies

Things that feel like proof strategies but often aren't:

- **"Try all cases"**: If there are infinitely many cases, this isn't a strategy — it's an avoidance of the real argument. Find the structural reason why all cases work.
- **"Assume the result and derive consequences"**: Deriving consequences of what you're trying to prove is not a proof (unless you arrive at a contradiction with a known fact, then it's a contradiction argument).
- **"The result seems obvious from the picture"**: Pictures are guides to intuition, not proofs. Make the picture into a proof by extracting the key property it illustrates.
- **"Generalize wildly"**: Adding parameters and hypotheses doesn't make a problem easier unless the generalization reveals hidden structure.

---

## Practice

The best way to internalize these strategies is to look, *after solving a problem*, for alternative approaches. Can you use a different strategy? Is there a more elegant approach? Can you see which strategy was "really" being used, even if you arrived at it accidentally?

Every hard problem you solve teaches you to recognize a class of situations. The metacognitive work — "what made this strategy work here?" — is what builds transferable skill.

See [[problems/intuition-builders]] for problems chosen to exercise each of these strategies.

---

*See also: [[philosophy/developing-intuition]], [[philosophy/the-unity-of-mathematics]]*
