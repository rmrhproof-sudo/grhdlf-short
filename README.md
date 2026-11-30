# On the Generalized Riemann Hypothesis for Dirichlet L-Functions: A Short Account

Robert Martinez (REM2) · Preprint · November 29, 2026

[View the short account (PDF, 29 pages)](GRHDLF_PartI.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf-short/releases/download/v1/GRHDLF_PartI.pdf)

[Download the Lean sources and verification records (ZIP)](https://github.com/rmrhproof-sudo/grhdlf-short/releases/download/v1/GRHDLF-PartI-Lean-2026-11-30.zip)

This paper proves that the Riemann hypothesis is equivalent to a one-sided inequality for a smoothed prime-power sum at fourth powers. The inequality must hold throughout arbitrarily late blocks of fourth powers. The analytic argument shows that a zeta zero with real part greater than $\beta$ forces the smoothed remainder to exceed $X^\beta$ somewhere in every sufficiently late interval $[Y,Y^{1+\delta}]$, for each $\delta>0$ and $\tfrac12\le\beta<1$. Convex interpolation gives the passage from the fourth powers to a full interval.

The paper develops a twisted criterion for Dirichlet $L$-functions using quadratically twisted sums restricted to arithmetic progressions. Section 6 combines that criterion with the one-sided arithmetic estimate in Theorem 6.1 to deduce RH and GRH for all Dirichlet characters. The estimate is cited from Sernau et al.’s shorter Lean formalization, which follows the Alpöge–Claude proof. The consequences include a sharp leading constant in the square-root bound for the smoothed zeta remainder and an asymptotic formula with error $O(\sqrt{x})$ for a weighted prime sum on $(x,2x]$. [Pinned Lean formalization](https://github.com/lsernau/grh-lean/commit/72fead102f663d5c7a407964a13dc0cf9d977207)

Earlier versions of the arguments in Sections 1–5 appear in the author’s full preprint, released on November 27, 2026 (UTC). [On the Generalized Riemann Hypothesis for Dirichlet L-Functions](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v1)

## Lean verification

Comparator matched nine headline statements, including the oscillation theorem, the fourth-power equivalence, the twisted criterion, the cited estimate, and the RH and GRH conclusions. The Lean default and paranoid checkers, nanoda, con-leche, and con-ron accepted the exported solution. Appendix A identifies the relevant Lean declarations and the results that use Ingham’s density theorem as an explicit hypothesis.

Comparator ran on macOS without the Linux sandbox (`--inadvisably-no-sandbox`). The companion run omitted lean4lean. lean4lean accepted the pinned upstream release in [A. Sutherland’s verification](https://math.mit.edu/~drew/shortgrh/).

The ZIP includes the companion files, pinned dependencies, build instructions, a check record (`CHECKS.md`), and the saved logs. On November 29, 2026, a build from a fresh extraction completed 9,977 jobs with exit status 0 (`lake build Challenge Solution`). The release ZIP contains the same Lean sources and Lake configuration. `clean-build.log` records the build with pinned dependencies and the Mathlib cache. The saved Comparator and five-checker runs used the original layout.

## SHA-256

- `GRHDLF_PartI.pdf` — `61fca032b6886bba3027f9f20ff43d0f91fee7e3bd670c6c8ef8ce3e406fb427`
- `GRHDLF-PartI-Lean-2026-11-30.zip` — `7c1fdffc99b3815b59f0e49a3345cab9c9f27ea6182ffa6383361b9acab35ec8`
