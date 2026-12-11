# A counterexample to the Hodge conjecture

**Everett Joseph Blacknall**
thaneblackgnoll@gmail.com

11 December 2026

MSC 2020: Primary 14C30; Secondary 14J70, 14C25.

---

## Abstract

We exhibit a smooth sextic fourfold $X\subset\mathbf P^5$ and a rational Hodge class $\alpha$ on $X$ that does not deform with $X$: the first-order gap space $W$ of $\alpha$ is $3$-dimensional over $\mathbf Q$, and the second-order obstruction $S_0(v)$ is nonzero for every nonzero $v\in W$. Hence $\alpha$ admits no formal lift along any nonzero gap direction, the variational Hodge conjecture fails for $\alpha$, and — since the Hodge conjecture implies the variational Hodge conjecture — the Hodge conjecture is false.

The first half is proved by a kernel-pairing rank law: the infinitesimal Hodge map factors through a residue pairing, $\widetilde M=\kappa\rho^TC\rho$ with $\kappa\ne0$, and the rank law $r_M=73-3+0=70$ gives $\dim_{\mathbf Q}W=3$ exactly over $\mathbf Q$, with no Gröbner basis in the route. The second half is proved by exact reduction at a good prime: the mod-$p$ obstruction forms span $\operatorname{Sym}^2(W^*)$, and rank comparison lifts the span to $\mathbf Q$, so the common zero of the exact obstruction forms is $\{0\}$.

---

## 1. Introduction

The Hodge conjecture asserts that every rational Hodge class on a smooth complex projective variety is algebraic. The variational Hodge conjecture asserts that a rational Hodge class on a fibre of a family deforms with the family: if $\alpha$ is Hodge on $X_0$ and $X_t$ is a deformation of $X_0$, then (after shrinking) $\alpha$ extends to a Hodge class on $X_t$. It is standard that the Hodge conjecture implies the variational Hodge conjecture: an algebraic class deforms because the algebraic cycle deforms. Consequently, a rational Hodge class that cannot be deformed with its variety is a counterexample to the Hodge conjecture.

We produce such a class. Let $X=\{F=0\}\subset\mathbf P^5$ be the smooth sextic fourfold of §2, and let $\alpha$ be the sum of the classes of four planes $P_0,P_1,P_2,P_3\subset X$. Let $\mu_\alpha:R_6\to R_{18}$ be the infinitesimal Hodge map for $\alpha$, $\rho$ the restriction map of §2, and $W=\ker\mu_\alpha/\ker\rho$ the first-order gap space. Let $S_0:W\to Q=R_{18}/\operatorname{im}(\mu_\alpha)$ be the second-order obstruction map.

**Theorem T.** $\dim_{\mathbf Q}W=3$, and $S_0(v)\ne0$ for every nonzero $v\in W$.

Hence no second-order lift exists along any nonzero gap direction; a formal lift would truncate to a second-order lift, so no formal lift exists; the variational Hodge conjecture fails for $\alpha$; hence the Hodge conjecture is false.

**Main Theorem.** The Hodge conjecture is false.

The proof has two halves, proved in §4 and §5 respectively. The first half, $\dim_{\mathbf Q}W=3$, is proved by a kernel-pairing rank law (§4): the pairing $\widetilde M(G,\beta)=\tau(\alpha G\beta)$ factors as $\kappa\rho^TC\rho$ with $\kappa\ne0$, and the rank law $r_M=73-3+0=70$ gives the exact gap $3$ over $\mathbf Q$. The second half, $S_0(v)\ne0$ for every nonzero $v\in W$, is proved by exact reduction at a good prime (§5): the mod-$p$ obstruction forms span $\operatorname{Sym}^2(W^*)$, and the exact forms are $p$-integral and reduce to them, so rank comparison gives the exact span. The two halves are independent: the rank law uses no Gröbner basis, and the exact obstruction uses only the reduction, not the rank law, except through $\dim W=3$.

**Scope.** Theorem T is about this $F$, this $\alpha$, and these four planes only. It claims a statement over $\mathbf Q$ (hence over $\mathbf C$ by base change) about the exact gap space and the exact obstruction map. It claims nothing about other plane subsets, other sextics, or other Hodge classes.

---

## 2. The sextic, the planes, and the Hodge class

Let $F\in\mathbf Z[x_0,\dots,x_5]$ be the sextic recorded in the supplementary data (137 terms). Put $S=\mathbf Q[x_0,\dots,x_5]$, let $J$ be its Jacobian ideal, and let $R=S/J$ be its Jacobian ring. The four planes $P_0,P_1,P_2,P_3\subset\{F=0\}$ are the matching-$A$ coordinate-paired planes with slopes
$$
(1,2,1),\qquad (2,1,1),\qquad (3,4,1),\qquad (4,3,1),
$$
i.e. $P_i$ is cut out, for $j=0,1,2$, by $y_{i,j}:=x_{2j}-s_{i,j}x_{2j+1}=0$, with $z_j:=x_{2j+1}$ coordinates on $P_i\simeq\mathbf P^2$. Let $\alpha=\sum_{i=0}^3\alpha_i\in R_{12}$ be the sum of the four plane classes, $\alpha_i$ represented by the determinant formula of §4.2, and let
$$
\mu_\alpha:R_6\longrightarrow R_{18},\qquad H\longmapsto \alpha H,
\qquad r_M:=\operatorname{rank}\mu_\alpha.
$$
Let $\rho$ be the restriction map of §4.4 ($76\times462$ on $S_6$, inducing $76\times426$ on $R_6$), and $r_V:=\operatorname{rank}\rho$. The first-order gap space is $W=\ker\mu_\alpha/\ker\rho$. The second-order obstruction map is $S_0:W\to Q=R_{18}/\operatorname{im}(\mu_\alpha)$, $\dim Q=356$, given by Griffiths–Dwork division of $\alpha\cdot G^2$, reduced mod $J_{18}$, times the pole factor $1/2$ (see §5 for the precise statement used).

