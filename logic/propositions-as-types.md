---
tags: [logic, type-theory, cs-theory, foundations, curry-howard]
connections: [cs/computability, cs/type-theory, algebra/groups, connections/logic-and-computation]
---

# Propositions as Types: The Curry-Howard Correspondence

> "The most important philosophical discovery of the 20th century is that mathematics is the same thing as computation."
>
> This is not a metaphor. It is a theorem.

---

## The Shock of the Correspondence

In 1934, Haskell Curry noticed something strange: the types of the combinators in combinatory logic looked exactly like the axioms of propositional logic.

In 1969, William Howard formalized what this means: there is a precise, structural correspondence between:

| Logic | Type Theory / Computation |
|-------|--------------------------|
| Proposition | Type |
| Proof of P | Program of type P |
| P → Q (implication) | Function type A → B |
| P ∧ Q (conjunction) | Product type A × B |
| P ∨ Q (disjunction) | Sum type A + B |
| ⊥ (false) | Empty type |
| ⊤ (true) | Unit type |
| ∀x. P(x) | Dependent product (Π type) |
| ∃x. P(x) | Dependent sum (Σ type) |
| Proof normalization | Program evaluation |

This is the **Curry-Howard correspondence**: **proofs are programs, propositions are types**.

A proof of P is a program of type P. Checking that a proof is valid is the same as type-checking a program. Finding a proof is the same as writing a program. *The same formal object does double duty.*

---

## Building Up from First Principles

### Implication as Function

Consider the proposition P → Q ("P implies Q"). A proof of P → Q is a method that, given any proof of P, produces a proof of Q.

That's exactly a **function**: something that takes an input of type P and produces an output of type Q.

- The type of proofs of P → Q is the function type P → Q.
- Modus ponens (from P → Q and P, conclude Q) is function application.
- The deduction theorem (if P ⊢ Q then ⊢ P → Q) is lambda abstraction.

This is not an analogy. The typing rules for simply typed lambda calculus are *identical* to the inference rules for propositional intuitionistic logic.

### Conjunction as Product

A proof of P ∧ Q requires both a proof of P and a proof of Q. So the type of proofs of P ∧ Q is the **product type** P × Q — pairs (p, q) where p : P and q : Q.

- Introduction rule (from p : P and q : Q, construct (p,q) : P × Q) corresponds to pair construction.
- Elimination rules (from (p,q) : P × Q, get p : P or q : Q) correspond to projections fst and snd.

### Disjunction as Sum

A proof of P ∨ Q is either a proof of P or a proof of Q (together with a tag indicating which). This is the **sum type** (coproduct) P + Q — either Left(p) for p : P, or Right(q) for q : Q.

- Introduction rules (from p : P, get Left(p) : P + Q; from q : Q, get Right(q) : P + Q)
- Elimination rule: proof by cases, i.e., pattern matching

### Falsehood as Empty Type

The type ⊥ (falsehood) has no proofs — it is the **empty type**, the type with no inhabitants.

Ex falso quodlibet: from a proof of ⊥, you can prove anything. In type theory: from a term of the empty type, you can produce a term of any type. This is the function type ⊥ → A, which has exactly one inhabitant (the "absurd" function, also called exfalso).

### Universal Quantification as Dependent Function

Here is where type theory becomes more expressive than basic programming languages.

A proof of ∀x : A. P(x) is a method that, given any a : A, produces a proof of P(a). But P(a) depends on a — it's a *type that depends on a value*.

The type of such proofs is the **dependent product** Π(a : A). P(a) — a function whose output type depends on its input. In Agda/Coq syntax: `(a : A) → P a`.

Example: The type `Π(n : ℕ). n + 0 = n` is the proposition "for all natural numbers n, n + 0 = n." A term of this type is a proof of this proposition — it's a function that takes n and returns a proof that n + 0 = n for that specific n.

### Existential Quantification as Dependent Pair

A proof of ∃x : A. P(x) consists of a specific a : A together with a proof that P(a) holds. This is a **dependent sum** Σ(a : A). P(a) — a pair (a, proof) where the type of the second component depends on the first.

