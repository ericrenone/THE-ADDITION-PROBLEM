# THE ADDITION PROBLEM

## A startup just solved the hardest puzzle in computer arithmetic — the one from 1962. Here is what it still cannot do.

*June 17, 2026*

---

In the summer of 1962, a researcher at the National Bureau of Standards named Jay Mitchell published a three-page paper that contained one of the most elegant ideas in the history of computing. The insight was this: if you store numbers as their logarithms, multiplication becomes addition. Addition is cheap. Multiplication is expensive. Therefore, he reasoned, computers that store logarithms would be much faster and use much less power than computers that store ordinary numbers.

The math was right. The idea never went anywhere.

Mitchell's failure was not the multiplication half. That part worked beautifully. It was the addition half. As soon as you try to add two numbers that are stored as logarithms, you run into a wall. The arithmetic becomes nonlinear. The elegant trick that made multiplication free suddenly makes addition expensive. For six decades, every engineer who rediscovered Mitchell's idea ran into the same wall. The paper gathered citations and not much else.

On June 15, 2026, a startup called Tensordyne announced that it had finally gone over the wall.

---

## The Most Expensive Thing in a Data Center

To understand why this matters, you need to know one fact about the way artificial intelligence works today.

Every time a language model generates a word — the next word in a sentence you typed, the next line of code in a program it is writing — it performs hundreds of billions of multiplications. These multiplications are not metaphorical. They are actual mathematical operations, executed one by one in silicon, consuming actual watts of electricity. The servers that run the world's major AI models — the ones in the data centers belonging to Google, Microsoft, Amazon, and Meta — are, to a first approximation, multiplication machines.

Multipliers are the most expensive component in those machines. An adder, the circuit that handles addition, grows linearly with the number of bits it processes. A multiplier grows quadratically. A 16-bit multiplier takes up roughly sixteen times the silicon area of a 16-bit adder. Scale that up to a chip with hundreds of billions of transistors, and the multiplier budget becomes enormous. Goldman Sachs estimates that the world will spend $630 billion on AI computing infrastructure in 2026 alone. A significant fraction of that money is, in a very literal sense, paying for multipliers.

Tensordyne's Pareto number system does what Mitchell suggested. It stores numbers as logarithms, so multiplications become additions. The chip it has built — named Napier, after the Scottish mathematician who invented logarithms in the early 1600s — is manufactured at TSMC's most advanced three-nanometer process and contains 138 billion transistors. The company claims it can run AI models at thirteen times the speed and seventeen times the power efficiency of Nvidia's current flagship system.

The multiplier problem, in other words, appears to have been solved.

But the addition problem has not gone away. It has just been handled more cleverly than before. And in that distinction — between solving a problem and handling it more cleverly — lies the most interesting question in chip design right now.

---

## The Elegant Trap

Here is why Mitchell's trick breaks down, and why Tensordyne's fix is more interesting than a straightforward solution.

When you store a number as its logarithm, multiplying two numbers is simple: you just add their logarithms. The mathematical identity is log(A × B) = log(A) + log(B). Clean, exact, zero error.

Addition is a different story. If you want to add two numbers stored as logarithms, you need to compute the logarithm of their sum. There is no neat identity for this. The computation requires evaluating a specific function — mathematicians call it the Gaussian logarithm — that is curved and nonlinear. The traditional solution was a lookup table: a pre-computed list of answers that the chip could consult. For small, specialized chips, this was fine. For an AI accelerator running general-purpose models, the lookup tables became too large, too slow, and too power-hungry to justify the savings from the multiplication shortcut.

This is the wall Mitchell hit. For six decades, anyone who built a logarithmic chip for general computing ran into the same problem: the addition table eats back most of what the multiplication shortcut saved.

Tensordyne's solution is called Pareto, and its key insight is that the addition function does not need to be computed exactly — it only needs to be computed well enough. The company starts with Mitchell's approximation, which is already a rough answer, and then adds a handful of correction terms: bit shifts, truncations, and rounding operations that bring the average error down by a factor of roughly a hundred. The result is converted back to ordinary numbers for accumulation, and the final answer lands within 99.9 percent of what a conventional high-precision chip would produce.

