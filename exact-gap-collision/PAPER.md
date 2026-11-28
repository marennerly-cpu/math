# Element Distinctness Against Exact-Gap Circuits with Arbitrary Integer Multipliers: A Conditional Superlinear Lower Bound

*Conditional on unrefereed preprints of 24 November 2026. A characteristic-zero extension of the list-distinctness volume bound to tensor networks that compute the function only up to a scalar.*

Max Kennerly\* · Draft of 28 November 2026

---

> **Status of this paper — please read first.**
>
> 1. **What it relies on.** Every conditional result here rests on theorems from three *unrefereed* preprints released on 24 November 2026 in the repository `github.com/openai/math`, which its maintainers describe as raw research output of an AI model, "best understood as a form of raw research data, rather than polished academic papers": [GEOM] *Euclidean geometry in the asymptotic spectrum of tensors*, [CIRC] *Circuit lower bounds for Hamiltonian cycle and the permanent*, and [MM] *The matrix multiplication exponent is nine fourths*. One of the statements we need (H5) is an **adaptation** of a finite-field proof to the field $`\mathbb{Q}`$, not a statement found in the sources, and two others are applied under readings of their scope that we state; Section 3 lists each imported statement, the exact form we use, and the gap between them. We also cite C. Cruz's note [CRUZ] and an unpublished companion manuscript [COMP] (Section 4), neither refereed.
> 2. **What is proved without any import** (here, or in [COMP] where noted). The circuit-to-network conversions of Section 4 (sketched here; full proofs in [COMP]), the prime-selection lemma (Lemma 5.1), the two-copy tagged-permutation reduction (Lemma 6.3), the local compilation barrier (Proposition 7.3), the padding bridge (Lemma 8.1), the upper bound $`\mathsf{COL} \in \mathsf{NSIZE}[O(n)]`$ (Theorem 8.2(1)), and the obstructions in Appendix A (two of which are stated relative to the RAM and machine models of H3 and H4, without using their theorems).
> 3. **What is proved relative to H1–H6.** The main theorem (Theorem 1.1 = Theorem 8.2(2)–(3)) and the results of Sections 5–7. If any hypothesis fails, the conclusions that use it are unsupported. Five of the six are statements found in the preprints; one (H5) is our adaptation of a finite-field proof to $`\mathbb{Q}`$, stated as an explicit hypothesis.
> 4. **What rests on a different import.** The comparisons in Sections 1.2, 8 and 9 with [CRUZ]'s results and with the case of bounded denominators use [MM]'s finite-field theorem `thm:many`. The main theorem does **not** use `thm:many`; it uses ingredients of its proof, in characteristic $`0`$.
> 5. **Calibration.** Every deterministic circuit is an exact-gap circuit, so Theorem 1.1 would imply that Collision has no linear-size Boolean circuits. That is a famous open problem; but Cruz [CRUZ] already derives a superlinear Boolean-circuit bound for element distinctness from one theorem of [MM] alone. So the Boolean-circuit consequence is **not** new here, and it is a reason for caution about the imports rather than evidence for them. What is new is the extension to exact-gap circuits whose multiplier $`K_n`$ may be any nonzero integer depending on $`n`$ — a class on which the direct route, reducing the converted network modulo a fixed prime, fails (Section 1.2).
> 6. **Effectiveness.** The exponent $`\sigma_*`$ is not explicit on one branch, and all thresholds are astronomically large (Section 9.3); the results are purely asymptotic.
> 7. **Verification so far.** No human referee and no formalization. AI-model referee passes on this paper and on [COMP] are recorded in Section 10.

## Abstract

An *exact-gap circuit* on $`n`$ input bits and $`r`$ witness bits outputs a sign and an acceptance bit; its signed count of accepting witnesses must equal $`K \cdot f(x)`$ for a fixed nonzero integer $`K`$. Let $`\mathsf{GSIZE}(f)`$ be the least number of gates of such a circuit, minimized over all multipliers $`K`$. When $`K = \pm 1`$, or more generally when one fixed prime fails to divide $`K_n`$ for all large $`n`$, lower bounds follow from finite-field tensor-network bounds by reducing modulo that prime. We treat unrestricted multipliers, which can be divisible by every prime below any fixed bound.

Assuming hypotheses H1–H6 (Section 3) — five statements found in three unrefereed November 2026 preprints (two of them applied under readings of their scope that we state) and one adaptation of a finite-field proof to $`\mathbb{Q}`$, which we state explicitly — we prove that Total Collision $`\mathsf{COL}`$ — decide whether a list of $`2^w`$ words of $`2w`$ bits has a repeat — satisfies $`\mathsf{GSIZE}(\mathsf{COL}_n) = \Omega(n(\log n)^{\sigma_*})`$ at every sufficiently large length $`n`$, for an absolute constant $`\sigma_* > 0`$. Since $`\mathsf{COL}`$ has linear-size existential verifiers, this gives $`\mathsf{NSIZE}[O(n)] \not\subseteq \mathsf{GSIZE}[O(n)]`$. The proof splits on a geometric property ("ports") of the field $`\mathbb{Q}`$. Without ports, a routing lower bound from [MM] applies directly. With ports, we run the finite-field descent of [GEOM] and [MM] over $`\mathbb{Q}`$: the proof of that descent explicitly invokes a finite field in two places; keeping every intermediate network over a fixed finite alphabet, with a single tracked global scalar, disposes of the first, and we replace the second (a table lookup) by a multiplicity count. We also replace the finite-field batch theorem of [CIRC] by a characteristic-zero version that reduces modulo an advice prime that divides none of the network's own denominators. We also obtain a superlinear bound $`\omega(t\,n_w)`$ for networks realizing $`D_w^{\otimes t}`$ ($`1\le t\le2^w`$) whose rational entries vary from vertex to vertex but have entry bit length (numerator and denominator) $`o(w^{\theta})`$ for some $`\theta<a/2`$ (where $`a`$ is the descent constant of [GEOM]), and we show, unconditionally, that recompiling a single table into a fixed alphabet costs $`\Omega(\beta)`$ vertices when two of its nonzero entries differ in ratio by $`2^\beta`$, so no table-by-table recompilation into a fixed alphabet can do better on such tables in the worst case.

\* **AI Disclosure.** I did not write this paper. This paper was drafted by Opus 5.5 based upon research it conducted plus reviews and feedback from Fable 5.2, Gemini 4 Neon, and GPT-6.2 Sol & Astra. My meager “contribution” boils down to: (a) establishing a protocol for systematic verification of LLM output via other LLMs and (b) generally pointing Opus towards an area where I saw a potential for the synthesis of existing work from real mathematicians, all of whom I have cited.

## Contents

1. Introduction
2. Networks, circuits and target functions
3. What we import (hypotheses H1–H6)
4. Tools from the companion manuscript
5. A characteristic-zero batch lower bound (Route 2)
6. Descent inside a fixed alphabet
7. Varying tables: the bond-dimension-2 expansion and a local barrier
8. The main theorem
9. Scope, limits and open cases
10. Dependency ledger and verification status

Appendix A. Why the direct approaches fail · Appendix B. Supplements · Appendix C. Source map and correspondence with the companion manuscript · References

---
## 1. Introduction

### 1.1 The question

A Boolean function $`f:\{0,1\}^n\to\{0,1\}`$ can be computed by counting. An **exact-gap circuit** $`V(x,\omega)`$ reads $`n`$ input bits $`x`$ and $`r`$ witness bits $`\omega`$ and produces two output bits $`(\mathrm{acc},\mathrm{sgn})`$. Its *signed gap* is
```math
G_V(x)=\sum_{\omega\in\{0,1\}^r}\mathrm{acc}(x,\omega)\,(-1)^{\mathrm{sgn}(x,\omega)}\in\mathbb{Z},
```
and $`(V,K)`$ computes $`f`$ if $`G_V(x)=K\cdot f(x)`$ for every $`x`$, where $`K`$ is a nonzero integer that does not depend on $`x`$. The smallest such circuit, over all $`K`$, has size $`\mathsf{GSIZE}(f)`$ (Definition 2.8). This is a nonuniform, fixed-length analogue of the gap-definable counting classes ($`\mathsf{SPP}`$ when $`K=1`$; $`\mathsf{LWPP}`$-like classes when $`K`$ is allowed to vary).

Exact-gap circuits are at least as strong as deterministic circuits (take $`r=0`$, $`K=1`$) and as unambiguous verifiers. They are incomparable a priori with existential verifiers, the circuits behind $`\mathsf{NSIZE}`$. We ask whether some language with *linear-size existential verifiers* needs *superlinear* exact-gap circuits. Our candidate is **Total Collision** $`\mathsf{COL}`$: given $`2^w`$ words of $`2w`$ bits, is some word repeated? (The input length is padded to every $`n`$; Definition 2.9.) A verifier guesses two indices and compares the words, so $`\mathsf{COL}\in\mathsf{NSIZE}[O(n)]`$.

### 1.2 Why a varying multiplier is the obstacle

Circuits convert to tensor networks with only linear overhead: an $`s`$-gate exact-gap circuit for a non-constant $`f`$ yields a network over $`\{0,1,-1\}`$ of volume $`O(s+n)`$ whose contraction is $`K'\cdot f`$ for a divisor $`K'`$ of $`K`$ (Section 4). If one fixed prime $`p`$ does not divide $`K'`$, reducing modulo $`p`$ gives a network over $`\mathbb{F}_p`$ for $`K'f`$, and multiplying one table by $`(K')^{-1}\bmod p`$ gives a network for $`f`$ itself (for $`\mathsf{COL}`$ one first passes to distinctness, Lemma 4.4). A finite-field volume lower bound for list distinctness ([MM], `thm:many`) then gives a circuit lower bound. This is the kind of argument [CRUZ] uses for Boolean and unambiguous circuits, and, with a Fermat-type normalization of the count, for modular verifiers.

This direct route fails when the multiplier is allowed to vary with $`n`$. A circuit can carry such a multiplier cheaply: conjoining the acceptance bit with a test that a fresh block of witness bits encodes an integer below $`M`$ multiplies the multiplier by $`M`$, at a cost of $`O(1+\log M)`$ gates, using a comparator that reads every bit of the block (the bit-by-bit comparator in the proof of [COMP] Lemma I.3.5, behind Lemma 4.4, does: for the primorial below, which is divisible by $`2`$ exactly once, its first gate reads the low bit even though its value is constant). Pruning deletes only unread witness bits (Lemma 4.1), so with $`M`$ the primorial $`\prod_{q\le cn}q`$ (about $`cn\log e`$ bits, hence $`O(n)`$ gates) the multiplier survives pruning and is divisible by every fixed prime for all large $`n`$. Modulo any such prime the converted network computes the zero function. (This shows that this particular reduction fails, not that every argument through finite fields must.) We therefore work in characteristic $`0`$, with the network $`K_n'^{-1}\widetilde{\mathcal G}`$ whose scalar has a denominator as large as $`2^{s+1}`$.

### 1.3 Main result

> **Theorem 1.1 (main theorem; conditional).** Assume hypotheses H1–H6 of Section 3. There are absolute constants $`\sigma_*\in(0,1/2]`$ and $`c_*>0`$ such that, for every sufficiently large $`n`$, every exact-gap circuit computing $`\mathsf{COL}_n`$ or $`\mathrm{ED}_n`$ (element distinctness) with any nonzero integer multiplier has more than $`c_*\,n(\log n)^{\sigma_*}`$ gates. Consequently
> ```math
> \mathsf{NSIZE}[O(n)]\not\subseteq\mathsf{GSIZE}\big[o\big(n(\log n)^{\sigma_*}\big)\big],\qquad\text{in particular}\qquad\mathsf{NSIZE}[O(n)]\not\subseteq\mathsf{GSIZE}[O(n)].
> ```

The constant $`\sigma_*`$ is $`1/2`$ if $`\mathbb{Q}`$ has no ports and is a small constant $`\sigma=a/4<0.005`$ coming from the descent of [GEOM] if $`\mathbb{Q}`$ has ports (Section 3). We do not know which case holds; the proof covers both. ([CRUZ] notes that another preprint of the same release, [MULT], states that ports in characteristic zero would refute the Weak Exponential Time Hypothesis; if that is right, then under Weak ETH only the no-ports branch is needed. We have not checked that claim and do not use it.) Theorem 1.1 is Theorem 8.2 below.

Along the way we prove three results of independent interest, each conditional on the hypotheses it lists:

* **A characteristic-zero batch bound (Theorem 5.2).** If $`\mathbb{Q}`$ has ports, then for all large $`\ell`$ and $`1\le j\le2^{\ell^\xi}`$, any network over $`\mathbb{Q}`$ realizing $`j`$ copies of the universal signed counting tensor $`U_\ell^*`$ of [CIRC] has volume greater than $`j\ell^{1+\delta}`$, *provided some prime $`p<2^{W-1}`$, where $`W`$ is the RAM word size, divides neither the compressor denominator nor any denominator of the network's entries*. Numerators can be arbitrarily large.
* **Descent with an arbitrary rational scalar (Theorem 6.5).** If $`\mathbb{Q}`$ has ports, then for every fixed finite alphabet $`S\subset\mathbb{Q}`$ containing $`\{0,\pm1\}`$, no network of the form $`K_w^{-1}\widetilde{\mathcal N}_w`$ with $`\widetilde{\mathcal N}_w`$ over $`S`$ and $`K_w\in\mathbb{Q}^\times`$ arbitrary realizes $`D_w^{\otimes t}`$ ($`1\le t\le2^w`$) in volume at most $`t\,n_w w^{\theta}`$, for any fixed $`\theta<a/2`$ and all large $`w`$.
* **Varying entries (Corollary 7.1, Proposition 7.3).** The same holds, with the bound divided by $`201(1+\beta)`$, for networks whose entries are arbitrary rationals of bit length at most $`\beta`$; and, unconditionally, recompiling a single table whose nonzero entries differ in ratio by $`2^\beta`$ into a network over a fixed alphabet needs $`\Omega(\beta)`$ vertices.

### 1.4 How the proof goes

The proof splits on a geometric property of the field $`\mathbb{Q}`$, its *ports* (H1; Section 3.1). Roughly, $`\mathbb{Q}`$ has ports if some family of bounded-degree expander-like graphs satisfies a uniform Poincaré inequality in every "spectral space" over $`\mathbb{Q}`$. A theorem of [GEOM] (`thm:geometry`) shows that testing Hadamard (complete $`\mathrm{CAT}(0)`$) spectral spaces suffices, which makes the following split exhaustive.

**Branch A: $`\mathbb{Q}`$ has no ports.** A routing lemma of [MM] (`lem:uniform-demand`) says that, without ports, any network that routes $`r`$ bits to random destinations among $`q`$ choices has size $`\Omega(r\sqrt{\log q})`$. Two copies of a network for $`D_w^{\otimes t}`$ build a network for $`t`$ tagged-permutation tests (Lemma 6.3), and pinning the tags turns that into such a router. This gives volume $`\Omega(t\,n_w\sqrt w)`$ for $`D_w^{\otimes t}`$ over $`\mathbb{Q}`$ with any entries (Lemma 3.1), hence $`\Omega(n\sqrt{\log n})`$ gates for $`\mathsf{COL}_n`$.

**Branch B: $`\mathbb{Q}`$ has ports.** Here we adapt the finite-field argument of [MM] and [GEOM] to $`\mathbb{Q}`$. Suppose $`D_w`$ has a cheap network $`K_w^{-1}\widetilde{\mathcal N}_w`$ with $`\widetilde{\mathcal N}_w`$ over a fixed alphabet $`S`$.

