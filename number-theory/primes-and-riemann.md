---
tags: [number-theory, primes, riemann-hypothesis, analytic-number-theory, L-functions]
connections: [analysis/complex-analysis, connections/fourier-analysis-everywhere, connections/the-unreasonable-unity, connections/symmetry-everywhere]
---

# Primes and the Riemann Hypothesis

> "God may not play dice with the universe, but something strange is going on with the prime numbers." — Paul Erdős (paraphrase)

The prime numbers — 2, 3, 5, 7, 11, 13, ... — are the atoms of arithmetic. Every integer factors uniquely into primes. They seem to be distributed irregularly, unpredictably. And yet there is deep, astonishing regularity hiding in their distribution. Uncovering that regularity is one of the central projects of mathematics.

---

## The Basic Mystery

**Question**: How many primes are there up to x?

Let π(x) = #{primes p : p ≤ x}. Here are the first values:
- π(10) = 4
- π(100) = 25
- π(1000) = 168
- π(10^6) = 78498
- π(10^9) = 50847534
- π(10^{23}) ≈ 1.92 × 10^{21}

Gauss noticed (around 1793, age 15): π(x) ≈ x/log x. The primes thin out, but slowly — there are about x/log x of them up to x.

Better approximation: Li(x) = ∫₂ˣ dt/log t (logarithmic integral). Gauss found Li(x) is extraordinarily accurate: the error |π(x) - Li(x)| is tiny compared to x/log x.

The **prime number theorem** (PNT): lim_{x→∞} π(x)/Li(x) = 1.

This was conjectured by Gauss ~1793 and proved by Hadamard and de la Vallée-Poussin in 1896, using complex analysis and the Riemann zeta function. The proof was a triumph of 19th century mathematics. It used tools from a completely different subject — analysis — to prove a theorem about integers.

---

## The Riemann Zeta Function

For Re(s) > 1, define:
$$\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s} = \prod_p \frac{1}{1 - p^{-s}}$$

The equality of the sum and product is a consequence of the unique factorization of integers. It connects the zeta function to primes (the product) to all integers (the sum).

**The Euler product in detail**:
$$\prod_p (1 - p^{-s})^{-1} = \prod_p (1 + p^{-s} + p^{-2s} + \cdots) = \sum_{n=1}^\infty n^{-s}$$

The last equality holds because every positive integer n has a unique prime factorization: n = p₁^{a₁} ··· p_k^{a_k}, so n^{-s} = p₁^{-a₁s} ··· p_k^{-a_k s} appears exactly once in the product expansion.

**Analytic continuation**: ζ(s) initially defined for Re(s) > 1 extends to a meromorphic function on all of ℂ, with a single simple pole at s = 1 with residue 1 (corresponding to the divergence of Σ 1/n).

The analytic continuation is not obvious from the original series. It requires the functional equation. See [[analysis/complex-analysis]].

**Functional equation**: Define ξ(s) = (1/2)s(s-1)π^{-s/2}Γ(s/2)ζ(s). Then:
$$\xi(s) = \xi(1-s)$$

This is a remarkable symmetry: it relates ζ(s) in the half-plane Re(s) > 1 to ζ(1-s) in the half-plane Re(s) < 0. The critical line Re(s) = 1/2 is the axis of symmetry.

The functional equation comes from the Poisson summation formula applied to the theta function θ(t) = Σ e^{-πn²t}. This is the same theta function that appears in heat kernels, modular forms, and the theory of quadratic forms. See [[connections/fourier-analysis-everywhere]].

---

## The Zeros and the Primes

The key to the prime number theorem is the location of the zeros of ζ(s).

**Trivial zeros**: ζ(s) = 0 at s = -2, -4, -6, ... (negative even integers). These come from the Γ factor in the functional equation.

**Non-trivial zeros**: All other zeros lie in the **critical strip** 0 < Re(s) < 1. By the functional equation, they are symmetric about the critical line Re(s) = 1/2 and about the real axis.