In Agda/Coq syntax: `Σ[ a ∈ A ] P a` or `∃ a, P a`.

---

## The Classical Logic Problem

The Curry-Howard correspondence, as stated, corresponds to **intuitionistic logic** — not classical logic. The difference:

**Classical logic** has the law of excluded middle: P ∨ ¬P for any P. This says: for any proposition, it is either true or false.

**Intuitionistic logic** does not include this axiom. To prove P ∨ Q, you must provide either a proof of P or a proof of Q — you can't just assert that one of them must be true.

Why does this matter computationally? The law of excluded middle P ∨ ¬P would correspond to a program that, for any type P, either produces a value of type P or shows P is empty — without knowing which. This is **not computable**: there's no algorithm that decides, for an arbitrary type, whether it's inhabited.

**Double negation elimination** (¬¬P → P, equivalent to excluded middle in classical logic) would correspond to a program that takes a function (P → ⊥) → ⊥ and produces a P. This is the **continuation-passing style**: it corresponds to call/cc (call with current continuation), a control operator in some programming languages (like Scheme).

So: classical logic corresponds to computation with continuations, and intuitionistic logic corresponds to pure computation. Restricting to constructive proofs *is the same thing as* restricting to computable functions.

---

## Proof Normalization = Program Evaluation

The correspondence goes deeper than just types. The **dynamics* also correspond:

A proof in natural deduction can have "detours" — you prove P ∧ Q and immediately apply conjunction elimination to get P back, for example. This is vacuous. The normalization procedure *removes these detours* to get the simplest possible proof.

This is **exactly** beta reduction in the lambda calculus: (λx. e) v reduces to e[v/x]. The computational step of applying a function to an argument corresponds to the logical step of cutting a detour out of a proof.

**Cut elimination** in sequent calculus (Gentzen) = normalization of lambda terms (Church-Rosser theorem).

This means:
- Proof checking = type checking (a syntactic, decidable property)
- Proof search = program synthesis (in general, undecidable)
- Proof normalization = program execution

---

## The Extension to Homotopy Type Theory

The story gets stranger.

In 2009, Voevodsky proposed interpreting type theory in a radically new way: not as sets, but as **homotopy types** (spaces up to homotopy equivalence). This is **Homotopy Type Theory (HoTT)**.

The key new idea: the identity type `a = b` (the type of proofs that a and b are equal) has interesting higher-dimensional structure. Two proofs of a = b can themselves be equal or not (a "path between paths"), and this continues.

Under the homotopy interpretation:
- Types = spaces (up to homotopy)
- Terms = points
- Identity proofs = paths
- Proofs that two identity proofs are equal = homotopies between paths
- ... (all the higher structure of homotopy theory)

This means **homotopy theory = type theory = logic**. The Curry-Howard correspondence extends to:

| Homotopy | Type Theory |
|----------|-------------|
| Space | Type |
| Point | Term |
| Path | Identity proof |
| Homotopy | Identity between identity proofs |
| n-groupoid | Type with nontrivial homotopy |
| Contractible space | Proof-irrelevant proposition |
| Fundamental group | Loop space type |

Voevodsky's **Univalence Axiom** says: "equivalent types are equal." In homotopy terms: "homotopy equivalent spaces are the same." This is an axiom that cannot be proved in standard type theory but holds in the homotopy model, and it makes mathematics much more natural (isomorphic structures are literally identical, not just "essentially the same").

HoTT is a new foundation for mathematics that unifies:
- Logic (propositions as types)
- Computation (proofs as programs)
- Homotopy theory (types as spaces)

---

## The Three Pillars: Logic, Computation, Category Theory

The Curry-Howard correspondence is one face of a three-way correspondence:

**Logic ↔ Type Theory ↔ Category Theory**

- A **proposition** in logic corresponds to a **type** in type theory, which corresponds to an **object** in a category.
- A **proof** corresponds to a **term** (program), which corresponds to a **morphism**.
- **Implication** (→) corresponds to **function type**, which corresponds to an **exponential object** (if the category is cartesian closed).
- **Conjunction** (∧) corresponds to **product type**, which corresponds to a **categorical product**.
- **Universal quantification** corresponds to **dependent product**, which corresponds to a **right adjoint to a pullback functor** (in the fibered category sense).