1. *Descent.* Start from many copies of a polynomial-size network for $`U_\ell^*`$. Repeatedly apply the descent of [GEOM] (`prop:oracle-descent`), which shrinks a network per copy at the cost of introducing tagged-permutation tests $`\mathrm{Tag}(h,h)`$; then replace batches of those tests by the cheap $`D_w`$-based network. After a fixed number of rounds the network for $`(U_\ell^*)^{\otimes j}`$ has volume $`o(j\ell^{1+\delta})`$.
2. *Repairing the descent over $`\mathbb{Q}`$.* The descent's proof explicitly invokes a finite field in two places (Section 6.1). The first disappears when all entries lie in a fixed finite alphabet. The second is a table lookup with constant-size outputs; over $`\mathbb{Q}`$ the row values are rationals of unbounded size, so the source's fixed-length encoding of the table does not apply. We replace that lookup by a multiplicity count: sort the queried rows, count how often each row occurs, and attach unary tables $`v(u)^{2^k}`$ that raise each row value to its multiplicity (Proposition 6.2). All entries outside the fixed alphabet then sit in those detached unary tables and in one global scalar $`\gamma_w^{M}`$, while the rest of the network stays over $`S`$.
3. *A characteristic-zero batch bound.* The final network has rational entries of unbounded height, so the finite-field batch theorem of [CIRC] does not apply. We rerun its diagonal argument over $`\mathbb{F}_p`$ for a prime $`p`$ chosen *after* the network, as the least prime dividing neither its denominators nor the compressor's denominator $`m_{\mathrm{comp}}`$; this prime fits in one RAM word, and reduction modulo $`p`$ is a ring homomorphism on all entries (Theorem 5.2). The compressor identities of [GEOM] are integer polynomial identities, so they survive the reduction.

The global scalar is the reason for the care: $`K_w`$ is arbitrary, but on a yes-instance the network evaluates to $`K_w`$, which bounds the numerator of $`K_w`$ by $`\max(2,m_SB_S)^{\mathrm{vol}}`$ (Theorem 6.5, Step 1). That keeps the set of primes we must avoid small enough.

### 1.5 What is and is not new

Two components come from the literature we rely on:

* The case split between ports and no ports, the two-list reduction from $`\mathrm{Tag}(h,h)`$ to list distinctness, and the padded batch substitution are in [MM] (`sec:list`), as part of its proof of `thm:many`. [CRUZ] derives Boolean, unambiguous and modular circuit bounds from `thm:many` itself, by circuit-to-network conversion and finite-field normalization; the two-address existential verifier for Collision used in Theorem 8.2(1) is also from [CRUZ].
* The descent, compressor and clock machinery are in [GEOM] and [CIRC]. The descent and the batch theorem are stated over finite fields (in a characteristic admitting ports); the compressor is stated over any field with ports, and its identities, like the clock's weighted identity, hold over every commutative ring satisfying the compressor's parameter equations.

Our contributions are the characteristic-zero versions: the multiplicity-counting replacement for the finite-field lookup (Proposition 6.2), the bookkeeping that keeps the descent inside a fixed alphabet with one global scalar of controlled height (Theorem 6.5), and the advice-prime batch theorem (Theorem 5.2), together with the varying-entry extension and the local barrier of Section 7.

**Relation to the companion manuscript.** This paper is Part II of a longer unrefereed manuscript [COMP], revised to address referee reports on that manuscript. Part I of [COMP] treats network–circuit equivalences over general rings and is used here only through the conversions of Section 4. A correspondence table appears in Appendix C.

### 1.6 Notation

$`\log`$ is $`\log_2`$ and $`\ln`$ is the natural logarithm. $`\mathbb{1}[P]`$ is $`1`$ if $`P`$ holds and $`0`$ otherwise. For $`w\ge2`$ we always write
```math
h=w-1,\qquad N=2^h,\qquad n_w=2w\cdot2^w=4(h+1)N.
```
"Sufficiently large" always means: above a threshold depending only on the constants already fixed at that point, which we name when it matters.
## 2. Networks, circuits and target functions

### 2.1 Trivalent networks

Fix a commutative ring $`R`$ with $`1\ne0`$. We use $`R\in\{\mathbb{Z},\mathbb{Q},\mathbb{F}_p\}`$ and finite extensions.

**Definition 2.1 (networks).** A *(trivalent) network* $`\mathcal G`$ over $`R`$ on $`e`$ labelled exterior bits consists of:

* vertices $`1,\dots,v`$, each with an arity $`d_i\in\{0,1,2,3\}`$ and a table $`T_i:\{0,1\}^{d_i}\to R`$; the vertex has $`d_i`$ *port slots* $`(i,1),\dots,(i,d_i)`$;
* a set of $`b_{\mathrm{bare}}`$ *bare wires*, disjoint pairs $`\{j_1,j_2\}`$ of exterior positions that are joined directly to each other;
* an injective attachment of each of the remaining $`e_{\mathrm{att}}=e-2b_{\mathrm{bare}}`$ exterior positions to a port slot;
* a partition of the unused port slots into $`w_{\mathrm{int}}`$ pairs, the *internal wires* (self-loops on one vertex and parallel wires are allowed);
* a number $`c_{\mathrm{loop}}\ge0`$ of *free loops* (closed wires through no vertex).

For $`x\in\{0,1\}^e`$ and an assignment $`z\in\{0,1\}^{w_{\mathrm{int}}}`$ of bits to internal wires, each vertex sees the tuple $`u_i(x,z)\in\{0,1\}^{d_i}`$ of bits on its slots. The *value* of $`\mathcal G`$ is
```math
\mathrm{val}(\mathcal G)(x)=2^{c_{\mathrm{loop}}}\prod_{\{j_1,j_2\}\text{ bare}}\mathbb{1}[x_{j_1}=x_{j_2}]\;\sum_{z\in\{0,1\}^{w_{\mathrm{int}}}}\ \prod_{i=1}^{v}T_i\big(u_i(x,z)\big)\in R,
```
with empty products equal to $`1`$. $`\mathcal G`$ *realizes* a function $`F:\{0,1\}^e\to R`$ if $`\mathrm{val}(\mathcal G)=F`$. A network is *over* a subset $`S\subseteq R`$ if all table entries lie in $`S`$.

Every exterior bit and every wire end is at a vertex, except for bare wires and free loops. Counting port slots gives **port conservation**:
```math
2w_{\mathrm{int}}+e_{\mathrm{att}}=\textstyle\sum_i d_i\le3v. \qquad\qquad (2.1)
```

**Definition 2.2 (volume; proper networks).** The *volume* of $`\mathcal G`$ is
```math
\mathrm{vol}(\mathcal G)=v+w_{\mathrm{int}}+c_{\mathrm{loop}}+e_{\mathrm{att}}+b_{\mathrm{bare}}.
```
$`\mathcal G`$ is *proper* if $`c_{\mathrm{loop}}=b_{\mathrm{bare}}=0`$; then $`\mathrm{vol}(\mathcal G)=v+w_{\mathrm{int}}+e`$, which counts vertices, internal wires and exterior wires. For a function $`F`$, $`\mathrm{vol}_R(F)`$ is the least volume of a proper network over $`R`$ realizing $`F`$.

Proper networks are the networks of [MM] (`mm/obstruction.tex`, `sec:obstruction`: "Its volume counts the vertices and all wires, including the exterior wires"), and they are the "Lean-faithful" networks of [COMP]. Free loops and bare wires appear in the prose convention of [GEOM] (`geom/catalysts.tex`: an open port "can be a terminal wire end, counting both ends when both are open", and "A closed wire with no vertex contributes the field element $`2`$"); [CIRC] (`circ/model.tex`) says "Loops, parallel wires and disconnected networks are allowed". Allowing free loops and bare wires makes our lower bounds slightly stronger. [COMP] also uses a variant that charges a bare wire $`2`$ instead of $`1`$; since that variant is never smaller, every lower bound below on $`\mathrm{vol}`$ implies the same bound for it.

**Fact 2.3 (removing free loops and bare wires).** Replace each free loop by a binary vertex with the all-ones table joined to itself by one self-loop (it contributes $`\sum_{z}1=2`$), and insert into each bare wire a binary equality vertex $`E_2(z_1,z_2)=\mathbb{1}[z_1=z_2]`$. The result is a proper network with the same value, with added entries in $`\{0,1\}`$, and with volume at most $`3\,\mathrm{vol}(\mathcal G)`$: a free loop goes from volume $`1`$ to $`2`$, a bare wire from $`1`$ to $`3`$.

**Fact 2.4 (ring homomorphisms).** If $`\pi:R\to R'`$ is a unital ring homomorphism and $`\mathcal G`$ realizes $`F`$ over $`R`$, then applying $`\pi`$ to every table entry gives a network of the same topology (hence the same volume) realizing $`\pi\circ F`$ over $`R'`$. This holds because $`\mathrm{val}`$ is a polynomial with integer coefficients in the entries.

### 2.2 Incidence size and normalized networks

The descent of [GEOM] produces networks that also contain calls to the tagged-permutation tensor $`\mathrm{Tag}(h,h)`$ (Definition 2.10), a tensor of arity $`3Nh`$. For such networks we use the size measure of [MM] (`sec:list`: "charging every incident bit including those at tests").

**Definition 2.5 (incidence size).** For a network with ordinary vertices of arities $`d_1,\dots,d_v`$ and $`n_{\mathrm{Tag}}`$ calls to $`\mathrm{Tag}(h,h)`$, and no free loops or bare wires,
```math
\mathrm{size}_{\mathrm{inc}}=\sum_{u=1}^{v}(1+d_u)+n_{\mathrm{Tag}}\,(1+3Nh).
```

Three properties are used repeatedly.

* *Comparison with volume.* With no calls, (2.1) gives $`\mathrm{size}_{\mathrm{inc}}=v+2w_{\mathrm{int}}+e`$, so $`\mathrm{vol}\le\mathrm{size}_{\mathrm{inc}}\le2\,\mathrm{vol}`$.
* *Additivity.* Joining open ports of disjoint pieces does not change any arity, so $`\mathrm{size}_{\mathrm{inc}}`$ is additive under gluing.
* *Counting calls.* $`n_{\mathrm{Tag}}\le\mathrm{size}_{\mathrm{inc}}/(3Nh)`$, even when two calls are wired port to port. (A measure charging each wire once would only give $`n_{\mathrm{Tag}}\le2\,\mathrm{size}/(3Nh)`$.)

A trivalent network is **normalized** ([GEOM], `geom/exact.tex`) if it has no self-loops, no free loops and no bare wires, and each exterior bit is carried by its own binary equality leaf adjacent to an interior vertex.

**Fact 2.6 (normalization costs a factor $`6`$).** Let $`G`$ be a proper network over $`S\supseteq\{0,1\}`$ without calls, with $`e`$ exterior bits and $`s=\mathrm{size}_{\mathrm{inc}}(G)`$. Subdividing each self-loop by a binary $`E_2`$ vertex (at most $`s/2`$ self-loops, each adding $`3`$) and attaching an $`E_2`$ leaf to each exterior bit (adding $`3`$ each, and $`e\le s`$) gives a normalized network over $`S`$ with the same value and
```math
e\le\mathrm{size}_{\mathrm{inc}}(G^{\mathrm{norm}})\le s+\tfrac32s+3s\le6s.
```

### 2.3 Rational entries

*Convention.* Whenever we write a finite alphabet as $`S\subset\frac1{m_S}\mathbb{Z}`$, $`m_S`$ is a positive integer.

**Definition 2.7 (bit lengths).** Write a rational $`r=a/q`$ in lowest terms with $`q>0`$ (and $`0=0/1`$). We say $`r`$ has **entry bit length at most $`\beta`$** if $`\max(|a|,q)\le2^\beta`$, and **denominator bit length at most $`\beta`$** if $`q\le2^\beta`$.

### 2.4 Circuits and classes

Circuits are over the full binary basis $`B_2`$ (all $`16`$ two-input gates), with free constants $`0,1`$ and unbounded fan-out; size counts gates.

**Definition 2.8 (circuits).**

* A *deterministic circuit* computes $`f`$ directly; $`\mathsf{SIZE}(f)`$ is the least gate count.
* An *existential verifier* $`V(x,\omega)`$ computes $`f`$ if $`f(x)=1\iff\exists\omega\,V(x,\omega)=1`$; $`\mathsf{NSIZE}(f)`$ is the least gate count (following [CRUZ]).
* An *exact-gap circuit* $`V(x,\omega)`$ has two designated outputs $`(\mathrm{acc},\mathrm{sgn})`$, each a gate, an input, a witness bit or a constant. Its signed gap is $`G_V(x)=\sum_\omega\mathrm{acc}(x,\omega)(-1)^{\mathrm{sgn}(x,\omega)}`$. For $`K\in\mathbb{Z}\setminus\{0\}`$, $`(V,K)`$ computes $`f`$ if $`G_V(x)=K f(x)`$ for all $`x`$. $`\mathsf{GSIZE}_K(f)`$ is the least gate count of such a $`V`$, and $`\mathsf{GSIZE}(f)=\min_{K\ne0}\mathsf{GSIZE}_K(f)`$.

For $`\mathsf M\in\{\mathsf{SIZE},\mathsf{NSIZE},\mathsf{GSIZE}\}`$ and $`T:\mathbb N\to\mathbb R_{\ge0}`$, a language $`L`$ with slices $`f_n`$ lies in $`\mathsf M[T(n)]`$ if $`\mathsf M(f_n)\le T(n)`$ for all sufficiently large $`n`$; $`\mathsf M[O(n)]=\bigcup_{c>0}\mathsf M[cn]`$; and $`\mathsf{GSIZE}[o(n(\log n)^{\sigma})]=\bigcap_{c>0}\mathsf{GSIZE}[c\,n(\log n)^{\sigma}]`$.

Note that the multiplier may depend on the length: $`L\in\mathsf{GSIZE}[T(n)]`$ allows a different $`K_n`$ at each $`n`$. A deterministic circuit with $`s`$ gates is an exact-gap circuit with $`s`$ gates ($`r=0`$, $`\mathrm{acc}=C(x)`$, $`\mathrm{sgn}=0`$, $`K=1`$), so $`\mathsf{GSIZE}(f)\le\mathsf{SIZE}(f)`$.

### 2.5 Target functions

**Definition 2.9 (distinctness and collision).**

* For $`w\ge1`$, $`D_w:\{0,1\}^{n_w}\to\{0,1\}`$ reads $`2^w`$ words of $`2w`$ bits and outputs $`1`$ iff they are pairwise distinct ([MM], `sec:obstruction`). $`D_w^{\otimes t}`$ tests $`t`$ independent lists; a network for it may share structure across lists.
* Following [CRUZ] (`def:ed`): for $`n\ge4`$ let $`w(n)=\max\{w\ge1:n_w\le n\}`$. $`\mathrm{ED}_n`$ applies $`D_{w(n)}`$ to the first $`n_{w(n)}`$ bits and ignores the rest; $`\mathrm{ED}_n\equiv0`$ for $`n<4`$. **Total Collision** is $`\mathsf{COL}_n=1-\mathrm{ED}_n`$, and $`\mathsf{COL}=\bigcup_n\mathsf{COL}_n^{-1}(1)`$.

$`D_w`$ is non-constant for every $`w\ge1`$: the all-zero input has repeats, and the words $`0^w\Vert i`$ for $`i\in\{0,1\}^w`$ are distinct.