**The connection to prime distribution** (Riemann's explicit formula):
$$\psi(x) = x - \sum_\rho \frac{x^\rho}{\rho} - \log(2\pi) - \frac{1}{2}\log(1 - x^{-2})$$

where ψ(x) = Σ_{p^k ≤ x} log p (sum over prime powers) and the sum is over non-trivial zeros ρ of ζ.

**This is extraordinary**: The distribution of prime powers (a discrete, purely arithmetic phenomenon) equals x (the "expected" value) plus a sum of oscillatory terms x^ρ, one for each zero.

Each zero ρ = σ + it contributes a term x^ρ = x^σ e^{it log x}. This oscillates with "frequency" t log x and amplitude x^σ. The zeros are literally the *frequencies* in the spectrum of the primes.

**The prime number theorem follows** from: ζ has no zeros on the line Re(s) = 1. Then all |x^ρ| = x^σ with σ < 1, so ψ(x) = x + o(x), giving π(x) ~ x/log x.

---

## The Riemann Hypothesis

**Riemann's Hypothesis** (1859): All non-trivial zeros of ζ(s) have Re(s) = 1/2.

If true: all terms x^ρ have amplitude x^{1/2}, so:
$$\psi(x) = x + O(\sqrt{x} \log^2 x)$$

This would give the sharpest possible error term in the prime number theorem — the primes are distributed as regularly as possible, given the constraints.

**Evidence for RH**:
1. **Numerical verification**: All zeros with |Im(ρ)| < 3 × 10^{12} have been verified to lie on the critical line (Platt-Trudgian, 2021: 2 × 10^{13} zeros verified)
2. **Function field analogues**: The "RH over function fields" was proved by Weil (1948) for curves and Deligne (1974) for higher-dimensional varieties. See [[connections/the-unreasonable-unity]].
3. **Random matrix theory**: The statistics of zeros match GUE random matrices, which have real spectrum. See [[connections/the-unreasonable-unity]].
4. **Conditional results**: Assuming RH, one can prove much stronger results about primes (sharper bounds, equidistribution, etc.)

**Equivalent formulations**:
- Li(x) - π(x) = O(√x log x)
- The error in the PNT is as small as possible
- Consecutive zeros are "repulsive" (they don't cluster too closely)
- No Dirichlet L-function L(s, χ) has a zero with Re(s) > 1/2 (Generalized RH)
- Certain number-theoretic functions have random-matrix-like statistics

**Why it's so hard**: The zeros of ζ(s) are defined analytically, but their relationship to primes is via the explicit formula — a connection that goes through harmonic analysis (the Mellin transform) and complex analysis (contour integration). To prove RH would require showing the "spectrum" of some operator is real — but no such operator is known. The problem straddles number theory, analysis, and possibly physics.

---

## Dirichlet L-functions: Primes in Arithmetic Progressions

For a Dirichlet character χ: ℤ → ℂ (periodic, completely multiplicative), the L-function is:
$$L(s, \chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s} = \prod_p \frac{1}{1 - \chi(p)p^{-s}}$$

These generalize ζ(s) = L(s, χ₀) where χ₀ is the trivial character.

**Dirichlet's theorem**: For gcd(a, q) = 1, there are infinitely many primes p ≡ a (mod q).

Proof strategy (Fourier analysis on the group (ℤ/qℤ)*): Expand the indicator of residue class a in terms of characters χ, then show L(1, χ) ≠ 0 for all non-trivial χ. The non-vanishing at s=1 is the hardest step, requiring careful analysis.

**Equidistribution (Dirichlet's theorem quantitatively)**: Primes are equidistributed among residue classes. Among primes ≤ x coprime to q, each residue class contains ~ (1/φ(q)) fraction of them. The error term is controlled by L-functions.

**Generalized Riemann Hypothesis (GRH)**: All non-trivial zeros of all Dirichlet L-functions L(s, χ) lie on Re(s) = 1/2.

GRH has extraordinary consequences:
- Effective bounds for the smallest prime in an arithmetic progression
- Algorithms in computational number theory become provably fast (assuming GRH)
- The precise distribution of primes in arithmetic progressions

---

## The Arithmetic of L-functions

L-functions are not just attached to characters. They can be attached to:
- **Elliptic curves**: The L-function L(E, s) encodes the number of points E(𝔽_p) for each prime p
- **Modular forms**: For f = Σ a_n q^n a cusp form, L(f, s) = Σ a_n n^{-s}
- **Algebraic varieties**: The zeta function Z(X/𝔽_q, T) is an L-function (Weil conjectures)
- **Galois representations**: For ρ: Gal(ℚ̄/ℚ) → GL(n, ℂ), an Artin L-function

**The Langlands philosophy** (see [[connections/the-unreasonable-unity]]): All these L-functions are related. Specifically, the L-function of an elliptic curve over ℚ equals the L-function of a modular form (Wiles' theorem). The L-function of a 2-dimensional Galois representation is an automorphic L-function.

**The BSD conjecture** (Birch and Swinnerton-Dyer): For an elliptic curve E over ℚ:
- The rank of E(ℚ) (number of independent rational points) equals the order of vanishing of L(E,s) at s=1
- The leading coefficient of L(E,s) at s=1 encodes arithmetic data (period, Tate-Shafarevich group, etc.)

This is: analytic information (order of vanishing of L-function) = algebraic information (rank of group of rational points). One of the Clay Millennium Problems.

---

## The Sieve Methods

How do you directly study primes without going through complex analysis?

**Sieve of Eratosthenes** (basic): Remove multiples of 2, then 3, then 5, etc. The integers remaining up to √x are primes.

**The Legendre sieve**: More systematic. Use inclusion-exclusion to count integers up to x not divisible by any prime in a set P: |A| = Σ_{d|P} μ(d) ⌊x/d⌋ where μ is the Möbius function.

**Brun's sieve** (1919): The first rigorous sieve method. Shows the sum Σ_{p: p+2 prime} 1/p converges (twin primes, if infinite, are "sparse"). This was the first quantitative result on twin primes.

**The Selberg sieve**: More efficient. Uses minimization of a quadratic form over linear functions. The key insight: instead of μ(d), use optimized weights λ_d.

**The large sieve**: An inequality bounding Σ_χ |Σ_n χ(n)a_n|² in terms of Σ|a_n|². This is the Fourier-analytic underpinning of many sieve arguments.

**GPY / Zhang / Maynard**: Goldston-Pintz-Yıldırım (2005) showed: liminf (p_{n+1} - p_n)/log p_n = 0. So prime gaps are infinitely often smaller than average. Zhang (2013) proved liminf(p_{n+1} - p_n) < 70,000,000 (bounded gaps between primes!). Maynard (2015) improved to 600 using a new multidimensional sieve. The Polymath8 project reduced it to 246. The twin prime conjecture (gap = 2 infinitely often) remains open.

---

## Algebraic Number Theory and L-functions

The Riemann zeta function is just one L-function. For a number field K (finite extension of ℚ), the **Dedekind zeta function** is:
$$\zeta_K(s) = \sum_{\mathfrak{a} \neq 0} \frac{1}{N(\mathfrak{a})^s} = \prod_{\mathfrak{p}} \frac{1}{1 - N(\mathfrak{p})^{-s}}$$

where the sum/product run over nonzero ideals/prime ideals in the ring of integers O_K.

**Key facts**:
- ζ_ℚ(s) = ζ(s) (the Riemann zeta function)
- ζ_K(s) factors as ζ(s) · (product of L-functions attached to the characters of Gal(K/ℚ)) for Galois extensions K/ℚ (Artin)
- The **residue formula**: lim_{s→1} (s-1)ζ_K(s) = 2^{r₁}(2π)^{r₂}R_K h_K / (w_K √{|d_K|}) — encodes the class number h_K, regulator R_K, discriminant d_K, roots of unity w_K

**Class number formula**: The residue of ζ_K at s = 1 encodes the class number h_K = |Cl(K)| (how far O_K is from being a UFD). For K = ℚ(√-1) (Gaussian integers), h = 1 (a UFD). For ℚ(√-5), h = 2. Primes in K split, remain prime, or ramify depending on their factoring in O_K, controlled by the Legendre symbol.

---

## The Explicit Formula: A Musical Score

Return to the explicit formula:
$$\psi(x) = x - \sum_\rho \frac{x^\rho}{\rho} - \cdots$$

Think of this as a **musical score** for the primes. The "melody" is x (the smooth trend). Each zero ρ = 1/2 + it contributes an "overtone" x^{1/2+it} = √x · e^{it log x} — an oscillation of amplitude √x and frequency t/(2π) in the variable log x.

If RH holds, all overtones have the same amplitude √x. The prime counting function is then x plus √x-sized waves, like a smooth function with a prescribed set of harmonics.

The zeros are the "frequencies" in the spectrum of the primes. Computing zeros of ζ is doing Fourier analysis on the primes.

This musical analogy was made rigorous by Guinand and Weil in a precise reciprocity formula: just as Poisson summation relates functions to their Fourier transforms, Weil's explicit formula relates the zeros of ζ to the primes — they are Fourier duals of each other.

---

## Problems That Build Intuition

1. **The Euler product**: Prove that Σ 1/p diverges (sum over primes). Use the Euler product: take log of ζ(s) as s → 1⁺ and argue that the divergence requires Σ 1/p to diverge.

2. **Partial summation**: Prove the PNT implies π(x) ~ x/log x. More carefully: use Abel summation / partial summation to convert estimates for ψ(x) to estimates for π(x).

3. **Characters and orthogonality**: For characters mod q, verify: (1/φ(q)) Σ_χ χ(a)χ̄(b) = [a=b]. This is the analogue of Fourier inversion on the finite group (ℤ/qℤ)*. Use it to write the indicator function of primes ≡ a mod q in terms of L-functions.

4. **Functional equation of ζ**: The functional equation follows from Poisson summation applied to θ(t) = Σ_{n=-∞}^{∞} e^{-πn²t}. The functional equation of θ (θ(1/t) = √t · θ(t)) gives the functional equation of ζ. Work out the connection.

5. **Numerical experiments**: Using a computer, compute the first 30 non-trivial zeros of ζ(s) (they are tabulated in many sources). Plot them on the complex plane. Verify they appear to lie on Re(s) = 1/2. Compute the pair correlation — does it match the GUE prediction?

6. **Sieve theory**: Prove that there are infinitely many primes using the divergence of Σ 1/p (this is Euler's proof, essentially). Now prove the twin prime conjecture is *consistent* with all known sieve bounds — i.e., the known upper bounds on the number of twin primes up to x don't rule out infinitely many twins.

7. **L-functions of elliptic curves**: For the elliptic curve E: y² = x³ - x, compute |E(𝔽_p)| for p = 5, 7, 11, 13. The L-function has Euler factors (1 - a_p p^{-s} + p^{1-2s})^{-1} where a_p = p + 1 - |E(𝔽_p)|. What are the first few a_p? What does the BSD conjecture predict about the rank of E(ℚ)?

---

*Connected to: [[analysis/complex-analysis]], [[connections/fourier-analysis-everywhere]], [[connections/the-unreasonable-unity]], [[connections/symmetry-everywhere]]*
