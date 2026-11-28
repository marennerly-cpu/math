# Element Distinctness Against Exact-Gap Circuits with Arbitrary Integer Multipliers — Page 3 of 3

[Page 1](PAPER.md) (front matter, Sections 1–4) · [Page 2](PAPER-2.md) (Sections 5–6) · **Page 3 (Sections 7–10, appendices, references)**

---

## 7. Varying tables: the bond-dimension-2 expansion and a local barrier

Theorem 6.5 needs the entries in a fixed finite alphabet. A general network over $`\mathbb{Q}`$ has entries that vary from vertex to vertex. If their bit length is small, we can rewrite each vertex, once, as a small gadget over the fixed alphabet $`\{0,1,-1,2\}`$, collecting all denominators into one global scalar, and then apply Theorem 6.5.

### 7.1 Small bit length

> **Corollary 7.1 (conditional on H2–H5, H5$`'`$ and $`P_{\mathrm{spec}}(\mathbb{Q})`$).** Let $`\theta\in(0,a/2)`$ and $`w_0=w_0(\{0,1,-1,2\},\theta)`$ from Theorem 6.5. For every $`w\ge w_0`$, $`1\le t\le2^w`$ and real $`\beta\ge0`$, every network $`\mathcal N`$ over $`\mathbb{Q}`$ (free loops and bare wires allowed) realizing $`D_w^{\otimes t}`$ whose entries all have entry bit length at most $`\beta`$ satisfies
> ```math
> \mathrm{vol}(\mathcal N)>\frac{t\,n_w\,w^\theta}{201(1+\beta)} .
> ```
> In particular, if $`\beta=\beta(w)=o(w^\theta)`$ for some $`\theta<a/2`$, then $`\mathrm{vol}(\mathcal N)=\omega(t\,n_w)`$.

*Proof.* Suppose $`V=\mathrm{vol}(\mathcal N)\le t\,n_ww^\theta/(201(1+\beta))`$.

*Clear denominators vertex by vertex.* Write each entry as $`T_v(\omega)=a_{v,\omega}/q_{v,\omega}`$ in lowest terms, with $`\max(|a_{v,\omega}|,q_{v,\omega})\le2^\beta`$. Let $`D_v=\mathrm{lcm}_\omega q_{v,\omega}`$ and $`\widetilde T_v=D_vT_v`$, an integer table, and let $`K=\prod_vD_v`$. Each $`D_v`$ belongs to one vertex, so $`\mathrm{val}(\mathcal N)=K^{-1}\mathrm{val}(\mathcal N^{\mathrm{int}})`$, where $`\mathcal N^{\mathrm{int}}`$ has tables $`\widetilde T_v`$. Since $`D_v/q_{v,\omega}`$ divides the product of the other at most $`7`$ denominators of vertex $`v`$,
```math
|\widetilde T_v(\omega)|=|a_{v,\omega}|\frac{D_v}{q_{v,\omega}}\le2^{\beta}\cdot2^{7\beta}=2^{8\beta}.
```
Put $`B=\lfloor8\beta\rfloor+1`$. Then every $`|\widetilde T_v(\omega)|`$ is an integer at most $`2^B-1`$.

*Replace each vertex by a gadget over $`\{0,1,-1,2\}`$.* If $`B=1`$ all entries are in $`\{0,\pm1\}`$ and the vertex is kept. If $`B\ge2`$, write each entry in sign–magnitude form, $`\widetilde T_v(\omega)=(-1)^{s(\omega)}\sum_{k=0}^{B-1}\delta_k(\omega)2^{B-1-k}`$, and use the matrix-product identity
```math
(1,\ \delta_0)\left(\prod_{k=1}^{B-2}\begin{pmatrix}1&\delta_k\\0&2\end{pmatrix}\right)\begin{pmatrix}\delta_{B-1}\\2\end{pmatrix}=\sum_{k=0}^{B-1}\delta_k2^{B-1-k},
```
which follows from $`(1,S)\begin{pmatrix}1&\delta\\0&2\end{pmatrix}=(1,2S+\delta)`$. Realize it as a chain of $`B`$ sites joined by $`B-1`$ bond wires: a left site $`L(\delta_0,s,b_1)=(-1)^s\big(\mathbb{1}[b_1=0]+\delta_0\mathbb{1}[b_1=1]\big)`$ with entries in $`\{0,\pm1\}`$ (putting the sign at the left end avoids the entry $`-2`$), middle sites $`M(\delta,b,b')=\begin{pmatrix}1&\delta\\0&2\end{pmatrix}_{b,b'}`$, and a right site $`R(\delta,b)=\delta\,\mathbb{1}[b=0]+2\,\mathbb{1}[b=1]`$. The bits $`s,\delta_0,\dots,\delta_{B-1}`$ are Boolean functions of the vertex's $`d_v\le3`$ inputs. For $`d_v=0`$ they are constants, hardwired into the site tables. For $`d_v=1`$, fan the input out to the $`B`$ sites by $`B-1`$ equality tables and absorb the digit functions (and, at the left site, the sign) into the site tables, whose entries stay in $`\{0,\pm1,2\}`$. For $`d_v\in\{2,3\}`$, compute the bits with $`\{0,1\}`$ relation tables fed by equality fan-out trees. For $`d_v=3`$, use $`g(\omega_1,\omega_2,\omega_3)=\varphi(\omega_1,\omega_2)\oplus\big(\omega_3\wedge\psi(\omega_1,\omega_2)\big)`$ with $`\varphi=g(\cdot,\cdot,0)`$ and $`\psi=g(\cdot,\cdot,0)\oplus g(\cdot,\cdot,1)`$, which needs four ternary relation tables per output bit. Counting vertices plus internal wires of the gadget:

| arity $`d_v`$ | vertices | internal wires | total |
|---|---|---|---|
| $`0`$ | $`B`$ | $`B-1`$ | $`2B-1`$ |
| $`1`$ | $`2B-1`$ | $`3B-3`$ | $`5B-4`$ |
| $`2`$ | $`4B+1`$ | $`6B`$ | $`10B+1`$ |
| $`3`$ | $`10B+6`$ | $`15B+7`$ | $`25B+13`$ |

