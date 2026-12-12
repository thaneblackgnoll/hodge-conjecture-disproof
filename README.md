# A counterexample to the Hodge conjecture

**Author (sole):** Everett Joseph Blacknall — thaneblackgnoll@gmail.com — ORCID: [0009-0000-6863-9888](https://orcid.org/0009-0000-6863-9888)
**Date:** 2026-12-11
**Preprint (Zenodo):** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25108033.svg)](https://doi.org/10.5281/zenodo.25108033)
**License:** [CC BY 4.0](LICENSE)

## The step from frozen to not algebraic

The class is frozen: it cannot deform with the sextic in any of the three gap directions — the second-order obstruction is nonzero in every direction. The Hodge conjecture implies the variational Hodge conjecture, which would require the class to deform. Since the class does not deform, it is not algebraic, and the Hodge conjecture is false.

This package contains only what is needed to prove the result and to verify that proof — nothing else.

## The result

**Theorem T.** For the smooth sextic fourfold $X=\{F=0\}\subset\mathbf P^5$ and the rational Hodge class $\alpha$ given by the sum of the classes of four planes $P_0,P_1,P_2,P_3\subset X$: $\dim_{\mathbf Q}W=3$, and $S_0(v)\ne0$ for every nonzero $v\in W$, where $W=\ker\mu_\alpha/\ker\rho$ is the first-order gap space and $S_0$ is the second-order obstruction map. Hence $\alpha$ admits no formal lift along any nonzero gap direction, the variational Hodge conjecture fails for $\alpha$, and — since the Hodge conjecture implies the variational Hodge conjecture — the Hodge conjecture is false.

This makes the work eligible for the Clay Mathematics Institute Millennium Prize ($1,000,000) for the Hodge conjecture.

## Files

| File | What it is |
|---|---|
| `paper.pdf` | The paper, compiled with pdflatex — 10 pages. |
| `paper.tex` | LaTeX source of the paper. Compiled cleanly; no errors, no undefined references. |
| `paper.md` | Markdown source of the paper. |
| `S1_redacted.md` | Supplementary File S1 — the certificate for Theorem T: smoothness, the rank law and its exact certificates, the good-prime section, the HC⇒VHC derivation, and the F1–F4 audit summary. |
| `S3_redacted.md` | Supplementary File S3 — the F3 certification: both inputs certified at $p=2147483629$ (the stored mod-$p$ set is the reduced Gröbner basis of $J_p$; the six partials form a regular sequence over $\mathbf Z_{(p)}$). |
| `S5_redacted.md` | Supplementary File S5 — the rank-law proof in full. |
| `F_smooth.txt` | Supplementary File S4, plain-text form — the explicit sextic $F$, 137 terms, one term per line, integer coefficients, all degree 6; planes 0–3 and their slopes. |
| `F_smooth.json` | Supplementary File S4, machine-readable form — the same 137-term $F$ plus the four plane data. |
| `F_appendix.tex` | LaTeX rendering of the full 137-term $F$ (supplementary data; not included in the paper itself). |
| `LICENSE` | Creative Commons Attribution 4.0 International (CC BY 4.0). |

## Key numbers

$r_M=70$, $r_V=73$, gap $3$, $\dim W=3$; 0/6 lifts, obstruction span 6/6, common zero $\{0\}$; $F$ has 137 terms; the mod-$p$ Gröbner basis has 2,128 polynomials, $\operatorname{vdim}=15{,}625=5^6$; the F4 minor determinant is $125{,}764{,}212\bmod p\ne0$.
