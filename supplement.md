# Supplement — "A counterexample to the Hodge conjecture"

**Author (sole):** Everett Joseph Blacknall — thaneblackgnoll@gmail.com — ORCID 0009-0000-6863-9888
**Licence:** CC BY 4.0

Recomputation routes for the finite exact inputs used in the paper, from
`F_smooth.json`. The exact basis vectors, obstruction forms, and Gröbner basis
are **not included**.

## 1. Data

`F_smooth.json` contains exactly two fields: `F`, the 137 terms of the sextic
(each term an exponent vector in `x0,…,x5` of total degree 6 with an integer
coefficient), and `planes`, the four planes with slopes (1,2,1), (2,1,1),
(3,4,1), (4,3,1). Notation is as in the paper.

## 2. Smoothness — recomputation

Compute a Gröbner basis of the Jacobian ideal `J` modulo `p = 32003`. `J` is
zero-dimensional, so the projective hypersurface is smooth modulo `32003`.
Smoothness over **Q** follows by the closedness argument in paper §3.

## 3. Rank-law certificates — recomputation from F

Inputs are only the coefficients of `F` and the four slope vectors.

1. **Plane-local data.** For each plane, form the coordinates and quintics
   `G_{i,0}, G_{i,1}, G_{i,2}` of paper §4.2–§4.3, the pairing `B_i` on
   **Q**[z]_6, and the Bézoutian block `Z_i` of paper §4.6.
2. **Residue functionals.** Each `τ_i` on **Q**[z]_12 is characterised by the
   108 equations `τ_i(z^a G_{i,j}) = 0` (`a` of degree 7) together with the
   normalisation `τ_i(det ∂G_i/∂z) = 125`. Solve this linear system exactly over
   **Q**; the solution space is 1-dimensional and the normalised solution is the
   canonical residue.
3. **Bézoutian identity.** Verify `B_i Z_i B_i = B_i` exactly over **Q** for
   `i = 0,1,2,3`.
4. **Gap space.** Assemble the 498×112 integer system of paper §4.6
   (36 annihilator equations and 462 restriction equations). Its rank is 109,
   and three exact rational solutions, linearly independent, satisfy all
   498 equations. Hence `dim W = 3`, `dim ker ρᵀ = 3`, and
   `rank ρ = 76 − 3 = 73`.
5. **Gram matrix.** In that basis of `W`, verify
   `Σ_i w_iᵀ Z_i w_i' = 0` as a 3×3 matrix in exact rational arithmetic.
With smoothness (§2) and these values, paper §4.5 gives
`r_M = 73 − 3 + 0 = 70`, `r_V = 73`, gap `3`, exactly over **Q**.

## 4. The good prime — recomputation

Let `p = 2147483629`. Recompute, from the six partial derivatives of `F` reduced
modulo `p`, a Gröbner basis of `J_p` (grevlex order). The resulting set is
reduced and monic, its standard-monomial Hilbert function equals the
complete-intersection Hilbert function `(1 + t + t² + t³ + t⁴)⁶` in every
degree, and the six partials reduce to zero against it. Hence it is the reduced
Gröbner basis of `J_p`, `J_p` is zero-dimensional, and the six partials form a
regular sequence over **Z**_(p). Together these give localised (GB-int)_(p) as
in paper §5.2, so division commutes with reduction at `p`. The Gröbner basis
itself is not included.

## 5. The exact obstruction — recomputation, and an open point

Let `v*_0, v*_1, v*_2` be an exact rational basis of `W` obtained as in §3,
step 4, and let `s : W → ker μ_α` be the section it determines.

1. **Membership.** Each `v*_i` lies in `ker μ_α` over **Q**: by the residue
   factorisation of paper §4, `τ(αGβ) = κ Σ_i res_i(β)ᵀ B_i res_i(G)` with
   `κ ≠ 0`, and the sum vanishes on all 462 coordinates for each basis vector,
   so `α v*_i = 0` in `R_18` by socle-pairing nondegeneracy. The common
   denominator of the basis is coprime to `p = 2147483629`, and the
   change-of-basis determinant to the mod-`p` gap basis is 1 modulo `p`.
2. **Denominators.** The exact `α` and `μ_α` have denominators dividing
   388,800 = 2⁶·3⁵·5². With localised (GB-int)_(p) (§4), the exact obstruction
   values for the section `s` have denominators dividing
   `388,800 · den(G)² · 2`, every factor coprime to `p`; they are `p`-integral.
3. **Modulo `p`.** Compute the obstruction forms for the reduction of `s`
   modulo `p` by Griffiths–Dwork division (one lift-and-divergence round,
   reduced modulo `J_18`, pole factor 1/2). The six forms span
   Sym²(W*) modulo `p` (span rank 6/6; 0/6 lift), with a 6×6 minor of
   determinant 125,764,212 mod `p`, which is nonzero.
4. **Rank comparison.** The exact forms for `s` are `p`-integral and reduce to
   the mod-`p` forms, so their exact span rank is at least 6, hence exactly 6.
   Their common zero is {0}: `(S_0 ∘ s)(v) ≠ 0` for every nonzero `v ∈ W`.

**Open point — representatives.** The forms in steps 3–4 are attached to the
named section `s`. The obstruction as computed does not obviously descend to
`W` independently of the representative: changing a representative by an
element of `ker ρ` can change the computed value. Nonvanishing for every
representative of every class in `W` — which is what a formal-lift conclusion
for every first-order direction requires — therefore needs a
representative-independence argument that is **not** given in the paper or in
this supplement. Until that argument is supplied, the proved statement is the
span statement for `S_0 ∘ s` above, together with `dim W = 3`.

## 6. From no formal lift to the Hodge conjecture

The Hodge conjecture implies the variational Hodge conjecture: an algebraic
class deforms with its variety. See Bloch–Esnault–Kerz, Appendix A,
Conjecture A.1 and Proposition A.2. Combined with a
representative-independent nonvanishing statement (§5), this would give the
conclusion of the paper; see the open point in §5.