This is not the same as solving the addition problem. It is more like negotiating a settlement with it. The Pareto system says: we accept that our addition will be slightly imprecise, and we accept it because our models still work. Testing on major open-source models — including the Llama and Falcon families — confirmed that the accuracy loss is invisible at the application level. Models ran, answers came out right, no retraining was required.

The settlement, in other words, turned out to be acceptable.

---

## A Different Approach, From 1959

Three years before Mitchell published his paper, a different engineer at a different institution had a different idea.

Jack Volder was working at Convair, an aerospace company, trying to solve a navigation problem for a new bomber. The plane's radar system needed to compute trigonometric functions — sines and cosines — very quickly, without a computer powerful enough to do the computation directly. Volder's solution was a technique he called CORDIC, for Coordinate Rotation Digital Computer. It worked by breaking a complicated calculation into a sequence of very simple steps: a shift, an addition, and a one-bit decision about which direction to go. Repeat that sequence enough times, and you converge on the exact answer to whatever trigonometric function you needed.

What made CORDIC unusual was not the shifting and adding — those are simple operations every chip can do. What made it unusual was the guarantee. Each additional step brought the answer closer. There was no approximation committed at the outset. There was no table consulted. There was just iteration, and the iteration converged.

CORDIC turned out to be capable of computing almost everything. Not just sines and cosines but exponentials, logarithms, square roots, hyperbolic functions. The same shift-and-add primitive, with a single mode switch — a bit that selected the geometry of the computation — handled all of them. Circular mode for trigonometry. Flat mode for ordinary arithmetic. Hyperbolic mode for logarithms, exponentials, and the curved mathematics of relativistic physics. Three modes. One primitive.

For sixty years, CORDIC was used in calculators, signal processors, and navigation systems. It was not used in artificial intelligence chips, because those chips ran on a floating-point standard ratified in 1985 that was optimized for the computing landscape of 1985. The standard is called IEEE 754, and it was a perfectly reasonable choice when AI was a laboratory discipline. It is a much less reasonable choice now that AI is spending $630 billion a year.

Researchers who have compared IEEE 754 floating-point arithmetic against CORDIC-native fixed-point arithmetic on the kinds of computations AI models actually perform have found a gap of two to ten times in energy efficiency. A 2019 study in the IEEE Transactions on Very Large Scale Integration established this figure as a measured result, not an estimate. The chip community has known about this gap for years. The gap has been unbooked on every balance sheet that counts.

---

## What the Two Systems Actually Are

To compare Tensordyne's Pareto approach and the CORDIC-native approach fairly, it helps to think of them as two different answers to the same question: what should a computer do with a multiplication?

**Pareto's answer:** Take the numbers into the logarithmic domain, where multiplication becomes addition. Handle the resulting addition awkwardly but well enough. Come back out into the regular domain and accumulate.

**CORDIC's answer:** Never do a multiplication in the first place. Instead, rotate. Shifting and adding is rotation. Rotation is the fundamental operation. From rotation, everything else follows.

These answers sound similar at the level of "avoid multiplication." They are deeply different at the level of what they can compute and what guarantees they can provide.

Pareto's settlement with the addition problem produces answers that are accurate enough for models tested so far. The key phrase is "models tested so far." The 99.9 percent figure comes from benchmarks on conventional transformer models running in conventional ways. It is a population-level accuracy measurement: on average, across many inputs, the output is very close to the high-precision result.

CORDIC's convergence guarantee is different in kind. At every step of a CORDIC computation, the error is known exactly: it is bounded by two raised to the power of negative n, where n is the number of steps taken. Double the steps, and the error bound falls by three quarters. The convergence is certified in hardware, not estimated from benchmarks. This distinction barely matters for a text completion. It matters enormously for a self-driving car deciding whether to brake.

---

## The Shape of the Problem

The most significant difference between the two approaches is not accuracy. It is geometry.

In 2024 and 2025, researchers at Columbia and Cornell published two papers that found something unexpected inside large language models. When they measured the curvature of the space in which these models organized their internal representations — the high-dimensional space where words and concepts lived — they found it was not flat. It was hyperbolic. The space curved away from flatness in a specific, measurable direction. The technical term is negative Ricci curvature, and it turns out to be the natural shape of hierarchical information: family trees, taxonomies, causal chains, anything where a root branches into progressively finer categories.

