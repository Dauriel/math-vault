---
tags: [category-theory, foundations, algebra, topology, logic]
connections: [algebra/groups, topology/what-is-topology, logic/propositions-as-types, connections/algebra-meets-topology, connections/the-unreasonable-unity]
---

# Category Theory

> "Category theory is the mathematics of mathematics." — Saunders Mac Lane
>
> Not quite. Category theory is the mathematics of *structure and relationships*. It asks: what can you say about a mathematical object purely from how it interacts with other objects?

---

## The Motivating Problem

Mathematics is full of situations where "the same thing" appears in different guises:
- Products in Set (Cartesian products), in Grp (direct products), in Top (product topology), in Ring — all different constructions, but they all satisfy the *same universal property*
- Free groups, free modules, free vector spaces — all different objects, but they're all "free" in the same sense
- Homology groups, cohomology groups, homotopy groups — all attach algebraic objects to topological spaces in a "functorial" way

Category theory is the language for making "the same" precise. It reveals that all these constructions are instances of the same categorical pattern — and once you know the pattern, you understand all instances simultaneously.

The payoff: categorical proofs are universal. A theorem about adjoint functors applies to every adjunction simultaneously — free/forgetful, tensor/Hom, direct image/pullback, suspension/loop space, quantification/substitution, ...

---

## The Definition

A **category** C consists of:
- A class of **objects** ob(C)
- For each pair of objects A, B: a set of **morphisms** Hom(A, B) (also written C(A, B) or A → B)
- For each triple A, B, C: a **composition** ∘: Hom(B, C) × Hom(A, B) → Hom(A, C)
- For each object A: an **identity morphism** id_A ∈ Hom(A, A)

Satisfying:
- **Associativity**: (h ∘ g) ∘ f = h ∘ (g ∘ f)
- **Unit laws**: id_B ∘ f = f and g ∘ id_A = g

That's it. The axioms are minimal — they capture exactly what is needed for composition of maps to make sense.

**The shift in perspective**: In category theory, the *morphisms* are as important as the objects — often more so. An object is understood through its relationships to other objects, not through its internal structure.

---

## Examples: Everything is a Category

| Category | Objects | Morphisms |
|----------|---------|-----------|
| Set | Sets | Functions |
| Grp | Groups | Group homomorphisms |
| Ab | Abelian groups | Group homomorphisms |
| Ring | Rings | Ring homomorphisms |
| Top | Topological spaces | Continuous maps |
| Vect_k | k-vector spaces | Linear maps |
| Man | Smooth manifolds | Smooth maps |
| Pos | Posets | Order-preserving maps |
| Graph | Graphs | Graph homomorphisms |
| hTop | Topological spaces | Homotopy classes of maps |
| Cob | Manifolds | Cobordisms between them |

**Non-standard examples** (revealing the generality):

**A group as a category**: One object *, and Hom(*, *) = G (the group elements). Composition is group multiplication. The identity is the group identity. Inverses become the fact that every morphism is an isomorphism. *A group is a category with one object where every morphism is invertible.*

**A poset as a category**: Objects are elements of the poset. Hom(a, b) has one element if a ≤ b, and is empty otherwise. Composition is transitivity. This makes "functors from a poset" into "diagrams" or "sheaves."

**A monoid as a category**: Like a group but without inverses. One object, morphisms are monoid elements.

**A Heyting algebra as a category**: Objects are propositions. Morphisms are proofs. The Curry-Howard correspondence says this is the same as the category of types and programs. See [[logic/propositions-as-types]].

---

## Functors: Maps Between Mathematical Worlds

A **functor** F: C → D is a map between categories that:
- Sends each object A ∈ C to an object FA ∈ D
- Sends each morphism f: A → B to a morphism Ff: FA → FB
- Preserves composition: F(g ∘ f) = Fg ∘ Ff
- Preserves identities: F(id_A) = id_{FA}

Functors are structure-preserving maps between categories. They send objects to objects and morphisms to morphisms, respecting all the structure.

**Key examples**:
- The **forgetful functor** U: Grp → Set sends each group to its underlying set and each homomorphism to the underlying function. It "forgets" the group structure.
- The **free functor** F: Set → Grp sends each set S to the free group on S. It "adds" structure.
- The **fundamental group functor** π₁: Top* → Grp (pointed spaces and basepoint-preserving maps). This is why π₁ behaves "naturally" under continuous maps.
- **Homology** H_n: Top → Ab is a functor — continuous maps induce homomorphisms on homology groups.
- The **Hom functor** Hom(A, -): C → Set sends B to the set of morphisms A → B. This functor "probes" the category with A.

