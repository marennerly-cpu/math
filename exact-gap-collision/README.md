# Counting Can't Cheat: Why Spotting a Repeat Is Hard for Circuits That Count, Whatever Multiple They Aim For

*Some computations are easy to check but hard to count. A new paper shows, conditionally on a set of brand-new and unrefereed preprints, that circuits which find repeated entries by exact counting need more than linear size, even when they may scale their count by any multiplier, one that can change with the input length.*

*This article overview was written by AI, just like the paper itself. So why do any of this? Because this is something LLMs are good at: identifying a novel synthesis of existing math concepts. The paper fully credits the real mathematicians whose work provided the foundation.*

**Paper:** [PAPER.md](PAPER.md), continued on [page 2](PAPER-2.md) and [page 3](PAPER-3.md) (Markdown with mathematics, split because GitHub renders only about a thousand formulas per page; the AI disclosure is under the abstract, and the status box at the top says what the paper relies on and how it was checked).

---

Hand someone a list of a million phone numbers and ask whether any number appears twice. If the answer is yes, convincing them is easy: point to the two matching entries, and they can check your claim in a moment. If the answer is no, there is no such shortcut. Proving that *every* entry is different seems to require looking at the whole list.

Computer scientists call the question "Collision", or, asked the other way round, "element distinctness", and they study it with **Boolean circuits**: wiring diagrams of simple logic gates, such as AND and OR, that read the list as a string of bits and output yes or no. A circuit's size, its number of gates, measures how much work the question takes. A circuit that simply reads its input needs a number of gates proportional to the input's length $`n`$. The deep open problem is to find *any* natural task that provably needs substantially more; the best proven lower bounds for general circuits computing an explicit function are only a small constant times $`n`$.

### Checking versus counting

The "point to the two matches" trick has a circuit version. A **verifier** circuit gets the list plus a short hint, called a *witness*, and accepts if the hint checks out. For Collision the witness is two positions in the list, and the verifier just compares the two entries there. This takes a number of gates proportional to $`n`$, so Collision is cheap to *verify*.

The new paper asks about a different kind of witness-based circuit, an **exact-gap circuit**. Instead of asking whether *some* witness works, it tallies *all* of them. Every possible witness casts a vote of $`+1`$, $`-1`$ or $`0`$, and the circuit is correct only if the total comes out *exactly* right: a fixed nonzero integer $`K`$ on every yes-instance and exactly $`0`$ on every no-instance. The multiplier $`K`$ cannot depend on which list is given, but it may change from one input length to the next. Demanding an exact total makes these circuits stricter than verifiers, while allowing negative votes that cancel makes them more flexible, so neither model obviously contains the other. Ordinary circuits are the special case with no witnesses and $`K = 1`$.

