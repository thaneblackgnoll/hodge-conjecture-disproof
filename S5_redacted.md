# The kernel-pairing rank law for the $F_{\mathrm{smooth}}$ four-plane case

**Supplementary File S5** — the rank-law proof in full, for the disproof paper "A counterexample to the Hodge conjecture".

## Exact gap $3$ over $\mathbf Q$, with no Gröbner basis in the route

**Status.** Formal proof of the rank law for the $F_{\mathrm{smooth}}$ four-plane case. Scope is exactly the $F_{\mathrm{smooth}}$ four-plane case below. No other plane family, degree, or hypersurface is claimed.

**Evidence discipline.** Statements are labelled **proved**,
**exact-verified** (finite exact rational/integer computation whose
output is checked by identities over $\mathbf Q$), or **assumption/input**. Mod-$p$
computations are never used as exactness arguments except in the
standard direction: a minor of an integral (or denominator-controlled)
matrix that is nonzero mod $p$ is nonzero over $\mathbf Q$, so mod-$p$
rank is a lower bound for exact rank.

---

## 1. Statement

Let $F\in\mathbf Z[x_0,\dots,x_5]$ be the sextic recorded in
`F_smooth.json` (137 terms), $S=\mathbf Q[x_0,\dots,x_5]$, $J$ its
Jacobian ideal, and $R=S/J$ its Jacobian ring. The four planes
$P_0,P_1,P_2,P_3\subset\{F=0\}$ are the matching-$A$ coordinate-paired
planes with slopes

\[
(1,2,1),\qquad (2,1,1),\qquad (3,4,1),\qquad (4,3,1),
\]

i.e. $P_i$ is cut out, for $j=0,1,2$, by
$y_{i,j}:=x_{2j}-s_{i,j}x_{2j+1}=0$, with $z_j:=x_{2j+1}$ coordinates
on $P_i\simeq\mathbf P^2$. Let $\alpha=\sum_{i=0}^3\alpha_i\in R_{12}$
be the sum of the four plane classes, $\alpha_i$ represented by the
determinant formula of §3 below, and let

\[
\mu_\alpha:R_6\longrightarrow R_{18},\qquad H\longmapsto \alpha H,
\qquad r_M:=\operatorname{rank}\mu_\alpha .
\]

Let $\rho$ be the restriction/annihilator map of §5
($76\times462$ on $S_6$, inducing $76\times426$ on $R_6$), and
$r_V:=\operatorname{rank}\rho$.

**Assumption (S) — smoothness, explicit input.**
$\{F=0\}\subset\mathbf P^5$ is smooth over $\mathbf Q$.
This is **not re-proved here**. Supporting evidence, recorded in the supplementary certificate (S1), §2: $F$ has integer coefficients; the Jacobian ideal is zero-dimensional mod $p$ at $p=32003$ and $p=32029$ (hence the projective hypersurface smooth mod $p$); the singular locus of the family over $\operatorname{Spec}
\mathbf Z$ is closed, the total space is irreducible, so if it
contained the generic point it would meet every fibre, contradicting
smoothness mod $32003$; hence the generic fibre over $\mathbf Q$ is
smooth. The stored mod-$32009$ Gröbner basis (2,128 polynomials,
zero-dimensional, pure-power leading monomials
$x_0^5,x_1^6,x_2^7,x_3^{10},x_4^{13},x_5^{25}$) is consistent supporting
evidence only; it is not used in the rank computation.

**Theorem 1 (rank law, $F_{\mathrm{smooth}}$ four-plane case).**
*Under Assumption (S), and given the exact computational certificates
of §8,*
\[
r_M=70,\qquad r_V=73,\qquad \text{gap}:=r_V-r_M=3
\]
*exactly over $\mathbf Q$. More precisely there is a factorisation*
\[
\widetilde M=\kappa\,\rho^{T}C\rho,\qquad \kappa\ne0,
\]
*with $C=\operatorname{diag}(C_0,C_1,C_2,C_3)$ invertible symmetric
$76\times76$, $\operatorname{rank}\rho=73$, $\dim\ker\rho^T=3$, and
the Gram matrix of $C^{-1}$ on $\ker\rho^T$ exactly zero; the rank
law*
\[
r_M=\operatorname{rank}U-\dim\ker V+\operatorname{rank}G
      =73-3+0=70,\qquad U=\kappa\rho^TC,\ V^T=\rho,
\]
*then gives the conclusion. No Gröbner basis, global Jacobian
quotient basis, $\alpha$ normal form, or $\mu_P$ matrix is computed
anywhere in the route.*