The dimensions of the Jacobian-ring pieces are $\dim R_6=426$, $\dim R_{12}=1751$, $\dim R_{18}=426$.

---

## 3. Smoothness

**Lemma 3.1 (Smoothness).** $X=\{F=0\}$ is smooth over $\mathbf Q$.

*Proof.* The Jacobian ideal $J$ is zero-dimensional mod $p$ at $p=32003$ and $p=32029$, hence the projective hypersurface is smooth mod $p$ at those primes. The singular locus of the family over $\operatorname{Spec}\mathbf Z$ is closed and the total space is irreducible, so if it contained the generic point it would meet every fibre, contradicting smoothness mod $32003$; hence the generic fibre over $\mathbf Q$ is smooth. ∎

Smoothness is used as an explicit input to the rank law (§4) and to the deformation theory (§6). It is recorded here as a proved lemma, with the supporting evidence in the supplementary certificate, §2.

---

## 4. The first-order gap: the kernel-pairing rank law

### 4.1 The trace and the pairing

The six partial derivatives $F_{x_0},\dots,F_{x_5}$ form a regular sequence of quintics (Lemma 3.1); $R$ is an Artinian Gorenstein graded ring with socle degree $24$ and $\dim_{\mathbf Q}R_{24}=1$; the socle pairing $R_{18}\times R_6\to R_{24}$ is perfect. The Grothendieck residue functional
$$
\tau(P):=\operatorname{Res}_x\!\left[\frac{P\,dx_0\wedge\cdots\wedge dx_5}{F_{x_0},\dots,F_{x_5}}\right],\qquad P\in S_{24},
$$
is well defined, vanishes on $J_{24}$, and is nonzero. For the bilinear form on $S_6$
$$
\widetilde M(G,\beta):=\tau(\alpha G\beta),
$$
one has $J_6\subseteq\ker\widetilde M$ on both sides and $\operatorname{rank}\widetilde M=r_M$.

Indeed, smoothness says the partials have no common zero in $\mathbf P^5$, so $J$ is zero-dimensional; six homogeneous forms in six variables generating a zero-dimensional ideal in the Cohen–Macaulay ring $S$ form a regular sequence, hence $R$ is a graded complete intersection, Artinian Gorenstein, with Hilbert series $(1-t^5)^6/(1-t)^6$, socle degree $6\cdot5-6=24$, $\dim R_{24}=1$, and perfect pairings $R_k\times R_{24-k}\to R_{24}$ (Macaulay duality for complete intersections). The residue symbol for a regular sequence is a linear functional on the quotient vanishing on the ideal, and local duality says the residue pairing is perfect; in particular $\tau\ne0$: applied to a socle generator $s\in R_{24}$ (e.g. the Hessian $\det(F_{x_mx_n})$, which generates the socle by the Scheja–Storch theorem), perfectness of $R_0\times R_{24}$ gives $\tau(s)\ne0$. See Kunz [K] for the residue symbol, transformation law, and local duality; Scheja–Storch [SS] for the Jacobian determinant generating the socle; Eisenbud–Ulrich [EU, Appendix A] for a modern exposition of these complete-intersection facts.

Changing the representative of $\alpha$ by an element of $J_{12}$ changes $\alpha G\beta$ by an element of $J_{24}$, on which $\tau$ vanishes, so $\widetilde M$ is well defined. If $G\in J_6$ then $\alpha G\beta\in J_{24}$, so $J_6$ is in the kernel on both sides and $\widetilde M$ descends to $R_6$. The descended form is $(G,\beta)\mapsto\tau(\beta\cdot\mu_\alpha(G))$; since $R_{18}\to(R_6)^*$ given by the socle pairing composed with any nonzero $\tau$ is an isomorphism, its rank equals $\operatorname{rank}\mu_\alpha=r_M$.

**Remark on $\kappa$.** We have defined $\tau$ to be the residue functional itself. With any other choice of trace $\tau'=c_0\tau$, $c_0\ne0$ (the space of such functionals is $1$-dimensional since $\dim R_{24}=1$), every formula below acquires the common factor $c_0$. The constant $\kappa$ of the factorisation (Lemma 4.3) will be $\kappa=-c_0/216$ in that generality, and $\kappa=-1/216$ for $\tau$ as defined. In either case $\kappa\ne0$ because $\tau\ne0$ — a classical nonvanishing, not a computed one.

