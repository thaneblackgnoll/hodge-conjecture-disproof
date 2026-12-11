# F3 certification — exact Stage 2a audit inputs (1) and (2) at p = 2147483629

**Supplementary File S3** — the F3 certification record, for the disproof paper "A counterexample to the Hodge conjecture".

**Date:** 2026-12-11. **Scope:** F_smooth four-plane case only, prime
p = 2147483629.

## 0. What F3 certifies

Two inputs, at p = 2147483629:

- **(1)** The stored mod-p Gröbner basis (sha256 `b3b5fd5a…5a2b`) is the reduced Gröbner basis of J_p, the Jacobian ideal mod p.
- **(2)** The six partials form a regular sequence over Z_(p) at p.

The audit's conditional statement: if (1) and (2) hold, then localised (GB-int)_(p) holds, division commutes with reduction at p, and exact Stage 2a faithfulness closes (F2's bound becomes unconditional at p).


## 2. Independent reproduction of the audit's GB facts

Recomputed independently from the stored basis file itself and the
sextic data. Every number matches the audit's exactly, including the
partial reduction step counts.

| Fact | Audit | Recomputed here |
|---|---|---|
| sha256 | b3b5fd5a…5a2b | identical |
| Polys / terms | 2,128 / 1,924,414 | 2,128 / 1,924,414 |
| All monic (grevlex x0>…>x5) | yes | yes |
| Leading terms distinct | yes | yes |
| Leading terms minimal (none divides another) | yes | yes |
| Reduced (non-leading terms standard) | 0 non-standard of 1,922,286 | 0 non-standard of 1,922,286 |
| Pure powers x0^5,x1^6,x2^7,x3^10,x4^13,x5^25 | present | present |
| Standard-monomial Hilbert function, degrees 0–24 | = (1+t+t²+t³+t⁴)^6 | = (1+t+t²+t³+t⁴)^6, all 25 degrees |
| Degrees 6, 12, 18, 24 | 426, 1751, 426, 1 | 426, 1751, 426, 1 |
| Total standard monomials | — | 15,625 = 5^6 |
| Partials reduce to 0 (steps) | (1,1,1,3,2,4) | (1,1,1,3,2,4), remainders all zero |

Consequence of the table: **J_p ⊆ (stored GB)** as ideals mod p (the
six partials reduce to 0), and the stored set is reduced, monic, with
the complete-intersection standard-monomial count. What the table
does **not** give (and cannot, by itself): the reverse inclusion
(stored GB ⊆ J_p) and that the set is a Gröbner basis of J_p. That is
input (1), and it needs §4.


## 4. Independent recomputation from the partials — (1)

Method: the Gröbner basis was recomputed independently from the six
Jacobian partials of the sextic reduced mod p (grevlex order), and the
result compared with the stored basis. A standard-basis computation
was run as a check.

Results:

- The recomputed basis has **2,128 polys, with an identical
  leading-term set to the stored GB**.
- **2,123 of 2,128 polys match the stored file exactly.**
- The standard-basis check returns size **2,128** — the recomputed
  set is a standard basis.
- The 5 differing polys all have degree-6 leading terms —
  (0,5,1,0,0,0), (0,6,0,0,0,0), (1,3,2,0,0,0), (2,2,2,0,0,0),
  (2,3,1,0,0,0) — and differ ONLY in degree-6 tail coefficients
  (total term counts 1,924,407 vs stored 1,924,414, a difference of 7
  terms). See §4.1 for the resolution.


### 4.1 The five differing polys — resolved, stored is right

The membership evidence establishes:

- The six partials used for the recomputation equal the exact
  differentiation of the sextic data (all six, exact). So the
  recomputed basis is a Gröbner basis of the true J_p, and the span
  test below is against the true J_6.
- rank of span{x_i·f_j} in S_6 is **36** (= 462 − 426), as expected.
- For each of the five LTs, the degree-6 component of BOTH versions
  lies in span{x_i·f_j} = (J_p)_6. The two versions differ ONLY in
  degree-6 terms, so their lower-degree components are identical;
  the recomputed polys are in J_p (output of the recomputation
  from the partials),
  hence the shared lower components are in J_p; hence the STORED
  polys are in J_p.
- The recomputed five polys each contain **1–4 NON-STANDARD tail terms**
  (terms divisible by another leading term of the set — e.g. (1,2,3,0,0,0)
  and (0,5,1,0,0,0), the latter being itself one of the five degree-6
  leading terms); the stored five contain **none**. The recomputed five
  are unreduced forms of the same ideal elements: each difference
  (recomputed − stored) reduces to 0 mod the stored basis in 1–4 steps.