The rest of this document proves Theorem 1 lemma by lemma. The only
external mathematical inputs are Assumption (S) and classical
Grothendieck-residue facts cited in §2; the only computational inputs
are the certificates listed in §8, each of which is an identity or
rank statement checked exactly over $\mathbf Q$ (with mod-$p$ ranks
used only as lower bounds, and independently re-verified exactly over
$\mathbf Q$ where noted).

---

## 2. The Jacobian-ring trace as a Grothendieck residue; $\kappa\ne0$

**Lemma 2 (trace and rank).** *Under (S), the six partial derivatives
$F_{x_0},\dots,F_{x_5}$ form a regular sequence of quintics; $R$ is an
Artinian Gorenstein graded ring with socle degree $24$ and
$\dim_{\mathbf Q}R_{24}=1$; the socle pairing
$R_{18}\times R_6\to R_{24}$ is perfect. The Grothendieck residue
functional*
\[
\tau(P):=\operatorname{Res}_x\!\left[\frac{P\,dx_0\wedge\cdots\wedge dx_5}
{F_{x_0},\dots,F_{x_5}}\right],\qquad P\in S_{24},
\]
*is well defined, vanishes on $J_{24}$, and is nonzero. For the
bilinear form on $S_6$*
\[
\widetilde M(G,\beta):=\tau(\alpha G\beta),
\]
*one has $J_6\subseteq\ker\widetilde M$ on both sides and
$\operatorname{rank}\widetilde M=r_M$.*

*Proof.* Smoothness says the partials have no common zero in
$\mathbf P^5$, i.e. $J$ is zero-dimensional (only the origin in
$\mathbf A^6$). Six homogeneous forms in six variables generating a
zero-dimensional ideal in the Cohen–Macaulay ring $S$ form a regular
sequence. Hence $R$ is a graded complete intersection, Artinian
Gorenstein, with Hilbert series $(1-t^5)^6/(1-t)^6$, socle degree
$6\cdot5-6=24$, $\dim R_{24}=1$, and perfect pairings
$R_k\times R_{24-k}\to R_{24}$ (Macaulay duality for complete
intersections).

The residue symbol for a regular sequence is a linear functional on
the quotient vanishing on the ideal, and local duality says the
residue pairing $(a,b)\mapsto\operatorname{Res}[ab\,dx/F_x]$ is
perfect; in particular $\tau\ne0$: applied to a socle generator
$s\in R_{24}$ (e.g. the Hessian $\det(F_{x_mx_n})$, which generates
the socle by the Scheja–Storch theorem), perfectness of
$R_0\times R_{24}$ gives $\tau(s)\ne0$. Classical references:
E. Kunz, *Residues and Duality for Projective Algebraic Varieties*, University Lecture Series 47, American Mathematical Society, 2008 (residue symbol, transformation law, local duality);
G. Scheja and U. Storch, *Über Spurfunktionen bei vollständigen
Durchschnitten*, J. Reine Angew. Math. 278/279 (1975), 174–190
(Jacobian determinant generates the socle); see also D. Eisenbud and
B. Ulrich, *Duality and socle generators for residual intersections*,
J. Reine Angew. Math. 756 (2019), 183–226, Appendix A, for a modern
exposition of these complete-intersection facts.

Changing the representative of $\alpha$ by an element of $J_{12}$
changes $\alpha G\beta$ by an element of $J_{24}$, on which $\tau$
vanishes, so $\widetilde M$ is well defined. If $G\in J_6$ then
$\alpha G\beta\in J_{24}$, so $J_6$ is in the kernel on both sides
and $\widetilde M$ descends to $R_6$. The descended form is
$(G,\beta)\mapsto\tau(\beta\cdot\mu_\alpha(G))$; since
$R_{18}\to(R_6)^*$ given by the socle pairing composed with any
nonzero $\tau$ is an isomorphism, its rank equals
$\operatorname{rank}\mu_\alpha=r_M$. $\square$