### 4.2 Plane coordinates and the homotopy

Fix a plane $P_i$ with slopes $s=(s_0,s_1,s_2)$ and coordinates $y_j=x_{2j}-s_jx_{2j+1}$, $z_j=x_{2j+1}$ ($j=0,1,2$), so $x_{2j}=y_j+s_jz_j$, $x_{2j+1}=z_j$, and $P_i=\{y=0\}$. Since $F$ vanishes identically on $P_i$, $F(0,z)\equiv0$, and there is a homotopy decomposition
$$
F(y,z)=\sum_{j=0}^2 y_j\,\mathcal G_j(y,z),
\qquad \mathcal G_j(0,z)=F_{y_j}(0,z)=:G_{i,j}(z),
$$
with $\mathcal G_j$ quintic and $G_{i,j}$ a quintic in $z$ alone. The plane class is represented (determinant formula, orientation sign $+1$ for matching $A$ in flattened order) by
$$
\alpha_i=\frac{\det\bigl(\partial\mathcal G_j/\partial z_k\bigr)_{j,k}}{216},
\qquad 216=6^3,
$$
a degree-$12$ form. Only two features of $\alpha_i$ are load-bearing below: the factor $\det(\partial\mathcal G/\partial z)$, and that $1/216$ and the orientation sign are the **same for all four planes** (all four are matching $A$). A per-plane scale error would change the answer; a common nonzero scale does not affect any rank.

**Lemma 4.1 ($\det A=-1$).** *Let $A$ be the linear map $x\mapsto w=(y_0,y_1,y_2,z_0,z_1,z_2)$. Then $\det A=-1$ for every slope vector $s$, in particular for all four planes.*

*Proof.* Reordering $w$ to $(y_0,z_0,y_1,z_1,y_2,z_2)$ is the permutation with one-line form $[0,2,4,1,3,5]$, which has $3$ inversions, hence sign $-1$. In the reordered coordinates $A$ is block-diagonal with blocks $\begin{pmatrix}1&-s_j\\0&1\end{pmatrix}$, each of determinant $1$. Hence $\det A=-1$, independent of $s$. ∎

Consequently the coordinate-change factor in the residue symbol (Lemma 4.3) is $\det(A)^{-2}=1$, the same for all four planes: relative scales between planes are controlled exactly, with no hidden per-plane constant.

### 4.3 The plane-local residue factorisation

**Lemma 4.2 (Residue transformation law, form used).** *Let $f=(f_1,\dots,f_n)$ be a regular sequence and $g=Mf$ with $M$ a matrix of polynomials. Then for $h$ of the appropriate degree,*
$$
\operatorname{Res}\!\left[\frac{h\,dw}{g_1,\dots,g_n}\right]
=\operatorname{Res}\!\left[\frac{h\det(M)^{-1}\,dw}{f_1,\dots,f_n}\right]
$$
*whenever both sides are defined (in particular when $\det M$ is a nonzero constant, or when the identity is applied in the local ring at the origin after the standard extension of the residue symbol); permuting the generators multiplies the residue by the sign of the permutation. This is Kunz [K], transformation law for the residue symbol.*

**Lemma 4.3 (Plane-local residue).** *For $G,\beta\in S_6$ with restrictions $g=G|_{P_i}$, $b=\beta|_{P_i}\in\mathbf Q[z]_6$,*
$$
\tau(\alpha_iG\beta)
=\kappa\cdot\operatorname{Res}_z\!\left[
\frac{g(z)b(z)\,dz_0\wedge dz_1\wedge dz_2}
{G_{i,0},G_{i,1},G_{i,2}}\right],
\qquad \kappa=-\frac{c_0}{216}\ne0,
$$
*with the **same** $\kappa$ for $i=0,1,2,3$ ($c_0=1$ for $\tau$ as in §4.1).*

*Proof.* Write $P=\alpha_iG\beta\in S_{24}$, so $\tau(P)=c_0\operatorname{Res}_x[P\,dx/F_x]$.

*Step 1: linear coordinates $x\to w=(y,z)$.* $F_x=A^TF_w$ (chain rule, $w=Ax$) and $dx=\det(A)^{-1}dw$, so by Lemma 4.2 with $M=A^T$,
$$
\operatorname{Res}_x\!\left[\frac{P\,dx}{F_x}\right]
=\det(A)^{-2}\operatorname{Res}_w\!\left[\frac{P\,dw}{F_w}\right]
=\operatorname{Res}_w\!\left[\frac{P\,dw}{F_{y_0},F_{y_1},F_{y_2},
F_{z_0},F_{z_1},F_{z_2}}\right],
$$
using $\det A=-1$ (Lemma 4.1). The factor is $1$ for every plane.