This matters because Pareto arithmetic is flat. The logarithm is a scalar transformation: it takes a number and maps it to another number. It does not know whether the computation it is performing lives on a flat surface or a curved one. The accumulation that follows the log-domain multiply-to-add conversion happens in ordinary Euclidean space, which is the flat case. For conventional transformer models trained on flat data, this works fine.

Researchers at NeurIPS 2025 demonstrated something that complicates this picture. They built a language model — a large one, with a billion parameters — that performed its operations in hyperbolic space rather than flat Euclidean space. This model outperformed its conventional flat counterpart on standard reasoning benchmarks. The advantage came from geometry: hyperbolic space can represent hierarchical structures more efficiently than flat space, and language and reasoning are deeply hierarchical.

Pareto cannot run this model the way it was designed to run. The log transform and the Euclidean accumulation would flatten the curvature the model was built to exploit.

CORDIC's hyperbolic mode — the m equals negative one setting — computes natively in curved space. The Lorentz distance, the Fisher information geodesic, the kind of arithmetic these models require: these are outputs of the hyperbolic CORDIC pipeline, not post-processing conversions. The geometry is not something to be handled afterward. It is baked into the iteration.

---

## The Honest Score

There is a number that should be stated clearly, because it changes the entire picture of this competition.

Tensordyne's Napier chip is fabricated at TSMC's three-nanometer process — the most advanced commercial semiconductor process in the world as of mid-2026. The CORDIC-native research chips that have been benchmarked most recently run at twenty-eight nanometers, a process that is many generations older. The CARMEN chip, which is the most thorough recent CORDIC-for-AI benchmark, achieves eleven-point-seven trillion operations per watt at twenty-eight nanometers.

The semiconductor industry has a rough rule of thumb: each new generation of process technology brings roughly two to three times the energy efficiency at comparable performance. Moving from twenty-eight nanometers to three nanometers covers several generations. By node scaling alone, a CORDIC-native chip at three nanometers would be expected to achieve somewhere between thirty-five and sixty trillion operations per watt — competitive with, or exceeding, Napier's arithmetic efficiency.

No CORDIC-native chip has taped out at three nanometers. Tensordyne's chip has.

This is the hardware lottery running in real time. The historian of technology Sara Hooker has written that research directions are not chosen on the basis of theoretical merit alone. They are chosen on the basis of co-fitness with the existing ecosystem — the chips that are available, the frameworks that are built around them, the industry inertia that flows toward whatever has manufacturing infrastructure behind it. The theoretically superior option does not automatically win. It wins only if it makes it to silicon before the inferior option captures the ecosystem.

Tensordyne is at three nanometers. CORDIC is at twenty-eight. That is the current state of the race.

---

## What the Claims Actually Mean

The numbers Tensordyne has announced deserve scrutiny, because they are doing several things at once.

The company compares a 288-chip Napier rack against a 72-chip Nvidia GB300 rack. Both consume roughly the same power — around 86 kilowatts for the accelerators in each configuration. This means that four times as many Tensordyne chips fit in the same power budget, by simple arithmetic. A significant fraction of the claimed thirteen-times speed advantage comes from this packaging density, not from arithmetic efficiency. Strip out the chip count advantage, and the per-chip arithmetic gain is closer to three to four times.

This is still a real gain. Three to four times the arithmetic efficiency per chip, from a change in mathematical representation, is substantial. The catch is that it is, as of June 2026, a simulated result. The Napier chip has taped out, meaning the design has been sent to TSMC for manufacturing. It has not shipped to customers. Systems are scheduled to arrive in the second half of 2027. At that point, the comparison will shift from Nvidia's current GB300 to Nvidia's upcoming Rubin architecture, which will have closed some of the gap.

The phrase "simulated results" in semiconductor announcements carries a specific meaning. It does not mean the company is being dishonest. It means the chip has not run the workloads yet, in the real world, under real conditions. The simulation was presumably rigorous. But simulation and silicon are different things, and the history of chip startups is littered with simulated results that did not survive contact with production.

---

## The Missing Certificate

There is a final distinction between the two approaches that receives almost no attention in the coverage of Tensordyne, and that may matter more than any of the efficiency numbers.

In June 2024, a Tesla autonomous vehicle was involved in an incident that resulted in a $243 million jury verdict. The details of the case involved questions about what the vehicle's inference system knew and when it knew it — whether the computation that preceded the vehicle's decision had actually converged to a reliable answer, or whether it had stopped at something close enough that looked like an answer.