- So the recomputation's post-processing did not fully reduce these
  five polys (it left non-standard tail terms). This is not a
  mathematical discrepancy: the stored file's reducedness was
  verified independently in §2 (0 non-standard terms of 1,922,286),
  and the membership evidence above pins the five stored polys in
  J_p.


### 4.2 Direct S-polynomial certificate for the stored GB itself

The stored file was loaded as an ideal S (2,128 polys) and the
standard-basis algorithm applied (Buchberger's criterion).

- **The standard-basis computation returns size 2,128**, and its
  leading-term set equals the stored set's (no leading term is
  divisible by another). Hence the leading-term ideal of the stored
  set equals the initial ideal of the ideal it generates: **the stored
  set IS a Gröbner basis of the ideal it generates** — Buchberger's
  criterion. This is the direct S-polynomial certificate input (1)
  asked for.
- Note: the post-processing of the standard-basis output does not
  fully reduce tails on this basis (it returns more terms than the
  stored file). It does not affect the standard-basis conclusion
  (the Buchberger check). The stored file's reducedness rests on
  the independent §2 verification.

**Input (1) conclusion.** (a) The standard-basis check certifies
the stored set is a Gröbner basis of the ideal it generates.
(b) stored ⊆ J_p: 2,123 polys equal the recomputed polys (in J_p);
the 5 remaining are in J_p by the §4.1 membership evidence.
(c) J_p ⊆ (stored): the six partials reduce to 0 mod the stored
basis (§2). Hence **(stored) = J_p**, and the stored set — reduced
and monic (§2) — **is THE reduced Gröbner basis of J_p**. Input (1):
**CERTIFIED**.


## 5. Input (2): regular sequence over Z_(p) — CERTIFIED

From the independently recomputed basis in §4 (independent of the
stored file; confirmed in two runs):

- **dim = 0** (Jacobian ideal zero-dimensional mod p).
- **vdim = 15,625 = 5^6.**
- **The Hilbert series** (both runs, identical) in two forms, both
  the complete-intersection series:
  (t^30−6t^25+15t^20−20t^15+15t^10−6t^5+1)/(1−t)^6 and
  (t^24+6t^23+21t^22+…+1)/(1−t)^0 — i.e. (1−t^5)^6/(1−t)^6 =
  (1+t+t²+t³+t⁴)^6, with degrees 6, 12, 18, 24 giving 426, 1751,
  426, 1.

Argument. Let S = Z_(p)[x_0,…,x_5] and f_0,…,f_5 the six partials
(homogeneous of degree 5, integral coefficients). The following are
equivalent for six homogeneous quintics:

- (a) f_0,…,f_5 form a regular sequence in F_p[x] (mod p);
- (b) S/J_p has Hilbert series (1−t^5)^6/(1−t)^6 =
  (1+t+t²+t³+t⁴)^6, i.e. the complete-intersection Hilbert function
  (finite, total dimension 5^6 = 15,625, socle degree 24);
- (c) dim J_p = 0 and the Hilbert function is the CI one.

The dimension and Hilbert series give (b) and (c) directly, hence (a). And (a)
mod p plus the generic fibre (over Q) having the CI Hilbert
function — which holds because F is smooth over Q, so J_Q is a
complete intersection of six quintics — implies the lifts form a
regular sequence over Z_(p) (flatness over the DVR: the quotient
S_(p)/J_(p) is flat over Z_(p) iff its Hilbert function is constant
across the generic and special fibres, which is exactly the equality
of the two Hilbert functions). So (2) is certified by the dimension (= 0) and the Hilbert series
(= the complete-intersection series) computed from the partials
alone, independent of the stored basis file.

**Input (2): CERTIFIED.**


## 6. Consequence

By the audit's conditional statement, localised (GB-int)_(p) now holds, division commutes with reduction at p, and F2's denominator bound becomes unconditional at p. The audit chain F1 (closed, incl. membership) + F2 (now unconditional) + F3 (certified here) + F4 (pass) is complete, so the rank-comparison argument closes exact span rank 6, common zero {0}, and Stage 2b vacuous exactly — i.e. **Theorem T's second half closes**: S0(v) ≠ 0 for every nonzero v ∈ W exactly over Q. There is no further mathematical input missing for exact Stage 2a faithfulness at this prime.