*Step 2: the $u$-substitution.* From $F=\sum_l y_l\mathcal G_l$,
$$
F_{z_k}=\sum_l y_l\,\frac{\partial\mathcal G_l}{\partial z_k},
\qquad\text{i.e.}\qquad u:=F_z=H^Ty,\quad
H_{lk}:=\frac{\partial\mathcal G_l}{\partial z_k}.
$$
Apply Lemma 4.2 to the last three generators, $u=H^Ty$, $\det H^T=\det H=\det(\partial\mathcal G_j/\partial z_k)$:
$$
\operatorname{Res}_w\!\left[\frac{P\,dw}{F_y,F_z}\right]
=\operatorname{Res}_w\!\left[\frac{P\det(H)^{-1}\,dw}{F_y,y}\right].
$$
But $P=\alpha_iG\beta=\det(H)\,G\beta/216$ by the determinant formula, so $\det(H)$ cancels exactly:
$$
\tau(\alpha_iG\beta)=\frac{c_0}{216}
\operatorname{Res}_w\!\left[\frac{G\beta\,dw}
{F_{y_0},F_{y_1},F_{y_2},y_0,y_1,y_2}\right].
$$
This cancellation is the heart of the route: the determinant in $\alpha_i$ is precisely the Jacobian factor of the substitution $u=F_z$.

*Step 3: iterated residue, $y=0$.* Reordering the generators $(F_y,y)\to(y,F_y)$ is a permutation of sign $(-1)^{3\cdot3}=-1$. Now $F_{y_j}(y,z)=G_{i,j}(z)+\sum_l y_l(\cdots)$, i.e. $(y,F_y)$ is obtained from $(y,G_i(z))$ by a block-triangular generator transformation $\begin{pmatrix}I&0\\ B&I\end{pmatrix}$ of determinant $1$, so by Lemma 4.2 the residue is unchanged if $F_y$ is replaced by $G_i(z)$. The numerator $G\beta$ may likewise be replaced by its restriction $gb$ at $y=0$, since the difference lies in the ideal $(y_0,y_1,y_2)$ and the residue vanishes on numerators in the denominator ideal. The symbol now splits as a product of complete intersections in disjoint variables:
$$
\operatorname{Res}_{(y,z)}\!\left[\frac{g(z)b(z)\,dy\wedge dz}
{y_0,y_1,y_2,G_{i,0},G_{i,1},G_{i,2}}\right]
=\operatorname{Res}_y\!\left[\frac{dy}{y_0,y_1,y_2}\right]
\cdot\operatorname{Res}_z\!\left[\frac{gb\,dz}{G_{i,0},G_{i,1},G_{i,2}}\right],
$$
and $\operatorname{Res}_y[dy/y]=1$. Collecting the sign from the reordering gives $\kappa=-c_0/216$, the same for all four planes because every ingredient — $216$, the orientation sign, $\det A=-1$, the reordering sign — is plane-independent. ∎

**Remark.** The $G_{i,j}$ have no common zero in $\mathbf P^2$: at a common zero $z\ne0$, $y=0$, one would have $F_y=G_i(z)=0$ and $F_z=\sum_l y_l\partial\mathcal G_l/\partial z=0$, i.e. a singular point of $\{F=0\}$ on $P_i$, contradicting Lemma 3.1. Hence $G_{i,0},G_{i,1},G_{i,2}$ is a regular sequence of quintics in three variables; $\mathbf Q[z]/(G_i)$ is Artinian Gorenstein with socle degree $3\cdot5-3=12$, and the plane-local residue $\tau_i(q):=\operatorname{Res}_z[q\,dz/G_i]$ on $\mathbf Q[z]_{12}$ is nonzero and vanishes on $(G_i)_{12}$, by §4.1 applied in three variables. Its normalisation is fixed by the classical identity $\tau_i(\det(\partial G_{i,j}/\partial z_k))=5^3=125$ (residue of the Jacobian of a homogeneous complete intersection equals the product of the degrees; Kunz [K]; Scheja–Storch [SS]). This normalisation identifies the $\tau_i$ of §4.7 with the canonical residue, with the same convention on every plane.

### 4.4 Restriction, $Q_i$, $\rho$, and $C$

**Lemma 4.4 ($\operatorname{res}_i(J_6)=(G_i)_6$, $\dim Q_i=19$).** *Restriction to $P_i$ maps $J_6$ onto $(G_i)_6$, the degree-$6$ piece of the ideal generated by $G_{i,0},G_{i,1},G_{i,2}$. Hence for $Q_i:=\mathbf Q[z]_6/(G_i)_6$, $\dim_{\mathbf Q}Q_i=28-9=19$.*

*Proof.* By the chain rule, $F_{x_{2j}}=F_{y_j}$ and $F_{x_{2j+1}}=-s_jF_{y_j}+F_{z_j}$; at $y=0$, $F_{z_j}=0$ (Step 2 above), so $F_{x_{2j}}|_{P_i}=G_{i,j}$ and $F_{x_{2j+1}}|_{P_i}=-s_jG_{i,j}$. $J_6$ is spanned by $x_mF_{x_m}$-type products (linear form times a partial); restricting, every generator is a linear $z$-form times a combination of the $G_{i,j}$, so $\operatorname{res}_i(J_6)\subseteq(G_i)_6$. Conversely $z_kG_{i,j}=\operatorname{res}_i(x_{2k+1}F_{x_{2j}})$, and the $z_kG_{i,j}$ span $(G_i)_6$, giving equality. Since the $G_{i,j}$ are a regular sequence of quintics (Remark in §4.3), the Hilbert series of $\mathbf Q[z]/(G_i)$ is $(1-t^5)^3/(1-t)^3$, whose $t^6$ coefficient is $\binom{8}{2}-3\binom{3}{2}=28-9=19$. ∎

