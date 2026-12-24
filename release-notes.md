# On the Generalized Riemann Hypothesis for Dirichlet and Artin L-Functions: A Short Account

Robert Martinez (REM2) · December 22, 2026 · 38 pages · `v4`

[Download the short account (PDF, 38 pages)](https://github.com/rmrhproof-sudo/grhdlf-short/releases/download/v4/GRH_short_v4.pdf) · [Download the LaTeX source](https://github.com/rmrhproof-sudo/grhdlf-short/releases/download/v4/GRH_short_v4.tex)

This short account reduces RH and GRH for all Dirichlet $L$-functions to a single one-sided estimate for quadratically twisted prime-power sums in arithmetic progressions (Theorem 6.1). It gives the analytic argument in full, including the windowed oscillation theorem and the fourth-power criterion for RH. It cites the estimate from the [full paper](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v4). Part II of that paper proves the estimate in prose following Lean work released by Levent Alpöge and Luke Sernau et al. (Anthropic).

Section 7.3 proves RH for the Dedekind zeta functions of abelian number fields and their Dirichlet norm twists. Section 8 extends the oscillation theorem to every number field. Heilbronn's argument and [OpenAI's theorem](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf) on Dedekind zeta functions imply that all zeros and poles of Artin $L$-functions in the open critical strip lie on the critical line. Baiying Liu [previously proved this](https://arxiv.org/html/2612.00545v1#S1.Thmtheorem2) for finite Galois extensions $L/F$ with $L$ totally real or CM.

Levent Alpöge and an anonymous coauthor, working with Claude, proved Artin's holomorphy conjecture in Lean ([verification by Andrew V. Sutherland](https://math.mit.edu/~drew/alpoge-anon-claude/)). The Artin $L$-function of every nontrivial irreducible representation is therefore entire and, by the preceding critical-line result, satisfies GRH. The holomorphy theorem also implies that $\zeta_K/\zeta_k$ is entire for every extension $K/k$ of number fields.

For every number field $K$, every fixed $\delta>0$ and $0<\varepsilon<\tfrac12$, each sufficiently late window $[Y,Y^{1+\delta}]$ contains an $X$ with $E_K(X)>X^{1/2-\varepsilon}$ (Theorem 8.17). For $X\ge2$, Proposition 8.18 gives $|F_K(X)|\le C(K)\sqrt X+r_2X^{-1}+\tfrac14r_1X^{-2}$, where $F_K(X)=E_K(X)-b_K-r_K\log X$ and the leading constant $C(K)$ is asymptotically optimal.

Appendix A links Sections 1–7 to the [full paper's Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4_Lean.zip). Theorems 3.7 and 4.10 and Corollary 3.8 take Ingham's density estimate as an explicit hypothesis. Section 8 cites the separate Lean results in Theorems 8.10 and 8.14 and gives its deductions in prose.

SHA-256 of `GRH_short_v4.pdf`: `3631344233bb18d5e09219de2372162ff758010d864164e37c6583ac9ce7c16e`

SHA-256 of `GRH_short_v4.tex`: `90ef481adc426a7887175509e001217f16b9caedc271c66b03589a93fc4a1194`