**Contravariant functors** reverse morphisms: F sends f: A → B to Ff: FB → FA. Example: the **cohomology functor** H^n: Top^{op} → Ab. A continuous map f: X → Y induces f*: H^n(Y) → H^n(X) going backwards. Similarly, the Hom functor Hom(-, A): C^{op} → Set is contravariant.

---

## Natural Transformations: The Right Maps Between Functors

A **natural transformation** α: F ⇒ G between functors F, G: C → D is a family of morphisms:
$$\alpha_A: FA \to GA \quad \text{for each object } A \in C$$
such that for every morphism f: A → B in C, the following **naturality square** commutes:

```
FA --αA--> GA
|          |
Ff         Gf
|          |
v          v
FB --αB--> GB
```

Naturality is the condition that "the map α is compatible with the structure of C."

**Why naturality matters**: A map between two constructions is "natural" if it doesn't depend on any arbitrary choices. The identity H_n(X) = H_n(X) is natural (no choices). The isomorphism V ≅ V** (double dual) for finite-dimensional vector spaces is natural (no basis needed). The isomorphism V ≅ V* (single dual) is *not natural* — it requires choosing a basis.

Naturality is the formalization of "coordinate-free" or "canonical."

**Natural isomorphism**: If each α_A is an isomorphism, then α is a natural isomorphism. Two functors connected by a natural isomorphism are "the same" in every relevant sense.

The **category of functors** Fun(C, D) has functors as objects and natural transformations as morphisms. Categories, functors, and natural transformations form a 2-category. This is where category theory becomes recursive and profound.

---

## The Yoneda Lemma: The Most Important Theorem

> "The Yoneda lemma is the Rosetta Stone of mathematics." — Tim Gowers (paraphrase)

For a locally small category C and any object A, define the **representable functor**:
$$\text{Hom}(A, -): C \to \text{Set}, \quad B \mapsto \text{Hom}(A, B)$$

**The Yoneda Lemma**: For any functor F: C → Set, there is a bijection:
$$\text{Nat}(\text{Hom}(A, -), F) \cong FA$$
This bijection is natural in both A and F.

**What it means**: A natural transformation from Hom(A, -) to F is completely determined by a single element of FA. The "global" data of a natural transformation — a map Hom(A, B) → FB for every B, natural in B — collapses to a single element.

**Yoneda embedding**: The functor y: C → Fun(C^{op}, Set) sending A ↦ Hom(-, A) is **fully faithful**: it embeds C into a larger category. Two objects are isomorphic iff their representable functors are isomorphic.

**Consequence**: An object A is completely determined by knowing all the morphisms into A (or out of A). You can think of A as "the thing that has these maps into it." This is the categorical version of "objects are determined by their relationships."

**In practice**: When you see a universal property, you're seeing the Yoneda lemma at work. The product A × B is the object representing Hom(-, A) × Hom(-, B). The tensor product V ⊗ W represents bilinear maps. The exponential B^A represents maps into B parameterized by A.

---

## Universal Properties: The Right Definitions

A **universal property** characterizes an object by specifying a natural bijection between morphisms into/out of that object and morphisms between simpler objects.

**Example: Products**. An object A × B with maps π₁: A × B → A and π₂: A × B → B is a **product** if for any object C with maps f: C → A and g: C → B, there exists a unique h: C → A × B with π₁ ∘ h = f and π₂ ∘ h = g.

This is the universal property of the product: Hom(C, A × B) ≅ Hom(C, A) × Hom(C, B), naturally in C.

**Consequences of universal properties**:
1. **Uniqueness up to unique isomorphism**: Any two products of A and B are uniquely isomorphic.
2. **No choices needed**: The universal property specifies the object without a construction — you don't need to know *how* it's built, only *what it does*.
3. **Functoriality**: If f: A → A' and g: B → B', the universal property gives a unique map A × B → A' × B'. The product is functorial.

**The table of universal properties**:

| Construction | Universal Property | Category |
|---|---|---|
| Product A × B | Hom(C, A×B) ≅ Hom(C,A) × Hom(C,B) | Any category |
| Coproduct A ⊔ B | Hom(A⊔B, C) ≅ Hom(A,C) × Hom(B,C) | Any category |
| Free group F(S) | Hom_{Grp}(F(S), G) ≅ Hom_{Set}(S, U(G)) | Grp & Set |
| Tensor product V ⊗ W | Bil(V×W, U) ≅ Hom(V⊗W, U) | Vect |
| Completion X̂ | Hom_{Top}(X̂, Y) ≅ Hom_{uniform}(X, Y) for complete Y | Metric spaces |
| Localization S⁻¹R | Hom_{Ring}(S⁻¹R, T) ≅ {f: R → T : f(S) ⊆ T×} | Rings |
| Colimit | Hom(colim F, C) ≅ lim Hom(F(-), C) | Any category |