(For $`d_v=3`$: $`4B+2`$ equality tables fan out $`\omega_1,\omega_2`$ to $`2(B+1)`$ copies each, $`B`$ more fan out $`\omega_3`$, $`4(B+1)`$ relation tables compute the $`B+1`$ bits, and $`B`$ sites form the chain; port conservation $`2(15B+7)+3=3(10B+6)-1`$ checks, the one missing slot being the right site's arity $`2`$.) The gadget's $`d_v`$ inputs attach to the original port slots, so all original wires, free loops and bare wires are unchanged, and by acyclicity every fan-out and relation wire is forced to its Boolean value. The $`B-1`$ bond wires are summed, which evaluates the matrix product above, so the gadget contracts to $`\widetilde T_v`$.

*Apply Theorem 6.5.* The new network $`\widetilde{\mathcal N}`$ is over $`S=\{0,1,-1,2\}`$ and $`K^{-1}\mathrm{val}(\widetilde{\mathcal N})=D_w^{\otimes t}`$, with
```math
\mathrm{vol}(\widetilde{\mathcal N})\le(25B+13)\,v+(V-v)\le(25B+13)V\le(200\beta+38)V\le200(1+\beta)V\le\tfrac{200}{201}\,t\,n_ww^\theta .
```
Even counting $`K^{-1}`$ as a $`0`$-ary vertex, the volume is at most $`\frac{200}{201}t\,n_ww^\theta+1<t\,n_ww^\theta`$, since $`t\,n_ww^\theta\ge n_5=320`$. This contradicts Theorem 6.5 with $`K_w=K`$. $`\square`$

**What the corollary does and does not cover.** The bound needs both numerators and denominators bounded. For a given $`\theta`$ it is superlinear only when $`\beta=o(w^\theta)`$; once $`\beta\ge\frac2{201}w^\theta-1`$ it falls below the trivial bound $`\mathrm{vol}\ge e_{\mathrm{att}}+b_{\mathrm{bare}}\ge\frac12t\,n_w`$. So the corollary covers bit lengths $`w^{c}`$ with $`c<a/2`$ and says nothing for $`c\ge a/2`$. That is a limit of *this corollary*, not a proven limit of the descent method (Remark 6.6), and Section 9 records a separate route for one case with unbounded numerators. Whether networks over $`\mathbb{Q}`$ with entries of bit length $`\mathrm{poly}(w)`$ can realize $`D_w^{\otimes t}`$ in linear volume on the ports branch is open.

**Remark 7.2 (pairing with Branch A).** Without ports (Lemma 3.1), $`\mathrm{vol}(D_w^{\otimes t})\ge\frac{c_1}3t\,n_w\sqrt w`$ over $`\mathbb{Q}`$ for all $`t\ge1`$ and with *no* restriction on the entries. Combining with Corollary 7.1 via Fact 3.0: under H1–H6 there is $`\sigma_*\in\{1/2,\ a/4\}`$ such that, for $`1\le t\le2^w`$ and $`\beta(w)=o(w^{\sigma_*})`$, every network over $`\mathbb{Q}`$ realizing $`D_w^{\otimes t}`$ with entries of bit length at most $`\beta(w)`$ has volume $`\Omega\big(t\,n_ww^{\sigma_*}/(1+\beta(w))\big)=\omega(t\,n_w)`$.

### 7.2 Why a local recompilation cannot go further

One might hope to handle larger $`\beta`$ by a cleverer local gadget that replaces each high-height table by a small network over a fixed alphabet. The next proposition shows that, for a table whose nonzero entries differ in ratio by $`2^\beta`$, every such gadget needs $`\Omega(\beta)`$ vertices, even up to an arbitrary overall scalar. So for such tables the corollary's $`1/(1+\beta)`$ loss is the best an entry-by-entry method can do. (Large bit length alone does not force large gadgets: a table whose entries share one huge common factor has bit length large but entry ratio small.)

> **Proposition 7.3 (local barrier; unconditional).** Let $`S\subset\mathbb{Q}`$ be finite with at least one nonzero element. Let $`m_S`$ be the lcm of the reduced denominators of the nonzero elements of $`S`$, $`g_S=\gcd\{|m_Ss|:s\in S\setminus\{0\}\}`$, $`c_S=m_S/g_S`$, and $`\widetilde M_S=\max_{s\in S}|m_Ss|/g_S`$, so that $`c_S\cdot S\subseteq\mathbb{Z}\cap[-\widetilde M_S,\widetilde M_S]`$. Let $`T:\{0,1\}^d\to\mathbb{C}`$ have two inputs $`x,y`$ with $`T(x),T(y)\ne0`$ and $`|T(y)|/|T(x)|\ge2^\beta`$, $`\beta>0`$. Then every network $`\mathcal G`$ over $`S`$ realizing $`\lambda T`$, for any $`\lambda\in\mathbb{C}^\times`$, has
> ```math
> v(\mathcal G)>\frac{\beta}{\frac32+\log\widetilde M_S},\qquad\mathrm{vol}(\mathcal G)\ge\frac{\beta}{\max\big(\frac{3+2\log\widetilde M_S}5,\ \log\widetilde M_S\big)} .
> ```

*Proof.* Split $`\mathcal G`$ into the part $`\mathcal G_{\mathrm{c}}`$ consisting of the components that meet an attached exterior bit ($`v_{\mathrm c}`$ vertices, $`w_{\mathrm c}`$ internal wires), the bare wires, and the closed remainder (including free loops). The closed remainder contributes a constant factor, which is nonzero because $`\lambda T(x)\ne0`$, and the bare-wire indicators equal $`1`$ at $`x`$ and at $`y`$. So $`|\mathrm{val}(\mathcal G_{\mathrm c})(y)|/|\mathrm{val}(\mathcal G_{\mathrm c})(x)|=|T(y)|/|T(x)|\ge2^\beta>1`$. Let $`I(u)=c_S^{v_{\mathrm c}}\mathrm{val}(\mathcal G_{\mathrm c})(u)`$, an integer. As $`I(x)\ne0`$, $`|I(x)|\ge1`$, while $`|I(y)|\le2^{w_{\mathrm c}}\widetilde M_S^{v_{\mathrm c}}`$. Hence $`\beta\le w_{\mathrm c}+v_{\mathrm c}\log\widetilde M_S`$. Port conservation in $`\mathcal G_{\mathrm c}`$ gives $`w_{\mathrm c}\le\frac32v_{\mathrm c}-\frac12e_{\mathrm{att}}`$ with $`e_{\mathrm{att}}\ge1`$, which gives the vertex bound. For the volume bound, put $`U=v_{\mathrm c}+w_{\mathrm c}\le\mathrm{vol}(\mathcal G)`$; then $`\frac25U\le v_{\mathrm c}\le U`$ and $`\beta\le U+(\log\widetilde M_S-1)v_{\mathrm c}`$, and maximizing the right side over that interval gives the stated denominator. $`\square`$

The order of magnitude is attained. Over $`\{0,1,2\}`$, for each $`k\ge1`$ the following proper network on one exterior bit $`x`$ has $`2k`$ vertices and realizes $`T_k(0)=1`$, $`T_k(1)=8^k`$: a path $`A_1,\dots,A_k`$ with $`u_0=x`$, where for $`j<k`$ the ternary table $`A_j(u_{j-1},u_j,v_j)`$ equals $`\mathbb{1}[u_j=v_j=0]`$ when $`u_{j-1}=0`$ and $`2\cdot\mathbb{1}[u_j=v_j=1]`$ when $`u_{j-1}=1`$, and the last table is binary, $`A_k(u_{k-1},v_k)=2^{u_{k-1}}\,\mathbb{1}[v_k=u_{k-1}]`$; and for each $`j`$ a ternary $`B_j(v_j,z,z')`$ whose last two slots are joined by a self-loop, with $`B_j(0,z,z')=\mathbb{1}[z=z'=0]`$ and $`B_j(1,\cdot,\cdot)=2`$. At $`x=1`$ each pair $`(A_j,B_j)`$ contributes $`2\cdot(2+2)=8`$; at $`x=0`$ each contributes $`1`$. So $`\beta=3k`$ is achieved with $`\frac23\beta`$ vertices, within a factor $`5/3`$ of the bound $`\frac25\beta`$ for $`\widetilde M_S=2`$.

Proposition 7.3 rules out only *local* replacements, each table by its own gadget, for worst-case tables. Global, amortized or instance-specific recompilations, which may reuse structure across vertices, are not addressed.
## 8. The main theorem

### 8.1 From a circuit for $`\mathsf{COL}_n`$ to a network for $`D_w`$

> **Lemma 8.1 (padding bridge; unconditional).** Let $`n\ge4`$, $`w=w(n)`$, and $`f\in\{\mathsf{COL}_n,\mathrm{ED}_n\}`$. If $`(V,K)`$ is an $`s`$-gate exact-gap circuit computing $`f`$, there are a nonzero integer $`K''\mid K`$ with $`|K''|\le2^{s+1}`$ and a proper network $`\widetilde{\mathcal N}_w`$ over $`\{0,1,-1\}`$ such that $`(K'')^{-1}\mathrm{val}(\widetilde{\mathcal N}_w)=D_w`$ and, counting the scalar $`1/K''`$ as one $`0`$-ary vertex,
> ```math
> \mathrm{vol}(\widetilde{\mathcal N}_w)+1\le10\,(s+n_w).
> ```

*Proof.* Replace every padding input by the constant $`0`$; this costs no gates and gives an $`s`$-gate exact-gap circuit on $`n_w`$ bits, with the same $`K`$, computing $`D_w`$ (if $`f=\mathrm{ED}_n`$) or $`1-D_w`$ (if $`f=\mathsf{COL}_n`$). Both are non-constant. Prune it (Lemma 4.1) to multiplier $`K'\mid K`$ with $`|K'|\le2^{s+1}`$, $`s'\le s`$ gates and $`r'\le s+1`$ witnesses. If $`f=\mathrm{ED}_n`$ this is a circuit for $`D_w`$ with $`s''=s'\le s`$ gates; if $`f=\mathsf{COL}_n`$, Lemma 4.4 gives a circuit for $`D_w`$ with the same multiplier $`K'`$ and $`s''\le2s+5`$ gates. Theorem 4.2, applied to that circuit, gives $`K''\mid K'`$ (hence $`|K''|\le|K'|\le2^{s+1}`$; the bound comes from divisibility, not from the size of the second circuit) and a proper network over $`\{0,1,-1\}`$ realizing $`K''D_w`$, with volume at most $`5s''+\lceil4n_w/3\rceil+5`$; adding the scalar vertex gives at most $`10s+\lceil4n_w/3\rceil+31\le10(s+n_w)`$, using $`n_w\ge4`$. $`\square`$

### 8.2 The theorem

> **Theorem 8.2.** There are constants $`\sigma_*\in(0,1/2]`$ and $`c_*>0`$ such that:
> 1. *(unconditional)* $`\mathsf{COL}\in\mathsf{NSIZE}[O(n)]`$; indeed $`\mathsf{NSIZE}(\mathsf{COL}_n)\le6n`$.
> 2. *(conditional on H1–H6)* For all sufficiently large $`n`$, $`\mathsf{GSIZE}(\mathsf{COL}_n)>c_*\,n(\log n)^{\sigma_*}`$ and $`\mathsf{GSIZE}(\mathrm{ED}_n)>c_*\,n(\log n)^{\sigma_*}`$.
> 3. *(conditional on H1–H6)* $`\mathsf{NSIZE}[O(n)]\not\subseteq\mathsf{GSIZE}[o(n(\log n)^{\sigma_*})]`$, and in particular $`\mathsf{NSIZE}[O(n)]\not\subseteq\mathsf{GSIZE}[O(n)]`$.
>
> If $`\mathbb{Q}`$ has no ports ($`\neg P_{\mathrm{Had}}(\mathbb{Q})`$) one can take $`\sigma_*=1/2`$; if it has ports ($`P_{\mathrm{spec}}(\mathbb{Q})`$), $`\sigma_*=a/4<0.005`$. Branch A uses only H1 and H6; Branch B uses H1–H5 and H5$`'`$.

*Proof of (1).* For $`n<4`$, $`\mathsf{COL}_n\equiv1`$. For $`n\ge4`$ we use the two-address verifier of [CRUZ], with an explicit gate count. The witness is two indices $`i,j\in\{0,1\}^w`$. For each of the $`2w`$ bit positions, two trees of $`2^w-1`$ multiplexers ($`3`$ gates each, $`\mathrm{mux}(c,u,v)=u\oplus(c\wedge(u\oplus v))`$) select that bit of word $`i`$ and of word $`j`$: $`12w(2^w-1)=6n_w-12w`$ gates. A ripple comparator checks $`i<j`$ in at most $`4w`$ gates, an equality test of the two words takes $`4w-1`$ gates, and one more gate takes the conjunction. The total is less than $`6n_w\le6n`$, the padding bits are ignored, and the verifier accepts iff some ordered pair $`i<j`$ of positions holds equal words.

*Padding inequalities.* For $`n\ge16`$ (so $`w=w(n)\ge2`$), maximality of $`w`$ gives $`n<n_{w+1}=2\frac{w+1}w\,n_w\le3n_w`$, so $`n_w>n/3`$. Since $`w+1<2^{3w-2}`$ for $`w\ge2`$, $`n<n_{w+1}<2^{4w}`$, so $`\log n<4w`$.

*Proof of (2), Branch A ($`\neg P_{\mathrm{Had}}(\mathbb{Q})`$).* Take $`c_1,w_1`$ from Lemma 3.1 and $`n`$ so large that $`w\ge\max(w_1,2,(20/c_1)^2)`$. Given an $`s`$-gate exact-gap circuit for $`f\in\{\mathsf{COL}_n,\mathrm{ED}_n\}`$, Lemma 8.1 gives a proper network for $`D_w`$ (the scalar vertex included) of volume at most $`10(s+n_w)`$. By Lemma 3.1 this is at least $`c_1n_w\sqrt w`$, so $`10s\ge c_1n_w\sqrt w-10n_w\ge\frac{c_1}2n_w\sqrt w`$, and
```math
s\ge\frac{c_1}{20}n_w\sqrt w>\frac{c_1}{120}\,n\sqrt{\log n}.
```
Take $`\sigma_*=1/2`$ and $`c_*=c_1/120`$.

*Proof of (2), Branch B ($`P_{\mathrm{spec}}(\mathbb{Q})`$).* Let $`\sigma=a/4`$ (any fixed exponent in $`(0,a/2)`$ would do; Remark 6.6), $`\sigma_*=\sigma`$, $`c_*=1/(60\cdot4^{\sigma})`$, and take $`n`$ so large that $`w\ge\max\big(w_0(\{0,1,-1\},\sigma),\,20^{1/\sigma}\big)`$. Suppose $`f`$ has an exact-gap circuit with $`s\le c_*n(\log n)^{\sigma}`$ gates. Lemma 8.1 gives $`K''`$ and $`\widetilde{\mathcal N}_w`$ over $`\{0,1,-1\}`$ with $`(K'')^{-1}\mathrm{val}(\widetilde{\mathcal N}_w)=D_w`$ and, using $`n<3n_w`$ and $`\log n<4w`$,
```math
\mathrm{vol}(\widetilde{\mathcal N}_w)+1\le10(s+n_w)\le10\cdot\frac{3n_w(4w)^\sigma}{60\cdot4^\sigma}+10n_w=\tfrac12n_ww^\sigma+10n_w\le n_ww^\sigma,
```
because $`w^\sigma\ge20`$. This contradicts Theorem 6.5 with $`t=1`$, $`S=\{0,1,-1\}`$ and $`K_w=K''`$ (no height bound on $`K''`$ is needed).

*Proof of (3).* By Fact 3.0 one of the two branches holds. In either, with that branch's $`\sigma_*`$ and $`c_*`$, $`\mathsf{GSIZE}(\mathsf{COL}_n)>c_*n(\log n)^{\sigma_*}`$ for all large $`n`$, so $`\mathsf{COL}\notin\mathsf{GSIZE}[c_*n(\log n)^{\sigma_*}]\supseteq\mathsf{GSIZE}[o(n(\log n)^{\sigma_*})]\supseteq\mathsf{GSIZE}[O(n)]`$. Together with (1), this proves (3). $`\square`$

**Remark 8.3 (what the theorem implies about Boolean circuits, and what was already known).** Since $`\mathsf{GSIZE}\le\mathsf{SIZE}`$, Theorem 8.2(2) implies $`\mathsf{SIZE}(\mathsf{COL}_n)=\Omega(n(\log n)^{\sigma_*})`$: a superlinear Boolean-circuit lower bound for an explicit function in $`\mathsf{P}`$, which would resolve a long-standing open problem. That consequence is **not** due to this paper. [CRUZ] (`thm:main`) already derives, *assuming [MM]'s `thm:many`*, that every fan-in-two circuit for $`\mathrm{ED}_n`$ has more than $`c\,n(\log n)^{\sigma}`$ gates; and (`thm:strict-verification`, assuming `thm:many` over $`\mathbb{F}_2`$) that $`\mathsf{USIZE}[O(n)]\subsetneq\mathsf{NSIZE}[O(n)]`$, witnessed by Collision. The point of Theorem 8.2 is the class $`\mathsf{GSIZE}`$ with an unrestricted multiplier, where the direct reduction of the converted network modulo a fixed prime gives nothing (Section 1.2). The Boolean consequence is best read as a measure of how much the imported statements claim: they are strong enough to settle an old question, which is a reason to scrutinize them, not evidence for them.
## 9. Scope, limits and open cases

### 9.1 Which networks are covered

The table below summarizes, for networks over $`\mathbb{Q}`$ realizing $`D_w^{\otimes t}`$ ($`1\le t\le2^w`$), what is proved here, what follows from other results, and what is open. "Ports" means $`P_{\mathrm{spec}}(\mathbb{Q})`$ and "no ports" means $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$. Every result in the last two columns is conditional on the imports it names, except Proposition 7.3, which is unconditional.

| Entries of the network | Ports branch | No-ports branch |
|---|---|---|
| All entries $`p`$-integral for one fixed prime $`p`$, no global scalar (e.g. entries in $`\{0,\pm1\}`$, or reduced denominators at most a fixed $`B`$ with $`p>B`$, numerators unrestricted) | Reduce modulo $`p`$ and apply [MM] `thm:many` over $`\mathbb{F}_p`$ after Fact 2.3: $`\mathrm{vol}>\frac13t\,n_ww^{\sigma_{\mathbb{F}_p}}`$ (compare [CRUZ], which builds such networks directly over $`\mathbb{F}_2`$ or $`\mathbb{F}_p`$ from circuits, and reduces a ring of entries to a finite field for exact quantum circuits). For $`\{0,\pm1\}`$ entries, also Theorem 6.5 | Lemma 3.1 (H6) |
| In a fixed finite $`S\subset\mathbb{Q}`$ (enlarged to contain $`\{0,\pm1\}`$ if necessary), times an arbitrary scalar $`K_w^{-1}`$, $`K_w\in\mathbb{Q}^\times`$ (this is the case of unrestricted $`\mathsf{GSIZE}`$, where $`K_w`$ may be divisible by every small prime) | **Theorem 6.5** (H2–H5, H5$`'`$) | Lemma 3.1 (H6) |
| Entry bit length $`\beta=o(w^{\theta})`$ for some $`\theta<a/2`$, varying from vertex to vertex, with no other restriction | **Corollary 7.1** (H2–H5, H5$`'`$) | Lemma 3.1 (H6) |
| Entry bit length not $`o(w^{\theta})`$ for any $`\theta<a/2`$ (e.g. $`w^{a/2}/\log w`$, or $`\mathrm{poly}(w)`$), with no fixed prime as in the first row and no reduction to a fixed alphabet up to a scalar with small enough overhead | **Not covered** by the results here in general. Corollary 7.1 gives only a trivial bound; by Proposition 7.3, an entry-by-entry recompilation must spend $`\Omega(\beta)`$ vertices on each table whose entries differ in ratio by $`2^\beta`$ | Lemma 3.1 (H6) |

The first row's bounded-denominator case was listed as open in [COMP] (its Table III.1, row 5b, and §III.3); it follows from `thm:many` by reducing modulo a prime larger than every denominator, irrespective of numerators. That argument does not extend to networks with an additional global scalar $`K_w^{-1}`$ when $`p\mid K_w`$, which is the situation of unrestricted $`\mathsf{GSIZE}`$.

For the batch tensors $`(U_\ell^*)^{\otimes j}`$ of Theorem 5.2 (rather than for $`D_w`$), networks for which every prime below $`2^{W-1}`$ divides $`m_{\mathrm{comp}}`$ or a denominator of the network are not covered by Theorem 5.2 (Remark B.2); whether such networks can be cheap is not known.

**Fixed complex alphabets.** Exact networks over a fixed finite set $`D\subset\mathbb{C}`$ already reduce to a finite field: the entries generate a finitely generated ring $`\mathbb{Z}[D]`$, a maximal ideal of it has a finite residue field, and reducing gives a network over that field, to which `thm:many` applies ([MM] uses this specialization in `mm/obstruction.tex`, and [CRUZ] uses it for exact quantum circuits over fixed gate sets). Separately, Part I of [COMP] (Theorems I.4.1 and I.4.5) claims, unconditionally, a linear-size compilation of such networks, and of fixed-gate-set exact quantum circuits with acceptance defined by the unnormalized squared weight, into exact-gap circuits with a power multiplier; composed with Theorem 8.2, that would give superlinear lower bounds against such networks and circuits for the single-list functions $`\mathrm{ED}_n`$ and $`\mathsf{COL}_n`$ under H1–H6 (not the $`t`$-list batch bound that `thm:many` gives). We have not re-proved those compilation theorems here and do not rely on them.


### 9.2 What is specific to distinctness

The only step that uses $`D_w`$ itself is Lemma 6.3, the cheap reduction from $`\mathrm{Tag}(h,h)^{\otimes t}`$ to two copies of a network for $`D_w^{\otimes t}`$. Everything else — `lem:uniform-demand`, the descent, the compressor, the clocks, Theorem 5.2 — is generic: `lem:uniform-demand` concerns any topology that routes a permutation, and the descent and batch arguments concern $`U_\ell^*`$. Consequently the network lower bound transfers to any family $`f_w`$ on $`\Theta(Nh)`$ input bits admitting a reduction like Lemma 6.3: two multiplicative copies plus $`O(tNh)`$ auxiliary volume, with auxiliary tables from a fixed finite alphabet (so that the clean-network invariant of Theorem 6.5 is kept). A circuit-class separation for such an $`f_w`$ would also need a padding bridge like Lemma 8.1 and its own linear-size verifier. A function with linear-size networks, such as parity, cannot admit such a reduction if H1–H6 hold; that is a consequence of the imports, not something we prove independently.

### 9.3 The constants are enormous

All thresholds are astronomically large, so every result here is asymptotic only.

* The descent exponent $`a`$ of [GEOM] is below $`0.02`$, so $`\sigma=a/4<0.005`$. Branch B of Theorem 8.2 needs $`w^{\sigma}\ge20`$, i.e. $`w\ge20^{1/\sigma}>20^{200}`$.
* Corollary 7.1 beats the trivial bound $`\frac12t\,n_w`$ only when $`w^\theta>100.5(1+\beta)`$; since $`\theta<a/2<0.01`$, even for $`\beta=0`$ this needs $`w>100.5^{100}\approx10^{200}`$ (and $`w>10^{400}`$ at $`\theta=a/4`$).
* The polynomial-size network for $`U_\ell^*`$ must have $`\mathrm{size}_{\mathrm{inc}}\ge\ell^{99}`$ (apply Proposition A.3 with $`\beta_L=0`$), so $`A_0\ge99`$, hence $`A\ge295`$ and the number of descent rounds is $`L>2A/a>29{,}500`$.

### 9.4 Other limits

* **Route 1 is blocked only for a defined class of evaluators.** Appendix A shows that natural integer evaluators (scaling by the product of denominators, or branching on integer entry products) cannot fit in the RAM's time budget when heavy entries are dense. This explains the design of Theorem 5.2 but is not used by any proof, and it does not rule out other integer evaluators.
* **Fixed number fields.** Theorem 5.2 extends to networks over a fixed number field (Remark B.1). We do not extend Theorem 6.5 or Corollary 7.1 to algebraic entries; networks over $`\overline{\mathbb{Q}}`$ or $`\mathbb{C}`$ whose entries generate fields of growing degree are open on the ports branch.
* **Formalization.** None of Sections 5–8 is formalized.
## 10. Dependency ledger and verification status

"Checked" below means that a reader re-derived the step from the source text. The readers so far are: [CRUZ] (whose note says which parts of [MM], [CIRC] and [GEOM] it checked), and two AI referee passes on the companion manuscript [COMP], by OpenAI GPT-6.2 Astra and Anthropic Claude Fable 5.2, each working from the staged source files. None of this is peer review. Section 10.2 records the review of this paper itself.

### 10.1 Imported results

| Imported result | Source (file, label) | Used in | What has been checked | Not checked to referee standard |
|---|---|---|---|---|
| Ports; curvature theorem | [GEOM] `geom/port-graphs.tex` `def:ports`; `geom/curvature.tex` `thm:geometry`, `lem:catzero`, `thm:crossing`; `geom/crossing-appendix.tex` | Fact 3.0 (both branches); H2 (via `lem:motif`) | Integral crossing factorization; tangent-sector midpoint argument; `lem:norm` | [CRUZ] reports `thm:geometry` as only spot-checked; the coefficientwise limit of the Wick expansions in `crossing-appendix.tex` |
| Price calculus | [GEOM] `geom/prices.tex` (`lem:spectral-comparison`, `sec:limits`, `thm:extension`, `prop:joint-convexity`, `cor:spectral-geodesic`) | H1 (via `thm:geometry`), H2, H6 (via `mm/background.tex`) | — | `thm:extension`, `prop:joint-convexity` |
| Compressor | [GEOM] `geom/compressor.tex` `thm:compressor`, `lem:motif`, `lem:descriptors`; `geom/compressor-appendix.tex` `lem:compressor-slots`; [CIRC] `circ/compress.tex` | H2, H3, H5 | `lem:motif` coefficients; the energy recursion; slot-packing multiplicities as used in H5 | the counting in `lem:compressor-slots`; `thm:compressor` beyond its energy recursion |
| Clock gap | [CIRC] `circ/gap.tex` `thm:gap` | H3, Theorem 5.2 | processor count in (1); cost equation in (2); no dependence on the field size or on $`p`$ | the routing layout in the proof of (2) |
| Batch argument | [CIRC] `circ/batch.tex` | template for Theorem 5.2, which is proved here | diagonal identity | a line-by-line audit of clocks and budgets, which [CRUZ] recommends |
| Signed counting tensor | [CIRC] `circ/model.tex` `sec:model` | H4 | statement and verifier | the polynomial size of the uniform verifier is asserted, not constructed in detail |
| Descent | [GEOM] `geom/exact.tex` `prop:oracle-descent`, `lem:sort-lift`; `geom/width.tex` (stable sort, memory-trace sort) | H5, Proposition 6.2 | the two finiteness sites; sort, scan and packing logic as adapted here | the RAM and packing steps of `exact.tex` in full; the multiplicity-one claim rests on a short passage |
| Routing without ports | [MM] `mm/list.tex` `lem:uniform-demand`; `mm/background.tex`; [CIRC] `circ/product.tex` `prod:main`, `circ/entropy.tex` (`lem:power`, `thm:loggraph`, `thm:entropy`, `cor:graph-entropy`) | H6, Lemma 3.1 | the price inequality and minimax in `lem:uniform-demand`; `lem:power`, `thm:loggraph`, `cor:support`, `thm:entropy`, `cor:graph-entropy` | `prod:main` (Zorn minimality, compactness of systems, the Ramsey limit in `prod:extract`); [CRUZ] lists the corresponding theorems of [CIRC] as spot-checked; `circ/product.tex` itself cites flat-quadrilateral, barycenter and scalar-expander results that are not in the staged archive |
| List-distinctness volume | [MM] `mm/obstruction.tex` `thm:many` | comparison only (Sections 1.2, 8, 9) | — | — |

[CRUZ] (`sec:status`, the paragraphs from "From distinctness to routing" to "Case 2: ports") reports that it checked the two-list reduction (including over $`\mathbb{F}_2`$), `lem:uniform-demand` itself, and "every parameter step of the ports case" in [MM]; that the CAT(0) results behind `lem:uniform-demand` were only spot-checked; and that the diagonal argument of [CIRC] "deserves a careful line-by-line audit of its clocks and budgets". Theorem 5.2 is a characteristic-zero rerun of exactly that diagonal argument, so the same caution applies to it.
### 10.2 Review of this paper

This paper was drafted by Anthropic's Claude (Opus 5.5) from [COMP], with planning advice from Claude Fable 5.2, and refereed by two AI models from other vendors, each given the paper and 21 source files (19 staged files of [GEOM], [CIRC] and [MM], [CRUZ], and the Section I.3 excerpt of [COMP]) and asked for a blind, adversarial review: Google's Gemini 4 Neon (High), through the Antigravity CLI, and OpenAI's GPT-6.2 Sol at reasoning effort `high`. Earlier verdicts were removed from the copies they read.

| Round | Neon | Sol | Main findings and resolution |
|---|---|---|---|
| 1 | Minor revisions | Minor revisions | No error on the main line. Fixed: missing $`\beta\ge0`$ in Propositions A.2–A.3 (counterexamples given); a false report of a defect in `geom/width.tex`; the public/private interface in the diagonal of Theorem 5.2; bond wires in Corollary 7.1 are summed, not forced; overstated scope of Proposition 7.3 and of the fixed-prime discussion; several hypothesis and ledger details. |
| 2 | Minor revisions | Minor revisions | No error on the main line. Fixed: attributions and quotation quantifiers in Section 3 (notably "For any fixed private machine" in `thm:gap`(1), and [MM]'s own use of `thm:geometry`); the source of the packed-row count in H5; edge cases in Theorem 6.5, Step 5; summaries in Sections 1 and 9. |
| 3 | Minor revisions | Minor revisions | Both reported no mathematical defect. Fixed: the primorial example in Section 1.2 (pruning can remove a factor $`2`$ unless the comparator reads the low bit; the cost is $`O(\log M)`$ gates); the quantifier order in H3(b); disclosure in H4–H6 (an attribution of two quotations to the wrong file, standing finite-field headers, uniformity of H5's exponents over alphabets); scope of Section 9's remarks; wording in the abstract and status box. |
| 4 | Minor revisions | Minor revisions | Both again reported no failure of any proof (Sol: every result correct; Neon: "No fatal or proof-breaking flaws"). Fixed: the abstract's batch range; the order in which Theorem 5.2 fixes the generator exponent and the private machine; a gap between two rows of Section 9.1; missing files in Appendix C.1; attribution of the two-address verifier and of the batch substitution; the transfer criterion of Section 9.2; and the compressor interface in H2. Review was stopped here because successive rounds produced only new wording-level items. |

A finding-by-finding log, the full reports, and the blinding script are kept with the working files and are not part of this posting. These reviews check the paper's deductions from H1–H6 and its reports of the sources; they are not a review of the imported preprints, and none of them is human peer review.

### 10.3 What would most efficiently test the imports

[CRUZ] proposes a concrete test of the no-ports branch: a spectral point whose wire distances on four sites violate the $`\mathrm{CAT}(0)`$ quadrilateral inequality. Such a point would refute the $`\mathrm{CAT}(0)`$ results on which the proof of `lem:uniform-demand` rests (in [CRUZ]'s words, it "would break" the lemma). For the ports branch, the most useful next steps would be a complete written proof of H5 (the descent over $`\mathbb{Q}`$ up to the row lookup, including the multiplicity-one bookkeeping) and an explicit check of the field-uniformity reading of `thm:gap`(2) in H3.
## Appendix A. Why the direct approaches fail

These results are not used in the proofs of Sections 5–8 (Proposition A.3 is used only in the remark on thresholds in Section 9.3). They explain why Theorem 5.2 reduces modulo an advice prime rather than evaluating over $`\mathbb{Z}`$, and why Section 6 keeps a fixed alphabet. Proposition A.1 is unconditional relative to the RAM model of H3, Proposition A.2 is unconditional, and Proposition A.3 is unconditional relative to the machine model of H4.

**Setting.** In the public RAM of H3 with cap $`T_+`$ and no private jobs, each tick requests at most one binary guess, so the computation tree has at most $`2^{T_+}`$ leaves, and $`T_+\le2R\ell^{1+b_c}`$. For a network $`\mathcal B`$ over $`\mathbb{Q}`$ realizing $`(U_\ell^*)^{\otimes j}`$, let $`D_v`$ be the lcm of the reduced denominators of vertex $`v`$'s entries, and let $`K_{\mathcal B}=(\prod_vD_v)^{R/j}`$, the factor by which clearing all denominators scales the substituted wiring of Theorem 5.2.

> **Proposition A.1 (integer evaluation is too slow when heavy entries are dense).** Fix $`c_0>0`$ and $`c_{\mathrm{dens}}\in(0,1)`$, and let $`\mathcal B`$ have volume at most $`j\ell^{1+\delta}`$.
> 1. If at least $`c_{\mathrm{dens}}j\ell^{1+\delta}`$ vertices of $`\mathcal B`$ have $`\log D_v\ge c_0\beta`$, and $`\beta\ge\frac3{c_0c_{\mathrm{dens}}}\ell^{b_c-\delta}`$, then there are no cap-$`T_+`$ job-free RAMs $`E_+,E_-`$ with $`\#E_+(D)-\#E_-(D)=K_{\mathcal B}Z(D)`$ for a description $`D`$ with $`Z(D)\ne0`$.
> 2. Suppose all entries of $`\mathcal B`$ are integers, the $`R/j`$ copies of $`\mathcal B`$ in the substituted wiring are joined only through the wiring's pins and pairs, and some surviving assignment (one whose total product of entries, including the wiring's own factors, is nonzero) makes at least $`c_{\mathrm{dens}}j\ell^{1+\delta}`$ vertices in *each* copy take values of magnitude at least $`2^{c_0\beta}`$. If $`\beta\ge\frac3{c_0c_{\mathrm{dens}}}\ell^{b_c-\delta}`$, no cap-$`T_+`$ job-free RAM can guess that assignment and then branch into a number of accepting paths equal to the absolute value of its entry product.

*Proof.* (1) $`\log K_{\mathcal B}\ge c_0c_{\mathrm{dens}}\beta R\ell^{1+\delta}>2R\ell^{1+b_c}\ge T_+`$, while $`|\#E_+-\#E_-|\le2^{T_+}`$. (2) The entry product has magnitude at least $`2^{c_0c_{\mathrm{dens}}\beta R\ell^{1+\delta}}>2^{T_+}`$, more than the number of leaves. $`\square`$

[CIRC]'s own evaluator (`circ/batch.tex`) multiplies the selected entries in the field and then guesses $`\lceil\log p\rceil`$ bits; it does not branch on an integer product. The evaluator in (2) is the hypothetical integer variant. Fixed polynomial growth $`\beta=\ell^{c}`$ with $`c\ge1/20`$ meets the threshold for large $`\ell`$, since $`b_c-\delta<1/20`$.

**Remark A.1$`'`$ (the interfaces of `thm:gap` do not certify integer evaluation).** `thm:gap`(1) counts unsigned accepting paths, not signed counts. And `thm:gap`(2) bounds each exponent $`E_i`$ only through its $`O(W)`$-bit encoding, so the stated interface does not bound the integer weights $`\prod_ia_i^{E_i}`$ in terms of the time budget; but an upper bound on exponents shows neither that some run attains large weights nor that branching on the bases is needed (bases in $`\{0,1\}`$ need none). The remark only notes that the stated interfaces leave this question open; Theorem 5.2 avoids it.

> **Proposition A.2 (one descent step over $`\mathbb{Q}`$ forces large entries).** Let $`a\in(0,1)`$, $`C>0`$, $`h\ge2`$ and $`m\ge8`$. Let $`G`$ be the disjoint union of $`\lfloor m/4\rfloor`$ four-cycles of binary all-ones tables; it is normalized, over $`\{0,1\}`$, closed, with at most $`m`$ vertices and $`m`$ wires, and $`\mathrm{val}(G)=2^{4\lfloor m/4\rfloor}`$. For every $`d\ge1`$, every closed network $`\widetilde G`$ over $`\mathbb{Q}`$ with $`\mathrm{val}(\widetilde G)=\mathrm{val}(G)^d`$, built from ordinary vertices with entries of magnitude at most $`2^{\beta_{\mathrm{out}}}`$, where $`\beta_{\mathrm{out}}\ge0`$, and any number of $`\{0,1\}`$-valued oracle tensors of any arity, with (ordinary vertices) + (internal wires) + (free loops) at most $`Cdm/h^a`$, satisfies
> ```math
> \beta_{\mathrm{out}}\ge\frac{h^a}{2C}-1 .
> ```

*Proof.* By the triangle inequality, $`2^{4d\lfloor m/4\rfloor}\le2^{w_{\mathrm{int}}+c_{\mathrm{loop}}+\beta_{\mathrm{out}}v}\le2^{(1+\beta_{\mathrm{out}})Cdm/h^a}`$, and $`4\lfloor m/4\rfloor\ge m/2`$. $`\square`$

So a descent step that saves a factor $`h^a`$ in volume, as `prop:oracle-descent` does, must over $`\mathbb{Q}`$ use entries of magnitude $`2^{\Omega(h^a)}`$ on some inputs. The bound is per entry, and it is attained up to constants: once $`Cdm/h^a\ge1`$, about $`Cdm/h^a`$ disconnected $`0`$-ary vertices with values $`2^{e_i}`$, $`e_i\le\lceil2h^a/C\rceil`$, realize $`\mathrm{val}(G)^d`$.

> **Proposition A.3 (the counting tensor has huge values).** There is $`\ell_0`$ such that for every $`\ell\ge\ell_0`$ there is $`x_{\mathrm{br}}\in\{0,1\}^\ell`$ with $`U_\ell^*(x_{\mathrm{br}})=2^{\ell^{99}}`$. Consequently every network over $`\mathbb{Q}`$ realizing $`(U_\ell^*)^{\otimes j}`$ with entries of magnitude at most $`2^{\beta_L}`$, where $`\beta_L\ge0`$, has $`j\ell^{99}\le(1+\beta_L)\,\mathrm{vol}`$; in particular volume at most $`j\ell^{1+\delta}`$ with $`\delta<98`$ forces $`\beta_L\ge\ell^{98-\delta}-1`$.

*Proof.* Let $`x_{\mathrm{br}}`$ consist of the code of a fixed program $`P_{\mathrm{br}}`$, a self-delimiting binary encoding of $`\ell`$, and zeros. (We put $`\ell`$ in the input because the source model gives the program "read access to all of $`x`$" but does not specify how it learns the length.) $`P_{\mathrm{br}}`$ reads $`\ell`$, computes $`M=\ell^{99}`$, and then $`M`$ times requests a private bit, ignores it, and decrements a counter; finally it halts with output $`+1`$. Each branch takes $`O(\ell^{99}\log\ell)\le\ell^{100}`$ steps for large $`\ell`$, and there are $`2^{M}`$ branches, so $`U_\ell^*(x_{\mathrm{br}})=2^{\ell^{99}}`$. The inequality follows by the triangle inequality at the input $`(x_{\mathrm{br}},\dots,x_{\mathrm{br}})`$. $`\square`$

Together these suggest (they do not prove, since Proposition A.1 concerns only particular evaluators) that a batch bound usable in characteristic $`0`$ should be insensitive to the size of entries, which is what reduction modulo an advice prime achieves.

## Appendix B. Supplements

**Remark B.1 (fixed number fields).** Let $`K`$ be a number field of fixed degree $`d_K`$ with ring of integers $`\mathcal O_K`$. Theorem 5.2 holds for networks over $`K`$ realizing $`(U_\ell^*)^{\otimes j}`$ whose entries lie in $`\mathcal O_K[1/Q_0]`$ for a positive integer $`Q_0`$, provided some prime $`p<2^{W-1}`$ divides neither $`m_{\mathrm{comp}}`$ nor $`Q_0`$; the thresholds then depend on $`d_K`$. *Proof sketch.* Take a maximal ideal $`\mathfrak p\supseteq p\mathcal O_K`$; its residue field is $`\mathbb{F}_{p^f}`$ with $`f\le d_K`$, and since $`\mathfrak p\cap\mathbb{Z}=p\mathbb{Z}`$ and $`p\nmid Q_0`$, reduction extends to $`\mathcal O_K[1/Q_0]\to\mathbb{F}_{p^f}`$. Store $`f`$ and a monic irreducible modulus of degree $`f`$ over $`\mathbb{F}_p`$ in the header, represent field elements by $`f`$ coordinates in $`\{0,\dots,p-1\}`$ (multiplication in $`O(f^2W)`$ ticks), and let $`E`$ output the first coordinate $`\lambda(u)`$ of each assignment's product as a count. Because $`\lambda`$ is $`\mathbb{F}_p`$-linear with $`\lambda(1)=1`$ and the true contraction $`Z(D)\bmod p`$ lies in $`\mathbb{F}_p`$, the total is still $`\equiv Z(D)\pmod p`$. The scalars $`\bar{\boldsymbol\alpha}`$ lie in $`\mathbb{F}_p`$, so the diagonal logic is unchanged (with $`P_{\mathrm{diag}}`$ embedding the modified evaluator). (`circ/batch.tex` uses the same projection.) $`\square`$

**Remark B.2 (when does the hypothesis of Theorem 5.2 fail?).** It fails only if every prime below $`2^{W-1}`$ divides $`m_{\mathrm{comp}}`$ or some reduced denominator of $`\mathcal B`$. Then, by Lemma 5.1, the primes involved have natural logarithms summing to at least $`\vartheta(2^{W-1}-1)\ge(2^{W-1}-1)/4`$, and those coming from the denominators of $`\mathcal B`$ alone contribute at least $`\vartheta(2^{W-1}-1)-\ln\mathrm{rad}(m_{\mathrm{comp}})`$. Large denominators concentrated on few primes never cause failure: a pure power $`2^H`$, however large $`H`$ is, excludes only $`p=2`$. In Theorem 6.5 the denominators involve only primes dividing $`m_{\mathrm{comp}}m_S|a_w|`$, with $`\log|a_w|\le2^{O(h)}`$, far inside the admissible range. The radical bound in Corollary 5.3(a) is only sufficient: $`Q_0=m_{\mathrm{comp}}\prod_{q\le X,\,q\ne p_*}q`$ has arbitrarily large radical while a fixed prime $`p_*\nmid m_{\mathrm{comp}}`$ remains available. (In [COMP] the hypothesis was phrased through an auxiliary integer $`Q_0`$; enlarging $`Q_0`$ could make that hypothesis fail without any change in the network, which the present phrasing avoids.)

## Appendix C. Source map and correspondence with the companion manuscript

### C.1 Source locators

Line numbers refer to the staged copies of the source files (`REPAIRED_PACKET/` in the authors' archive), which are byte-identical to the corresponding `build/` files at commit `3344da59991ed94f9ba711217b29c1d760badfa6` of `github.com/openai/math` (we compared SHA-256 hashes of all 22 staged `geom/`, `circ/` and `mm/` files, of which 18 are cited here, against a clean checkout of that commit). For [CRUZ] the line numbers refer to our local copy of the LaTeX source.

| Item | File | Lines |
|---|---|---|
| `def:ports`; port-graph normalization | `geom/port-graphs.tex` | 20–30; 38–54 |
| `thm:geometry`; `lem:catzero` | `geom/curvature.tex` | 176–179; 195–212 |
| ring-universality of identities | `geom/compressor.tex` | 51–54, 311–312 |
| `lem:motif` (cites `lem:catzero` at l.228) | `geom/compressor.tex` | 214–241 |
| `thm:compressor` | `geom/compressor.tex` | 314–340 |
| characteristic-zero scalars | `circ/compress.tex` | 57–60, 165–166 |
| RAM model; `thm:gap` | `circ/gap.tex` | 13–46; 48–75 |
| proof of `thm:batches` | `circ/batch.tex` | 9–90 |
| $`U_\ell^*`$ and its verifier; `thm:batches` | `circ/model.tex` | 20–61; 82–88 |
| normalized networks; `prop:oracle-descent` | `geom/exact.tex` | 11–14; 16–31 |
| `lem:sort-lift`; stable sort and lookup | `geom/exact.tex` | 37–83; 85–96 |
| stacking and layout patterns; Site E1; choice of $`a`$ | `geom/exact.tex` | 109–144; 155–159; 185–186 |
| rows; Site E2; conclusion | `geom/exact.tex` | 232–240; 252–258; 260–267 |
| two-list construction | `mm/list.tex` | 11–43 |
| ports for Hadamard spaces; `lem:uniform-demand` and proof; application | `mm/list.tex` | 47–53; 55–117; 119–126 |
| ports case of `thm:many` | `mm/list.tex` | 128–205 |
| networks and volume; $`D_w`$; `thm:many` | `mm/obstruction.tex` | 10–21; 46–51; 53–60 |
| bit-network conventions (free loops, open ports); `def:tag` | `geom/catalysts.tex` | 15–24; 35–42 |
| standing convention; stable sort via one $`\mathrm{Tag}`$ call; memory-trace sort | `geom/width.tex` | 3; 49–54; 119–123 |
| prices; `sec:limits`; `lem:spectral-comparison`; `lem:comparison`; `thm:extension` | `geom/prices.tex` | 1–44; 152; 172; 239; 289 |
| `lem:compressor-slots` | `geom/compressor-appendix.tex` | 9 ff. |
| proof of `thm:crossing` | `geom/crossing-appendix.tex` | 1–175 |
| `lem:power`; `thm:loggraph`; `thm:entropy`; `cor:graph-entropy` | `circ/entropy.tex` | 36; 54; 203; 436 |
| `prod:main` | `circ/product.tex` | 18–24 |
| prices and wire distances (cites `thm:geometry`) | `mm/background.tex` | 1–99 (citation at 83) |
| `thm:main`; `thm:strict-verification`; `def:ed`; what [CRUZ] checked | [CRUZ] `n06_local.tex` | 87–92; 108–118; 198–205; 339–388 |

### C.2 Correspondence with [COMP]

| This paper | [COMP] |
|---|---|
| Definitions 2.1–2.2, Fact 2.3 | Definition 0.1(1)–(5) |
| Definition 2.5, Fact 2.6 | Definition 0.1(6) |
| Definitions 2.7, 2.8, 2.9 | Definition 0.1(7), Definition I.3.1, §I.5.1 |
| H1–H6 | §0.4: IMP-PORTS, IMP-COMP, IMP-GAP, IMP-MODEL, IMP-EXACT, IMP-NOPORTS |
| Fact 3.0, Lemma 3.1 | proof of Theorem II.4.2; IMP-NOPORTS |
| Lemma 4.1, Theorems 4.2–4.3, Lemma 4.4, Remark 4.5 | Lemma I.3.3(1), Theorem I.3.4(1), Corollary I.3.4a, Lemma I.3.5, Remark I.3.1a |
| Lemma 5.1, Theorem 5.2, Corollary 5.3 | Lemma II.2.1, Theorem II.2.2 |
| Section 6.1 | §II.1.2.1 |
| Proposition 6.2, Lemma 6.3, Lemma 6.4, Theorem 6.5 | Proposition II.3.1, Lemma II.3.1a, Lemma II.0.1, Theorem II.3.2 |
| Corollary 7.1, Remark 7.2, Proposition 7.3 | Corollary II.3.4, Remark II.3.5 |
| Lemma 8.1, Theorem 8.2, Remark 8.3 | Corollary II.4.1, Theorem II.4.2, §II.4.3 |
| Section 9.1 | Table III.1 (rows bearing on Part II) |
| Propositions A.1–A.3, Remark A.1$`'`$ | Propositions II.1.1–II.1.3, Remark II.1.1a |
| Remarks B.1, B.2 | Remarks II.2.3, II.3.3 and Stress Test 3 |

### C.3 Main changes from [COMP], Part II

* The imported statements are separated into source, use and gap (Section 3). H5 is presented as an explicit adaptation hypothesis, not a verbatim import. The characteristic-zero no-ports bound is derived (Lemma 3.1) rather than cited. The input-endmarker convention is no longer assumed.
* Clean networks may carry self-loops; normalization removes them before each descent step. The cleanup in Theorem 6.5 now uses Fact 2.3, so the tracked scalar is exactly $`K_w^{-1}`$.
* Theorem 5.2's hypothesis is the existence of one admissible prime; the radical bound is a corollary (Corollary 5.3).
* The bounded-denominator, unbounded-numerator case without a global scalar is no longer listed as open (Section 9.1). The claim that bit length $`\Omega(w^{a/4})`$ is a boundary of the method is withdrawn: Theorem 6.5 and Corollary 7.1 are now stated for every exponent $`\theta<a/2`$ (Remark 6.6).
* H5 is stated as an identity of tensors (3.1) rather than as a witness bijection, and Proposition 6.2 is split into H5 and a self-contained multiplicity counter. Theorem 5.2 is stated with a single admissible prime instead of an integer $`Q_0`$, which also makes the last parameter inequality of [COMP]'s Lemma II.0.1 unnecessary.
* $`P_{\mathrm{Had}}`$ is defined with the graph class of `def:ports`, which removes the graph-class mismatch between [MM] and [GEOM] from the case split.
* Cruz's results are cited with their hypothesis (`thm:many`), and the Boolean-circuit consequence is attributed to [CRUZ] (Remark 8.3).
* The sentence asserting that no reduction from $`\mathrm{Tag}`$ to parity exists is replaced by the narrower statement of Section 9.2.
* The variant of Corollary 7.1 for shared-denominator ("$`b`$-bit bounded") networks, the five parallel volume conventions, and the inline stress tests were dropped as unnecessary.

## References

* **[GEOM]** OpenAI. *Euclidean geometry in the asymptotic spectrum of tensors.* Preprint, 24 November 2026. `github.com/openai/math`, commit `3344da5`, `preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/`.
* **[CIRC]** OpenAI. *Circuit lower bounds for Hamiltonian cycle and the permanent.* Preprint, 24 November 2026. Same repository, `preprints/Circuit-lower-bounds-for-Hamiltonian-cycle-and-the-permanent-November-24-2026/`.
* **[MM]** OpenAI. *The matrix multiplication exponent is nine fourths.* Preprint, 24 November 2026. Same repository, `preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/`.
* **[MULT]** OpenAI. *The logarithmic exponent of integer multiplication on tapes.* Preprint, 24 November 2026. Same repository, `preprints/The-logarithmic-exponent-of-integer-multiplication-on-tapes-November-24-2026/`. Cited only for context (Section 1.3).
* **[CRUZ]** C. Cruz. *Superlinear lower bounds for element distinctness and unambiguous verification of collision from a tensor-network volume bound.* Note, 24 November 2026, revised 25 November 2026. (We worked from a local copy and have not recorded a public URL.)
* **[COMP]** *Characteristic-0 network-volume ceilings, exact two-scale Net–GSIZE equivalence, varying-multiplier descent, and conditional port-unconditional $`\mathsf{NSIZE}[O(n)]\not\subseteq\mathsf{GSIZE}[O(n)]`$.* Unpublished manuscript, version frozen 27 November 2026 (SHA-256 `90279a89…52fb19`).
