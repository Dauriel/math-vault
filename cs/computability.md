---
tags: [cs-theory, computability, logic, foundations, stub]
connections: [logic/propositions-as-types, connections/logic-and-computation]
---

# Computability: What Can Be Computed?

*Stub — to be expanded.*

## The Question
Before asking "how fast can we compute X?", ask: "can we compute X at all?"

The answer, surprisingly often, is no.

## The Church-Turing Thesis
Every effectively computable function is computable by a Turing machine.

This is not a theorem (it can't be — "effectively computable" is not a mathematical term). It's a thesis about the relationship between intuitive and formal notions of computation. So far, no counterexample has been found.

Equivalent models of computation: Turing machines, lambda calculus, recursive functions, register machines, cellular automata, Post systems. They all compute exactly the same functions.

## The Halting Problem
There is no algorithm that, given a program P and input x, decides whether P halts on x.

**Proof** (Cantor diagonalization at its finest):
Suppose H(P, x) decides halting. Define D(P) = loop forever if H(P, P) = halts; else halt. Now ask: does D(D) halt? If D(D) halts, then H(D, D) said "halts", so D loops. Contradiction. If D(D) loops, then H(D, D) said "loops", so D halts. Contradiction.

The halting problem is **undecidable**: no Turing machine solves it.

## Reductions and Undecidability
To show problem A is undecidable: reduce the halting problem to A. If you could solve A, you could solve halting — contradiction.

Many natural problems are undecidable:
- Does a given program produce output "hello"? (Rice's theorem: any non-trivial property of programs is undecidable)
- Does a given Diophantine equation have an integer solution? (Hilbert's 10th problem — proved undecidable by Matiyasevich 1970)
- Does a given group presentation define the trivial group?
- Does a given tiling tile the plane?

## The Curry-Howard Connection
The undecidability of the halting problem = the incompleteness of arithmetic (Gödel's theorem). See [[logic/propositions-as-types]].

A program halts iff its type-theoretic proof is normalizing. Undecidability of halting = undecidability of proof normalization in sufficiently expressive type systems.

## The Arithmetical Hierarchy
Not all undecidable problems are equally hard. The arithmetical hierarchy classifies them:
- Σ₁: enumerable (c.e.): the halting set
- Π₁: co-enumerable: the complement of the halting set
- Σ₂: limit of enumerable sets
- ...

The hierarchy is strict: each level contains problems not solvable at lower levels.

## Oracle Computability and Relative Computation
An oracle machine for A can query whether x ∈ A in a single step. Problems computable relative to A are those in the Turing degree of A.

The structure of Turing degrees is a dense partial order without a maximum — a rich mathematical structure studied in computability theory (formerly called recursion theory).