**Remark on $\kappa$.** We have *defined* $\tau$ to be the residue
functional itself. With any other choice of trace
$\tau'=c_0\tau$, $c_0\ne0$ (the space of such functionals is
1-dimensional since $\dim R_{24}=1$), every formula below acquires
the common factor $c_0$. The constant $\kappa$ of Theorem 1 will be
$\kappa=-c_0/216$ in that generality, and $\kappa=-1/216$ for
$\tau$ as defined. In either case $\kappa\ne0$ because $\tau\ne0$ by
Lemma 2 — this is the citable classical nonvanishing, and no computation in the route is used to prove
it. (Using the mod-$p$ rank of $\rho^TC\rho$ to prove $\kappa\ne0$
would be circular for the Gröbner-independence claim; we do not.)

---

## 3. Plane coordinates, the homotopy, and $\det A=-1$

Fix a plane $P_i$ with slopes $s=(s_0,s_1,s_2)$ and coordinates
$y_j=x_{2j}-s_jx_{2j+1}$, $z_j=x_{2j+1}$ ($j=0,1,2$), so
$x_{2j}=y_j+s_jz_j$, $x_{2j+1}=z_j$, and $P_i=\{y=0\}$.
Since $F$ vanishes identically on $P_i$, $F(0,z)\equiv0$, and there is
a **homotopy decomposition**
\[
F(y,z)=\sum_{j=0}^2 y_j\,\mathcal G_j(y,z),
\qquad \mathcal G_j(0,z)=F_{y_j}(0,z)=:G_{i,j}(z),
\]
with $\mathcal G_j$ quintic and $G_{i,j}$ a quintic in $z$ alone.
The plane class is represented (determinant formula, orientation
sign $+1$ for matching $A$ in flattened order) by
\[
\alpha_i=\frac{\det\bigl(\partial\mathcal G_j/\partial z_k\bigr)_{j,k}}{216},
\qquad 216=6^3,
\]
a degree-$12$ form. Only two features of $\alpha_i$ are load-bearing
below: the factor $\det(\partial\mathcal G/\partial z)$, and that
$1/216$ and the orientation sign are the **same for all four planes**
(all four are matching $A$). A per-plane scale error would change
the answer; a common nonzero scale does not affect any rank.

**Lemma 3 ($\det A=-1$).** *Let $A$ be the linear map
$x\mapsto w=(y_0,y_1,y_2,z_0,z_1,z_2)$. Then $\det A=-1$ for every
slope vector $s$, in particular for all four planes.*

*Proof.* Reordering $w$ to $(y_0,z_0,y_1,z_1,y_2,z_2)$ is the
permutation with one-line form $[0,2,4,1,3,5]$, which has $3$
inversions, hence sign $-1$. In the reordered coordinates $A$ is
block-diagonal with blocks $\begin{pmatrix}1&-s_j\\0&1\end{pmatrix}$,
each of determinant $1$. Hence $\det A=-1$, independent of $s$.
$\square$

Consequently the coordinate-change factor in the residue symbol
(Lemma 4) is $\det(A)^{-2}=1$, the same for all four planes: relative
scales between planes are controlled exactly, with no hidden
per-plane constant.

---

## 4. The plane-local residue factorisation

**Lemma 4 (residue transformation law, form used).** *Let
$f=(f_1,\dots,f_n)$ be a regular sequence and $g=Mf$ with $M$ a matrix
of polynomials. Then for $h$ of the appropriate degree,*
\[
\operatorname{Res}\!\left[\frac{h\,dw}{g_1,\dots,g_n}\right]
=\operatorname{Res}\!\left[\frac{h\det(M)^{-1}\,dw}{f_1,\dots,f_n}\right]
\]
*whenever both sides are defined (in particular when $\det M$ is a
nonzero constant, or when the identity is applied in the local ring
at the origin after the standard extension of the residue symbol);
permuting the generators multiplies the residue by the sign of the
permutation. This is Kunz, op. cit., transformation law for the
residue symbol.*

