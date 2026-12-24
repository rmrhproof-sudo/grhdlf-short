# On the Generalized Riemann Hypothesis for Dirichlet and Artin L-Functions: A Short Account

Robert Martinez (REM2) · Preprint

**Latest edition · December 22, 2026** · [View the short account (PDF, 38 pages)](GRH_short_v4.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf-short/releases/download/v4/GRH_short_v4.pdf) · [LaTeX source](GRH_short_v4.tex)

[Full paper](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v4) · [Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4_Lean.zip) · [Release notes](https://github.com/rmrhproof-sudo/grhdlf-short/releases/tag/v4)

This short account reduces the Riemann hypothesis (RH) and the generalized Riemann hypothesis (GRH) for all Dirichlet $L$-functions to a single one-sided arithmetic estimate (Theorem 6.1). It gives the classical analytic argument in full and cites the estimate from the author's [On the Generalized Riemann Hypothesis for Dirichlet L-Functions and Abelian Number Fields](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v4), where Part II proves it in detail.

The argument establishes that RH is equivalent to a one-sided inequality for a smoothed prime-power sum at fourth powers. A windowed oscillation theorem for Mellin transforms yields a criterion for Dirichlet GRH when applied to quadratically twisted sums in arithmetic progressions. Theorem 6.1 supplies the bound required by this criterion. Its proof in the full paper follows Lean work released by Levent Alpöge and Luke Sernau et al. (Anthropic).

Sections 1–7 retain the numbering of Part I of the full paper. Section 7.3 proves RH for the Dedekind zeta functions of abelian number fields and their Dirichlet norm twists.

Section 8 goes beyond the full paper. It extends the oscillation theorem to every number field and uses Heilbronn's positivity argument to give a criterion for the Artin $L$-functions of a finite Galois extension to have no zeros or poles off the critical line in the open critical strip. Baiying Liu's earlier [Theorem 1.2(a)](https://arxiv.org/html/2612.00545v1#S1.Thmtheorem2) establishes this conclusion for extensions $L/F$ with $L$ totally real or CM.

Applying the criterion with [OpenAI's theorem](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf) on Dedekind zeta functions gives the conclusion for all Artin $L$-functions over every number field. Section 8 also obtains a bound with an asymptotically optimal leading constant for the centered sum $F_K(X)$.

Levent Alpöge and an anonymous coauthor, working with Claude, proved Artin's holomorphy conjecture in Lean, with [verification by Andrew V. Sutherland](https://math.mit.edu/~drew/alpoge-anon-claude/). Combining this result with the criterion and OpenAI's theorem shows that the Artin $L$-function of every nontrivial irreducible representation is entire and satisfies GRH. The holomorphy theorem also implies that $\zeta_K/\zeta_k$ is entire for every extension $K/k$ of number fields.

Appendix A records the Lean correspondence for Sections 1–7 in the full paper's package and identifies the two cited Lean inputs in Section 8. The deductions in Section 8 are in prose.

SHA-256 of the PDF: `3631344233bb18d5e09219de2372162ff758010d864164e37c6583ac9ce7c16e`.

SHA-256 of the LaTeX source: `90ef481adc426a7887175509e001217f16b9caedc271c66b03589a93fc4a1194`.

## Earlier versions

- [v3 release](https://github.com/rmrhproof-sudo/grhdlf-short/releases/tag/v3) · December 6, 2026 (EST) · [Read the v3 PDF](https://github.com/rmrhproof-sudo/grhdlf-short/blob/v3/GRH_short_v3.pdf)
- [v2 release](https://github.com/rmrhproof-sudo/grhdlf-short/releases/tag/v2) · December 2, 2026 (EST) · [Read the v2 PDF](https://github.com/rmrhproof-sudo/grhdlf-short/blob/v2/GRH_short_v2.pdf)
- [v1 release](https://github.com/rmrhproof-sudo/grhdlf-short/releases/tag/v1) · November 29, 2026 (EST) · [Read the v1 PDF](https://github.com/rmrhproof-sudo/grhdlf-short/blob/v1/GRHDLF_PartI.pdf)

Earlier versions of the arguments in Sections 1–5 appear in the full preprint released November 26, 2026 (EST). [Full preprint](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v1)
