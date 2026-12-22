# Complete Resolution of Open Problem 39: Irreducible Polynomials in $`n`$-Cyclic Refined Neutrosophic Rings

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542904.svg)](https://doi.org/10.5281/zenodo.25542904)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20223%20(PR%20%235019)-informational.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5019)

This directory contains a complete mathematical resolution and standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization of **Open Problem 39** from:

> A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali, *"On Some Open Problems About n-Cyclic Refined Neutrosophic Rings And Number Theory"*, *Journal of Neutrosophic and Fuzzy Systems* (JNFS), Vol. 3, No. 2, pp. 37–42 (2022), DOI `10.54216/jnfs.030204`.

**Open Problem 39:** "Find irreducible polynomials in an $`n`$-cyclic refined neutrosophic ring."

## Main Results

Let $`R`$ be a nontrivial commutative ring with $`1`$, let $`n \ge 1`$, and let $`R_n(I) = \{ a_0 + \sum_{k=1}^n a_k I_k : a_i \in R \}`$ be the $`n`$-cyclic refined neutrosophic ring with $`I_i I_j = I_k`$ ($`k \in \{1, \dots, n\}`$, $`k \equiv i + j \pmod n`$).

1. **Canonical Polynomial Ring Decomposition (`NCRing.ncPolyEquiv`):** For every commutative ring $`R`$ and every $`n \ge 1`$,
   $$R_n(I)[X] \cong R[X] \times R[C_n][X].$$
2. **Universal Irreducibility Criterion (`NCRing.ncPoly_irreducible_iff`, `prod_irreducible_iff`, `pi_irreducible_iff`):** A polynomial $`P \in R_n(I)[X]`$ is irreducible if and only if its image $`(P_0, \widetilde{P}) \in R[X] \times R[C_n][X]`$ satisfies:
   - either $`P_0`$ is irreducible in $`R[X]`$ and $`\widetilde{P}`$ is a unit in $`R[C_n][X]`$,
   - or $`P_0`$ is a unit in $`R[X]`$ and $`\widetilde{P}`$ is irreducible in $`R[C_n][X]`$.
3. **Universal Classical Reducibility Collapse (`NCRing.classical_poly_not_irreducible`):** For every nontrivial commutative ring $`R`$ and every $`n \ge 1`$, no classical non-unit polynomial $`f(X) \in R[X]`$ (in particular, no classical irreducible polynomial over $`R`$) is irreducible in $`R_n(I)[X]`$. Every such $`f(X)`$ factors nontrivially as
   $$f(X) = \big(f(X) + (1 - f(X)) I_n\big)\big(1 + (f(X) - 1) I_n\big)$$
   into two non-units of $`R_n(I)[X]`$.
4. **Complete Semisimple Classification (`NCRing.semisimple_irreducible_iff`, `semisimple_no_nonconst_units`, `semisimple_no_const_irreducibles`, `semisimple_reduced`):** Over a field $`F`$ with $`\mathrm{char}(F) \nmid n`$, $`F[C_n] \cong \prod_{j=1}^r K_j`$ is a finite product of field extensions $`K_j / F`$, and $`P \in F_n(I)[X]`$ is irreducible if and only if in $`F[X] \times \prod_{j=1}^r K_j[X]`$ exactly one component is a classical irreducible polynomial and all remaining $`r`$ components are nonzero constants. In this regime, $`F_n(I)`$ is reduced, every unit of $`F_n(I)[X]`$ is constant, and no constant polynomial is irreducible.
5. **Modular / Non-Semisimple Theory ($`\mathrm{char}(F) \mid n`$) & Local Artinian Factors (`TruncPoly.*`, `NCRing.modular_*`, `NCRing.dichotomy_n2`):** When $`\mathrm{char}(F) = p \mid n`$, $`F[C_n]`$ decomposes into local Artinian principal ideal rings $`K_j[t]/(t^{p^k})`$ ($`p^k \ge 2`$). We establish:
   - Exact unit characterization in $`(K[t]/(t^q))[X]`$ (`truncPoly_isUnit_iff`): $`u`$ is a unit iff $`u \bmod t \in K^\times`$.
   - Existence of **degree-$`0`$ (constant) irreducible polynomials** (`truncPoly_t_irreducible`, `modular_const_irreducible_direct`, `modular_const_irreducible_factor`).
   - Exact classification of irreducibles in $`(t)`$ (`truncPoly_ideal_t_irreducible_iff`): $`f \in (t)`$ is irreducible iff $`f = t \cdot u`$ for a unit $`u`$.
   - Lifting of irreducibles (`truncPoly_lift_irreducible`): if $`f \bmod t`$ is irreducible in $`K[X]`$, then $`f`$ is irreducible in $`(K[t]/(t^q))[X]`$.
   - Hensel Obstruction (`truncPoly_hensel_reducible`): if $`f \bmod t = a_0 b_0`$ with Bézout identity $`u_0 a_0 + v_0 b_0 = 1`$ and $`a_0, b_0`$ non-units, then $`f`$ is reducible.
   - Eisenstein Irreducibility Criterion (`truncPoly_eisenstein_irreducible`, `truncPoly_X_pow_plus_t_irreducible`): if $`f \bmod t = c \cdot p^e`$ ($`c \neq 0`$, $`p`$ prime in $`K[X]`$, $`e \ge 1`$) and $`p \nmid \pi_1(f)`$, then $`f`$ is irreducible (e.g., $`X^e + t`$ is irreducible for all $`e \ge 2`$ despite $`X^e`$ being reducible mod $`t`$).
   - Non-constant units of every degree $`d \ge 1`$ (`modular_nonconst_units`): $`1 + (I_1 + \dots + I_n) X^d`$ is a unit whenever $`n = 0`$ in $`F`$.
   - Complete unconditional dichotomy for $`F_2(I)[X]`$ across all fields $`F`$ (`dichotomy_n2`).

## Files

- `NeutrosophicIrreduciblePoly.lean` (3,259 lines): Complete standalone Lean 4 (`v4.36.0`) formalization with `#print axioms` verification.
- `lean-toolchain`: Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable standard-library-only verification script (Lean compilation, zero-warning check, axiom audit, banned-token audit, and independent Python computational tests).
- `REPORT.md`: Detailed mathematical and formalization report.

## Verification

```bash
python verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542904](https://doi.org/10.5281/zenodo.25542904)
- **Concept DOI (all versions):** [10.5281/zenodo.25542903](https://doi.org/10.5281/zenodo.25542903)
- **Zenodo Record:** https://zenodo.org/record/25542904