![Diagram: on a yes-list, the witnesses' votes add up to exactly K; on a no-list, they add up to exactly zero](figures/fig1_exact_gap_circuit.png)

*Figure 1. An exact-gap circuit. Each possible witness casts a vote of +1, −1 or 0. The circuit computes the answer if the votes always total exactly K times the answer: K on a list with a repeat, 0 on a list without one. K can be any nonzero integer, fixed for each input length.*

The paper's main theorem says that, if six underlying hypotheses hold, **every exact-gap circuit for Collision needs more than $`c\,n(\log n)^{\sigma}`$ gates**, for fixed positive constants $`c`$ and $`\sigma`$ and all large enough inputs, *whatever multipliers it uses*. That is only slightly more than linear, since $`\log n`$ grows very slowly, but it is strictly more. Because Collision is linear-size to verify, this shows that the verifier model can do something cheaply that the exact-counting model cannot.

### The loophole in the multiplier

Why does the multiplier matter? The natural route to a lower bound goes through *clock arithmetic*; it is the kind of argument C. Cruz used recently for ordinary circuits and some of their relatives. Convert the circuit into a network of small numerical tables (a "tensor network") whose combined value is the answer times $`K`$, or times a divisor of $`K`$. Then do all the arithmetic modulo some fixed prime $`p`$, the way a clock face does arithmetic modulo 12. If $`p`$ does not divide the multiplier, the clock still sees the answer, and powerful lower bounds that hold in clock arithmetic take over.

But a circuit can sabotage this. With extra gates numbering only a constant times $`n`$, which a linear-size circuit can afford, it can multiply its own count by a huge number, such as the product of all primes up to a constant times $`n`$. Then the multiplier is divisible by every small prime, and on every one of those clocks the circuit's value reads zero on every input. The answer becomes invisible to the clock.

![Diagram: clock faces for the primes 2, 3, 5, 7, 11 and 13, where K = 30,030 reads zero on every one, and a clock for 17, where it reads 8](figures/fig2_vanishing_clocks.png)

*Figure 2. Why a varying multiplier defeats arithmetic modulo a fixed prime. If K is 30,030 = 2 × 3 × 5 × 7 × 11 × 13, then modulo each of those primes the count K reads 0, exactly as it does on a no-list, so the clock cannot tell yes from no. A clock for a prime that does not divide K, such as 17, still sees the answer. But a circuit can make its multiplier divisible by every prime up to a constant times the input length, using a number of extra gates proportional to that length, so no prime fixed in advance is safe.*

So the paper works with ordinary fractions, which no multiplier can wipe out, even though the strongest available tools were built for clock arithmetic.

### Two roads to the same destination

The paper rests on three preprints released on 24 November 2026 in a public OpenAI repository. Their maintainers describe them as raw output of an AI model, "best understood as a form of raw research data". The preprints develop a geometric theory of tensors in which a number system can have a property called **"ports"**. Nobody yet knows whether the ordinary fractions have ports. The preprints actually use two slightly different versions of the property, and one of their theorems guarantees that at least one of the two cases the proof needs holds. The paper proves its theorem in each case.

![Diagram: the proof forks on whether the fractions have ports; both branches reach the same conclusion](figures/fig3_two_roads.png)

*Figure 3. The structure of the proof. A theorem in the preprints guarantees that one of the two branches holds. Without ports, a routing bound applies directly. With ports, the paper adapts a finite-field "descent" to ordinary fractions (two repairs) and replaces the final fixed-prime counting argument by one that chooses its prime afterwards (a third repair). Either way, exact-gap circuits for Collision need more than linear size.*

**Without ports**, one of the preprints shows that shipping information through a network to scattered destinations is expensive. A construction from the preprints turns two copies of a cheap element-distinctness network (which any Collision circuit yields) into such a router, giving a bound of a constant times $`n\sqrt{\log n}`$ gates.

**With ports**, the preprints offer a powerful "descent" that repeatedly cuts the cost per copy of a network, at the price of inserting tagged-permutation tests, which a cheap distinctness network could then stand in for. If Collision were cheap, the descent would compress a certain universal counting network below a size that a diagonal counting argument from the preprints rules out. But the descent was written for clock arithmetic, and its proof uses that in two specific places. The paper's main technical work replaces each of them:

- **Keep the alphabet small.** Every table in the main network keeps its entries in a fixed short list of numbers. The fractions the descent creates are set aside in separate one-bit tables that are reattached only at the end, and the circuit's own multiplier is tracked exactly in a single overall scale factor.
- **Count instead of looking up.** Where the original proof looks values up in a table, which works when values are small clock numbers but not when they are fractions of unbounded size, the new proof sorts the requests and counts how often each one repeats. It then raises each value to that power using those separate one-bit tables.

A third repair handles the final diagonal counting argument, which the preprints carry out in a fixed finite field. The new version **chooses its prime after seeing the network**: the smallest prime that divides none of the denominators in the network or in the preprints' machinery. Why can't the multiplier knock out that prime too? On a yes-list, the circuit's own unscaled network evaluates to the multiplier itself, capping the multiplier's size by that network's size. That leaves few enough primes to avoid that a small one always remains.

### How much to trust it

![Diagram: the main theorem rests on results proved in the paper, which rest on two independent supports: results proved without the hypotheses, and six hypotheses (five from unrefereed preprints, one adapted here)](figures/fig4_what_rests_on_what.png)

*Figure 4. What the main theorem rests on. Some steps are proved in the paper without any imports, though the full proofs of the circuit conversions are in an unpublished, unrefereed companion manuscript. The rest also depend on six hypotheses, H1 to H6. Five are statements found in the preprints, two of them read in a scope the paper states. The sixth, H5, is the paper's own adaptation of a preprint proof to ordinary fractions and is the step most in need of independent checking.*

There is also a built-in reason for caution. Every ordinary circuit is an exact-gap circuit, so the theorem would imply that no linear-size Boolean circuit decides Collision. That would be a historic advance, but it is not new here: Cruz had already derived it from a single theorem of the preprints. The paper treats so strong a consequence as a reason for caution about the preprints, not evidence for them. The new contribution is narrower: extending the argument to circuits whose multiplier is unrestricted, the case where the fixed-prime route breaks. Nor do the results cover all tensor networks with fractional entries: on the ports branch, networks whose entries are fractions with even moderately many digits remain open.

The constants are also enormous. On the ports branch the exponent $`\sigma`$ is below $`0.005`$, and its exact value is not known. The argument applies only once lists exceed $`2^{20^{200}}`$ bits, at the very least. This is a statement about how computation scales in principle, not about any computer that could exist.

The paper was drafted by an AI model and then refereed in four rounds by two AI models from other companies, working blind from the paper and the preprint sources. Every report recommended minor revisions. None found an error in the main line of the proof, and the smaller errors they did find, in side results and in descriptions of the sources, were corrected. Those referees checked the paper's reasoning *from* hypotheses H1–H6. They did not certify the preprints, they did not supply the full written proof that H5 still lacks, and they saw only an excerpt of the companion manuscript. No human has refereed any of it.

### What would settle it

The cleanest tests are the ones the paper itself names. On the ports branch, the most useful next steps are a complete written proof of H5 and an explicit check that one imported theorem about simulating clocks works uniformly across all the primes the argument needs, as the paper reads it. Cruz's call for a line-by-line audit of the preprints' diagonal counting argument applies, the paper says, to its own version too. On the no-ports branch, Cruz points to a concrete way the preprints' foundations could be refuted: a single example violating a specific inequality from geometry.

### License

The paper, this article and the figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE.md](LICENSE.md) for details and a suggested credit line.