**Lemma 5 (plane-local residue).** *For $G,\beta\in S_6$ with
restrictions $g=G|_{P_i}$, $b=\beta|_{P_i}\in\mathbf Q[z]_6$,*
\[
\tau(\alpha_iG\beta)
=\kappa\cdot\operatorname{Res}_z\!\left[
\frac{g(z)b(z)\,dz_0\wedge dz_1\wedge dz_2}
{G_{i,0},G_{i,1},G_{i,2}}\right],
\qquad \kappa=-\frac{c_0}{216}\ne0,
\]
*with the **same** $\kappa$ for $i=0,1,2,3$ ($c_0=1$ for $\tau$ as in
Lemma 2).*

*Proof.* Write $P=\alpha_iG\beta\in S_{24}$, so
$\tau(P)=c_0\operatorname{Res}_x[P\,dx/F_x]$.

*Step 1: linear coordinates $x\to w=(y,z)$.*
$F_x=A^TF_w$ (chain rule, $w=Ax$) and $dx=\det(A)^{-1}dw$, so by
Lemma 4 with $M=A^T$,
\[
\operatorname{Res}_x\!\left[\frac{P\,dx}{F_x}\right]
=\det(A)^{-2}\operatorname{Res}_w\!\left[\frac{P\,dw}{F_w}\right]
=\operatorname{Res}_w\!\left[\frac{P\,dw}{F_{y_0},F_{y_1},F_{y_2},
F_{z_0},F_{z_1},F_{z_2}}\right],
\]
using $\det A=-1$ (Lemma 3). The factor is $1$ for every plane.

*Step 2: the $u$-substitution.* From $F=\sum_l y_l\mathcal G_l$,
\[
F_{z_k}=\sum_l y_l\,\frac{\partial\mathcal G_l}{\partial z_k},
\qquad\text{i.e.}\qquad u:=F_z=H^Ty,\quad
H_{lk}:=\frac{\partial\mathcal G_l}{\partial z_k}.
\]
Apply Lemma 4 to the last three generators, $u=H^Ty$,
$\det H^T=\det H=\det(\partial\mathcal G_j/\partial z_k)$:
\[
\operatorname{Res}_w\!\left[\frac{P\,dw}{F_y,F_z}\right]
=\operatorname{Res}_w\!\left[\frac{P\det(H)^{-1}\,dw}{F_y,y}\right].
\]
But $P=\alpha_iG\beta=\det(H)\,G\beta/216$ by the determinant
formula, so $\det(H)$ cancels exactly:
\[
\tau(\alpha_iG\beta)=\frac{c_0}{216}
\operatorname{Res}_w\!\left[\frac{G\beta\,dw}
{F_{y_0},F_{y_1},F_{y_2},y_0,y_1,y_2}\right].
\]
This cancellation is the heart of the route: the determinant in
$\alpha_i$ is precisely the Jacobian factor of the substitution
$u=F_z$.

*Step 3: iterated residue, $y=0$.* Reordering the generators
$(F_y,y)\to(y,F_y)$ is a permutation of sign $(-1)^{3\cdot3}=-1$.
Now $F_{y_j}(y,z)=G_{i,j}(z)+\sum_l y_l(\cdots)$, i.e.
$(y,F_y)$ is obtained from $(y,G_i(z))$ by a block-triangular
generator transformation $\begin{pmatrix}I&0\\ B&I\end{pmatrix}$ of
determinant $1$, so by Lemma 4 the residue is unchanged if $F_y$ is
replaced by $G_i(z)$. The numerator $G\beta$ may likewise be replaced
by its restriction $gb$ at $y=0$, since the difference lies in the
ideal $(y_0,y_1,y_2)$ and the residue vanishes on numerators in the
denominator ideal. The symbol now splits as a product of complete
intersections in disjoint variables:
\[
\operatorname{Res}_{(y,z)}\!\left[\frac{g(z)b(z)\,dy\wedge dz}
{y_0,y_1,y_2,G_{i,0},G_{i,1},G_{i,2}}\right]
=\operatorname{Res}_y\!\left[\frac{dy}{y_0,y_1,y_2}\right]
\cdot\operatorname{Res}_z\!\left[\frac{gb\,dz}{G_{i,0},G_{i,1},G_{i,2}}\right],
\]
and $\operatorname{Res}_y[dy/y]=1$. Collecting the sign from the
reordering gives $\kappa=-c_0/216$, the same for all four planes
because every ingredient — $216$, the orientation sign, $\det A=-1$,
the reordering sign — is plane-independent. $\square$