The cartesian closed categories are exactly the categories that model simply typed lambda calculus. This is the **Curry-Howard-Lambek correspondence**.

For dependent type theory, the corresponding category theory uses **locally cartesian closed categories** or **categories with families**.

For HoTT, the corresponding category theory is **∞-toposes** — the deepest structures in modern higher category theory.

---

## Practical Consequences: Proof Assistants

The Curry-Howard correspondence is not just philosophy. It is the foundation of modern **proof assistants**:

**Coq** and **Agda**: Based on the Calculus of (Inductive) Constructions, a powerful dependent type theory. You write programs; the type checker verifies mathematical proofs. Used to formalize the four-color theorem, the Feit-Thompson odd order theorem, and many others.

**Lean 4**: A newer proof assistant / programming language. Mathlib4 contains a vast formalization of modern mathematics.

**Haskell/ML type systems**: Less expressive than dependent types, but based on the same ideas. The Hindley-Milner type system is essentially propositional logic; GADTs and type families add more expressive power.

**The practical upshot**: In a dependently typed language, you can write a function with type `(n : ℕ) → Sorted (sort n)` — a sorting function that returns a proof that the output is sorted. The type *is* the specification. A program that type-checks is correct by construction.

---

## Why This Is Deep

The correspondence tells us something profound: **the structure of deduction is the structure of computation**. These are not two separate human activities that happen to have parallel formalisms — they are *the same thing* viewed differently.

Consequences:
1. **Consistency of logic = termination of computation**: A type system is consistent as a logic (no proof of ⊥) iff every well-typed program terminates. Inconsistent type systems = Turing-complete languages with no termination guarantee.

2. **Undecidability of proof search = undecidability of type inhabitation**: In full dependent type theory, deciding whether a type is inhabited is equivalent to deciding whether a proposition is provable — which is generally undecidable.

3. **Independence results in logic = undecidability in computation**: The independence of the continuum hypothesis from ZFC has a computational interpretation in terms of what can be computed relative to certain oracles.

4. **The incompleteness theorems**: Gödel's incompleteness theorem — there are true propositions that cannot be proved in a consistent system — corresponds to the fact that there are total computable functions not provably total in formal arithmetic. The same phenomenon, different language.

---

## Problems That Build Intuition

1. **Type check a proof**: In propositions-as-types, write the following logical proof as a lambda term: From A → B and B → C, conclude A → C. What is the type of your term? Now write the proof `λ f. λ g. λ a. g (f a)` in logical terms.

2. **Double negation**: Show that ¬¬P → P is not provable intuitionistically by finding a model (a Heyting algebra, or a topological space) where it fails. Show that P → ¬¬P is provable. Write the lambda term.

3. **Peirce's law**: ((P → Q) → P) → P is equivalent to excluded middle over intuitionistic logic. Write it as a type. Try to write a program of this type. Why can't you?

4. **Dependent types**: In Agda or Lean (or on paper), write the type of a function that takes a list and returns a list of the same length. Now write the type of a function that takes a sorted list and returns a sorted list. How does the type encode the specification?

5. **The Brouwer-Heyting-Kolmogorov interpretation**: P ∧ Q is proved by a pair of proofs; P ∨ Q is proved by a proof of one of them; P → Q is a construction that turns proofs of P into proofs of Q; ⊥ has no proof; ¬P = P → ⊥. Using only this, prove: (P → (Q → R)) ↔ (P ∧ Q → R).

6. **Coherence**: A function f : ℕ → ℕ is "provably total" in PA iff it is primitive recursive (roughly). What does this say about the Curry-Howard correspondence for PA?

7. **Univalence**: The univalence axiom says `(A ≃ B) ≃ (A = B)`. What does this mean informally? Why is it useful? (Consider: without univalence, isomorphic groups in a formalization are not literally equal — you have to carry the isomorphism around everywhere.)

---

*Connected to: [[cs/computability]], [[cs/type-theory]], [[connections/logic-and-computation]], [[topology/fundamental-group]] (via HoTT)*
