---
tags: [algebra, ring-theory, field-theory, number-theory, stub]
connections: [algebra/groups, connections/symmetry-everywhere, logic/propositions-as-types]
---

# Rings and Fields

*Stub — to be expanded.*

## The Progression
Groups: one operation (often thought of as multiplication or addition)
Rings: two operations (addition + multiplication), addition is abelian group, multiplication is associative, distributive law connects them
Fields: rings where every non-zero element has a multiplicative inverse

## The Key Examples

**Rings**: Z (integers), Z[x] (polynomials over integers), Z[i] (Gaussian integers), M_n(R) (matrices — non-commutative), k[x₁,...,x_n] (polynomial rings)

**Fields**: Q, R, C, F_p = Z/pZ (finite fields of prime order), F_{p^n} (finite fields), Q(√2), Q(ζ_n) (cyclotomic fields)

## Why Polynomial Rings Are Central
The ring k[x] over a field k has unique factorization (just like Z). The analog of primes are irreducible polynomials. This analogy is not accidental — both Z and k[x] are **Euclidean domains**: they have a notion of division with remainder.

The chain: Euclidean domains ⊂ PIDs (principal ideal domains) ⊂ UFDs (unique factorization domains) ⊂ integral domains ⊂ commutative rings

## Ideals and Quotients
An ideal I ⊆ R is a subset closed under addition and under multiplication by any ring element. The quotient ring R/I consists of cosets, just as for groups.

Key: R/I is a field iff I is a maximal ideal. R/I is an integral domain iff I is a prime ideal.

Example: R[x]/(x² + 1) ≅ C. You're "declaring" that x² + 1 = 0, i.e., that x = i. This is how field extensions work.

## Algebraic Extensions and Galois Theory
Given a field k and an irreducible polynomial p(x) ∈ k[x], the field extension k[x]/(p(x)) is the "smallest" field containing k in which p has a root.

The symmetries of the extension K/k — the automorphisms of K fixing k — form the Galois group Gal(K/k). See [[connections/symmetry-everywhere]].

## The Integers vs. the Rationals
Z is a ring but not a field (no multiplicative inverses for most elements). Q is its **field of fractions**: the smallest field containing Z. The same construction works for any integral domain: localize by inverting all non-zero elements.

## Modules: When a Ring Acts on an Abelian Group
A module over a ring R is an abelian group M with a scalar multiplication R × M → M satisfying the usual axioms.

Modules generalize vector spaces: a vector space is a module over a field.

Key examples:
- R-module over itself: free module
- Z-modules: same thing as abelian groups
- k[x]-modules: a vector space with a chosen linear operator (the action of x)

The classification of finitely generated modules over a PID (like Z or k[x]) is a single theorem that simultaneously proves:
1. Classification of finitely generated abelian groups
2. Jordan normal form / rational canonical form for matrices