**Remark.** The $G_{i,j}$ have no common zero in $\mathbf P^2$: at a
common zero $z\ne0$, $y=0$, one would have $F_y=G_i(z)=0$ and
$F_z=\sum_l y_l\partial\mathcal G_l/\partial z=0$, i.e. a singular
point of $\{F=0\}$ on $P_i$, contradicting (S). Hence
$G_{i,0},G_{i,1},G_{i,2}$ is a regular sequence of quintics in three
variables; $\mathbf Q[z]/(G_i)$ is Artinian Gorenstein with socle
degree $3\cdot5-3=12$, and the plane-local residue
$\tau_i(q):=\operatorname{Res}_z[q\,dz/G_i]$ on $\mathbf Q[z]_{12}$
is nonzero and vanishes on $(G_i)_{12}$, by Lemma 2 applied in three
variables. Its normalisation is fixed by the classical identity
$\tau_i(\det(\partial G_{i,j}/\partial z_k))=5^3=125$ (residue of the
Jacobian of a homogeneous complete intersection equals the product
of the degrees; Kunz, op. cit.; Scheja–Storch, op. cit.). This
normalisation is what identifies the computed $\tau_i$ of §8 with the
canonical residue, with the same convention on every plane.

---

## 5. Restriction, $Q_i$, $\rho$, and $C$

**Lemma 6 ($\operatorname{res}_i(J_6)=(G_i)_6$, $\dim Q_i=19$).**
*Restriction to $P_i$ maps $J_6$ onto $(G_i)_6$, the degree-$6$ piece
of the ideal generated by $G_{i,0},G_{i,1},G_{i,2}$. Hence for
$Q_i:=\mathbf Q[z]_6/(G_i)_6$, $\dim_{\mathbf Q}Q_i=28-9=19$.*

*Proof.* By the chain rule,
$F_{x_{2j}}=F_{y_j}$ and $F_{x_{2j+1}}=-s_jF_{y_j}+F_{z_j}$; at $y=0$,
$F_{z_j}=0$ (Step 2 above), so
$F_{x_{2j}}|_{P_i}=G_{i,j}$ and $F_{x_{2j+1}}|_{P_i}=-s_jG_{i,j}$.
$J_6$ is spanned by $x_mF_{x_m}$-type products (linear form times a
partial); restricting, every generator is a linear $z$-form times a
combination of the $G_{i,j}$, so $\operatorname{res}_i(J_6)\subseteq
(G_i)_6$. Conversely $z_kG_{i,j}=\operatorname{res}_i(x_{2k+1}
F_{x_{2j}})$, and the $z_kG_{i,j}$ span $(G_i)_6$, giving equality.
Since the $G_{i,j}$ are a regular sequence of quintics (Remark in
§4), the Hilbert series of $\mathbf Q[z]/(G_i)$ is
$(1-t^5)^3/(1-t)^3$, whose $t^6$ coefficient is
$\binom{8}{2}-3\binom{3}{2}=28-9=19$. $\square$


Define $B_i(g,b):=\tau_i(gb)$ for $g,b\in\mathbf Q[z]_6$. If
$g\in(G_i)_6$ then $gb\in(G_i)_{12}$ and $\tau_i$ vanishes, so $B_i$
descends to $Q_i$; by Gorenstein duality in degree $6$ vs socle
degree $12$ (Lemma 2 in three variables) the descended form is
**perfect**: $\operatorname{rank}B_i=19$.

Choose $\Pi_i:\mathbf Q[z]_6\to\mathbf Q^{19}$ whose rows are a basis
of the annihilator $\operatorname{Ann}((G_i)_6)\subset
(\mathbf Q[z]_6)^*$; thus $\ker\Pi_i=(G_i)_6$ and $\Pi_i$ induces an
isomorphism $Q_i\simeq\mathbf Q^{19}$. There is a unique symmetric
$C_i$ ($19\times19$) with $B_i=\Pi_i^TC_i\Pi_i$, and $C_i$ is
invertible because $\operatorname{rank}B_i=19=\operatorname{rank}
\Pi_i$. Set
\[
\rho_i:=\Pi_i\circ\operatorname{res}_i:S_6\longrightarrow\mathbf Q^{19},
\qquad \rho:=\begin{pmatrix}\rho_0\\\rho_1\\\rho_2\\\rho_3\end{pmatrix}
:S_6\to\mathbf Q^{76},\qquad C:=\operatorname{diag}(C_0,\dots,C_3).
\]
By Lemma 6, $J_6\subseteq\ker\rho$, so $\rho$ induces the
restriction map $R_6\to\mathbf Q^{76}$, and
$r_V=\operatorname{rank}\rho$ on either domain.

