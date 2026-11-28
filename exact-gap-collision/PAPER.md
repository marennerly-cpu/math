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

GitHub renders only about a thousand formulas per page, so the paper is split into three pages.

**Page 1 (this page)**

1. Introduction
2. Networks, circuits and target functions
3. What we import (hypotheses H1–H6)
4. Tools from the companion manuscript

**[Page 2](PAPER-2.md)**

5. A characteristic-zero batch lower bound (Route 2)
6. Descent inside a fixed alphabet

**[Page 3](PAPER-3.md)**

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
4. *Denominators.* By the caps of `thm:compressor` with $`T=s_{\mathrm b}`$ and $`W_0=B`$, each record has at most $`C_2^{s_{\mathrm b}}`$ leaves, each a $`B`$-fold product of entries of $`S`$ (denominator dividing $`m_S^B`$), and at most $`C_2^{s_{\mathrm b}}`$ map entries, each a monomial in $`\boldsymbol\alpha`$ of degree at most $`C_2^{s_{\mathrm b}}(B+1)`$ (denominator dividing $`m_{\mathrm{comp}}^{C_2^{s_{\mathrm b}}(B+1)}`$); a row has at most $`W_{\mathrm{row}}`$ records. So $`v(u)`$ has denominator dividing $`(m_{\mathrm{comp}}m_S)^{\lceil E\rceil}`$ with $`E=h(C_2^{2s_{\mathrm b}}(B+1)+C_2^{s_{\mathrm b}}B)=O(h^{1.7})`$, using $`C_2^{s_{\mathrm b}}=O(h^{0.1})`$ (`geom/exact.tex`: "Fix $`a<0.02`$ small enough that all preceding $`2^{O(s)}\mathrm{polylog}\,h`$ bounds are $`O(h^{.1})`$"). Only the membership $`v(u)\in\mathbb{Z}[1/(m_{\mathrm{comp}}m_S)]`$ is used later.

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

---

**Continued on [Page 2](PAPER-2.md):** Sections 5–6.
