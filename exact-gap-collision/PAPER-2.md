# Element Distinctness Against Exact-Gap Circuits with Arbitrary Integer Multipliers — Page 2 of 3

[Page 1](PAPER.md) (front matter, Sections 1–4) · **Page 2 (Sections 5–6)** · [Page 3](PAPER-3.md) (Sections 7–10, appendices, references)

---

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

---

**Continued on [Page 3](PAPER-3.md):** Sections 7–10, appendices and references.