**Corollary 7 (factorisation).** $\widetilde M=\kappa\rho^TC\rho$
*as bilinear forms / matrices on $S_6$ ($\dim S_6=\binom{11}{5}=462$).*

*Proof.* Sum Lemma 5 over $i=0,\dots,3$:
$\widetilde M(G,\beta)=\kappa\sum_i B_i(\operatorname{res}_iG,
\operatorname{res}_i\beta)
=\kappa\sum_i(\rho_iG)^TC_i(\rho_i\beta)
=\kappa(\rho G)^TC(\rho\beta)$. $\square$

**Corollary 8 ($\ker\rho\subseteq\ker\mu_P$).** *On $R_6$,
$\ker\rho\subseteq\ker\mu_\alpha$. No separate draft lemma is needed;
it is immediate from Corollary 7 and Lemma 2.*

*Proof.* If $\rho v=0$ then $\widetilde Mv=\kappa\rho^TC\rho v=0$;
$\widetilde M$ on $R_6$ is $\mu_\alpha$ followed by the socle-pairing
isomorphism (Lemma 2), so $\mu_\alpha v=0$. $\square$

---

## 6. The rank law

**Lemma 9 (kernel-pairing rank law, this case).** *Let
$U=\kappa\rho^TC$ ($462\times76$), $V^T=\rho$, so
$\widetilde M=UV^T$. Suppose $C$ invertible, $\kappa\ne0$,
$\operatorname{rank}\rho=73$. Then $\operatorname{rank}U=73$,
$\dim\ker V=\dim\ker\rho^T=3$, $\ker U=C^{-1}\ker\rho^T$, and*
\[
r_M=\operatorname{rank}\widetilde M
=73-3+\operatorname{rank}G=70+\operatorname{rank}G,
\]
*where $G$ is the Gram matrix of $C^{-1}$ restricted to
$\ker\rho^T$ (in any basis). In particular $r_M=70$ iff $G=0$.*