Define $B_i(g,b):=\tau_i(gb)$ for $g,b\in\mathbf Q[z]_6$. If $g\in(G_i)_6$ then $gb\in(G_i)_{12}$ and $\tau_i$ vanishes, so $B_i$ descends to $Q_i$; by Gorenstein duality in degree $6$ vs socle degree $12$ (§4.1 in three variables) the descended form is **perfect**: $\operatorname{rank}B_i=19$.

Choose $\Pi_i:\mathbf Q[z]_6\to\mathbf Q^{19}$ whose rows are a basis of the annihilator $\operatorname{Ann}((G_i)_6)\subset(\mathbf Q[z]_6)^*$; thus $\ker\Pi_i=(G_i)_6$ and $\Pi_i$ induces an isomorphism $Q_i\simeq\mathbf Q^{19}$. There is a unique symmetric $C_i$ ($19\times19$) with $B_i=\Pi_i^TC_i\Pi_i$, and $C_i$ is invertible because $\operatorname{rank}B_i=19=\operatorname{rank}\Pi_i$. Set
$$
\rho_i:=\Pi_i\circ\operatorname{res}_i:S_6\longrightarrow\mathbf Q^{19},
\qquad \rho:=\begin{pmatrix}\rho_0\\\rho_1\\\rho_2\\\rho_3\end{pmatrix}
:S_6\to\mathbf Q^{76},\qquad C:=\operatorname{diag}(C_0,\dots,C_3).
$$
By Lemma 4.4, $J_6\subseteq\ker\rho$, so $\rho$ induces the restriction map $R_6\to\mathbf Q^{76}$, and $r_V=\operatorname{rank}\rho$ on either domain.

**Corollary 4.5 (Factorisation).** $\widetilde M=\kappa\rho^TC\rho$ *as bilinear forms / matrices on $S_6$ ($\dim S_6=\binom{11}{5}=462$).*

*Proof.* Sum Lemma 4.3 over $i=0,\dots,3$: $\widetilde M(G,\beta)=\kappa\sum_i B_i(\operatorname{res}_iG,\operatorname{res}_i\beta)=\kappa\sum_i(\rho_iG)^TC_i(\rho_i\beta)=\kappa(\rho G)^TC(\rho\beta)$. ∎

**Corollary 4.6 ($\ker\rho\subseteq\ker\mu_\alpha$).** *On $R_6$, $\ker\rho\subseteq\ker\mu_\alpha$.*

*Proof.* If $\rho v=0$ then $\widetilde Mv=\kappa\rho^TC\rho v=0$; $\widetilde M$ on $R_6$ is $\mu_\alpha$ followed by the socle-pairing isomorphism (§4.1), so $\mu_\alpha v=0$. ∎

### 4.5 The rank law

**Lemma 4.7 (Kernel-pairing rank law, this case).** *Let $U=\kappa\rho^TC$ ($462\times76$), $V^T=\rho$, so $\widetilde M=UV^T$. Suppose $C$ invertible, $\kappa\ne0$, $\operatorname{rank}\rho=73$. Then $\operatorname{rank}U=73$, $\dim\ker V=\dim\ker\rho^T=3$, $\ker U=C^{-1}\ker\rho^T$, and*
$$
r_M=\operatorname{rank}\widetilde M
=73-3+\operatorname{rank}G=70+\operatorname{rank}G,
$$
*where $G$ is the Gram matrix of $C^{-1}$ restricted to $\ker\rho^T$ (in any basis). In particular $r_M=70$ iff $G=0$.*

