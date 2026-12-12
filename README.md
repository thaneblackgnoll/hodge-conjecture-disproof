# A counterexample to the Hodge conjecture — full story

**Author (sole):** Everett Joseph Blacknall — thaneblackgnoll@gmail.com — ORCID: [0009-0000-6863-9888](https://orcid.org/0009-0000-6863-9888)
**Date:** 2026-12-11
**Preprint (Zenodo):** DOI [10.5281/zenodo.25108033](https://doi.org/10.5281/zenodo.25108033)
**License:** [CC BY 4.0](LICENSE)

This package gives away the full story: the paper, the complete
supplementary certificate records, the rank-law proof in full, the
second-prime checks, the aggregates, and the explicit data. The only
omission is any mention of changes to the engine after its
open-source publication (General Machine v1.0.1, DOI
10.5281/zenodo.25034832, December 9, 2026).

## The result, stated honestly

For the smooth sextic fourfold $X=\{F=0\}\subset\mathbf P^5$ and the
rational Hodge class $\alpha$ given by the sum of the classes of four
planes $P_0,P_1,P_2,P_3\subset X$: $\dim_{\mathbf Q}W=3$ by the rank
law $73-3+0=70$, and the obstruction forms for the named section
$S_0\circ s$ span $\operatorname{Sym}^2(W^*)$ (span 6/6, 0 of 6 lifts,
common zero $\{0\}$ on the named section).

**Representative-independence is open.** That the obstruction closes
every first-order direction independently of the chosen representative
is recorded in S1 (Item 4, Section-vs-class) as an explicit hypothesis
with a stated falsifier. The Hodge conclusion — no formal lift,
variational Hodge fails, Hodge conjecture false — is therefore
**conditional** on representative-independence. No unconditional
disproof is claimed here.

## Files

| File | What it is |
|---|---|
| `paper.pdf` | The paper (conditional wording). |
| `paper.tex` | LaTeX source of the paper. |
| `supplement.md` | Supplement: recomputation routes for smoothness, rank-law certificates, good prime, exact obstruction, HC ⇒ VHC derivation. |
| `S1_redacted.md` | Supplementary File S1 — certificate record: smoothness, rank law and exact certificates, good-prime section, HC⇒VHC derivation, F1–F4 audit summary, aggregates, second-prime checks, section-vs-class hypothesis. |
| `S3_redacted.md` | Supplementary File S3 — F3 certification at $p=2147483629$: stored mod-$p$ set is the reduced Gröbner basis of $J_p$; six partials form a regular sequence over $\mathbf Z_{(p)}$. |
| `S5_redacted.md` | Supplementary File S5 — the rank-law proof in full. |
| `F_smooth.json` | Explicit sextic $F$ (137 terms, integer coefficients, all degree 6), planes 0–3 with slopes, plus `dim_J_modp` and `gb_polys_modp` fields. |
| `F_smooth.txt` | Plain-text form of $F$, one term per line, with planes and slopes. |
| `F_appendix.tex` | LaTeX rendering of the full 137-term $F$. |
| `README.md` | This file. |
| `LICENSE` | Creative Commons Attribution 4.0 International (CC BY 4.0). |

## Key numbers

$r_M=70$, $r_V=73$, gap $3$, $\dim W=3$; 0/6 lifts, obstruction span
6/6 (named section); $F$ has 137 terms; mod-$p$ Gröbner basis has
2,128 polynomials, $\operatorname{vdim}=15{,}625=5^6$; F4 minor
determinant $125{,}764{,}212\bmod p\ne0$; checks at both
$p=2147483629$ and $p=2147483647$.