---

## Adjoint Functors: The Most Important Concept

Two functors F: C → D and G: D → C form an **adjunction** F ⊣ G if there is a natural bijection:
$$\text{Hom}_D(FA, B) \cong \text{Hom}_C(A, GB)$$

F is the **left adjoint** of G; G is the **right adjoint** of F.

**Intuition**: F and G are "inverse" in a weak sense. Giving a map FA → B is the same as giving a map A → GB. They are transpose to each other.

**Why adjunctions are fundamental**: Mac Lane said "adjoint functors arise everywhere." They encode the fundamental relationships between mathematical structures.

**The canonical examples**:

- **Free ⊣ Forgetful**: The free group functor F: Set → Grp is left adjoint to the forgetful functor U: Grp → Set. Hom_{Grp}(F(S), G) ≅ Hom_{Set}(S, U(G)). "A group homomorphism out of the free group = a function from the generating set."

- **Tensor ⊣ Hom**: In the category of R-modules: Hom(A ⊗_R B, C) ≅ Hom(A, Hom_R(B, C)). This is the tensor-hom adjunction. In programming terms: currying!

- **Suspension ⊣ Loop**: In homotopy theory: [ΣX, Y] ≅ [X, ΩY]. Maps out of the suspension = based loops in the target.

- **Limit ⊣ Diagonal**: In any category: Hom(A, lim F) ≅ Nat(ΔA, F) where Δ is the constant functor. Limits are right adjoint to the diagonal.

- **Direct image ⊣ Pullback**: For a map f: X → Y of spaces: f_*F ≅ G iff F ≅ f*G (under appropriate conditions). This is the fundamental adjunction in sheaf theory.

- **Logical quantifiers**: ∃ ⊣ pullback ⊣ ∀ in the internal logic of a category.

**Units and counits**: An adjunction F ⊣ G gives:
- **Unit** η: Id_C → GF: a natural transformation. For each A, η_A: A → GFA is the "universal map" from A to something in the image of G.
- **Counit** ε: FG → Id_D: for each B, ε_B: FGB → B.

These satisfy the **triangle identities**: (Gε)(ηG) = id_G and (εF)(Fη) = id_F.

---

## Limits and Colimits: Universal Shapes

A **diagram** in C is a functor D: I → C from a small "index category" I. A **cone** over D is an object A with morphisms f_i: A → D(i) commuting with all maps in the diagram. The **limit** lim D is the terminal cone — the universal one.

**Colimits** are the dual: cocones and initial cocones.

| Diagram I | Limit | Colimit |
|---|---|---|
| Empty | Terminal object 1 | Initial object 0 |
| Pair {A, B} | Product A × B | Coproduct A ⊔ B |
| Arrow pair A ⇉ B | Equalizer | Coequalizer |
| Cospan A → C ← B | Pullback A ×_C B | — |
| Span A ← C → B | — | Pushout A ⊔_C B |
| Sequence A₀→A₁→... | — | Filtered colimit |

A category that has all small limits is **complete**; all small colimits is **cocomplete**. Most "nice" categories (Set, Grp, Ab, Top, Vect) are both.

**Limits in practice**:
- Pullbacks: fibered products, preimages of sets, fiber products of schemes
- Equalizers: solution sets of equations (solutions to f = g form an equalizer)
- Inverse limits: p-adic numbers, profinite groups, formal power series
- Pushouts: amalgamated free products, gluing in topology (van Kampen), quotients

---

## Abelian Categories and Exact Sequences

An **abelian category** is a category where:
- Every Hom-set is an abelian group (enriched over Ab)
- Every morphism has a kernel and cokernel
- The natural map from the image to the cokernel of the kernel is an isomorphism

The canonical examples: Ab, Vect_k, Mod_R (modules over a ring), Sh(X) (sheaves of abelian groups on X), Coh(X) (coherent sheaves on an algebraic variety).

In an abelian category, the machinery of **homological algebra** works: chain complexes, exact sequences, derived functors (Ext and Tor), spectral sequences.

**The embedding theorem** (Freyd-Mitchell): Every small abelian category embeds faithfully and exactly into a category of modules. So abelian-categorical arguments can always be "made concrete" without loss of generality. You can always "chase elements."

**Why abelian categories?** They are exactly the categories where you can do linear algebra. A morphism f: A → B has a kernel (the "failure of injectivity") and a cokernel (the "failure of surjectivity"), and these fit together into exact sequences. The "long exact sequences" in algebraic topology are canonical abelian-categorical constructions.

---

## Derived Categories: Complexes Are the Objects