This is not a problem unique to Tesla. It is a problem inherent in any system that uses a probabilistic confidence score as a proxy for "the computation is done." A confidence score says: based on the statistics of my training, this answer looks right. It does not say: the underlying arithmetic has converged to a provably correct result under the current conditions of this processor, at this temperature, with this silicon, at this voltage.

CORDIC's iterative structure allows for something that a fixed-depth approximation does not: a convergence certificate. Because each CORDIC step reduces the error bound by a known factor, a hardware implementation can verify, before acting on a result, that the computation has run long enough to reach the required precision. This is the same principle used in avionics, where hardware must be certified to specific fault-tolerance standards before it is trusted with a human life.

Tensordyne's Pareto approximation produces answers that are, on average, 99.9 percent accurate. That is a population statistic. It does not tell you, on any given inference, whether this answer is in the 99.9 percent or the 0.1 percent. There is no convergence certificate embedded in the architecture, because the architecture is not iterative. It computes once, to a fixed depth, and produces an answer.

For a chatbot generating text, this distinction is invisible. For a vehicle deciding whether to brake, it is not.

---

## Two Things That Are True at Once

This is where the story becomes genuinely interesting rather than simply technical.

Tensordyne's system is real, clever, and will likely ship to customers in 2027. The Pareto arithmetic gain is real. The memory density advantage is real. The ability to run models without retraining is real. For the dominant use case of 2026 — large language models running inference in data centers — it represents a meaningful improvement over the current state of the art.

And CORDIC's approach is also real, demonstrably more efficient at matched process nodes, geometrically correct for the next generation of AI models, certifiable for safety-critical applications, and extensible to quantum computing in ways that logarithmic arithmetic is not. Researchers at IBM demonstrated in 2026 that a twenty percent reduction in inference chip power consumption produces a three to five percent increase in electric vehicle driving range — a carbon accounting item worth billions of dollars at fleet scale that no life-cycle assessment for EVs currently captures. CORDIC-native arithmetic at the vehicle level is not just an efficiency number. It is an energy-transition variable.

These two things — "Tensordyne's approach will probably win the current product cycle" and "CORDIC-native is the more correct substrate" — are not contradictory. They describe the same situation from two different vantage points: the vantage point of what ships in 2027, and the vantage point of what the problem actually requires.

The history of technology is full of moments when the better answer lost because it arrived at the wrong time, at the wrong node, at the wrong moment in the ecosystem cycle. The compact fluorescent bulb was more efficient than the incandescent. It lost to LED. The technically correct intermediate technology lost to the one that arrived later, cheaper, and better-timed. This is not a tragedy. It is how technological transitions work.

The question is whether the right substrate — the one that gets the geometry correct, certifies the convergence, extends to quantum hardware, and reduces the carbon variable — makes it to three nanometers before the logarithmic approach captures the ecosystem.

As of June 17, 2026, Tensordyne has a chip at three nanometers. The CORDIC-native camp does not.

The addition problem has been handled. The geometry problem has not been touched.

One of those things is true of both systems.

---

## What to Watch For

**If Tensordyne's numbers hold in measured silicon:** The per-chip gain will be somewhere in the three to four times range against comparable Nvidia hardware, the rack-level gain will be partly density and partly arithmetic, and the company will have validated a production path for logarithmic AI inference.

**If hyperbolic language models go mainstream:** The flat-accumulation assumption in Pareto becomes a liability. Models designed to exploit the curvature of language — and the NeurIPS 2025 results suggest these models are better — will run on Pareto at a disadvantage. This is the moment CORDIC-native's geometric advantage becomes a product requirement rather than a theoretical preference.

**If automotive AI at ASIL-D safety levels scales up:** The convergence certificate gap becomes a product requirement for any chip sold into that market. CORDIC's iterative structure is the natural home for automotive safety certification. Pareto's fixed-depth approximation is not.

**If a CORDIC-native chip tapes out at three nanometers:** The comparison resets entirely, and the matched-node benchmark becomes possible for the first time. This may happen before Tensordyne ships to customers.

**If neither happens:** Logarithmic arithmetic captures the inference ecosystem, becomes the de facto standard for the next generation of AI chips, and the question of whether there was a better substrate becomes historical rather than current.