*Proof.* $\operatorname{rank}U=\operatorname{rank}\rho^T=73$ since $\kappa C$ is invertible; $\dim\ker\rho^T=76-73=3$; $Un=0\iff C n\in\ker\rho^T\iff n\in C^{-1}\ker\rho^T$ (using $C$ symmetric only to write the Gram form below). Now $\operatorname{rank}\widetilde M=\operatorname{rank}\rho-\dim\ker(U|_{\operatorname{im}\rho})$. Let $K=\ker\rho^T=(\operatorname{im}\rho)^\perp$ (standard dot product). The radical of the Gram pairing $(n,n')\mapsto n^TC^{-1}n'$ on $K$ is $\{n\in K:C^{-1}n\perp K\}=\{n\in K:C^{-1}n\in\operatorname{im}\rho\}$, and $n\mapsto C^{-1}n$ injects it onto $\ker U\cap\operatorname{im}\rho=\ker(U|_{\operatorname{im}\rho})$. Hence $\dim\ker(U|_{\operatorname{im}\rho})=\dim\operatorname{rad}(G)=3-\operatorname{rank}G$, and $r_M=73-(3-\operatorname{rank}G)$. ∎

So the entire exact-gap question is reduced, with no approximation, to two finite exact statements: $\operatorname{rank}\rho=73$ and $G=0$.

### 4.6 The Bézoutian certificate for $G$

For each plane, let $\Delta_{jk}(z,z')$ be the divided differences
$$
\Delta_{jk}=\frac{G_{i,j}(z_0,\dots,z_{k-1},z'_k,\dots,z'_2)
-G_{i,j}(z_0,\dots,z_k,z'_{k+1},\dots,z'_2)}{z_k-z'_k},
$$
and let $Z_i$ be the degree-$(6,6)$ block (in the monomial bases of $\mathbf Q[z]_6$, $\dim28$) of the Bézoutian determinant $\det(\Delta_{jk})$: an explicit integer $28\times28$ matrix. The only property used is the identity
$$
B_iZ_iB_i=B_i\qquad(i=0,1,2,3), \tag{$\ast$}
$$
which holds exactly over $\mathbf Q$ (see §4.7); no appeal to the general Bézoutian inverse-pairing theorem is needed for the certificate, though $(\ast)$ is exactly that theorem's degree-$(6,6)$ shadow.

**Lemma 4.8 (Gram via Bézoutians).** *Assume $(\ast)$. For $n,n'\in\ker\rho^T$, writing $w_i=\Pi_i^Tn_i\in\operatorname{Ann}((G_i)_6)$ and $w_i'=\Pi_i^Tn_i'$,*
$$
n^TC^{-1}n'=\sum_{i=0}^3 w_i^TZ_iw_i'.
$$
*Moreover $n\mapsto(w_i)$ is an isomorphism $\ker\rho^T\simeq W$, where*
$$
W=\Bigl\{(w_i):w_i\in\operatorname{Ann}((G_i)_6),\
\sum_i\operatorname{res}_i^Tw_i=0\Bigr\}.
$$

*Proof.* $\Pi_i^T$ is injective with image $\operatorname{Ann}((G_i)_6)$ by construction, and $\sum_i\operatorname{res}_i^Tw_i=\rho^Tn$ since $\rho=\mathrm{stack}(\Pi_i\circ\operatorname{res}_i)$; this gives $W\simeq\ker\rho^T$. For the identity, fix a section $S_i$ of $\Pi_i$ and put $u=S_iC_i^{-1}n_i$, $u'=S_iC_i^{-1}n_i'$. Then $B_iu=\Pi_i^TC_i\Pi_iS_iC_i^{-1}n_i=\Pi_i^Tn_i=w_i$, similarly $B_iu'=w_i'$, and by $(\ast)$
$$
w_i^TZ_iw_i'=u^TB_iZ_iB_iu'=u^TB_iu'
=n_i^TC_i^{-1}\Pi_iS_iC_i^{-1}n_i'=n_i^TC_i^{-1}n_i',
$$
using $C_i$ symmetric. Summing over $i$ gives the claim. ∎

Hence $G=0$ iff $\sum_iw_i^TZ_iw_i'=0$ on a basis of $W$. $W$ is cut out by $36$ annihilator equations ($9$ per plane) and $462$ restriction equations: a $498\times112$ integer system ($112=4\cdot28$).

### 4.7 Exact certificates

The following hold exactly over $\mathbf Q$. They are the finite exact inputs to Theorem 4.1; each is recorded, with its verification, in the supplementary certificate (Supplementary File S1, §4.5 there; see also Supplementary File S5, §8).

1. **$\tau_i$ identification.** $\tau_i$ on $\mathbf Q[z]_{12}$ ($\dim91$) is characterised by $108$ equations $\tau_i(z^aG_{i,j})=0$ ($a$ degree $7$) plus the normalisation $\tau_i(\det\partial G_i/\partial z)=125$. The equation system has nullity exactly $1$, and the solution is the canonical residue of §4.3, not an arbitrary annihilator.
2. **$B_iZ_iB_i=B_i$ exactly**, all four planes, with $Z_i$ the explicit integer Bézoutian blocks of §4.6.
3. **$\dim W=3$, $\operatorname{rank}\rho=73$.** The $498\times112$ equation matrix has rank $109$, and three exact rational basis vectors satisfying all $498$ equations exactly give $\dim W\ge3$. Hence $\dim W=3$, $\dim\ker\rho^T=3$, $\operatorname{rank}\rho=76-3=73=r_V$ exactly.
4. **Gram $=0$ exactly.** $\sum_iw_i^TZ_iw_i'=0$ as a $3\times3$ matrix in exact rational arithmetic.
5. **$C$ invertible.** Theoretically from §4.4 (perfect $B_i$); computationally $\operatorname{rank}B_i=19$ exactly over $\mathbf Q$, $\operatorname{rank}C=76$.

**Theorem 4.1 (Rank law, $F_{\mathrm{smooth}}$ four-plane case).** *Under Lemma 3.1 (smoothness), and given the exact certificates of §4.7,*
$$
r_M=70,\qquad r_V=73,\qquad \text{gap}:=r_V-r_M=3
$$
*exactly over $\mathbf Q$.*

*Proof.* By Lemma 4.7 and certificates 3–4, $r_M=73-3+0=70$; $r_V=73$; gap $=3$, exactly over $\mathbf Q$. ∎

**Corollary 4.2 (Gap space dimension).** $\dim_{\mathbf Q}\ker\mu_\alpha/\ker\rho=3$ on $R_6$.

*Proof.* $J_6$ lies in both kernels on $S_6$ (§4.1, Lemma 4.4), so passing $S_6\to R_6$ subtracts $\dim J_6$ from both kernel dimensions; on $S_6$, $\dim\ker\widetilde M-\dim\ker\rho=(462-70)-(462-73)=3$ by rank–nullity and Theorem 4.1, and $\ker\rho\subseteq\ker\mu_\alpha$ by Corollary 4.6, so the quotient has dimension $3$. ∎

No Gröbner basis, global Jacobian quotient basis, $\alpha$ normal form, or $\mu_\alpha$ matrix is used anywhere in this route.

---

## 5. The second-order obstruction: exact Stage 2a

### 5.1 The obstruction map

Let $W$ be as in §2, $\dim_{\mathbf Q}W=3$ (Corollary 4.2). The second-order obstruction map $S_0:W\to Q=R_{18}/\operatorname{im}(\mu_\alpha)$, $\dim Q=356$, is the quadratic map given by Griffiths–Dwork division of $\alpha\cdot G^2$, reduced mod $J_{18}$, times the pole factor $1/2$. Its $356$ coordinate functions are quadratic forms on $W$; since $\dim\operatorname{Sym}^2(W^*)=6$, they span at most a $6$-dimensional space. $S_0(v)=0$ iff the first-order deformation along $v$ lifts to second order. The claim to be proved is that their common zero is $\{0\}$.

At the prime $p=2147483629$ (and independently at $p=2147483647$), the mod-$p$ obstruction has the following exact values: **0/6 lift** — every nonzero direction in the three-dimensional mod-$p$ gap space is obstructed at second order; the obstruction span has rank **6/6**; the common-zero locus is $\{0\}$; Stage 2b is vacuous. These are the mod-$p$ facts; the rest of this section lifts them to $\mathbf Q$.

### 5.2 The good prime

**Lemma 5.1 (Good prime, localised).** *The prime $p=2147483629$ is good for the Jacobian-ideal Gröbner basis in the localised sense: the mod-$p$ Gröbner basis is the reduction of an exact Gröbner basis with the same leading-term set and $p$-integral coefficients — localised $(\mathrm{GB\text{-}int})_{(p)}$, not global integrality. Hence division by the exact Gröbner basis commutes with reduction at $p$.*

The two inputs to this lemma are certified in the supplementary F3 record: (1) the stored mod-$p$ set is the reduced Gröbner basis of $J_p$ (2,128 polynomials); (2) the six partials form a regular sequence over $\mathbf Z_{(p)}$ ($\dim J_p=0$, $\operatorname{vdim}=15{,}625=5^6$, and the Hilbert function equals the complete-intersection Hilbert function in every degree $0$–$24$). Together they imply localised $(\mathrm{GB\text{-}int})_{(p)}$: the exact reduced Gröbner basis has the same leading terms and $p$-integral coefficients, reducing to the stored basis.

### 5.3 Exact gap directions and denominator control

**Lemma 5.2 (Exact $W$ basis).** *The vectors $v^*_0,v^*_1,v^*_2$ form an exact $\mathbf Q$-basis of $W$. Their denominators are coprime to $p$, and the change-of-basis determinant to the mod-$p$ gap basis is $1$ mod $p$.*

The membership $v^*_i\in\ker\mu_\alpha$ over $\mathbf Q$ is proved by the residue factorisation:
$$
\tau(\alpha G\beta)=\kappa\sum_i\operatorname{res}_i(\beta)^TB_i\operatorname{res}_i(G),
\qquad \kappa\ne0;
$$
the sum $\sum_i\operatorname{res}_i^TB_i\operatorname{res}_i(v^*_i)$ vanishes on all $462$ coordinates for all three seeds, so $\alpha v^*_i=0$ in $R_{18}$ by socle-pairing nondegeneracy, i.e. $v^*_i\in\ker\mu_\alpha$. Spanning follows since $\rho$ has rank $73$ mod $p$, the seed images in $W$ are independent, and $\dim W=3$ by the rank law. The denominator record is $\operatorname{den}(G)=359$ bits / $108$ digits, coprime to $p$; the change-of-basis determinant is $1$ mod $p$. See the supplementary certificate (Supplementary File S1), Item 4, F1.

**Lemma 5.3 (Denominator control).** *The exact $S_0$ values have denominators dividing $388{,}800\cdot\operatorname{den}(G)^2\cdot2$, and every factor of this bound is coprime to $p$, so the exact $S_0$ values are $p$-integral.*

Indeed, the exact $\alpha$ and $\mu_\alpha$ have denominators dividing $388{,}800=2^6\cdot3^5\cdot5^2$; the localised $(\mathrm{GB\text{-}int})_{(p)}$ of Lemma 5.1 suffices for $p$-integrality, since division by a monic Gröbner basis with $p$-integral coefficients introduces no $p$-denominator. The $S_0$ denominator bound is $388{,}800\cdot\operatorname{den}(G)^2\cdot2$ ($737$ bits / $222$ digits): the factor $2$ is the second-order coefficient, and $\operatorname{den}(G)$ is coprime to $p$ (Lemma 5.2). See the supplementary certificate (Supplementary File S1), Item 4, F2.

### 5.4 Rank comparison: the exact obstruction

**Lemma 5.4 (Rank comparison).** *Let $M$ be a rational matrix with $p$-integral entries. Then
$$
\operatorname{rank}(M\bmod p)\le\operatorname{rank}_{\mathbf Q}(M).
$$*

*Proof.* A minor vanishing over $\mathbf Q$ vanishes mod $p$. ∎

**Proposition 5.5 (Exact obstruction).** *The exact obstruction forms span $\operatorname{Sym}^2(W^*)$ over $\mathbf Q$; hence $S_0(v)\ne0$ for every nonzero $v\in W$, and no second-order lift exists along any nonzero gap direction.*

*Proof.* The mod-$p$ obstruction forms span $\operatorname{Sym}^2(W^*)$ (span rank $6/6$ at $p=2147483629$; also at $p=2147483647$), with an exhibited $6\times6$ minor of determinant $125{,}764{,}212\bmod p\ne0$ (supplementary certificate, Supplementary File S1, Item 4, F4). The exact forms are $p$-integral (Lemma 5.3) and reduce to the mod-$p$ forms (Lemma 5.1: division commutes with reduction at $p$), so by rank comparison (Lemma 5.4) their exact span rank is $\ge6$, hence exactly $6$, since $\dim\operatorname{Sym}^2(W^*)=6$. The common zero of all quadrics on $W$ is therefore $\{0\}$: $S_0(v)\ne0$ for every nonzero $v\in W$. ∎

This is the second half of Theorem T.

---

## 6. No formal lift; the Hodge conjecture is false

**Theorem 6.1 (Theorem T).** $\dim_{\mathbf Q}W=3$, and $S_0(v)\ne0$ for every nonzero $v\in W$. Hence no second-order lift exists along any nonzero gap direction; hence no formal lift exists; hence the variational Hodge conjecture fails for $\alpha$; hence the Hodge conjecture is false.

*Proof.* $\dim_{\mathbf Q}W=3$ is Corollary 4.2 (Theorem 4.1). $S_0(v)\ne0$ for every nonzero $v\in W$ is Proposition 5.5. So no second-order lift exists along any nonzero gap direction; a formal lift would truncate to a second-order lift, so no formal lift exists. The Hodge conjecture implies the variational Hodge conjecture: a Hodge class that is algebraic deforms with its variety, so an algebraic class on the total space of a family restricts to a Hodge class on every fibre; see [BEK, Appendix A, Conjecture A.1 and Proposition A.2] for the variational Hodge conjecture and its equivalence with the infinitesimal form (Conjecture 1.4), and the supplementary certificate, §6 (L5), for the checked derivation (including Deligne, \textit{Théorie de Hodge II}, §4.1, \textit{partie fixe}). Hence the failure of variational Hodge for $\alpha$ implies the Hodge conjecture is false. ∎

**Main Theorem.** The Hodge conjecture is false.

*Proof.* Theorem 6.1. ∎

---

## References

- [K] E. Kunz, *Residues and Duality for Projective Algebraic Varieties*, University Lecture Series 47, American Mathematical Society, 2008 (with the assistance of and contributions by D. A. Cox and A. Dickenstein).
- [SS] G. Scheja and U. Storch, *Über Spurfunktionen bei vollständigen Durchschnitten*, J. Reine Angew. Math. 278/279 (1975), 174–190.
- [EU] D. Eisenbud and B. Ulrich, *Duality and socle generators for residual intersections*, J. Reine Angew. Math. 756 (2019), 183–226 (Appendix A).
- [BEK] S. Bloch, H. Esnault, M. Kerz, *Deformation of algebraic cycle classes in characteristic zero*, Algebraic Geometry 1(3) (2014), 290–310; arXiv:1310.1773. Cited: Appendix A, Conjecture A.1 (variational Hodge conjecture) and Proposition A.2 (equivalence with the infinitesimal Hodge conjecture, Conjecture 1.4); Theorem 1.2, with (iii) $\Rightarrow$ (ii) $\Rightarrow$ (i) proved directly without the Chow–Künneth hypothesis. The implication HC $\Rightarrow$ VHC is standard; see BEK Appendix A and Deligne, *Théorie de Hodge II*, Publ. Math. IHÉS 40 (1971), §4.1 (*partie fixe*), as checked in the supplementary certificate, §6 (L5).

## Supplementary records

The exact identities and verifications underlying this paper are recorded in the supplementary material, cited in the text as follows. Supplementary File S1 is the certificate (smoothness, the rank law and its exact certificates, the good-prime section, the HC⇒VHC derivation, and the F1–F4 audit summary). Supplementary File S3 is the F3 certification record. Supplementary File S4 is the explicit sextic $F$ (137 terms, integer coefficients) and the plane data, in machine-readable and plain-text form. Supplementary File S5 is the rank-law proof in full.