*Proof.* $\operatorname{rank}U=\operatorname{rank}\rho^T=73$ since
$\kappa C$ is invertible; $\dim\ker\rho^T=76-73=3$;
$Un=0\iff C n\in\ker\rho^T\iff n\in C^{-1}\ker\rho^T$ (using $C$
symmetric only to write the Gram form below).
Now $\operatorname{rank}\widetilde M
=\operatorname{rank}\rho-\dim\ker(U|_{\operatorname{im}\rho})$.
Let $K=\ker\rho^T=(\operatorname{im}\rho)^\perp$ (standard dot
product). The radical of the Gram pairing
$(n,n')\mapsto n^TC^{-1}n'$ on $K$ is
$\{n\in K:C^{-1}n\perp K\}=\{n\in K:C^{-1}n\in\operatorname{im}\rho\}$,
and $n\mapsto C^{-1}n$ injects it onto
$\ker U\cap\operatorname{im}\rho=\ker(U|_{\operatorname{im}\rho})$.
Hence $\dim\ker(U|_{\operatorname{im}\rho})
=\dim\operatorname{rad}(G)=3-\operatorname{rank}G$, and
$r_M=73-(3-\operatorname{rank}G)$. $\square$

So the entire exact-gap question is reduced, with no approximation,
to two finite exact statements: $\operatorname{rank}\rho=73$ and
$G=0$.

---

## 7. The Bézoutian certificate for $G$

Computing $C^{-1}$ directly is exact but involves $\tau_i$ entries of
height $\sim700$ digits. The certificate instead uses integer
Bézoutian blocks.

For each plane, let $\Delta_{jk}(z,z')$ be the divided differences
\[
\Delta_{jk}=\frac{G_{i,j}(z_0,\dots,z_{k-1},z'_k,\dots,z'_2)
-G_{i,j}(z_0,\dots,z_k,z'_{k+1},\dots,z'_2)}{z_k-z'_k},
\]
and let $Z_i$ be the degree-$(6,6)$ block (in the monomial bases of
$\mathbf Q[z]_6$, $\dim28$) of the Bézoutian determinant
$\det(\Delta_{jk})$: an explicit integer $28\times28$ matrix
(max $|$entry$|$ recorded in §8). The only property used is the
identity
\[
B_iZ_iB_i=B_i\qquad(i=0,1,2,3), \tag{$\ast$}
\]
which is **exact-verified over $\mathbf Q$** in §8; no appeal to the
general Bézoutian inverse-pairing theorem is needed for the
certificate, though $(\ast)$ is exactly that theorem's degree-$(6,6)$
shadow.

**Lemma 10 (Gram via Bézoutians).** *Assume $(\ast)$. For
$n,n'\in\ker\rho^T$, writing $w_i=\Pi_i^Tn_i\in
\operatorname{Ann}((G_i)_6)$ and $w_i'=\Pi_i^Tn_i'$,*
\[
n^TC^{-1}n'=\sum_{i=0}^3 w_i^TZ_iw_i'.
\]
*Moreover $n\mapsto(w_i)$ is an isomorphism
$\ker\rho^T\simeq W$, where*
\[
W=\Bigl\{(w_i):w_i\in\operatorname{Ann}((G_i)_6),\
\sum_i\operatorname{res}_i^Tw_i=0\Bigr\}.
\]

*Proof.* $\Pi_i^T$ is injective with image
$\operatorname{Ann}((G_i)_6)$ by construction, and
$\sum_i\operatorname{res}_i^Tw_i=\rho^Tn$ since
$\rho=\mathrm{stack}(\Pi_i\circ\operatorname{res}_i)$; this gives
$W\simeq\ker\rho^T$. For the identity, fix a section $S_i$ of
$\Pi_i$ and put $u=S_iC_i^{-1}n_i$, $u'=S_iC_i^{-1}n_i'$. Then
$B_iu=\Pi_i^TC_i\Pi_iS_iC_i^{-1}n_i=\Pi_i^Tn_i=w_i$, similarly
$B_iu'=w_i'$, and by $(\ast)$
\[
w_i^TZ_iw_i'=u^TB_iZ_iB_iu'=u^TB_iu'
=n_i^TC_i^{-1}\Pi_iS_iC_i^{-1}n_i'=n_i^TC_i^{-1}n_i',
\]
using $C_i$ symmetric. Summing over $i$ gives the claim. $\square$

Hence $G=0$ iff $\sum_iw_i^TZ_iw_i'=0$ on a basis of $W$. $W$ is cut
out by $36$ annihilator equations ($9$ per plane) and $462$
restriction equations: a $498\times112$ integer system
($112=4\cdot28$).

---

## 8. Computational certificates

Inputs are only the coefficients of $F$ and the four slope vectors. No global Jacobian quotient, Gröbner basis, $\alpha$ normal form, $\mu_P$ matrix, or known rank value is used as input; known GB ranks ($70/73/3$) appear only as end comparison. The computation was independently re-run on the same inputs and reproduced identical results.

**Exact-verified over $\mathbf Q$:**

1. **$\tau_i$ identification.** $\tau_i$ on $\mathbf Q[z]_{12}$
   ($\dim91$) is characterised by $108$ equations
   $\tau_i(z^aG_{i,j})=0$ ($a$ degree $7$) plus the normalisation
   $\tau_i(\det\partial G_i/\partial z)=125$. The equation system has
   rank $90$ mod $32009$, hence exact rank $\ge90$ and nullity $\le1$;
   the reconstructed exact solution (verified against all $108$ equations and the normalisation
   exactly; entry heights $698,705,731,769$ digits by plane) is
   nonzero, so nullity is exactly $1$ and the computed $\tau_i$ is
   the canonical residue of §4, not an arbitrary annihilator.
   Independent check: exact rational nullspace, nullity $1$
   all planes, same heights.
2. **$B_iZ_iB_i=B_i$ exactly**, all four planes, $Z_i$ integer with
   max $|$entry$|$ $386053076108356001420$,
   $643314064441667605836$, $427728957105028997819832$,
   $411340384787832278148333$. Independent check: own Bézoutian
   implementation, identical $Z$ maxima, identity exact.
3. **$\dim W=3$, $\operatorname{rank}\rho=73$.** The $498\times112$
   equation matrix has rank $109$ mod $32009$, hence exact rank
   $\ge109$ and $\dim W\le3$; three exact rational basis vectors
   (verified against all $498$ equations exactly;
   $11/15/12$ nonzero entries, denominators $\le108$) give
   $\dim W\ge3$. Hence $\dim W=3$, $\dim\ker\rho^T=3$,
   $\operatorname{rank}\rho=76-3=73=r_V$ exactly.
   Independent check: equation-matrix rank $109$ **over $\mathbf Q$**,
   the basis vectors exact and independent.
4. **Gram $=0$ exactly.** $\sum_iw_i^TZ_iw_i'=0$ as a $3\times3$
   matrix in exact rational arithmetic. Independent check: own $Z$,
   shipped $w$, Gram all zero exactly.
5. **$C$ invertible.** Theoretically from §5 (perfect $B_i$);
   computationally $\operatorname{rank}B_i=19$ exactly over
   $\mathbf Q$ (independent check), $\operatorname{rank}C=76$.

**Assembly.** By Lemma 9 and certificates 3–4,
$r_M=73-3+0=70$; $r_V=73$; gap $=3$, exactly over $\mathbf Q$.
This proves Theorem 1. $\square$

**Corollary 11 (gap space dimension).**
$\dim_{\mathbf Q}\ker\mu_\alpha/\ker\rho=3$ on $R_6$.

*Proof.* $J_6$ lies in both kernels on $S_6$ (Lemmas 2, 6), so
passing $S_6\to R_6$ subtracts $\dim J_6$ from both kernel
dimensions; on $S_6$,
$\dim\ker\widetilde M-\dim\ker\rho
=(462-70)-(462-73)=3$ by rank–nullity and Theorem 1, and
$\ker\rho\subseteq\ker\mu_\alpha$ by Corollary 8, so the quotient
has dimension $3$. $\square$

---

## 9. What is proved, what is input, what remains open

**Proved** (modulo Assumption (S) and §8 certificates):
plane-local residue factorisation with common $\kappa\ne0$
(Lemmas 3–5, Corollary 7); $\operatorname{res}_i(J_6)=(G_i)_6$,
$\dim Q_i=19$ (Lemma 6); $\ker\rho\subseteq\ker\mu_P$
(Corollary 8); rank-law reduction $r_M=70+\operatorname{rank}G$
(Lemma 9); Bézoutian Gram identity (Lemma 10).

**Exact-verified:** $\tau_i$ equations + normalisation;
$B_iZ_iB_i=B_i$; $w$ basis; Gram $=0$; $\dim W=3$;
$\operatorname{rank}\rho=73$; $C$ invertible. Hence exact
$r_M=70$, $r_V=73$, gap $=3$. Independently re-verified (independent exact/mod-$p$ arithmetic, rational nullspace, independent Bézoutian), including stronger exact-over-$\mathbf Q$ ranks where the original route used mod-$p$ lower bounds.

**Assumption/input:** smoothness of $F_{\mathrm{smooth}}$ (S), with
the closed-locus evidence cited in §1, not re-proved; classical
residue facts (Kunz; Scheja–Storch) for $\kappa\ne0$, local duality,
transformation law, and $\tau_i(\mathrm{Jacobian})=125$; the
determinant formula for $\alpha_i$ with matching-$A$ orientation
sign $+1$ (only commonality across planes is load-bearing).

## References

- E. Kunz, *Residues and Duality for Projective Algebraic Varieties*, University Lecture Series 47, American Mathematical Society, 2008.
- G. Scheja and U. Storch, *Über Spurfunktionen bei vollständigen
  Durchschnitten*, J. Reine Angew. Math. 278/279 (1975), 174–190.
- D. Eisenbud and B. Ulrich, *Duality and socle generators for
  residual intersections*, J. Reine Angew. Math. 756 (2019), 183–226
  (Appendix A: classical complete-intersection duality/socle facts).