Jay Mitchell had the right idea in 1962. It took sixty-four years to get it to silicon. The question now is whether the more complete idea — the one that handles not just multiplication but geometry, convergence, and curvature — arrives before the window closes.

That is always the question with hardware. The window is open now. It will not stay open forever.

---

## Key Numbers

| | Tensordyne Napier (Pareto/LNS) | CORDIC-Native |
|--|------|------|
| Process node | TSMC 3nm | 28nm (most recent benchmark) |
| Efficiency benchmark | 17× tokens/watt vs GB300 rack (simulated) | 11.67 TOPS/W at 28nm (measured) |
| Per-chip arithmetic gain | ~3.3× vs GB300 | 2–10× vs IEEE 754 (Luo et al., 2019) |
| Addition problem | Approximate fix (99.9% model accuracy) | Not applicable — no log domain |
| Multiplication | Eliminated (log domain) | Eliminated (shift-and-add) |
| Geometry | Euclidean (flat accumulation) | Selectable: flat / circular / hyperbolic |
| Convergence certificate | No (fixed depth, population accuracy) | Yes (error bounded by 2^{−n} per n steps) |
| Quantum extension | None | Demonstrated O(n) depth quantum circuits |
| Models require retraining | No | No |
| Status | Taped out; ships Q2 2027 | Not taped out at 3nm |
| Named after | John Napier, inventor of logarithms (1614) | Jack Volder, Convair (1959) |

---

## Sources

Volder, J. — *The CORDIC Trigonometric Computing Technique.* IRE Transactions on Electronic Computers, 1959. The founding paper.

Mitchell, J.N. — *Computer Multiplication and Division Using Binary Logarithms.* IRE Transactions on Electronic Computers, 1962. The founding paper for what became LNS.

Luo et al. — IEEE Transactions on Very Large Scale Integration Systems, 2019. Measured 2–10× energy overhead for IEEE 754 versus CORDIC-native on iterative workloads.

Kumar et al. (CARMEN) — arXiv:2605.06878, June 2026. CORDIC-for-AI at 28nm: 4.83 TOPS/mm², 11.67 TOPS/W.

He et al. (HELM) — arXiv:2505.24722, NeurIPS 2025. Hyperbolic LLM outperforms Euclidean counterpart at billion-parameter scale on MMLU and ARC-Challenging.

Robinson, Dey & Sweet — arXiv:2410.08993, 2024; arXiv:2504.01002, 2025. Significantly negative Ricci curvature in production LLM token embeddings.

ILNN — arXiv:2602.23981, ICLR 2026. Fully intrinsic Lorentz architecture; eliminates all Euclidean operations.

Burge et al. — arXiv:2411.14434, 2024. Quantum CORDIC: trigonometric circuits at O(n) depth on quantum hardware.

Tensordyne press announcement — June 15, 2026. Napier tape-out; Pareto number system; TSMC 3nm; 300W; 138B transistors; $200M+ in expected orders.

NextPlatform interview with Gilles Backhus — June 16, 2026. Architecture details: 48 cores, 128×128 systolic arrays, novel accumulator design.

Recogni/Tensordyne — Pareto announcement, August 20, 2024. First public disclosure; accuracy results on Mixtral, Llama, Falcon, Stable Diffusion.

Hooker, S. — *The Hardware Lottery.* arXiv:2009.06489; CACM 2020. Co-fitness determines which research directions survive; the foundational paper on why the correct substrate does not automatically win.

IBM Research — 2026. Inference efficiency conversion rate: 20% reduction in inference power produces 3–5% increase in EV driving range.

Goldman Sachs — 2026. $7.6 trillion cumulative AI CapEx through the mid-2030s; $630–700 billion deployed in 2026.

SYCore — arXiv:2503.11685, 2025. Systolic CORDIC arrays: 4.64× throughput, 5.02× power reduction.

NeuEdge — arXiv:2602.02439, 2026. Sub-1W edge inference; 4.7× efficiency gain over baseline.

Safe-NEureka — arXiv:2602.04803, 2026. Hybrid modular-redundant DNN for safety-certified GNC; 24-cycle hardware fault recovery.

Walther, J. — *A Unified Algorithm for Elementary Functions.* AFIPS Spring Joint Computer Conference, 1971. Extended CORDIC to three modes: circular, flat, and hyperbolic.