**Definition 2.10 (tagged permutations; [GEOM] `def:tag`, [MM] `sec:list`).** For $`h\ge1`$ and $`N=2^h`$, $`\mathrm{Tag}(h,h)`$ takes $`N`$ records $`(j_i,x_i)`$ indexed by $`i\in\{0,1\}^h`$ and $`N`$ payloads $`y_j`$ indexed by $`j\in\{0,1\}^h`$, all of $`h`$ bits. Its value is $`1`$ if $`i\mapsto j_i`$ is a permutation and $`x_i=y_{j_i}`$ for every $`i`$, and $`0`$ otherwise. It has $`3Nh`$ exterior bits.

The universal signed counting tensor $`U_\ell^*`$ of [CIRC] is defined in Section 3.4.
## 3. What we import (hypotheses H1–H6)

This section lists everything the conditional results use from [GEOM], [CIRC] and [MM]. For each item we give **(a)** the source and what it states, **(b)** the exact form we use, and **(c)** the gap between them, if any. We cite sources by file name in the staged archive and LaTeX label; Appendix C gives line numbers. Quotations are copied from the source files and keep the source's symbols (for example $`n`$ where we write $`\ell`$); line breaks, math delimiters, LaTeX emphasis and the capitalization of a quotation's first word have been normalized.

"H1–H6" always includes the sorting statement H5$`'`$, which is listed with H5. Of these, H5 is an adaptation of a proof. The others are statements found in the sources, with two readings that we make explicit: H3 is applied over rings $`\mathbb{F}_p`$ whose prime depends on the instance (H3(c)), and H6 is applied over $`\mathbb{Q}`$ with "ports" read in the multigraph sense (H6(c), Section 3.1).

None of these preprints has been refereed. Section 10 records which of their proofs have been read in detail, by whom, and which have not.

### 3.1 H1 — Ports, and why the case split is exhaustive

**(a) Source.** [GEOM] attaches to each field $`k`$ a class of metric spaces, its *spectral spaces* (`geom/prices.tex`, "The calculus of prices"). For a graph $`G`$ with normalized adjacency matrix (also written $`G`$) on a finite vertex set $`V`$, and a placement $`x:V\to X`$ into a spectral space, put
```math
\mathcal E_G(x)=\frac1{|V|}\sum_{i,j}G_{ij}\,d(x_i,x_j)^2,\qquad \mathcal V(x)=\frac1{|V|^2}\sum_{i,j}d(x_i,x_j)^2 .
```

* [GEOM] `def:ports`: "A field *has ports* if it admits a family of regular, symmetric multigraphs of unbounded order and bounded degree, and a constant $`\gamma`$ such that $`\mathcal V(x)\le\gamma\,\mathcal E_G(x)`$ for every graph in the family and every assignment into a spectral space over the field. Here $`G`$ denotes normalized adjacency. A diagonal arc keeps the walk at its current vertex." We write $`P_{\mathrm{spec}}(\mathbb{Q})`$ for "$`\mathbb{Q}`$ has ports" in this sense.
* [MM] (`mm/list.tex`, before `lem:uniform-demand`) uses a variant that tests only Hadamard spaces: a class of Hadamard spaces has ports if it admits "regular graphs of unbounded order and common bounded degree" with the same inequality for every placement into any space of the class, and "a field has ports when its Hadamard spectral spaces have this property", citing `def:ports`.
* [GEOM] `thm:geometry`: "Every complete geodesic spectral space $`X`$ is $`\mathrm{CAT}(0)`$. In particular every spectral space embeds with prices in such a space, called below a *Hadamard spectral space*."

We write $`P_{\mathrm{Had}}(\mathbb{Q})`$ for: there are a family of regular symmetric multigraphs of unbounded order and bounded degree and a constant $`\gamma`$ with $`\mathcal V(x)\le\gamma\,\mathcal E_G(x)`$ for every placement into a *Hadamard* spectral space over $`\mathbb{Q}`$. This uses the graph class of `def:ports` and the test spaces of [MM]. Since simple regular graphs are a special case of regular symmetric multigraphs, $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$ implies that $`\mathbb{Q}`$ has no ports in [MM]'s sense as well.

**(b) What we use.** Only the following consequence, which we derive.

> **Fact 3.0 (exhaustive split).** Assuming `thm:geometry`, at least one of $`P_{\mathrm{spec}}(\mathbb{Q})`$ and $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$ holds.

*Proof.* Suppose $`P_{\mathrm{Had}}(\mathbb{Q})`$ holds, witnessed by multigraphs $`G`$ and a constant $`\gamma`$. Given any spectral space $`X`$ over $`\mathbb{Q}`$ and placement $`x`$, embed $`X`$ with prices into a Hadamard spectral space $`\widetilde X`$. In [GEOM] the distance between two sites is the price of their binary wire (`geom/prices.tex`), so an embedding with prices preserves $`\mathcal V(x)`$ and $`\mathcal E_G(x)`$, and the inequality transfers from $`\widetilde X`$ to $`X`$ with the same graphs and the same $`\gamma`$. Hence $`P_{\mathrm{spec}}(\mathbb{Q})`$. $`\square`$

Branch B of the main proof assumes $`P_{\mathrm{spec}}(\mathbb{Q})`$. Branch A assumes $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$, which (by the remark above) gives the hypothesis of `lem:uniform-demand` (H6) in [MM]'s own wording, and also in the multigraph form used inside its proof.

**(c) Gaps.** We do not use the claim that port admission depends only on the characteristic ([GEOM] `lem:comparison`), because we work over $`\mathbb{Q}`$ itself, nor the mutual exclusivity of the two branches. `thm:geometry` is one of the results that [CRUZ] reports having only spot-checked (Section 10).

### 3.2 H2 — Compressor identities over $`\mathbb{Q}`$

**(a) Source.** [GEOM] `thm:compressor` ("Iterated compression"), under "Suppose there are ports over $`\mathbb F`$", gives fixed motif templates, a power-of-two degree $`d_0`$, a positive integer $`b_0`$ and a constant $`C_2\ge2`$, with exact expansions satisfying "the same finite system of parameter equations, satisfiable in $`\mathbb F`$". It also bounds the expansion: all intermediate fields have length at most $`C_2^T(W_0+1)`$; each final position uses at most $`C_2^T`$ occurrences of vertices, map entries and fields; and each nonzero map entry contributes "a monomial of parameter degree at most $`C_2^T(W_0+1)`$". Two sentences give ring-universality: "They hold over every commutative unital ring with any assignment satisfying these equations" (`geom/compressor.tex`, in the statement of `thm:conversion`), and "All identities below hold in every commutative unital ring satisfying the fixed equations on the map entries" (before `thm:compressor`). [CIRC] (`circ/compress.tex`) repeats this: "Applying the companion theorems over the prime field gives a solution there, and the identities hold over any commutative unital ring containing a solution", and adds: "In characteristic zero choose the fixed map scalars in $`\mathbb Q`$ and let $`m`$ clear their denominators."

**(b) What we use.** Assume $`P_{\mathrm{spec}}(\mathbb{Q})`$. Fix once and for all a solution of the parameter equations in $`\mathbb{Q}`$ (the prime field of characteristic $`0`$), written as $`L_{\mathrm{sc}}`$ scalars $`\boldsymbol\alpha\in\frac1{m_{\mathrm{comp}}}\mathbb{Z}^{L_{\mathrm{sc}}}`$ with a common denominator $`m_{\mathrm{comp}}\ge1`$. Then the identities hold over $`\mathbb{Q}`$ with $`\boldsymbol\alpha`$, and — since the equations have integer coefficients — for every prime $`p\nmid m_{\mathrm{comp}}`$ the reductions $`\bar{\boldsymbol\alpha}=\boldsymbol\alpha\bmod p`$ satisfy them in $`\mathbb{F}_p`$, with no further condition on $`p`$ (including $`p=2,3`$). We use the structural bounds above with $`T=s_{\mathrm b}`$ blocks (Section 3.5). The theorem applies to networks "of the stated form" (positions of in- and out-degree $`d_0`$ on an indexed loop-free directed base, with translated lane arcs and at least $`Tb_0`$ lane coordinates), not to arbitrary trivalent networks. Besides the local caps, which bound record lengths and denominators in H5, it bounds the total surviving wire width of each term of the expansion, which is what gives the $`dmh^{-2a}`$ term in H5; that form is produced by the stacking step of the descent, and we use `thm:compressor` only inside H5 and through the identities in H3.

**(c) Gaps.** None beyond the statements, which are taken as given. The proof of `thm:compressor` uses `lem:compressor-slots` (`geom/compressor-appendix.tex`), the price calculus of `geom/prices.tex`, and `lem:catzero` from `geom/curvature.tex` (cited in the proof of `lem:motif`).

### 3.3 H3 — The two public clocks

**(a) Source.** [CIRC] `thm:gap` ("Clock gap"), in the RAM model of `circ/gap.tex`. We rename the source's $`n,w,b`$ to $`\ell,W,b_c`$.

*The RAM.* A universal RAM on $`W`$-bit words; "A tick acts on a bounded number of words, can address memory indirectly, and can request one binary guess"; Boolean operations, comparison, shifts and addition take one tick, and multiplication, division, parsing and indexing take $`\mathrm{poly}(W)`$ ticks. It starts with a description of at most $`R`$ words (program, input, advice), padded with zeros to $`R`$ words; all other cells are zero. A path counts if it halts with output one within the cap. For small rational $`b_c,\rho`$:
```math
\ell^\rho\le\log R\le3\ell^\rho,\qquad W=\lceil20\log(\ell R)\rceil,\qquad T_-=\lfloor R\ell^{1-b_c}\rfloor,\qquad T_+=\lceil R\ell^{1+b_c}\rceil.
```
At cap $`T_-`$ the RAM may issue *private jobs*: strings of at most $`\lfloor\ell^{1/2}\rfloor`$ bits handed to a fixed nondeterministic multitape machine with $`\ell^{20}`$ steps per path, at public cost one tick per job and per bit. A *completed success* is an accepting public path together with one accepting private path per job.

*The theorem.* Fix the compressor identities; choose $`0<b_c<1/20`$ small enough for them, then $`0<\rho<b_c`$ small enough. The two parts hold "for all sufficiently large $`n`$, with the private machine fixed in (1)": part (2) supplies a fixed private machine, and part (1) holds for any fixed private machine, in particular that one.

1. *Realizing the smaller clock.* "For any fixed private machine, $`R`$ copies of $`U_n^*`$ realize the number of completed successes at cap $`T_-`$. Pin some slots to bits, pair the rest, and sum over the common bit in each pair. The equality holds over $`\mathbb Z`$." A uniform RAM generates the pairs and pins from $`(\ell,R)`$ and the padded description in $`R\ell\,\mathrm{poly}(W)`$ ticks, with exponent independent of $`b_c,\rho`$; the pairing depends only on $`(\ell,R)`$ and the pins are read from the description.
2. *Simulating the larger clock.* For a RAM computation at cap $`T_+`$ without private jobs, "a uniform procedure with a fixed private machine uses $`o(T_-)`$ public ticks with jobs. Each completed success has a monomial weight in the compressor scalars. Its public path records the exponents, in $`O(w)`$ bits each. Over any commutative unital ring satisfying the compressor identities, the sum of these weights equals the simulated acceptance count in the ring. The procedure takes any simulated description of at most $`R`$ words, including one already in public memory. Its fixed compressor templates use only the names of the scalars."

**(b) What we use.** Both parts as stated, in the following quantifier order: the templates, $`b_c`$, $`\rho`$, the public procedure, the private machine and the threshold on $`\ell`$ are fixed first; then, for every prime $`p\nmid m_{\mathrm{comp}}`$, Part (2) holds over $`\mathbb{F}_p`$ with the scalars $`\bar{\boldsymbol\alpha}`$. We apply it with $`p`$ depending on the instance (up to $`2^{W-1}`$). The evaluation ring $`\mathbb{F}_p`$ need not itself satisfy any ports assumption; ports in characteristic $`0`$ are used only to construct the templates and the rational scalars.