Classical approach: work with objects, use homological algebra to study them.
Modern approach: **chain complexes** themselves are the objects. The **derived category** D(A) of an abelian category A has:
- Objects: chain complexes A• = (...→ A_{n+1} → A_n → A_{n-1} → ...)
- Morphisms: chain maps, with quasi-isomorphisms (maps inducing isomorphisms on cohomology) **inverted**

**Why?** Because homological algebra is about complexes "up to quasi-isomorphism." Derived functors (like Ext and Tor) naturally live in the derived category.

**Derived equivalences**: Two algebraic varieties (or algebras) X and Y might have equivalent derived categories D(Coh(X)) ≅ D(Coh(Y)) without being isomorphic. This is "homological mirror symmetry." See [[connections/the-unreasonable-unity]].

The derived category perspective unifies: long exact sequences, spectral sequences, Ext and Tor, derived tensor products, D-modules, perverse sheaves. The "∞-categorical" version (∞-derived categories) is the foundation of modern algebraic geometry (Lurie's work).

---

## The Topos: Category as a Universe of Mathematics

A **topos** is a category that "looks like" the category of sets. Specifically, it has finite limits, exponentials (function objects), and a subobject classifier (a "truth object").

**Why toposes?** Because they are alternative "universes" in which you can do mathematics. Each topos has an internal logic (its own "set theory"), and theorems provable internally in a topos hold in the universe it represents.

**Examples**:
- **Set**: the standard topos of sets
- **Sh(X)**: sheaves on a topological space X. This is the "world" of variable sets parametrized by X. Used throughout algebraic geometry and differential geometry.
- **[C^{op}, Set]**: presheaves on a small category C. The Yoneda embedding maps C into this topos.
- **BG**: the topos of G-sets (sets with a G-action), for a group G. This is the "world" where everything has a G-symmetry.
- **Étale topos** of a scheme: the technical heart of étale cohomology and the Weil conjectures.

**The internal language**: Every topos has an internal language (a kind of type theory). Statements provable in the internal language hold in the topos. Geometric morphisms f: E → F between toposes correspond to "models of F inside E" — the categorical analogue of models in logic.

This connects category theory directly to logic: **toposes are models of intuitionistic set theory**. See [[logic/propositions-as-types]].

**∞-toposes**: The modern version (Lurie's "Higher Topos Theory"), where morphisms between objects can have higher coherences. These are the natural setting for derived algebraic geometry and higher homotopy theory.

---

## Problems That Build Intuition

1. **Functors in action**: Show that the fundamental group π₁ is a functor Top* → Grp. What is π₁ of a product space? (Use the universal property of the product in Grp.) What does "functorial" tell you about induced maps on π₁?

2. **Yoneda**: Let C = Pos (posets). Show that the Yoneda embedding sends a poset element a to the "downset" {x : x ≤ a}. What does the Yoneda lemma say in this case?

3. **Free-forgetful adjunction**: Verify the bijection Hom_{Grp}(F(S), G) ≅ Hom_{Set}(S, U(G)) explicitly for S = {x} (one-element set) and G = ℤ. What is F({x})? How many group homomorphisms F({x}) → ℤ are there? How many functions {x} → ℤ?

4. **Limits as equalizers**: Show that any limit can be constructed from products and equalizers. (Hint: lim D = equalizer of two maps: one using all morphisms in D, one using all objects in D.) Dually, colimits from coproducts and coequalizers.

5. **Abelian category diagram chase**: In an abelian category, prove the **five lemma**: if A→B→C→D→E and A'→B'→C'→D'→E' are exact sequences with vertical maps making all squares commute, and the maps on A,B,D,E are isomorphisms, then the map on C is too. Use only the axioms of abelian categories.

6. **Adjoint functor theorem**: Look up the statement of the adjoint functor theorem (every limit-preserving functor between complete categories, satisfying a "solution set condition," has a left adjoint). Identify several situations where it applies.

7. **Natural transformations between Hom-functors**: Show that any natural transformation Hom(A, -) → Hom(B, -) is of the form "composition with some fixed map f: B → A" (contravariance!). This is a special case of Yoneda.

8. **Derived categories toy example**: Consider the category of chain complexes of abelian groups. Show that the map 0 → ℤ →^{×2} ℤ → ℤ/2ℤ → 0 is a quasi-isomorphism from the complex [ℤ → ℤ] (in degrees 0 and 1) to the complex [ℤ/2ℤ] (in degree 0). What does this say about "equivalence" in the derived category?

---

*Connected to: [[connections/algebra-meets-topology]], [[logic/propositions-as-types]], [[connections/the-unreasonable-unity]], [[algebra/groups]], [[topology/what-is-topology]]*