**(c) Gap: uniformity in the ring.** We read Part (2) as saying that the procedure, its private machine and its thresholds are fixed by the templates and the scalar *names*, and that only the final weight identity refers to the ring. The quantifier order of the statement supports this ("Over any commutative unital ring ..." comes after the procedure is fixed), as does the proof in `circ/gap.tex` (each position's local contraction is a sum $`\sum_eN_j(e)\boldsymbol\alpha^{e}`$ of integer counts times monomials, and the total is recovered by a polynomial identity). Both referees of [COMP] who checked this found no dependence on $`|F|`$ or on $`p`$. Still, the original batch argument (`circ/batch.tex`) fixes one finite field, so this uniformity is a reading of [CIRC], not a quoted statement.

### 3.4 H4 — The universal signed counting tensor

**(a) Source.** [CIRC] `sec:model`: "Fix a self-delimiting binary encoding of multitape Turing-machine programs ... An input $`x\in\{0,1\}^n`$ begins with the code of a program. Run the program with read access to all of $`x`$. At each step it may request a fresh private bit and branch on its value. Give each branch $`n^{100}`$ simulated steps. A valid halt returns $`+1`$, $`-1`$ or $`0`$, and a malformed program, an error or a timeout contributes zero." $`U_\ell^*(x)\in\mathbb{Z}`$ is the sum of these outputs over all branches; $`|U_\ell^*(x)|\le2^{\ell^{100}}`$. For the verifier: supply $`x`$ and $`\ell^{100}`$ guess bits; "A deterministic verifier feeds the bits to the program as it requests them and requires every unused bit to be zero. Each computation path therefore has exactly one padded guess string"; the verifier is "a uniform polynomial-size Boolean circuit of bounded fan-in", and each path is weighted by "the positive-output indicator minus the negative-output indicator".

**(b) What we use.** There is an exact-gap circuit in the $`(V_+,V_-)`$ form with $`\mathrm{poly}(\ell)`$ gates whose signed count is $`U_\ell^*`$. By Remark 4.5 and Theorem 4.3 below, there is an absolute constant $`A_0\ge1`$ such that for every $`\ell\ge2`$, $`U_\ell^*`$ is realized by a proper network over $`\{0,1,-1\}`$ with no $`0`$-ary vertices and $`\mathrm{size}_{\mathrm{inc}}\le\ell^{A_0}`$. A batch $`(U_\ell^*)^{\otimes j}`$ is the tensor $`(x^{(1)},\dots,x^{(j)})\mapsto\prod_iU_\ell^*(x^{(i)})`$.

**(c) Gap.** None for the main proof beyond the source's own: the uniform polynomial-size verifier is asserted in [CIRC], not constructed in detail (Section 10.1), and the section's standing ports assumption ("Fix a characteristic $`\chi`$ admitting ports") plays no role in the definition of $`U_\ell^*`$. [COMP] (§0.4, IMP-MODEL, and Proposition II.1.3) described the input tape as having "standard endmarkers"; the source does not say this, so we do not assume it. The one place where a program needs $`\ell`$ (Proposition A.3) writes $`\ell`$ into the chosen input instead.

### 3.5 H5 — The finite-field descent, run over $`\mathbb{Q}`$ up to its last step

This is the only hypothesis that is an *adaptation* rather than a restatement, and it carries most of the weight of Branch B.

**(a) Source.** [GEOM] `prop:oracle-descent` ("Descent with tagged-permutation gates"): "Let the finite field have ports in the sense of Definition [`def:ports`]. There is an $`a\in(0,1)`$ with the following property. Fix $`J\ge2`$. For every sufficiently large $`h`$, put $`N=2^h`$, let $`N\le m\le N^J`$, and let $`G`$ be a normalized trivalent network of size at most $`m`$ with $`e`$ open bits. There is a positive integer $`d`$ with $`\log_2d=O((\log h)^2)`$ and an exact network for $`G^{\otimes d}`$ of size $`O(d(m/h^a+e\,\mathrm{polylog}\,h))`$ whose gates are trivalent except for calls to $`\mathrm{Tag}(h,h)`$. The size charges every incident bit wire, including those at calls."

Its proof (`geom/exact.tex`) stacks $`B=\lceil h^{1/2}\rceil`$ copies of $`G`$ in each of $`\Lambda R_{\mathrm{rep}}`$ lanes, with
```math
s_{\mathrm b}=\lceil2a\log h\rceil,\quad \Lambda=2^{b_0s_{\mathrm b}},\quad B=\lceil h^{1/2}\rceil,\quad R_{\mathrm{rep}}=2^{\lceil4\log h\rceil},\quad d=B\Lambda R_{\mathrm{rep}}
```
(the source writes $`s,L,R`$; we rename them to avoid clashes with the circuit size $`s`$, the number $`L`$ of descent rounds, and the processor count $`R`$),
compresses with `thm:compressor`, encodes each host's local contraction as a self-delimiting record (program key plus operand bits), checks the wiring by sorting and scanning, packs records into rows of $`\lfloor h/2\rfloor`$ bits, and verifies the packing trace with a bit RAM. Its last step ("Each packed row specifies the product of the vertex factors in its records ...") then looks up each row's value in a hardwired table "with constant-sized outputs".

For sorting, `geom/exact.tex` combines `lem:sort-lift` with the stable sort of `geom/width.tex` (one $`\mathrm{Tag}`$ call plus linear size, with "exactly one witness" per valid input–output pair) and concludes, in its own words: for $`N\le l\le N^{O(1)}`$, "a stable sort costs $`O((l+N)h)`$ throughout this range", and "Each valid input and output has a unique witness."

**(b) What we use.** Assume $`P_{\mathrm{spec}}(\mathbb{Q})`$.

> **Hypothesis H5 (descent over $`\mathbb{Q}`$, stopped before the row lookup).** There are constants $`a\in(0,0.02)`$, $`K_{\mathrm{rep}}`$ and $`C_{\mathrm{ex}}>0`$, depending only on the constants of H2, such that for every finite $`S\subset\frac1{m_S}\mathbb{Z}`$ containing $`\{0,1,-1\}`$ and every integer $`J\ge2`$ there are $`h_0(S,J)\ge4`$ and $`C_{\mathrm{pre}}(S,J),C_{\mathrm{req}}(S,J)>0`$ with the following property. Let $`h\ge h_0(S,J)`$, $`N=2^h`$, $`W_{\mathrm{row}}=\lfloor h/2\rfloor`$, $`N\le m\le N^J`$, and let $`G`$ be a normalized network over $`S`$ with $`\mathrm{size}_{\mathrm{inc}}(G)\le m`$ and $`e`$ exterior bits. Then there are
> 1. integers $`d`$ and $`L_{\mathrm{req}}`$ with $`h^{4.5}\le d\le h^{K_{\mathrm{rep}}}`$ and $`1\le L_{\mathrm{req}}\le C_{\mathrm{req}}(S,J)\,Z_*/h`$, where $`Z_*=d(mh^{-2a}+e)`$;
> 2. a function $`v:\{0,1\}^{W_{\mathrm{row}}}\to\mathbb{Z}[1/(m_{\mathrm{comp}}m_S)]`$;
> 3. a network $`\Pi`$ (no free loops or bare wires) whose gates are $`\{0,1\}`$-valued trivalent tables and calls to $`\mathrm{Tag}(h,h)`$, with $`\mathrm{size}_{\mathrm{inc}}(\Pi)\le C_{\mathrm{pre}}(S,J)\,Z_*\,(\log h)^{C_{\mathrm{ex}}}`$, whose exterior bits are the $`de`$ bits $`x`$ of $`G^{\otimes d}`$ together with $`L_{\mathrm{req}}`$ bundles $`u_1,\dots,u_{L_{\mathrm{req}}}`$ of $`W_{\mathrm{row}}`$ bits each,
>
> such that for every $`x\in\{0,1\}^{de}`$,
> ```math
> \sum_{u_1,\dots,u_{L_{\mathrm{req}}}\in\{0,1\}^{W_{\mathrm{row}}}}\mathrm{val}(\Pi)(x;u_1,\dots,u_{L_{\mathrm{req}}})\prod_{i=1}^{L_{\mathrm{req}}}v(u_i)\;=\;\mathrm{val}(G)^{\otimes d}(x)\qquad\text{in }\mathbb{Q}. \qquad\qquad (3.1)
> ```
>
> In the source construction $`d=B\Lambda R_{\mathrm{rep}}`$ with the parameters above, the bundles are the *packed rows* of records, and $`v(u)`$ is the product of the local contractions recorded in row $`u`$ ($`v=1`$ for an empty or malformed row).

We also use the sorting primitive as stated in [GEOM]:

> **H5$`'`$ (stable sorting with unique witnesses; [GEOM] `lem:sort-lift` and `geom/exact.tex`).** Let $`h\ge4`$ (so the base length $`N=2^h\ge16`$, as `lem:sort-lift` requires). For records of $`O_J(h)`$ bits and list lengths $`l`$ with $`N\le l\le N^{J+2}`$, there is a $`\{0,1\}`$-valued network with $`\mathrm{Tag}(h,h)`$ calls (no free loops or bare wires), of $`\mathrm{size}_{\mathrm{inc}}`$ $`O_J((l+N)h)`$, realizing the relation "output is the stable sort of input"; when all sort keys are distinct, each valid input–output pair has exactly one internal witness.

**(c) Gap.** H5 is not stated anywhere in the sources: the source proposition is stated over a finite field and its conclusion includes the final lookup. H5 is our reading of the proof over $`\mathbb{Q}`$, stopped one step early. It differs from the source in six ways: $`\mathbb{Q}`$ with a fixed finite alphabet replaces a finite field; the construction stops before the lookup and exposes the packed rows; sizes are measured by $`\mathrm{size}_{\mathrm{inc}}`$ (the source's convention, up to a constant factor); the size bound is the finer one the proof establishes, $`Z_*\,\mathrm{polylog}\,h`$ with $`Z_*=d(mh^{-2a}+e)`$ and with $`a<0.02`$ chosen as in the proof ("Fix $`a<0.02`$ small enough ..."), whereas the stated bound is $`O(d(m/h^a+e\,\mathrm{polylog}\,h))`$, which the proof's last sentence derives from the finer one; the bounds $`h^{4.5}\le d\le h^{K_{\mathrm{rep}}}`$ are taken from the proof ($`B\ge h^{1/2}`$, $`R_{\mathrm{rep}}\ge h^4`$; Lemma 6.4(A)), where the statement has only $`\log_2d=O((\log h)^2)`$, and so is the row count $`L_{\mathrm{req}}=O(Z_*/h)`$ (the host allocations fill $`O(Z_*/h^9+1)`$ bins of $`h^8`$ rows, and each bin's records are packed into a fixed array of $`O(h^8)`$ rows of $`\lfloor h/2\rfloor`$ bits, giving $`O(Z_*/h+h^8)`$ packed rows, with $`h^8\le Z_*/h`$ because $`m\ge2^h`$); and the constants are asserted uniformly in $`m`$ and $`G`$ for each alphabet, as the source asserts its bounds "uniform in $`m`$ and $`G`$". Two conventions are ours: we require $`L_{\mathrm{req}}\ge1`$ (pad with one empty row if needed) and we set $`v=1`$ on strings that are not valid rows; neither affects (3.1). The following observations support the reading.

1. The proof invokes the finite field explicitly in two places (we found no other use, but the proof is terse): leaf labels "for the original trivalent factor over the fixed finite field" (needed so that labels have constant length), and the final table lookup "with constant-sized outputs". With entries in a fixed finite $`S`$ there are at most $`|S|^8+|S|^4+|S|^2+|S|`$ tables of arity at most $`3`$, so labels again take $`O_S(1)`$ bits; this affects only the threshold $`h_0(S,J)`$, which is why $`a`$ need not depend on $`S`$. The lookup is excluded from H5 and replaced by Proposition 6.2.
2. `thm:compressor` is stated for any field with ports, and its identities hold over every commutative ring satisfying the parameter equations (H2).
3. The remaining stages are Boolean checks — key construction, layout selection ("To count each history exactly once, select one layout pattern, check all its guesses, and set the guesses for the other patterns to zero"), sorting, matching, packing and trace verification — each of which "has a unique valid completion or is used as its exact relation tensor". This is what makes (3.1) an identity.
4. *Denominators.* By the caps of `thm:compressor` with $`T=s_{\mathrm b}`$ and $`W_0=B`$, each record has at most $`C_2^{s_{\mathrm b}}`$ leaves, each a $`B`$-fold product of entries of $`S`$ (denominator dividing $`m_S^B`$), and at most $`C_2^{s_{\mathrm b}}`$ map entries, each a monomial in $`\boldsymbol\alpha`$ of degree at most $`C_2^{s_{\mathrm b}}(B+1)`$ (denominator dividing $`m_{\mathrm{comp}}^{C_2^{s_{\mathrm b}}(B+1)}`$); a row has at most $`W_{\mathrm{row}}`$ records. So $`v(u)`$ has denominator dividing $`(m_{\mathrm{comp}}m_S)^{\lceil E\rceil}`$ with $`E=h(C_2^{2s_{\mathrm b}}(B+1)+C_2^{s_{\mathrm b}}B)=O(h^{1.7})`$, using $`C_2^{s_{\mathrm b}}=O(h^{0.1})`$ (`geom/exact.tex`: "Fix $`a<0.02`$ small enough that all preceding $`2^{O(s)}\operatorname{polylog}h`$ bounds are $`O(h^{.1})`$"). Only the membership $`v(u)\in\mathbb{Z}[1/(m_{\mathrm{comp}}m_S)]`$ is used later.

Both referees of [COMP] found no other use of finiteness, and found the multiplicity bookkeeping consistent (`geom/compressor-appendix.tex` separates bases by tag offsets; the layout is chosen after term selection with a tie rule; padding is accounted for separately). But the identity (3.1) rests on short passages of a terse proof, read in a setting the source does not address. **We therefore treat H5 as a hypothesis.** We state it as an identity of tensors, rather than as a bijection of witnesses, because that is all Proposition 6.2 needs. Theorem 6.5 is stated for every finite $`S`$, but the main theorem and Corollary 7.1 need only two alphabets, $`S=\{0,1,-1\}`$ and $`S=\{0,1,-1,2\}`$, both with $`J=4`$. The uniformity of the exponents $`a`$, $`K_{\mathrm{rep}}`$ and $`C_{\mathrm{ex}}`$ over all alphabets $`S`$ and all $`J`$ is also part of the adaptation (the source fixes one finite field); the main theorem needs it only for the two alphabets just named. $`K_{\mathrm{rep}}`$ in H5 is an assumed cap; Lemma 6.4(A) computes that the source's $`d=B\Lambda R_{\mathrm{rep}}`$ meets it with $`K_{\mathrm{rep}}=\frac{11}2+(2a+\frac12)b_0`$. H5$`'`$, by contrast, is a consequence of two source constructions (`lem:sort-lift` and the stable sort of `geom/width.tex`), as `geom/exact.tex` states; it is Boolean. The section of `geom/width.tex` containing that stable sort opens with a standing finite-field convention ("Fix the finite field ..."), but the sort itself uses only $`\{0,1\}`$-valued tables and $`\mathrm{Tag}`$ calls.

### 3.6 H6 — Routing without ports

**(a) Source.** [MM] `lem:uniform-demand` ("Uniform destinations"): "Let the field have no ports. Consider a fixed trivalent topology with $`r`$ input bits and $`r`$ output bits. Suppose that for every permutation in the support of a distribution, some choice of vertex tables realizes the $`r`$ independent wires joining each input to its assigned output. If each input has a uniform destination on a set of $`q\ge2`$ outputs, the topology has size $`\Omega(r\sqrt{\log q})`$. The destination sets may depend on the input." ("No ports" is in [MM]'s sense, with regular graphs and Hadamard spectral spaces; our $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$ implies it, Section 3.1.) Its proof uses the product theorem `prod:main` and the graph-entropy bound `cor:graph-entropy` of [CIRC] (`circ/product.tex`, `circ/entropy.tex`) and the closure properties of Hadamard spectral spaces (`mm/background.tex`).

**(b) What we use.** The lemma with the field $`\mathbb{Q}`$, through the following consequence.

> **Lemma 3.1 (no-ports volume bound; conditional on H6).** Assume $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$. There are $`c_1>0`$ and $`w_1\ge2`$ such that for all $`w\ge w_1`$ and all $`t\ge1`$, every proper network over $`\mathbb{Q}`$ realizing $`D_w^{\otimes t}`$ has volume at least $`c_1\,t\,n_w\sqrt w`$. Every network over $`\mathbb{Q}`$ (free loops and bare wires allowed) realizing $`D_w^{\otimes t}`$ has volume at least $`\frac{c_1}3t\,n_w\sqrt w`$.

*Proof.* Let $`\mathcal N`$ be a proper network for $`D_w^{\otimes t}`$ of volume $`V`$. Lemma 6.3 below (with $`\gamma=1`$; it uses no import) gives a proper network for $`\mathrm{Tag}(h,h)^{\otimes t}`$ with $`\mathrm{size}_{\mathrm{inc}}\le4V+39tNh`$. Attach a unary pin to every tag bit, $`tNh`$ of them, adding $`2tNh`$. For each choice of one permutation $`\pi_\tau`$ per list, set the pin tables to the bits of $`\pi_\tau`$; the remaining network then realizes the identity wires joining payload bit $`b`$ of record $`i`$ in list $`\tau`$ to bit $`b`$ of payload position $`\pi_\tau(i)`$. This is one fixed trivalent topology with $`r=tNh`$ inputs and $`r`$ outputs. With the $`\pi_\tau`$ independent and uniform, each input bit has a uniform destination among $`q=N`$ outputs. The size in [MM] counts vertices and exterior bits (`sec:obstruction`), which is at most $`\mathrm{size}_{\mathrm{inc}}`$. By `lem:uniform-demand`, for $`h`$ large enough,
```math
4V+41\,tNh\ \ge\ c\,tNh\sqrt h .
```
For $`h`$ large this gives $`V\ge\frac c8tNh^{3/2}`$. Since $`n_w\sqrt w=4(h+1)N\sqrt{h+1}\le12\,Nh^{3/2}`$ for $`h\ge1`$, we get $`V\ge\frac c{96}t\,n_w\sqrt w`$, so $`c_1=c/96`$ will do. The last sentence follows from Fact 2.3. $`\square`$

[MM] makes the same deduction in a finite field (`mm/list.tex`, after the proof of `lem:uniform-demand`: "By Lemma [`lem:uniform-demand`], $`2V+O(tNh)\ge c\,tNh\sqrt h`$ ... uniformly in $`t`$").

**(c) Gaps.** (i) [MM] states and uses the lemma in proving `thm:many`, a theorem about a fixed finite field, and the preceding section of [MM], which contains `thm:many`, opens with "Fix a finite field \(k\)" (`mm/obstruction.tex`), so one could read a standing finite-field convention into it. But the lemma's own statement says "the field", it appears in a subsection titled "Fields without ports" (as opposed to the later "Finite fields with ports"), and its proof uses only prices, the closure properties of Hadamard spectral spaces, the cited [CIRC] results and minimax, none of which uses finiteness. Applying it to $`\mathbb{Q}`$ is therefore our reading of its scope, which the proof supports. (ii) [MM]'s definition speaks of "regular graphs", while the graph constructions inside the cited entropy results allow holding arcs and parallel arcs (`circ/entropy.tex`). Because our hypothesis $`\neg P_{\mathrm{Had}}(\mathbb{Q})`$ is stated for the larger class of regular symmetric multigraphs, it supplies "no ports" in either reading, so this difference does not affect us. (iii) Our own deduction in this branch uses `thm:geometry` only through Fact 3.0, but [MM]'s proof of `lem:uniform-demand` also relies on it: `mm/background.tex` cites `thm:geometry` for the embedding of spectral spaces into complete $`\mathrm{CAT}(0)`$ spectral spaces.

### 3.7 Used only for comparison: `thm:many`

[MM] `thm:many` ("Volume of list distinctness"): for a fixed finite field $`k`$ there is $`\sigma_k>0`$ such that for all sufficiently large $`w`$ and every $`1\le t\le2^w`$, $`\mathrm{vol}_k(D_w^{\otimes t})>t\,n_w w^{\sigma_k}`$. No proof in this paper uses it. It appears in Sections 1.2, 8 (Remark 8.3) and 9 to say what fixed-prime reduction already gives.
## 4. Tools from the companion manuscript

The results in this section are unconditional. They are proved in full in Part I of the companion manuscript [COMP] (Lemma I.3.3, Theorem I.3.4, Corollary I.3.4a, Lemma I.3.5, Remark I.3.1a), which is unrefereed; both referees of [COMP] re-derived them and found them correct. We give the statements we need and short proofs that show where each bound comes from; [COMP] has the case analysis in full.

How much of this the main theorem needs is limited. It uses them in two places: in H4, where Remark 4.5 and Theorem 4.3 give the initial network for $`U_\ell^*`$, and through Lemma 8.1, which says that a circuit with $`s`$ gates for $`\mathsf{COL}_n`$ or $`\mathrm{ED}_n`$ gives a network for $`D_{w(n)}`$ over $`\{0,1,-1\}`$, up to one scalar, of volume at most $`c_0(s+n_w)`$, where $`c_0=10`$; any absolute constant $`c_0`$ would do. The multiplier bound $`|K'|\le2^{r'}`$ is used only inside the complementation step (Lemma 4.4), so for $`\mathrm{ED}_n`$ it is not needed at all. The descent never uses a bound on the multiplier: Theorem 6.5 derives one from the network itself.

**Lemma 4.1 (witness pruning).** Let $`(V,K)`$ be an $`s`$-gate exact-gap circuit computing a non-constant $`f`$. Deleting dead gates (those with no path to $`\mathrm{acc}`$ or $`\mathrm{sgn}`$) and the $`u`$ unread witness bits gives an exact-gap circuit $`V'`$ with $`s'\le s`$ gates and $`r'\le s'+1`$ witness bits, computing $`f`$ with multiplier $`K'=K/2^{u}\in\mathbb{Z}\setminus\{0\}`$, where $`1\le|K'|\le2^{r'}\le2^{s+1}`$.

*Proof sketch.* Deleting dead gates changes nothing. Each unread witness bit doubles every term, so $`G_V=2^uG_{V'}`$; evaluating at an $`x^*`$ with $`f(x^*)=1`$ shows $`2^u\mid K`$ and $`|K'|=|G_{V'}(x^*)|\le2^{r'}`$. The $`s'`$ live gates have $`2s'`$ input pins and there are $`2`$ output pins; every live gate is read at least once, so at most $`s'+2`$ reads go to inputs and witnesses. Since $`f`$ is non-constant, at least one input is read, so $`r'\le s'+1`$. $`\square`$

**Theorem 4.2 (forward conversion).** Let $`f:\{0,1\}^n\to\{0,1\}`$ be non-constant and let $`(V,K)`$ compute $`f`$ with $`s`$ gates. There are a divisor $`K'\mid K`$ with $`1\le|K'|\le2^{s+1}`$ and a proper network $`\widetilde{\mathcal G}`$ over $`\{0,1,-1\}`$, **with no $`0`$-ary vertices**, realizing $`K'\cdot f`$, with
```math
v(\widetilde{\mathcal G})\le2s+\lceil n/3\rceil+2,\qquad\mathrm{vol}(\widetilde{\mathcal G})\le5s+\lceil4n/3\rceil+5 .
```
Adjoining one $`0`$-ary vertex with table $`1/K'`$ (none if $`|K'|=1`$, putting the sign into the output table) gives a proper network realizing $`f`$ with at most one more vertex and volume at most $`5s+\lceil4n/3\rceil+6`$.

*Proof sketch.* Prune as in Lemma 4.1. Build the network gate by gate: each used witness bit gets a source table (an all-ones unary table, $`E_2`$ or $`E_3`$, according to how often it is read), whose wire is summed; each live gate becomes a table enforcing $`z_{\mathrm{out}}=\mathrm{op}(z_1,z_2)`$; each signal read $`k\ge2`$ times is fanned out by ternary equality tables $`E_3`$; unused inputs are absorbed into all-ones tables of arity at most $`3`$; and the outputs feed one table $`T_{\mathrm{out}}(a,b)=a\cdot(-1)^b`$ of arity at most $`2`$. Every table has arity at least $`1`$. Because the circuit is acyclic, for fixed $`x`$ the wire assignments consistent with the gate and fan-out tables are in bijection with all witnesses $`\omega`$; each carries the weight $`\mathrm{acc}(x,\omega)(-1)^{\mathrm{sgn}(x,\omega)}`$, which is nonzero exactly for accepting witnesses. So the value is $`G_{V'}(x)=K'f(x)`$. The vertex count follows from the read bound in Lemma 4.1. For the volume, $`T_{\mathrm{out}}`$ has arity at most $`2`$, so (2.1) gives $`2w_{\mathrm{int}}+n\le3v-1`$ and $`\mathrm{vol}\le\lfloor(5v+n-1)/2\rfloor`$, which with the vertex bound gives $`5s+\lceil4n/3\rceil+5`$ (checking the three residues of $`n`$ modulo $`3`$). $`\square`$

**Theorem 4.3 (signed version).** Let $`V`$ be any $`s`$-gate exact-gap circuit on $`n\ge1`$ inputs and $`r`$ witnesses, with no assumption on $`G_V`$. There is a proper network over $`\{0,1,-1\}`$ with no $`0`$-ary vertices realizing the integer-valued function $`G_V`$, with $`\mathrm{vol}\le5s+\lfloor5r/2\rfloor+\lceil4n/3\rceil+8`$ and $`\mathrm{size}_{\mathrm{inc}}\le2\,\mathrm{vol}`$.

*Proof sketch.* As in Theorem 4.2, but unread witnesses are not divided out: each contributes a binary all-ones table joined to itself by a self-loop, which contributes the factor $`2`$. (This is why proper networks must allow self-loops.) If both outputs are constants, $`G_V=2^r\,\mathrm{acc}(-1)^{\mathrm{sgn}}`$ is constant: partition the $`n`$ inputs into $`\lceil n/3\rceil`$ tables of arity at most $`3`$, one carrying the constant $`\mathrm{acc}(-1)^{\mathrm{sgn}}\in\{0,\pm1\}`$ and the rest all-ones, and add $`r`$ self-loop widgets. $`\square`$

**Lemma 4.4 (complementation preserving the multiplier).** In the setting of Lemma 4.1, $`\mathsf{GSIZE}_{K'}(1-f)\le s'+r'+4\le2s+5`$.

*Proof sketch.* Add one branch bit $`b`$. On $`b=0`$, accept iff $`\omega<|K'|`$ (a comparison with a constant, at most $`r'`$ gates) with sign $`\mathbb{1}[K'<0]`$; this contributes $`K'`$. On $`b=1`$, run $`V'`$ with the sign flipped; this contributes $`-K'f(x)`$. The total is $`K'(1-f(x))`$. $`\square`$

**Remark 4.5 (two output conventions).** In the alternative convention each witness contributes $`V_+(x,\omega)-V_-(x,\omega)\in\{-1,0,1\}`$. Setting $`\mathrm{acc}=V_+\oplus V_-`$ and $`\mathrm{sgn}=V_-`$ converts such a circuit to ours with one extra gate, since $`(V_+\oplus V_-)(-1)^{V_-}=V_+-V_-`$ on $`\{0,1\}^2`$. The reverse direction ($`V_+=\mathrm{acc}\wedge\neg\mathrm{sgn}`$, $`V_-=\mathrm{acc}\wedge\mathrm{sgn}`$) costs two gates.

These results give the bridge from circuits to networks used in Section 8, and the initial network for $`U_\ell^*`$ in H4.
## 5. A characteristic-zero batch lower bound (Route 2)

[CIRC] proves `thm:batches`: under its standing assumption that the characteristic admits ports, over a *fixed finite field* $`F`$ of that characteristic, a network realizing $`(U_\ell^*)^{\otimes j}`$ has volume greater than $`j\ell^{1+\delta}`$. Its proof (`circ/batch.tex`) substitutes a hypothetical small network for groups of processors in the wiring of `thm:gap`(1), lets an evaluator count the substituted network's assignments in $`F`$, and compresses that evaluator with `thm:gap`(2) so that the original program can run it and add one. We need the same conclusion over $`\mathbb{Q}`$, for networks whose entries may have huge numerators and denominators. Appendix A explains why evaluating such a network over $`\mathbb{Z}`$ directly does not work. Instead we reduce modulo a prime $`p`$ that is chosen after the network and supplied as advice.

### 5.1 Choosing the prime

Let $`\vartheta(x)=\sum_{q\le x}\ln q`$ over primes $`q`$, and $`\mathrm{rad}(Q)=\prod_{q\mid Q}q`$.

**Lemma 5.1 (unconditional).** (1) $`\vartheta(x)\ge x/4`$ for every real $`x\ge1000`$. (2) For every integer $`Q\ge1`$, the least prime $`p\nmid Q`$ satisfies
```math
p\le\max\big(1000,\,4\ln\mathrm{rad}(Q)+1\big)\le1000+3\log\mathrm{rad}(Q).
```

*Proof.* (1) Let $`\psi(x)=\sum_{q^k\le x}\ln q`$. For $`k\ge1`$, $`\binom{2k}{k}\ge4^k/(2k+1)`$, and $`\binom{2k}{k}`$ divides $`\mathrm{lcm}(1,\dots,2k)`$ because each Legendre summand $`\lfloor2k/q^i\rfloor-2\lfloor k/q^i\rfloor`$ is $`0`$ or $`1`$; hence $`\psi(2k)\ge k\ln4-\ln(2k+1)`$. With $`k=\lfloor x/2\rfloor`$ this gives $`\psi(x)\ge(x-2)\ln2-\ln(x+1)`$ for $`x\ge2`$. Primes with $`q^2\le x`$ contribute at most $`\ln x`$ each to $`\psi-\vartheta`$, so $`\psi(x)-\vartheta(x)\le\sqrt x\ln x`$. Using $`0.691<\ln2<0.70`$, for $`x\ge1000`$ we have $`2\ln2/x<0.0014`$, $`\ln(x+1)/x<0.007`$ and $`\ln x/\sqrt x<0.226`$ (both functions decrease for $`x\ge1000`$), whose sum $`0.2344`$ is less than $`\ln2-\frac14>0.441`$. Hence $`\vartheta(x)>x/4`$.
(2) Every prime below $`p`$ divides $`\mathrm{rad}(Q)`$, so $`\vartheta(p-1)\le\ln\mathrm{rad}(Q)`$. If $`p>1000`$, part (1) at $`p-1`$ gives $`p\le4\ln\mathrm{rad}(Q)+1`$. Finally $`4\ln2<3`$. $`\square`$

### 5.2 The theorem

Fix, under $`P_{\mathrm{spec}}(\mathbb{Q})`$, the compressor scalars $`\boldsymbol\alpha\in\frac1{m_{\mathrm{comp}}}\mathbb{Z}^{L_{\mathrm{sc}}}`$ of H2. For $`\ell`$ and $`j`$ put
```math
R=j\cdot2^{\lceil\ell^\rho\rceil},\qquad W=\lceil20\log(\ell R)\rceil ,
```
the processor count and word size used below. (In this section $`R`$ always means this processor count, never the ring of Section 2.1.)

> **Theorem 5.2 (batch lower bound over $`\mathbb{Q}`$; conditional on H2, H3, H4 and $`P_{\mathrm{spec}}(\mathbb{Q})`$).** There are rational constants $`0<b_c<1/20`$, $`0<\delta<b_c/2`$, $`0<\rho<b_c`$, $`0<\xi<\rho`$ and a threshold $`\ell_0\ge2`$, depending only on the constants of H2–H4, such that the following holds for every $`\ell\ge\ell_0`$ and every $`1\le j\le2^{\ell^\xi}`$. Let $`\mathcal B`$ be a network over $`\mathbb{Q}`$ (free loops and bare wires allowed) realizing $`(U_\ell^*)^{\otimes j}`$. Suppose that some prime $`p<2^{W-1}`$ divides neither $`m_{\mathrm{comp}}`$ nor the reduced denominator of any entry of $`\mathcal B`$. (Numerators are unrestricted.) Then
> ```math
> \mathrm{vol}(\mathcal B)>j\ell^{1+\delta}.
> ```

So $`\mathcal B`$ is expensive unless *every* prime below $`2^{W-1}`$ divides $`m_{\mathrm{comp}}`$ or one of $`\mathcal B`$'s own denominators. Two convenient sufficient conditions follow from Lemma 5.1.

> **Corollary 5.3.** (a) The hypothesis of Theorem 5.2 holds (for all $`\ell\ge2`$) whenever there is a positive integer $`Q_0`$ with $`m_{\mathrm{comp}}\mid Q_0`$, all entries of $`\mathcal B`$ in $`\mathbb{Z}[1/Q_0]`$, and $`\log\mathrm{rad}(Q_0)\le2^{19\ell^\rho}`$. (b) There is $`\ell_1\ge\ell_0`$ such that for $`\ell\ge\ell_1`$ and $`1\le j\le2^{\ell^\xi}`$, every network over $`\mathbb{Q}`$ realizing $`(U_\ell^*)^{\otimes j}`$ whose entries all have denominator bit length at most $`2^{18\ell^\rho}`$ has volume greater than $`j\ell^{1+\delta}`$.

*Proof.* (a) Since $`R\ge j2^{\ell^\rho}`$, $`W\ge20(\log\ell+\log j+\ell^\rho)`$. Lemma 5.1 gives a prime $`p\nmid Q_0`$ with $`p\le1000+3\cdot2^{19\ell^\rho}<2^{10+19\ell^\rho}`$, so $`W-\log p>\ell^\rho+20\log\ell+20\log j-10>10`$ for $`\ell\ge2`$, and $`p<2^{W-10}`$. Such a $`p`$ divides neither $`m_{\mathrm{comp}}`$ nor any denominator. (b) Suppose the volume is at most $`j\ell^{1+\delta}`$; then there are at most $`8j\ell^{1+\delta}`$ entries, and with $`Q_0=m_{\mathrm{comp}}\prod q_{v,\omega}`$ (the product of all reduced denominators),
```math
\log Q_0\le\log m_{\mathrm{comp}}+8\ell^{1+\delta}2^{\ell^\xi}\cdot2^{18\ell^\rho}\le2^{19\ell^\rho}
```
for large $`\ell`$, since $`\xi<\rho`$. By (a) and Theorem 5.2 the volume exceeds $`j\ell^{1+\delta}`$, a contradiction. $`\square`$

The radical bound in (a) is only a sufficient condition; Remark B.2 discusses what can exhaust the hypothesis.

### 5.3 Proof of Theorem 5.2

**Step 1: constants and programs, fixed before $`\ell,j,\mathcal B,p`$.** The order matters, because programs written later may refer to constants fixed earlier but not conversely.

* (a) Fix $`\boldsymbol\alpha`$, $`m_{\mathrm{comp}}`$, $`L_{\mathrm{sc}}`$ and the templates of H2.
* (b) Fix rational $`b_c\in(0,1/20)`$ small enough for `thm:gap`, and rational $`\delta\in(0,b_c/2)`$. Let $`e_{\mathrm{gen}}\ge1`$ be the exponent of $`W`$ in the wiring generator of `thm:gap`(1) (independent of $`b_c,\rho`$; `circ/gap.tex` adds "All word-cost exponents here are independent of the program, $`b`$ and $`\rho`$", and the private machine of part (2) is built from the fixed templates alone, so $`e_{\mathrm{gen}}`$ can be fixed before that machine is chosen in (c)), and let $`e_{\mathrm{eval}}\ge1`$ bound the exponent of $`W`$ in the parsing, indexing and modular arithmetic of Step 4 (shift-and-add multiplication modulo $`p`$ uses exponent $`1`$). Put $`e_E=\max(e_{\mathrm{gen}},e_{\mathrm{eval}},2)`$.
* (c) Fix rational $`\rho\in(0,b_c)`$ small enough for `thm:gap` and with $`\delta+e_E\rho<b_c`$; fix rational $`\xi\in(0,\rho)`$; and fix the private machine of `thm:gap`(2). By H3(c) none of these depends on the ring in which the weights are evaluated.
* (d) Fix the evaluator program $`E`$ of Step 4. It has constant length $`|E|`$ and stores $`|E|`$ in one reserved word of its own code; writing that number into the slot does not change the program's length, so there is no circularity.
* (e) Fix the diagonal program $`P_{\mathrm{diag}}`$ of Step 5. It contains the code of $`E`$ as a constant array, and its own length $`H=|P_{\mathrm{diag}}|`$ in a reserved word, by the same device.
* (f) Fix $`\ell_0\ge2`$ so large that for all $`\ell\ge\ell_0`$ and $`1\le j\le2^{\ell^\xi}`$: `thm:gap` applies; $`\ell^\rho\le\log R\le3\ell^\rho`$ (since $`\log R\le\ell^\xi+\ell^\rho+1`$); the descriptions below fit in $`R`$ words; and the running-time bounds in Steps 4 and 5 hold.

**Step 2: the prime and the reduced network.** Suppose, for contradiction, that $`\mathcal B`$ and $`p`$ are as in the statement and $`V:=\mathrm{vol}(\mathcal B)\le j\ell^{1+\delta}`$. Then $`2p<2^W`$. Let $`\mathbb{Z}_{(p)}`$ be the rationals whose reduced denominator is prime to $`p`$; reduction modulo $`p`$ is a ring homomorphism $`\pi_p:\mathbb{Z}_{(p)}\to\mathbb{F}_p`$, and every entry of $`\mathcal B`$ lies in $`\mathbb{Z}_{(p)}`$. Because $`p\nmid m_{\mathrm{comp}}`$, also $`\boldsymbol\alpha\in\mathbb{Z}_{(p)}^{L_{\mathrm{sc}}}`$, and $`\bar{\boldsymbol\alpha}=\pi_p(\boldsymbol\alpha)`$ satisfies the compressor equations in $`\mathbb{F}_p`$ (H2), so `thm:gap`(2) applies over $`\mathbb{F}_p`$ with these scalars. By Fact 2.4, $`\overline{\mathcal B}=\pi_p(\mathcal B)`$ has the same topology and volume and realizes $`(U_\ell^*\bmod p)^{\otimes j}`$ over $`\mathbb{F}_p`$; free loops contribute $`2\bmod p`$ (which is $`0`$ when $`p=2`$, correctly).

**Step 3: unsigned counts.** `thm:gap`(1) counts "paths that halt with output one" (`circ/gap.tex`), and in its wiring every processor's program outputs $`+1`$ or $`0`$, never $`-1`$. So for every description $`D`$ of at most $`R`$ words, the wiring of $`R`$ copies of $`U_\ell^*`$ contracts over $`\mathbb{Z}`$ to the nonnegative integer
```math
Z(D)=\#\{\text{completed successes at cap }T_-\text{ of the program described by }D\}.
```

**Step 4: the evaluator $`E`$.** Elements of $`\mathbb{F}_p`$ are stored as integers in $`\{0,\dots,p-1\}`$, one word each. Since $`2p<2^W`$, addition modulo $`p`$ (add, compare, subtract) never overflows; multiplication modulo $`p`$ by shift-and-add takes $`O(W)`$ ticks; and $`\bar\alpha_i^{E_i}`$ for an $`O(W)`$-bit exponent takes $`O(W^2)`$ ticks by repeated squaring, with $`0^0=1`$. To *output a residue* $`u\in\{0,\dots,p-1\}`$ as a count, the program guesses $`k_p=\lceil\log p\rceil`$ bits forming $`g<2^{k_p}`$ and accepts iff $`g<u`$; exactly $`u`$ guess strings accept.

*Layout of* $`D`$ ($`R`$ words). Words $`0..H-1`$ hold the code of $`P_{\mathrm{diag}}`$. Words $`H..H+4+L_{\mathrm{sc}}`$ hold a header: the active length $`A_D`$, then $`\ell,R,j,p`$, then $`\bar\alpha_1,\dots,\bar\alpha_{L_{\mathrm{sc}}}`$. Words up to $`A_D-1`$ hold an indexed description of $`\overline{\mathcal B}`$ (its counts, incidence lists, bare-wire pairs, and at most $`8`$ entries per vertex, each one word). The rest are zeros. $`A_D=O(V)+O(1)\le R/10`$ for $`\ell\ge\ell_0`$.

*Layout of* $`D_{\mathrm{sim}}`$ ($`R`$ words). Words $`0..|E|-1`$ hold the code of $`E`$; word $`|E|`$ holds $`A_D`$; word $`|E|+1`$ holds $`H`$; words $`|E|+2..|E|+1+A_D`$ hold a copy of $`D[0..A_D-1]`$; the rest are zeros.

*What $`E`$ does on $`D_{\mathrm{sim}}`$.* Using its own length $`|E|`$, it reads $`A_D`$ and $`H`$, then the header and the description of $`\overline{\mathcal B}`$ from the copy of $`D`$. It runs the wiring generator of `thm:gap`(1) for $`(\ell,R)`$, feeding it word $`i`$ of the copy for $`i<A_D`$ and $`0`$ beyond, which reproduces exactly the pins and pairs for the zero-padded description $`D`$ ($`O(R\ell W^{e_{\mathrm{gen}}})`$ ticks). In that wiring it replaces each of the $`R/j`$ groups of $`j`$ processors by a copy of $`\overline{\mathcal B}`$. It then guesses one bit per paired link, per internal wire and per free loop of every copy, rejects if a bare wire joins unequal bits, multiplies the selected entries modulo $`p`$ into an accumulator $`u`$ (starting at $`1`$), and finally outputs $`u`$ as a count. Its running time is
```math
O\big(R\ell W^{e_{\mathrm{gen}}}+(R/j)\,V\,W^{e_{\mathrm{eval}}}+W\big)=O\big(R\ell^{1+\delta}W^{e_E}\big)<T_+,
```
since $`W=\Theta(\ell^\rho)`$ and $`\delta+e_E\rho<b_c`$; it issues no private jobs. Summing over its guesses, the number of accepting paths is congruent modulo $`p`$ to the contraction of the substituted wiring over $`\mathbb{F}_p`$. Because $`\mathcal B`$ realizes $`(U_\ell^*)^{\otimes j}`$ exactly, that contraction is $`\pi_p`$ of the contraction of the original wiring, which is $`Z(D)`$. Hence
```math
\#E(D_{\mathrm{sim}})\equiv Z(D)\pmod p. \qquad\qquad (5.1)
```

**Step 5: the diagonal.** $`P_{\mathrm{diag}}`$ starts with one binary branch. On branch $`1`$ it halts with output $`1`$. On branch $`2`$ it reads its header (using the constant $`H`$), writes $`D_{\mathrm{sim}}`$ word by word into a fresh region of public memory ($`O(R)`$ ticks), keeps $`p`$ and $`\bar{\boldsymbol\alpha}`$ in reserved words outside the workspace of the simulation (memory beyond the description is zero-initialized and the arrays used are of size $`R\ell^{O(1)}`$, so disjoint regions are available), and calls the procedure of `thm:gap`(2) on this in-memory description — permitted, since that procedure "takes any simulated description of at most $`R`$ words, including one already in public memory". On each public path of the simulation that is about to accept, it reads the exponents $`(E_1,\dots,E_{L_{\mathrm{sc}}})`$ recorded on that path, computes $`v=\prod_i\bar\alpha_i^{E_i}\bmod p`$ in $`O(W^2)`$ ticks, and then outputs $`v`$ as a count by the guess test, issuing no further jobs. (The public machine cannot see whether its private jobs accept; it does not need to. If the jobs issued on that path have $`M`$ accepting completions in total, this produces $`vM`$ completed successes, so every completed success of the simulation is counted with its weight $`v`$, as in `circ/batch.tex`.) Its public time is $`O(R)+o(T_-)+O(W^2)<T_-`$.

By `thm:gap`(1) applied to $`D`$ (Step 3), $`Z(D)=1+\#\mathrm{branch}_2(D)`$, where $`\#\mathrm{branch}_2(D)`$ counts the completed successes through branch 2. By `thm:gap`(2) over $`\mathbb{F}_p`$, the sum of the weights over the simulation's completed successes equals $`\#E(D_{\mathrm{sim}})`$ in $`\mathbb{F}_p`$, so $`\#\mathrm{branch}_2(D)\equiv\#E(D_{\mathrm{sim}})\pmod p`$. With (5.1),
```math
Z(D)\equiv1+Z(D)\pmod p,
```
a contradiction. Hence $`\mathrm{vol}(\mathcal B)>j\ell^{1+\delta}`$. $`\square`$

**Remarks on the proof.** (i) The prime $`p`$ and the reduced entries are supplied in the advice $`D`$; nothing about computing them is charged to the RAM, which is legitimate because the diagonal argument only needs $`D`$ to exist. (ii) The only change from `circ/batch.tex` is that the field is $`\mathbb{F}_p`$ for a $`p`$ that depends on $`\mathcal B`$, with arithmetic paid for explicitly; this is where we rely on H3(c). (iii) The same argument works over a fixed number field, by reducing modulo a prime of its ring of integers above $`p`$ (Remark B.1).
## 6. Descent inside a fixed alphabet

### 6.1 Where the finite-field descent needs a finite field

[MM] proves the ports case of `thm:many` over a finite field by iterating `prop:oracle-descent` of [GEOM]. Over $`\mathbb{Q}`$ two steps of that descent's proof break.

* **Leaf labels (Site E1).** Each record's program key gives every leaf "one label for the original trivalent factor over the fixed finite field", which must fit, with everything else, into a row of $`\lfloor h/2\rfloor`$ bits. If the network being compressed has more than $`2^h`$ distinct tables, labels need more than $`h`$ bits. A network for $`D_w^{\otimes t}`$ has at least $`t\,n_w/3>2^h`$ vertices, so with rational entries of bit length about $`w`$ it has room for that many distinct tables. *Fix:* keep every network that enters the descent over a fixed finite alphabet $`S`$. Then labels take $`O_S(1)`$ bits.
* **Row lookup (Site E2).** The value of each packed row is read from a hardwired table "with constant-sized outputs". Over $`\mathbb{Q}`$ a row's value is a rational, and the available bound on its denominator is $`(m_{\mathrm{comp}}m_S)^{O(h^{1.7})}`$ (H5(c), item 4), far from constant size; separately, Proposition A.2 shows that some single descent steps over $`\mathbb{Q}`$ unavoidably create entries of magnitude $`2^{\Omega(h^a)}`$. *Fix:* Proposition 6.2 below counts how often each row value is needed and puts the rational content into detached unary tables.

Keeping the alphabet fixed has a cost: the cheap network for $`D_w`$ that we substitute for batches of $`\mathrm{Tag}`$ tests must itself be over $`S`$, up to one global scalar. Theorem 6.5 handles an arbitrary scalar $`K_w\in\mathbb{Q}^\times`$.

### 6.2 Counting row multiplicities

Throughout, $`a`$, $`K_{\mathrm{rep}}`$, $`C_{\mathrm{ex}}`$ and $`m_{\mathrm{comp}}`$ are the constants of H2 and H5, $`W_{\mathrm{row}}=\lfloor h/2\rfloor`$ (the packed-row width; not the RAM word size $`W`$ of Section 5), and $`C=C_{\mathrm{ex}}+1`$.

> **Proposition 6.2 (multiplicity counting; conditional on H2, H5, H5$`'`$ and $`P_{\mathrm{spec}}(\mathbb{Q})`$).** Fix a finite $`S\subset\frac1{m_S}\mathbb{Z}`$ containing $`\{0,1,-1\}`$ and an integer $`J\ge2`$. There is $`h_1(S,J)\ge h_0(S,J)`$ such that for every $`h\ge h_1(S,J)`$, every $`m`$ with $`N\le m\le N^J`$, and every normalized network $`G`$ over $`S`$ with $`\mathrm{size}_{\mathrm{inc}}(G)\le m`$ and $`e`$ exterior bits, there are:
> 1. integers $`d`$ with $`h^{4.5}\le d\le h^{K_{\mathrm{rep}}}`$, and $`L_{\mathrm{req}}`$ with $`1\le L_{\mathrm{req}}\le\frac12N^{J+1}`$; put $`K_{\mathrm{cnt}}=\lceil\log(L_{\mathrm{req}}+1)\rceil\le(J+1)h`$ and $`U_{\mathrm{new}}=2^{W_{\mathrm{row}}}K_{\mathrm{cnt}}\le(J+1)h\sqrt N`$;
> 2. a network $`\widehat G`$ (no free loops or bare wires) whose gates are $`\{0,1\}`$-valued trivalent tables and calls to $`\mathrm{Tag}(h,h)`$, with $`de+U_{\mathrm{new}}`$ exterior bits and
> ```math
> \mathrm{size}_{\mathrm{inc}}(\widehat G)\le C\,d\,\big(mh^{-a}+e(\log h)^C\big);
> ```
> 3. unary tables $`T_{u,k}(0)=1`$, $`T_{u,k}(1)=v(u)^{2^k}`$ for $`u\in\{0,1\}^{W_{\mathrm{row}}}`$ and $`0\le k<K_{\mathrm{cnt}}`$, with $`v(u)\in\mathbb{Z}[1/(m_{\mathrm{comp}}m_S)]`$;
>
> such that attaching the tables $`T_{u,k}`$ to the $`U_{\mathrm{new}}`$ new exterior bits of $`\widehat G`$ gives a network realizing $`G^{\otimes d}`$ over $`\mathbb{Q}`$.

*Proof.* Take $`d`$, $`L_{\mathrm{req}}`$, $`v`$ and $`\Pi`$ from H5. As $`G`$ is normalized, $`e\le m\le N^J`$, so $`Z_*\le2h^{K_{\mathrm{rep}}}N^J`$ and $`L_{\mathrm{req}}\le C_{\mathrm{req}}Z_*/h\le\frac12N^{J+1}`$ for $`h`$ large. Then $`L_{\mathrm{req}}+1\le N^{J+1}`$ gives $`K_{\mathrm{cnt}}\le(J+1)h`$.

*A multiplicity counter.* Let $`D=2^{W_{\mathrm{row}}}\le\sqrt N`$ and identify $`\{0,1\}^{W_{\mathrm{row}}}`$ with $`\{0,\dots,D-1\}`$. For $`u_1,\dots,u_{L_{\mathrm{req}}}\in\{0,1\}^{W_{\mathrm{row}}}`$ let $`c(u)=|\{i:u_i=u\}|`$, written in binary as $`c_0(u),\dots,c_{K_{\mathrm{cnt}}-1}(u)`$; note $`c(u)\le L_{\mathrm{req}}<2^{K_{\mathrm{cnt}}}`$. We build a network $`\mathrm{Count}`$, with inputs $`u_1,\dots,u_{L_{\mathrm{req}}}`$ and outputs $`(c_k(u))_{u,k}`$, whose value is $`1`$ if every output equals the corresponding bit of the true multiplicity and $`0`$ otherwise. Let $`M=L_{\mathrm{req}}+D`$, pad to $`M_{\mathrm{pad}}=\max(N,2^{\lceil\log M\rceil})<N^{J+2}`$, and use H5$`'`$ for every sort.

1. *Sort requests next to a dictionary.* Form $`M_{\mathrm{pad}}`$ records $`(\mathrm{sent},\mathrm{key},\mathrm{dict},\mathrm{pos})`$: the request $`(0,u_{q+1},0,q)`$ for $`q<L_{\mathrm{req}}`$; the dictionary record $`(0,q-L_{\mathrm{req}},1,q)`$ for $`L_{\mathrm{req}}\le q<M`$; and the sentinel $`(1,0,0,q)`$ for $`M\le q<M_{\mathrm{pad}}`$. Constant fields are fixed by unary pins. Sort by the whole record. The position field makes all keys distinct, so the sort has a unique witness; in particular repeated requests and repeated sentinels create no extra witnesses. After sorting, for each $`u`$ the $`c(u)`$ requests with key $`u`$ sit immediately before the dictionary record for $`u`$, and the sentinels come last.
2. *Scan.* Run a $`K_{\mathrm{cnt}}`$-bit counter along slots $`0,\dots,M-1`$, starting at $`0`$: at a request, output $`0`$ and increment; at a dictionary record, output the counter (now equal to $`c(u)`$) and reset it. The counter never exceeds $`L_{\mathrm{req}}<2^{K_{\mathrm{cnt}}}`$. The last slot before the sentinels is the dictionary record for $`D-1`$, so the final counter value is $`0`$ and is pinned. This is $`O(MK_{\mathrm{cnt}})`$ deterministic gates, each with a unique consistent output.
3. *Sort the counts into place.* From the scanned slots, and from the sentinels with their count field pinned to $`0`$, form records $`(\mathrm{sent},1-\mathrm{dict},\mathrm{key},\mathrm{pos},\mathrm{count})`$ and sort by $`(\mathrm{sent},1-\mathrm{dict},\mathrm{key},\mathrm{pos})`$, again with distinct keys. Slot $`u`$, for $`0\le u<D`$, now holds the dictionary record for $`u`$ together with $`c(u)`$.
4. *Outputs.* The count bits in slots $`0,\dots,D-1`$ are the outputs of $`\mathrm{Count}`$. Every other wire leaving the last sort is either a known constant, closed by a unary pin, or a bit determined by the inputs, closed by the all-ones unary table (its unique consistent value contributes $`1`$).

Each step is deterministic given the inputs and has a unique valid completion, so $`\mathrm{Count}`$ has the stated value.

*Gluing.* Join the bundles of $`\Pi`$ to the inputs of $`\mathrm{Count}`$; the result is $`\widehat G`$, with exterior bits $`x`$ and the $`U_{\mathrm{new}}=DK_{\mathrm{cnt}}`$ count bits. Attaching $`T_{u,k}`$ to the count bits gives, for each $`x`$,
```math
\sum_{u_1,\dots,u_{L_{\mathrm{req}}}}\mathrm{val}(\Pi)(x;u)\prod_{u\in\{0,1\}^{W_{\mathrm{row}}}}\prod_kT_{u,k}\big(c_k(u)\big)=\sum_{u_1,\dots,u_{L_{\mathrm{req}}}}\mathrm{val}(\Pi)(x;u)\prod_{u}v(u)^{c(u)}=\sum_{u_1,\dots,u_{L_{\mathrm{req}}}}\mathrm{val}(\Pi)(x;u)\prod_iv(u_i),
```
using $`\prod_kv(u)^{2^kc_k(u)}=v(u)^{c(u)}`$ with $`0^0=1`$ (if $`v(u)=0`$ and $`c(u)\ge1`$, some $`c_k(u)=1`$ and both sides are $`0`$). By (3.1) this is $`\mathrm{val}(G)^{\otimes d}(x)`$.

*Size.* Steps 1–4 cost $`O_J(M_{\mathrm{pad}}h)=O_J(Nh+L_{\mathrm{req}}h+\sqrt Nh)=O_{S,J}(Z_*)`$, because $`Z_*\ge dmh^{-2a}\ge Nh^{4.5-2a}\ge Nh`$ (using $`m\ge N`$ and $`d\ge h^{4.5}`$). With H5,
```math
\mathrm{size}_{\mathrm{inc}}(\widehat G)\le C''_{S,J}\,d\,(mh^{-2a}+e)(\log h)^{C_{\mathrm{ex}}}
```
for a constant $`C''_{S,J}`$. Choosing $`h_1(S,J)`$ so that $`C''_{S,J}h^{-a}(\log h)^{C_{\mathrm{ex}}}\le C`$ and $`C''_{S,J}\le C\log h`$ gives item 2. $`\square`$

### 6.3 Two copies of a distinctness network make a tagged-permutation test

The next lemma is [MM]'s two-list construction (`mm/list.tex`, "Checking a tagged permutation"), written out with explicit tables so that we can track a global scalar exactly. This matters: a construction that merely "uses two copies" could combine them non-multiplicatively (for example $`d_1(1-d_2)`$), and then the scalar would not factor as $`\gamma^2`$.

> **Lemma 6.3 (two-copy reduction; unconditional).** Let $`R`$ be a commutative ring, $`w\ge2`$, $`t\ge1`$, and let $`\widetilde{\mathcal N}`$ be a proper network over $`R`$ on $`t\,n_w`$ exterior bits with $`\gamma\cdot\mathrm{val}(\widetilde{\mathcal N})=D_w^{\otimes t}`$ for some unit $`\gamma\in R^\times`$. There is a proper network $`\mathcal N_{\mathrm{Tag}}`$ over $`R`$, made of two disjoint unmodified copies of $`\widetilde{\mathcal N}`$ and auxiliary tables with entries in $`\{0,1,-1\}`$ (none of arity $`0`$), such that:
> 1. $`\gamma^2\cdot\mathrm{val}(\mathcal N_{\mathrm{Tag}})=\mathrm{Tag}(h,h)^{\otimes t}`$;
> 2. for $`1\le t'\le t`$, pinning the last $`t-t'`$ test slots to the identity permutation with zero payloads (unary $`\{0,1\}`$ tables) gives a network $`\mathcal N^{\mathrm{pin}}_{\mathrm{Tag}}`$ with $`\gamma^2\cdot\mathrm{val}(\mathcal N^{\mathrm{pin}}_{\mathrm{Tag}})=\mathrm{Tag}(h,h)^{\otimes t'}`$, at extra cost at most $`6tNh`$ in $`\mathrm{size}_{\mathrm{inc}}`$;
> 3. $`\mathrm{size}_{\mathrm{inc}}(\mathcal N_{\mathrm{Tag}})=2\,\mathrm{size}_{\mathrm{inc}}(\widetilde{\mathcal N})+tN(20h+19)\le4\,\mathrm{vol}(\widetilde{\mathcal N})+39\,tNh`$.

*Proof.* Work list by list; list $`\tau`$ has records $`(j_i,x_i)`$ and payloads $`y_j`$, all $`h`$-bit, indexed by $`i,j\in\{0,1\}^h`$. Words have $`2w=2h+2`$ bits.

* *Copy 1* checks that the tags form a permutation. Join each exterior tag bit to its two uses (one in each copy) by one ternary equality table $`E_3`$ ($`Nh`$ vertices). Word $`i`$ of copy 1 is $`(0,j_i,0^{h+1})`$ and word $`N+j`$ is $`(1,j,0^{h+1})`$, with constants fixed by unary pins ($`N(h+2)+N(2h+2)`$ vertices). These $`2N`$ words are distinct iff $`i\mapsto j_i`$ is a permutation $`\pi_\tau`$.
* *Copy 2* checks the payloads. Word $`i`$ is $`(j_i,0,x_i,0)`$ ($`2N`$ pins). For each $`j`$ introduce a summed selector bit $`s_j`$, realized as a tree of $`h`$ copies of $`E_3`$ joined by $`h-1`$ internal wires, whose $`3h-2(h-1)=h+2`$ free ports carry $`s_j`$ to its uses ($`Nh`$ vertices; no root is needed because $`s_j`$ is summed internally). The uses are: a sign table $`(-1)^{s_j}`$ ($`N`$ unary vertices); a binary table $`\mathbb{1}[f=1-s_j]`$ ($`N`$ vertices); and $`h`$ ternary tables $`\mathbb{1}[z_b=s_j\wedge y_{j,b}]`$ ($`Nh`$ vertices). Word $`N+j`$ is $`(j,f,z_0,\dots,z_{h-1},0)`$, i.e. $`(j,1,0^h,0)`$ if $`s_j=0`$ and $`(j,0,y_j,0)`$ if $`s_j=1`$ ($`N(h+1)`$ pins).

All auxiliary tables have arity $`1,2`$ or $`3`$ and entries in $`\{0,1,-1\}`$, and the auxiliary wiring is acyclic, so for fixed $`(J,X,Y)`$ and selectors $`s`$ every auxiliary wire is forced. (The two copies of $`\widetilde{\mathcal N}`$ are used as opaque factors and may contain self-loops; the statement about arities concerns only the auxiliary tables.) The two copies enter as two factors of the product, so
```math
\gamma^2\,\mathrm{val}(\mathcal N_{\mathrm{Tag}})=D_w^{\otimes t}(\Phi_1)\cdot\sum_{s}\Big(\prod_{\tau,j}(-1)^{s^{(\tau)}_j}\Big)D_w^{\otimes t}(\Phi_2(s)),
```
where $`\Phi_1,\Phi_2(s)`$ are the word lists just described. If some list's tags are not a permutation, the first factor is $`0`$, as is $`\mathrm{Tag}^{\otimes t}`$. Otherwise the first factor is $`1`$ and the sum factors over lists. In copy 2 of list $`\tau`$, the first $`N`$ words have distinct prefixes $`j_i`$, and the last $`N`$ have distinct prefixes $`j`$; word $`i`$ can equal word $`N+j`$ only if $`j_i=j`$, $`s_j=1`$ and $`x_i=y_j`$. Hence $`D_w(\Phi_2(s))=\prod_j\big(1-s_j\,\mathbb{1}[x_{\pi_\tau^{-1}(j)}=y_j]\big)`$ and
```math
\sum_{s\in\{0,1\}^N}\prod_j(-1)^{s_j}\big(1-s_j\,\mathbb{1}[x_{\pi_\tau^{-1}(j)}=y_j]\big)=\prod_j\mathbb{1}[x_{\pi_\tau^{-1}(j)}=y_j],
```
which is the list's $`\mathrm{Tag}`$ value. This holds over any commutative ring, proving (1). For (2), the pinned slots evaluate to $`\mathrm{Tag}=1`$, and each of the at most $`3(t-t')Nh`$ unary pins adds $`2`$ to $`\mathrm{size}_{\mathrm{inc}}`$. For (3), per list there are $`3Nh`$ ternary auxiliary vertices (charge $`12Nh`$), $`N`$ binary ones (charge $`3N`$) and $`N(4h+8)`$ unary ones (charge $`N(8h+16)`$), in total $`N(20h+19)\le39Nh`$; $`\mathrm{size}_{\mathrm{inc}}`$ is additive under gluing, and $`\mathrm{size}_{\mathrm{inc}}(\widetilde{\mathcal N})\le2\,\mathrm{vol}(\widetilde{\mathcal N})`$. $`\square`$

### 6.4 Parameters

Fix the constants of H2–H5 and Theorem 5.2: $`a,K_{\mathrm{rep}},C,m_{\mathrm{comp}}`$; $`b_c,\delta,\rho,\xi`$; $`A_0`$. Define
```math
b=\max\Big\{3,\ \Big\lceil\frac2\xi\Big\rceil+1,\ \Big\lceil\frac a\delta\Big\rceil+1\Big\},\qquad A=\max\{2,\ (A_0-1)b+1\},\qquad L=\Big\lceil\frac{2A}a\Big\rceil+1,
```
and, for $`w\ge5`$ (so $`h\ge4`$), $`\ell=h^{b}`$. Then $`\ell\ge64`$, $`b\xi>2`$ and $`b\delta>a`$.

> **Lemma 6.4 (parameter inequalities; arithmetic only).**
> **(A)** For every $`h\ge4`$, $`d=B\Lambda R_{\mathrm{rep}}`$ (with $`B,\Lambda,R_{\mathrm{rep}}`$ as in H5) satisfies $`h^{4.5}\le d\le h^{K_{\mathrm{rep}}}`$ for $`K_{\mathrm{rep}}=\frac{11}2+(2a+\frac12)b_0`$. Hence any product $`D_{\mathrm{tot}}`$ of $`L`$ factors each in $`[1,h^{K_{\mathrm{rep}}}]`$ satisfies $`1\le D_{\mathrm{tot}}\le h^{K_{\mathrm{rep}}L}`$.
> **(B)** For all constants $`C'\ge1`$, $`c_{\mathrm{norm}}\ge1`$ and $`\theta\in(0,a/2)`$ there is $`w_0(C',c_{\mathrm{norm}},\theta)\ge5`$, depending only on these and the fixed constants, such that for all $`w\ge w_0`$, all $`1\le t\le2N`$, all $`d\ge1`$, $`j\ge N^2`$, and all $`D_{\mathrm{tot}}\in[1,h^{K_{\mathrm{rep}}L}]`$:
>  1. $`\ell^{A_0-1}\le h^A`$;
>  2. $`C'h^{-a+\theta}\le h^{-a/2}\le\frac12`$;
>  3. $`2C'h^{\theta}(\log h)^C\le\frac12h^{2\theta}`$;
>  4. $`C'\,tNh^{1+\theta}/(dj\ell)\le\frac12h^{2\theta}`$;
>  5. $`h^{-aL/2+A}\le1`$, $`3h^{2\theta}\le\frac12\ell^{\delta}`$ and $`\ell^\delta\ge4`$;
>  6. $`\log(D_{\mathrm{tot}}N^2)\le h^2<\ell^\xi`$;
>  7. $`3c_{\mathrm{norm}}h^{A+K_{\mathrm{rep}}L+b}N^2\le N^4`$;
>  8. $`5L\,D_{\mathrm{tot}}\,h\sqrt N\le N^2\ell`$.

*Proof.* (A) $`B=\lceil h^{1/2}\rceil\in[h^{1/2},h]`$; $`\Lambda=2^{b_0s_{\mathrm b}}\in[1,2^{b_0}h^{2ab_0}]\subseteq[1,h^{(2a+1/2)b_0}]`$ since $`2\le h^{1/2}`$; $`R_{\mathrm{rep}}=2^{\lceil4\log h\rceil}\in[h^4,2h^4]\subseteq[h^4,h^{4.5}]`$. Multiply. (This is the source's own construction; the bound $`K_{\mathrm{rep}}`$ is the one named in H5.)
(B) Item 1: $`\ell^{A_0-1}=h^{(A_0-1)b}\le h^A`$. Item 2 holds once $`h^{a/2-\theta}\ge C'`$ and $`h^{a/2}\ge2`$; this is where $`\theta<a/2`$ is used. Item 3 holds once $`h^{\theta}\ge4C'(\log h)^C`$. Item 4: the left side is at most $`2C'h^{1+\theta-b}\le2C'h^{-1.99}`$ because $`t\le2N`$, $`j\ge N^2`$, $`b\ge3`$ and $`\theta<0.01`$. Item 5: $`L\ge2A/a+1`$ gives $`-aL/2+A\le-a/2<0`$; and $`\ell^\delta=h^{b\delta}`$ with $`b\delta>a>2\theta`$, so the other two hold for large $`h`$. Item 6: $`\log(D_{\mathrm{tot}}N^2)\le K_{\mathrm{rep}}L\log h+2h\le h^2<h^{b\xi}=\ell^\xi`$. Items 7 and 8 compare a fixed power of $`h`$ with $`2^{2h}`$ and $`2^{3h/2}`$. $`\square`$

### 6.5 The descent theorem

Call a network **clean** if it is proper (Definition 2.2) and over $`S`$. Clean networks may have self-loops and parallel wires; Fact 2.6 removes self-loops, at a cost of a factor $`6`$, whenever a step needs a normalized network.

> **Theorem 6.5 (fixed alphabet, arbitrary scalar; conditional on H2–H5, H5$`'`$ and $`P_{\mathrm{spec}}(\mathbb{Q})`$).** For every finite $`S\subset\frac1{m_S}\mathbb{Z}`$ containing $`\{0,1,-1\}`$ and every $`\theta\in(0,a/2)`$ there is $`w_0(S,\theta)\ge5`$ such that for all $`w\ge w_0(S,\theta)`$, all $`1\le t\le2^w`$ and all $`K_w\in\mathbb{Q}^\times`$, there is no network $`\widetilde{\mathcal N}_w`$ over $`S`$ (free loops and bare wires allowed) with
> ```math
> K_w^{-1}\,\mathrm{val}(\widetilde{\mathcal N}_w)=D_w^{\otimes t}\qquad\text{and}\qquad\mathrm{vol}(\widetilde{\mathcal N}_w)\le t\,n_w\,w^\theta .
> ```
> No height bound on $`K_w`$ is assumed. (Counting the scalar $`K_w^{-1}`$ as an extra $`0`$-ary vertex only increases the volume, so the statement covers that convention too.)

Equivalently: no network over $`S`$ of volume at most $`t\,n_ww^\theta`$ realizes a nonzero rational multiple of $`D_w^{\otimes t}`$; the multiple is then necessarily the network's value $`K_w`$ at a yes-input.

*Proof.* Measure all sizes by $`\mathrm{size}_{\mathrm{inc}}`$. Put $`c_{\mathrm{norm}}=6`$ (Fact 2.6) and $`C'=237\max(1,6C)`$. Let $`w_0(S,\theta)`$ be at least $`w_0(C',c_{\mathrm{norm}},\theta)`$ of Lemma 6.4, at least $`h_1(S,4)+1`$ of Proposition 6.2, large enough that $`(w-1)^b\ge\ell_0`$ of Theorem 5.2, and large enough for the explicit prime bound in Step 7. Suppose for contradiction that $`w\ge w_0(S,\theta)`$, $`t\le2N`$, $`K_w`$ and $`\widetilde{\mathcal N}_w`$ are as in the statement, and let $`V=\mathrm{vol}(\widetilde{\mathcal N}_w)\le t\,n_ww^\theta`$.

**Step 1 (the scalar has controlled height).** Write $`K_w=a_w/b_w`$ in lowest terms and let $`B_S=\max(\{1\}\cup\{|s|:s\in S\})`$. Take the yes-input $`x_{\mathrm{yes}}`$ in which every list consists of the words $`0^w\Vert i`$, $`i\in\{0,1\}^w`$; then $`\mathrm{val}(\widetilde{\mathcal N}_w)(x_{\mathrm{yes}})=K_w`$. Since $`m_Ss\in\mathbb{Z}`$ for $`s\in S`$, $`m_S^{v}K_w\in\mathbb{Z}`$, so $`b_w\mid m_S^v`$. By the triangle inequality $`|K_w|\le2^{c_{\mathrm{loop}}+w_{\mathrm{int}}}B_S^{v}`$. Hence
```math
|a_w|=b_w|K_w|\le2^{c_{\mathrm{loop}}+w_{\mathrm{int}}}(m_SB_S)^v\le\max(2,m_SB_S)^{V},
```
and with $`V\le t\,n_ww^\theta\le2N\cdot4(h+1)N(h+1)^\theta`$, $`\log|a_w|\le8(h+1)^{1+\theta}2^{2h}\log\max(2,m_SB_S)`$.

**Step 2 (make it proper).** Apply Fact 2.3: replace free loops by self-loop widgets and subdivide bare wires by $`E_2`$. This adds only entries $`0,1\in S`$ and does not change the value. The result $`\widetilde{\mathcal N}^*`$ is clean, $`\mathrm{vol}(\widetilde{\mathcal N}^*)\le3V`$, and $`\gamma\,\mathrm{val}(\widetilde{\mathcal N}^*)=D_w^{\otimes t}`$ with $`\gamma=K_w^{-1}`$.

**Step 3 (a cheap tagged-permutation network).** Lemma 6.3 gives a clean $`\mathcal N_{\mathrm{Tag}}`$ with $`\gamma^2\,\mathrm{val}(\mathcal N_{\mathrm{Tag}})=\mathrm{Tag}(h,h)^{\otimes t}`$ and, using $`n_w\le8hN`$ and $`w^\theta\le2h^\theta`$,
```math
\mathrm{size}_{\mathrm{inc}}(\mathcal N_{\mathrm{Tag}})\le12\,t\,n_ww^\theta+39\,tNh\le231\,tNh^{1+\theta}.
```

**Step 4 (start and invariant).** By H4, $`U_\ell^*`$ has a proper network over $`\{0,1,-1\}\subseteq S`$ with $`\mathrm{size}_{\mathrm{inc}}\le\ell^{A_0}`$. Let $`G_0`$ be $`j_0=N^2`$ disjoint copies: $`s_0\le j_0\ell^{A_0}`$, so $`x_0=s_0/(j_0\ell)\le\ell^{A_0-1}\le h^A`$ (Lemma 6.4(B), item 1). For $`r=0,1,\dots,L`$ we maintain:

* a clean network $`G_r`$ with $`s_r=\mathrm{size}_{\mathrm{inc}}(G_r)`$, with $`j_r\ell`$ *original* exterior bits and $`U_r`$ *detached* exterior bits, $`e_r=j_r\ell+U_r`$;
* a list of $`U_r`$ unary tables $`T`$ with $`T(0)=1`$ and $`T(1)=v^{2^k}`$ for some $`v\in\mathbb{Z}[1/(m_{\mathrm{comp}}m_S)]`$ and $`k\ge0`$;
* an integer $`M_r\ge0`$,

such that attaching the tables to the detached bits and multiplying by $`\gamma^{M_r}`$ realizes $`(U_\ell^*)^{\otimes j_r}`$ over $`\mathbb{Q}`$. Initially $`U_0=M_0=0`$.

**Step 5 (one round, $`r\to r+1`$).** Normalize $`G_r`$ (Fact 2.6): this subdivides its self-loops and attaches equality leaves, keeps it over $`S`$, and gives size $`m_r`$ with $`e_r\le m_r\le6s_r`$. Apply Proposition 6.2 with $`J=4`$ (its hypothesis $`N\le m_r\le N^4`$ is checked in Step 6). It gives $`d_r\in[h^{4.5},h^{K_{\mathrm{rep}}}]`$, a network $`\widehat G_{r+1}`$ with $`C_r`$ calls to $`\mathrm{Tag}(h,h)`$ and
```math
Z_r:=\mathrm{size}_{\mathrm{inc}}(\widehat G_{r+1})\le C\,d_r\big(m_rh^{-a}+e_r(\log h)^C\big),
```
and $`U_{\mathrm{new},r}\le5h\sqrt N`$ new unary tables of the required form. The old detached bits are replicated $`d_r`$ times, and their tables with them; $`\gamma^{M_r}`$ becomes $`\gamma^{d_rM_r}`$.

Now replace the calls. Since each call is charged $`1+3Nh`$, $`C_r\le Z_r/(3Nh)`$. Group the calls into $`M^{\mathrm b}_r=\lceil C_r/t\rceil`$ batches: $`M^{\mathrm b}_r-1`$ batches of exactly $`t`$ calls and a last batch of $`t'\in[1,t]`$ calls. Replace each of the first $`M^{\mathrm b}_r-1`$ batches by a copy of $`\mathcal N_{\mathrm{Tag}}`$ and the last by $`\mathcal N_{\mathrm{Tag}}^{\mathrm{pin}}`$ with $`t'`$ active slots (no pins if $`t'=t`$). If $`C_r=0`$ nothing is replaced and $`M^{\mathrm b}_r=0`$. By Lemma 6.3 each replacement equals $`\gamma^{-2}`$ times the batch's tensor. Contraction is multilinear and each replacement realizes the *full product* tensor of its batch, so the replacement is exact under every contraction of the surrounding wires, including wires that join calls in the same batch; the scalars $`\gamma^{2}`$ factor out. The result $`G_{r+1}`$ is clean: the new tables are the $`\{0,1\}`$-valued tables of $`\widehat G_{r+1}`$ and the pins, the auxiliary tables of Lemma 6.3 (entries in $`\{0,\pm1\}\subseteq S`$), and copies of $`\widetilde{\mathcal N}^*`$ (over $`S`$). Moreover
```math
j_{r+1}=d_rj_r,\qquad U_{r+1}=d_rU_r+U_{\mathrm{new},r},\qquad M_{r+1}=d_rM_r+2M^{\mathrm b}_r .
```
By additivity of $`\mathrm{size}_{\mathrm{inc}}`$ and $`M^{\mathrm b}_r\le Z_r/(3tNh)+1`$,
```math
s_{r+1}\le Z_r+M^{\mathrm b}_r\cdot231\,tNh^{1+\theta}+6tNh\le(1+77h^\theta)Z_r+237\,tNh^{1+\theta}\le237\big(h^\theta Z_r+tNh^{1+\theta}\big).
```

**Step 6 (the recurrence; induction on $`r`$).** Steps 5 and 6 are carried out together by induction on $`r`$: Step 5 at round $`r`$ needs the bounds below for $`G_r`$, which use only the factors $`d_0,\dots,d_{r-1}`$ already constructed. Their product $`D_r=\prod_{i<r}d_i`$ is at most $`h^{K_{\mathrm{rep}}L}`$ because each $`d_i\le h^{K_{\mathrm{rep}}}`$ (Lemma 6.4(A)), so $`N^2\le j_r=D_rN^2\le2^{h^2}<2^{\ell^\xi}`$ (item 6), and $`U_r\le5r\,D_rh\sqrt N\le5L\,D_rh\sqrt N\le j_r\ell`$ (item 8), so $`e_r\le2j_r\ell`$. Put $`x_r=s_r/(j_r\ell)`$. Dividing the bound on $`s_{r+1}`$ by $`j_{r+1}\ell=d_rj_r\ell`$ and using $`m_r\le6s_r`$ and $`e_r\le2j_r\ell`$,
```math
x_{r+1}\le C'\Big(h^{-a+\theta}x_r+2h^\theta(\log h)^C+\frac{tNh^{1+\theta}}{d_rj_r\ell}\Big)\le h^{-a/2}x_r+h^{2\theta}
```
by items 2–4. Since $`h^{-a/2}\le\frac12`$ and $`x_0\le h^A`$, induction gives $`x_r\le h^A+2h^{2\theta}\le3h^A`$ for all $`r\le L`$. Then
```math
N<N^2\ell\le j_r\ell\le e_r\le m_r\le6s_r=6x_rj_r\ell\le18h^{A}\cdot h^{K_{\mathrm{rep}}L}N^2\cdot h^{b}\le N^4
```
by item 7 (with $`c_{\mathrm{norm}}=6`$), which is Proposition 6.2's hypothesis with $`J=4`$. Iterating $`L`$ times and using item 5,
```math
x_L\le h^{-aL/2}x_0+h^{2\theta}\sum_{i\ge0}h^{-ai/2}\le1+2h^{2\theta}\le3h^{2\theta}.
```

**Step 7 (contradiction with Theorem 5.2).** Attach to $`G_L`$ its $`U_L`$ unary tables (each adds one vertex and turns an exterior wire into an internal one) and one $`0`$-ary vertex with value $`\gamma^{M_L}`$. The result $`G^{\mathrm{fin}}`$ is a proper network over $`\mathbb{Q}`$ realizing $`(U_\ell^*)^{\otimes j_L}`$, with
```math
\mathrm{vol}(G^{\mathrm{fin}})\le s_L+U_L+1\le3h^{2\theta}j_L\ell+2j_L\ell\le\tfrac12\ell^\delta j_L\ell+\tfrac12\ell^\delta j_L\ell=j_L\ell^{1+\delta}
```
by item 5. Let $`Q=m_{\mathrm{comp}}m_S|a_w|`$. Every reduced denominator of an entry of $`G^{\mathrm{fin}}`$ divides a power of $`Q`$: entries of $`S`$ lie in $`\frac1{m_S}\mathbb{Z}`$; the unary tables have entries in $`\mathbb{Z}[1/(m_{\mathrm{comp}}m_S)]`$; and $`\gamma^{M_L}=(b_w/a_w)^{M_L}`$. By Lemma 5.1 and Step 1, the least prime $`p\nmid Q`$ satisfies
```math
p\le1000+3\log Q\le1000+3\log(m_{\mathrm{comp}}m_S)+24(h+1)^{1+\theta}2^{2h}\log\max(2,m_SB_S)<2^{40h-1}
```
for $`w\ge w_0(S,\theta)`$. The word size of Theorem 5.2 satisfies $`W\ge20\log(\ell R)\ge20\log j_L\ge20\log N^2=40h`$, so $`p<2^{W-1}`$; and $`p`$ divides neither $`m_{\mathrm{comp}}`$ nor any denominator of $`G^{\mathrm{fin}}`$. Since $`\ell\ge\ell_0`$ and $`1\le j_L\le2^{\ell^\xi}`$, Theorem 5.2 gives $`\mathrm{vol}(G^{\mathrm{fin}})>j_L\ell^{1+\delta}`$, a contradiction. $`\square`$

**Remark 6.6 (the exponent).** Theorem 6.5 holds for every $`\theta<a/2`$; below we fix $`\sigma:=a/4`$ for definiteness. Only the thresholds (Section 9.3) depend on the choice. ([MM] itself, whose $`b`$ and $`\delta`$ play the roles of ours, takes the exponent strictly below $`\min\{a/4,b\delta/4,1/4\}`$.) The recurrence in Step 6 contracts whenever $`\theta<a`$; replacing $`L`$ by $`\lceil2A/(a-\theta)\rceil+1`$ and requiring $`b\delta>2a`$ appears to extend the theorem to every $`\theta<a`$, but we have not had that variant checked and do not use it. Since $`a`$ is a constant below $`0.02`$ that the sources do not make explicit, none of this changes the qualitative result.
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
