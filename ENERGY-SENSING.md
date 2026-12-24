# Energy Sensing: From Bioenergetic Control-State Failure to the Next Measurement

**Peter Viviani** · 24 December 2026 · Integrated research manuscript for scientific review

## Abstract

The core hypothesis is that a measurable loss of adaptive energy-sensing flexibility, together with structural reserve and verified target engagement, can explain or predict treatment response beyond diagnosis and conventional risk markers. The relevant signal is not simply how far one pathway moves, but how a tissue shifts among growth, repair and inflammation under challenge, recovers and responds to a second challenge. Peripheral trial outcomes motivate the question; negative Alzheimer’s and Parkinson’s trials constrain it. This is a hypothesis, not an established disease classification or a treatment recommendation.

We connect the framework to a practical problem: when does a measured signal outlast exposure, and when does that change a functional decision? In a published seven-analogue GLP-1 receptor screen [1], ranking by prewash versus postwash mean cAMP response reversed nine of 21 pairwise comparisons, and the top two did not overlap. The window-specific normalization, uncertainty and remaining receptor activity rule out interpreting that result as proof of durable recovery. For normalized nonnegative mixtures of fixed decay rates, we show why finite noisy measurements cannot distinguish persistence from arbitrarily slow decay without an independently justified rate bound. Under such a bound we derive a two-reading separation rule, and use an exact five-cube observability example to show why changing **what** is measured can matter even when changing **when** cannot. The translational proposal is a blinded challenge-and-recovery study and a held-out comparison against simpler measurements at equal cost. No new biological experiment, clinical validation, or product assessment is reported.

## 1. The control-state hypothesis

Cells must respond to scarcity without losing the ability to resume normal function. The proposal is not “low AMPK,” “high mTOR,” or “GLP-1 treats chronic disease.” It is that impaired switching, coordination or recovery across energy sensing, growth, repair and inflammatory pathways can be measured, and may predict response in some settings [6]. The test has three prespecified axes, not three explanations to invoke after a negative result:

| Axis | What to measure or verify | What it does not establish |
| --- | --- | --- |
| **Control-state flexibility** | Response amplitude, timing and recovery after a standardized challenge; preserved ability to respond again | A change in one static marker is not evidence of better repair |
| **Structural reserve** | Tissue-appropriate preservation of functioning architecture, measured before treatment; compare against ordinary staging | An imaging or disease-stage label alone does not measure rescue capacity |
| **Target engagement** | First exposure, then relevant-cell exposure where measurable, then a tissue-specific downstream or functional response | Plasma exposure, weight change and a peripheral biomarker are not evidence of engagement in the brain |

The proposed **Energy-Sensing Flexibility Index (ESFI)** is initially a vector, not a diagnostic score. The minimal panel combines AMPK activation and mTORC1 suppression/recovery; ULK1/TFEB behavior and a genuine measure of autophagic flux; mitochondrial function and recovery; and a tissue-appropriate inflammatory or functional readout. AMPK, mTORC1 and GLP-1R anchor the map; SIRT/PGC-1α signaling, oxidative and ER stress pathways, mitophagy, SASP and mitochondrial permeability are secondary measures where relevant. Static LC3-II or p62 measurements cannot substitute for a flux assay [28]. Record peak, time to peak, recovery and overshoot separately. Freeze feature definitions and report the vector before fitting or naming any composite score. Diagnosis-only, baseline markers, clinical risk and simpler challenge features are mandatory comparators.

Structural reserve is disease-specific. Candidate readings include organ function and fibrosis in renal or hepatic studies, and regional structural imaging with appropriate pathology markers in neurologic studies. A pathology marker can support diagnosis without being a measure of reserve. Define the target tissue, reserve measure and timing beforehand; test reserve as a modifier rather than implying that a failed study was merely “too late.”

## 2. Evidence and competing explanations

| Evidence tier | What is established for this argument | What remains open |
| --- | --- | --- |
| **Peripheral trials** | SELECT and FLOW reported cardiovascular and kidney benefits in their defined populations [20, 21]. ESSENCE reported improved histologic outcomes in its MASH study [22]. | Benefit does not isolate energy-sensing restoration, establish a cross-disease mechanism, or prove persistence after withdrawal. |
| **Alzheimer’s disease** | ELAD missed its primary endpoint; evoke and evoke+ did not slow clinical progression on their primary endpoint [23, 24]. | A biomarker signal is not clinical efficacy. A different stage or exposure is a prospective hypothesis, not an explanation already proved. |
| **Parkinson’s disease** | Lixisenatide had a phase 2 motor signal; the later phase 3 exenatide study did not show disease modification [25, 26]. | These are different agents and trials. Neither selective comparison nor a post-hoc subgroup demonstrates a class effect. |
| **Addiction, aging and progeroid biology** | A small randomized alcohol-use trial and separate progeria mechanistic work motivate narrower follow-ups [27, 29]. | Not grounds for routine treatment, a general aging claim, or extrapolating a specific progeroid mechanism to other tissues. |
| **Other settings** | Cancer, immune, infectious and psychiatric conditions are boundary tests, not established extensions. | The same signaling change can have opposite consequences in different compartments; do not pool them as one disease. |

The strong null is that existing benefits reflect conventional mediators, including weight, glycemia, blood pressure or correlated changes, rather than a distinct control-state mechanism. Observational estimates must also address selection, healthy-user effects and reverse causation. Prespecify the clinically relevant total effect separately from the hypothesized mechanism; conditioning on post-treatment weight or glycemia alone cannot settle mediation. Use available randomized or matched mechanistic comparisons with explicit assumptions, preserve negative results and separate exploratory subgroup analysis from confirmation. Drug classes discussed in V3, including incretins, SGLT2 inhibitors, metformin, rapalogs and ketone signaling, are research perturbations, not interchangeable treatments or evidence for combinations.

The Golden Horizon Principle supplied a distinction between structure and dynamics and a question about what a measurement boundary hides. It does not establish any biological mechanism. Nuclear-lamina and chromatin topology, protein-knot chirality and neural reciprocal-flow measures are exploratory. If pursued, compare them with standard morphology, conventional genomic or mechanical features and matched controls, and ask whether they add reproducible information on held-out systems. None is a prerequisite for the main hypothesis.

## 3. A worked example: what outlasts the peptide?

The framework needs an example where changing the measurement actually changes the decision. A published GLP-1 receptor screen provides one. It is not the scope of the program and it did not measure tissue recovery.

### Which two would you keep?

Imagine your company has seven candidates and room for two follow-ups. Pick the largest initial signal and you choose analogues 2 and 3. Pick the largest signal after washing the cells and you choose 1 and 7. The shortlists share nothing.

### A real screen, read in two different windows

Cary and colleagues measured signaling in cells expressing the human GLP-1 receptor [1]. They tracked a cellular messenger called cyclic AMP (cAMP). The researchers measured the area under its response curve (AUC) before and after washing away the surrounding solution. We ranked the seven numbered analogues by the published mean in each window.

**Before washing, highest first**  ·  2, 3, 5, 4, 1, 7, 6.

**After washing, highest first**  ·  1, 7, 2, 5, 3, 4, 6.

The numbered analogues follow the original study [1]. AUC is a percentage of native GLP-1 in that window.

## How stable is the reversal?

Analogue 1 moves from fifth to first. Its two numbers, 62 and 164, compare it with a different native reference in each window. They cannot tell us that its absolute signal grew after washing.

| Analogue | Before wash | After wash | Rank before | Rank after |
| --- | --- | --- | --- | --- |
| 1 | 62 ± 3 | 164 ± 1 | 5 | 1 |
| 2 | 100 ± 3 | 156 ± 10 | 1 | 3 |
| 3 | 99 ± 7 | 109 ± 19 | 2 | 5 |
| 4 | 70 ± 9 | 83 ± 9 | 4 | 6 |
| 5 | 94 ± 10 | 138 ± 21 | 3 | 4 |
| 6 | 43 ± 3 | 46 ± 1 | 7 | 7 |
| 7 | 56 ± 5 | 159 ± 5 | 6 | 2 |

Table 1. Derived ranks and selected numerical data from Cary et al. [1], Table 1. Mean ± standard error of the mean (SEM), n = 3 per washout assay. Native GLP-1 equals 100 separately in each column.

### Counting disagreements

Each analogue has six rivals, giving 7 × 6 / 2 = 21 distinct pairs. Twelve kept their order and nine switched. Kendall’s rank correlation is (12 − 9) / 21 = 1/7. This calculation uses rounded means from one panel. The comparisons share analogues and are statistically dependent.

### How much freedom do the error bars allow?

Let each mean move independently by up to k SEM. For each window, enumerate every strict ordering allowed by its seven intervals. Cross every feasible early order with every feasible late order and count disagreements. Exact ties are excluded.

| Allowed variation | Early orders | Late orders | Reversals possible |
| --- | --- | --- | --- |
| Published means | 1 | 1 | 9 of 21 |
| ±1 SEM | 18 | 30 | 4 to 13 of 21 |
| ±2 SEM | 66 | 84 | 2 to 15 of 21 |

Even at ±2 SEM, analogues 1 and 7 each start below 3 and finish above it. For 7 versus 3, the early intervals are [46, 66] and [85, 113]. The late intervals are [149, 169] and [71, 147].

These boxes test sensitivity to a stated perturbation. They carry no confidence level, ignore covariance and cannot validate a lead. The top-two example is a retrospective choice of metric. The original investigators studied signal duration, without selecting a commercial winner.

## What did the peptide change?

Suppose a signal stays high after the medium changes. The first question is whether the receptor is still being stimulated. Only then can we ask whether the cell changed the way it responds.

### Three questions of increasing difficulty

**1   Did the intended signal move?** Receptor activation can alter cAMP. In a different system the relevant readout might be insulin secretion or glucose uptake. Choose the biological function in advance. A large response can be helpful or harmful depending on the task.

**2   Did the signal last beyond measurable exposure?** A wash removes medium. Bound ligand, sustained receptor activity, downstream feedback and a slow reporter can all prolong the trace. Use an independent measure of exposure or receptor activity, alongside a readout with known response time. Record what remains unresolved [1].

**3   Did the response to a later challenge change?** A system can return to its original resting value yet react differently the next time. Compare responses to a matched challenge after recovery. Track peak size, time to recover and overshoot separately. A smaller peak could reflect protection, exhaustion or reduced viability.

### An energy-sensing map for selecting questions

| Example | Published observation | What remains open |
| --- | --- | --- |
| Apelin-13 [2] | In two groups of eight men, the higher exposure improved insulin sensitivity in a clamp study. | Would the change persist after exposure? |
| Ghrelin [3] | In eight men, insulin-stimulated glucose disposal fell from 6.1 to 3.9 mg/kg/min versus placebo. | Different studies cannot establish an opposing pair for treatment. |
| MOTS-c [4] [5] | Cell research links it to AMPK. Insulin-resistance findings include mouse experiments. | Compounded preparations have major human safety uncertainties. |

Energy Sensing V3 treated growth, repair and inflammation as separate dimensions [6]. AMPK helps cells respond to an energy shortfall. mTORC1 helps regulate investment in growth. A change in either marker alone cannot establish improved repair. A useful check would pair the signaling readout with a measure of how much damaged material the cell actually clears.

> Keep the three outcomes separate in the research record. A signal can be strong, long-lived and biologically unhelpful at the same time.

## What lasted in people?

A response during exposure, a measurable difference after withdrawal and a year of clinical remission are three different findings. These trials measured different things.

### A response that changes during continued exposure

In ten people with type 2 diabetes, average glucose fell from 13.1 to 4.9 mmol/L within four hours of GLP-1 administration. Insulin rose and then approached baseline while GLP-1 continued [7]. The response depended on the evolving state of the system. This experiment did not test lasting recovery.

### Two trials where the measured advantage faded

**LIBRA [8].** Among 51 people with early type 2 diabetes randomized after initial intensive insulin therapy, liraglutide improved an index of pancreatic beta-cell function at week 48. Two weeks after withdrawal the study could no longer demonstrate an advantage.

| LIBRA measure | Liraglutide | Placebo | P value |
| --- | --- | --- | --- |
| ISSI-2 at 48 weeks | 339.8 | 229.3 | 0.008 |
| ISSI-2 two weeks off | 191.9 | 238.1 | 0.20 |

ISSI-2 relates secretion to insulin sensitivity. A nonsignificant off-treatment comparison leaves uncertainty about the size and direction of any difference. It cannot establish equivalence.

**RISE [9].** In 267 adults, liraglutide with metformin produced the largest glucose-stimulated C-peptide improvement on treatment, while the additional response to arginine declined. Three months after withdrawal, none of the active groups showed sustained improvement in beta-cell function. Changing the probe changed the apparent answer.

### Evidence that a benefit can outlast treatment

**Weng et al. [10].** Among 382 newly diagnosed participants randomized in China, one-year remission was 51.1% and 44.9% in two initial insulin groups versus 26.7% with oral drugs. The analysis was per protocol. Initial control differed by arm, and diet and exercise continued. The trial supports a durable outcome in some people while leaving its mechanism open.

**Bunck et al. [11].** Four weeks off the study drugs after three years, change in a secretion measure adjusted for insulin sensitivity favored exenatide over glargine (+1.43 versus −0.99, P = 0.028). Only 36 of 69 participants completed three years. Background metformin and group differences in weight complicate attribution.

None of these trials tested the sampling rule below. No pooled effect estimate is appropriate. Clinical treatment decisions need their own evidence and medical supervision.

## When would one more reading help?

Imagine that every process in a cell keeps some fraction of its previous signal at each tick. Some processes fade quickly. Others barely move. A single readout blends their signals.

### The restricted model

Subtract a known baseline and normalize the initial positive deviation to exactly one. Let X be the fraction retained per equal interval, weighted by each component’s initial contribution. All weights are nonnegative and sum to one. Rates stay fixed, and fresh input has ceased.

$$
y_j=\mathbb{E}[X^j],\qquad 0\le X\le 1,\quad y_0=1,\quad m=y_1
$$

The second follow-up contains an exact clue. Its distance above the single-rate forecast is $y_{2}$ − m² = Var(X). A positive gap measures variation in retention rates under this model. It cannot identify how many mechanisms were involved.

### The best time depends on the first reading

Paper II of The Next Measurement [12] compares a single rate m with mixtures of the same exact mean and variance at least v = κm(1 − m), where 0 < m < 1 and 0 < κ ≤ 1. Put b = m + v/m. For j ≥ 2 the smallest possible gap is

$$
G_j=m\big(b^{j-1}-m^{j-1}\big).
$$

**Proof.** Give each component x its old weight multiplied by x/m. These weights sum to one and their mean is E[X²]/m ≥ b. Jensen’s inequality for the convex power j − 1 gives $y_{j}$ ≥ $mb^{j-1}$. Mass m/b at b and the rest at zero achieves equality at every time. A gap above twice the absolute error separates the cases. Otherwise, the two curves’ midpoints fit both at every tick.

### Exact reproduction of the earlier grid

We used 99 means from 0.01 to 0.99, four κ values (0.01, 0.05, 0.10, 0.25), five error bounds (0, 0.001, 0.005, 0.010, 0.020) and ticks 2 through 32. Each method spends one more reading. Waiting is free. The best fixed tick can differ by κ and error, while adaptive timing also sees m.

| Guaranteed cases out of 1,980 | Tick 2 | Best fixed | Adaptive |
| --- | --- | --- | --- |
| Exact rational recomputation | 1,126 | 1,132 | 1,256 |

These counts give equal weight to arbitrary design cases. They have no interpretation as patient accuracy. Uncertain m, continuing input or random errors that average down change the problem.

## Where a hidden signal becomes visible

Better timing cannot rescue a sensor that always reads zero. The five-cube model makes this failure concrete. We can build a changing field that every standard channel misses forever.

### A geometric example with no fitted parameters

PENTORA joins five 3 × 3 × 3 grids at their common center and pairs their corners. That leaves 135 − 4 − 20 = 111 sites. The standard sensors read the center, the shared corners and the six face sums in each room. In one room choose coordinates x, y, z from {−1, 0, 1}. Define two patterns [12, 13].

**Pattern U.** At each site use x(y² − z²). This is zero at the shared sites. Opposing contributions cancel on each face.

**Pattern V.** Assign the three axes weights (−1, −1, 2). At each face center put its axis weight. At each edge midpoint put half the weight of the missing axis. Set the center and corners to zero. Extend both patterns by zero into the other rooms.

### One location shows exactly the two-rate model

The graph Laplacian L sums the differences between a site and each neighbor. Direct substitution gives LU = 4U and LV = 6V. Shared sites receive zero net contribution. Under the update I − L/64, starting from (U + V)/2, the two patterns shrink at different rates. Every standard reading remains zero. At (1, 1, 0), both patterns start at one.

$$
y_j=\tfrac12\left[(60/64)^j+(58/64)^j\right]
$$

Here m = 59/64 and the variance is 1/4096. Over ticks 2 to 32, knowing only that mean and variance floor chooses tick 13. Knowing the exact two rates instead favors tick 25. Both compare with a single-rate curve of retention 59/64. That comparator need not be a hidden mode of this graph.

In the PhenFlex study, 20 men with type 2 diabetes and 20 healthy men differed on 18 of 132 fasting measures versus 58 response profiles [18]. These are group differences. They say nothing about diagnostic accuracy in a new patient.

> The practical question for a peptide lab is which second measurement could reveal a difference the first one hides. In RISE, glucose and arginine gave different views of secretion. The graph illustrates the logic without assigning a physical cube to a cell.

The computational checks reported in Energy Sensing IV verify all 54 local eigenvalue equations, 18 shared-site zeros, 12 zero face sums and both sensor values. The trilogy calls this local coordinate site 61.

## Three readings, opposite futures

Can a perfectly measured early response tell us whether a change will last? Consider two fading signals. They agree through the second follow-up, down to the last digit.

| Tick | A   Fully transient | B   Persistent component |
| --- | --- | --- |
| 0 | 1 | 1 |
| 1 | 2/3 | 2/3 |
| 2 | 8/15 | 8/15 |
| 3 | 32/75 | 12/25 |
| Long-run limit | 0 | 4/9 |

**A.** One sixth vanishes by the first tick. Five sixths retain 4/5 per tick. **B.** Five ninths retain 2/5 per tick. Four ninths remain constant. Use the convention that every component contributes at time zero. 

### How large a plateau can those readings hide?

Write p for the weight at retention 1. With m = $y_{1}$ < 1 and s = $y_{2}$, every compatible distribution obeys the following bound. For any a < 1, the squared distance (X − a)² equals (1 − a)² on the plateau. Elsewhere it is nonnegative. Set a = (m − s)/(1 − m) and rearrange.

$$
p\le\frac{\mathbb{E}[(X-a)^2]}{(1-a)^2}=\frac{s-m^2}{1-2m+s}
$$

The bound gives 4/9 exactly. A and B attain the lower and upper limits. Mixing them preserves the first three values and realizes every plateau between zero and 4/9. Perfect early measurements can leave a whole interval of incompatible futures.

### Why every real application needs a speed limit

A constant trace and a pure transient with retention 1 − h differ by at most jh at tick j. For any finite horizon T and positive absolute error ε, choose 0 < h ≤ 2ε/T with h < 1. The midpoint fits both at every observed tick. Eventually one trace goes to zero and the other stays at one.

> A finite noisy trace alone cannot prove permanence. To ask a narrower question, we must independently bound how slowly a temporary signal can fade. Without that evidence, report persistence only through the observed window.

## How much can any trace hide?

Even an entire series of perfect readings can hide a permanent component. Once we know the slowest possible temporary rate, we can calculate exactly how much ambiguity survives.

Assume every retention lies in [0, ρ] or equals 1, with 0 < ρ < 1. Observe $y_{0}$ through $y_{n}$ exactly, n ≥ 1. Take two distributions that agree on all these readings. How far apart can their plateau weights be? This is a bounded moment problem [14, 15, 19].

### A polynomial that isolates the plateau

Use the Chebyshev polynomial defined by $T_{n}$(cos θ) = cos(nθ). Let h(x) = $T_{n}$(2x/ρ − 1) and Q = h(1) > 1. On the temporary interval, |h| ≤ 1. Approximate the indicator of x = 1 by h(x)/(1 + Q). At every allowed x the error is at most 1/(1 + Q), including x = 1.

The distributions have the same expectation for every polynomial of degree at most n. Applying the error bound once to each distribution gives the following upper bound on the difference in plateau weights. The construction below attains equality.

$$
\max |p_A-p_B|=\frac{2}{1+T_n(2/\rho-1)}.
$$

### Why equality is possible

Take the n + 1 successive extrema of h on [0, ρ] and append 1, all in increasing order. At each node give it weight equal to the reciprocal of the product of its differences from every other node. Lagrange interpolation shows that the weighted sum of each power through n vanishes. It is the coefficient of degree n + 1 in the interpolant of that power.

The weights alternate signs, ending positive at 1. Separate the positive and negative parts and normalize each to total mass one. Their moments match. On positive nodes the indicator exceeds the approximation by exactly 1/(1 + Q). On negative nodes it falls short by the same amount. This attains the bound.

| Last tick n at ρ = 0.80 | 2 | 3 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- | --- |
| Exact worst gap | 44.44% | 20.00% | 8.16% | 1.23% | 0.18% |
| Noisy upper bound | 45.44% | 23.20% | 17.16% | 65.23% | 100% |

**Why the second row rises.** For two curves fitting the same readings within 0.001, corresponding moments can differ by 0.002. With $y_{0}$ exact, add 0.002 times the sum of absolute nonconstant coefficients of h divided by (1 + Q), then cap at one. The polynomial amplifies error. This is a loose bound for that filter. An optimal reader can always ignore later readings. The exact row and the noisy row answer different questions.

## A test with two readings

Suppose an independent calibration says that every temporary component retains at most ρ of its signal per tick. Can a second reading expose a residual that the last reading alone would miss?

### A restricted decision, stated before observing the trace

Take 0 < ρ < 1. The allowed retentions lie in [0, ρ] or equal 1. Let p be the mass at 1. The null has p = 0. The alternative has p at least a chosen positive minimum. Each observed reading differs from its true value by at most ε, with arbitrary dependence. The baseline and $y_{0}$ = 1 are exact.

Choose two positive integer ticks s < t in advance. Let a = $\rho ^{t-s}$. A purely temporary signal can retain at most a of its earlier value. For the true contrast C and the measured contrast Ĉ,

$$
C=y_t-a y_s,\qquad |\widehat C-C|\le\varepsilon(1+a).
$$

Under the null, C ≤ 0. Flag an excess only when Ĉ > ε(1 + a). A smaller reading can be inconclusive. Even a positive flag is conditional on the assumed model.

### The component that hides a plateau most effectively

A component with retention x contributes f(x) = $x^{t}$ − a $x^{s}$. Over [0, ρ] its minimum is −L. Differentiating gives the interior minimum at z, with both endpoints contributing zero.

$$
z=\rho(s/t)^{1/(t-s)},\qquad L=a z^s-z^t.
$$

A plateau contributes 1 − a per unit of mass. Even the most unfavorable mixture has C ≥ p(1 − a) − (1 − p)L. A guaranteed flag requires that lower bound to exceed twice the contrast error. Solving gives the following sufficient boundary for the chosen pair.

$$
p>D(s,t)=\frac{L+2\varepsilon(1+a)}{1-a+L}.
$$

For the last reading alone, the sharp boundary is $\rho ^{t}$ + 2ε when below one. The null spans [0, $\rho ^{t}$] and a signal with plateau p can reach as low as p. The two error intervals must be disjoint.

**Worked example.** With s = 8, t = 12 and ρ = 0.90, a = 0.6561. If the earlier measured value is 0.30 and ε = 0.005, a purely transient later reading cannot exceed 0.6561 × 0.30 + 0.0082805 = 0.2051105. Seeing 0.22 would justify an investigation of the assumptions.

The next section checks when the best two-reading boundary is unavoidable, even for a nonlinear decision rule. This is an application of classical moment bounds and experimental design [14–16]. Priority remains open.

## When precision changes the schedule

In the noiseless example, sample twice near the end. As uncertainty increases, move the first observation earlier. The longer interval gives a fading signal more time to separate from a residual.

We fixed ρ = 0.90, an exact baseline and start, ticks 1 through 12, two distinct fixed follow-ups and five absolute error bounds. Each percentage below is a fraction of the initial deviation. Smaller boundaries are better. A guarantee requires a plateau strictly above the unrounded boundary.

| Error bound | Tick 12 alone | Ticks 6 & 12 | Best pair | Best boundary |
| --- | --- | --- | --- | --- |
| 0.0% | 28.24% | 13.10% | 11 & 12 | 8.29% |
| 0.2% | 28.64% | 14.23% | 9 & 12 | 12.20% |
| 0.5% | 29.24% | 15.94% | 8 & 12 | 15.14% |
| 1.0% | 30.24% | 18.78% | 7 & 12 | 18.75% |
| 2.0% | 32.24% | 24.46% | 5 & 12 | 24.15% |

Table 2. Synthetic decision limits. The equal-budget comparison is column three versus column five. The final-only column spends one reading. The 0.5% row improves by 0.796 percentage points over ticks 6 and 12. These numbers are unrelated to the SEMs in Table 1.

### Why a smarter classifier cannot beat the best fixed pair

Let d be the smallest D over the 66 pairs at a given error. For any pair, write D for its own boundary and set q = d/D. Construct two distributions over retentions. The alternative places qD at 1, q(1 − D) at z and the rest at zero. The null places the following weight at ρ and the rest at zero.

$$
w=q\,\frac{D+(1-D)z^s+2\varepsilon}{\rho^s}
$$

Subtract the null readings from the alternative. At s the difference is −2εq. At t, substitution gives q[D(1 − a) − (1 − D)L − 2εa] = 2εq. Their midpoint is legal under both. Thus every pair has an ambiguous case at d. The minimizing pair separates every p > d by the preceding bound.

**Verification.** For all 330 cases the weights are valid, with w below 0.917. The script encloses $z^{s}$ using 96 binary steps and exact fractions, checks a strict minimum and verifies the weight inequalities. It also checks the 6 and 12 comparison with q = 1. Optimality covers these fixed pairs and worst-case errors. Adaptive schedules and statistical power are separate questions.

At ε = 0.005 the best boundary lies between 0.151403014745 and 0.151403014746. The other pair-specific D values are sufficient limits, with no general claim that each is tight.

## How to fool the test

The easiest way to manufacture a lasting effect is to underestimate how long a temporary effect can last. This failure occurs even with a perfectly measured signal.

### Failure 1   A temporary signal clears too slowly

Use the highlighted schedule, ticks 8 and 12, with ρ = 0.90 and ε = 0.005. A pure transient actually retains 0.97 per tick. Its plateau is exactly zero. With no measurement error the contrast becomes

$$
0.97^{12}-0.90^4\times 0.97^8\approx0.179628>0.0082805.
$$

The rule flags this signal. It has correctly challenged the assumed transient class. Interpreting that flag as permanent recovery would be false. Calibrate the slowest plausible decay independently for each readout. If a slower rate is credible, withhold the plateau interpretation.

### Failure 2   A real glucose trace rejects the model

Any positive mixture of fading rates observed at three equally spaced times must satisfy AC ≥ B² by Cauchy–Schwarz. In Karp et al. [17], the group 1 means for 50 subjects were 85 fasting and 125, 116, 107 at 30, 60, 90 minutes. Subtracting 85 gives 40, 31, 22.

$$
AC-B^2=40\times22-31^2=-81.
$$

Even shifting each reported mean by up to half a unit for rounding, the maximum is −18. Increase both outer values, reduce the middle one and check the two baseline endpoints. The baseline term is affine after cancellation. This checks rounding only. These are group means after oral intake, with possible continuing absorption. We reject this passive fit, with no individual inference.

### Failure 3   The base level moved

An unrecognized constant offset can look exactly like a residual. If y starts at one, adding a constant c > 0 and renormalizing gives (y + c)/(1 + c), a spurious plateau of c/(1 + c) for a fading y. An independent baseline control is essential. Baseline error is outside the theorem unless explicitly bounded in the normalized errors.

### How the company should record the result

For a flagged trace, report the duration observed, the reference signal and the uncertainty about residual exposure. Keep a later functional response as a separate result. A catalog claim about human recovery would require its own product-specific evidence.

> A persistent readout can be a warning about the model, the measuring device or continued drug activity. A functional claim needs separate evidence.

## The experiment worth funding

Start with existing, blinded time courses. Can two measurements predict a later functional response better than the laboratory’s current screen at the same measurement cost?

### 01   Choose the outcome before ranking candidates

Use an independent repeat-challenge response at a prespecified later window as the primary endpoint. One example is the difference in repeat-response AUC versus matched controls, normalized to a fixed reference. Keep its sign. Define in advance which direction is desirable for the intended function. Score cytotoxicity, residual exposure and measurement drift separately.

### 02   Reserve unseen families for testing

Split whole molecular families and assay batches before fitting. Keep technical replicates together and reserve an independent laboratory or campaign for confirmation. Require matched controls, response measurements on a common time grid, and a separate measure of residual activity. If these are missing, limit the analysis to descriptive rank stability.

### 03   Compare schedules at the same cost

Compare two scheduled readings against the laboratory’s existing two readings, midpoint plus endpoint, and the strongest fixed pair picked using training data. Use the same baseline, exposure controls, time horizon and prediction model for every pair. Include a simple single-endpoint baseline and report its lower cost. Freeze all model choices before unmasking outcomes.

The theorem optimizes separation of an ideal plateau. Predicting a later response is a different task. Evaluate the schedule as a hypothesis. Do not apply the plateau label if continuing inputs, rebound, unmeasured slow components or uncertain calibration invalidate the assumptions.

### 04   Specify what would change the decision

Use mean absolute prediction error, weighted equally by held-out family. Resample whole families to obtain a paired 95% confidence interval for error reduction. Set a minimum worthwhile reduction using follow-up costs before seeing outcomes. Track shortlist overlap and abstentions. Score abstentions with a fixed fallback prediction and report missing outcomes by group.

> Adopt the schedule only if the lower confidence bound on error reduction clears the prespecified margin against the best equal-cost comparator and the result repeats externally. A tie favors the simpler schedule. If the largest early signals already predict the later outcome, retire the added complexity.

The published table alone lacks the independent repeat-challenge outcome needed here. No participant-level data, proprietary assay records or new biological experiments were used.

## Translational validation and stopping rules

The experiment above tests the **measurement choice**; it does not by itself test the full disease hypothesis. Run the program in this order:

1. **Validate the dynamic phenotype.** In blinded, independently replicated disease and comparison samples, use matched baseline, challenge, recovery and repeat-challenge observations. Prespecify pathway readouts, a functional endpoint, viability and missing-data handling. Distinguish analytical variation from donor and batch effects. If the disease and comparison groups do not differ reproducibly, narrow the claim before proceeding.
2. **Test target engagement separately.** Separate exposure from tissue-specific activity and from the later functional response. The clinically relevant test is not whether a proxy moved, but whether the chosen intervention reached its intended compartment and changed a relevant function. When continued activity, drift or slow clearance cannot be ruled out, label persistence unresolved.
3. **Test incremental prediction and the null.** Compare a conventional model with models that add, in order, dynamic readouts, reserve and engagement. Prespecify held-out batches and cohorts, calibration and minimum useful effect size. Where trial-bank data permit, examine ELAD, evoke/evoke+, LixiPark and Exenatide-PD3 separately; do not manufacture missing measures or treat exploratory subsets as a prospective trial.
4. **Stop rather than explain away failure.** A reliable dynamic phenotype that adds no held-out value is not a useful predictor. If conventional mediators account for benefit under a credible causal design, prefer that explanation. If independently defined high-reserve, target-engaged conditions repeatedly show no functional benefit, narrow or reject the proposed mechanism for that setting. If a two-reading schedule ties the best simpler comparator, keep the simpler one.

**Evidence boundary.** Published trial outcomes, retrospective readout rankings, exact conditional mathematical claims and the proposed translational tests are separate evidence categories. The geometry is an observability example, not a model of a cell or a proof that a biological target is hidden. This synthesis neither recommends treatment nor proposes clinical dosing or combinations. Writing and computational work in the source drafts were AI-assisted; no independent peer review is claimed.

## Studies and source data

Numbers in the paper refer to these entries. Article descriptions identify the relevant experiment. Follow the links for the source. The review is selective and has no pooled effect estimate.

**[1]** Cary BP et al. Prolonged signaling of backbone-modified GLP-1 analogues. PNAS 122, e2407574122 (2025). Figure 1 and Table 1.  
<https://doi.org/10.1073/pnas.2407574122>

**[2]** Gourdy P et al. Apelin and insulin sensitivity in overweight men. Diabetes, Obesity and Metabolism 20, 157–164 (2018).  
<https://doi.org/10.1111/dom.13055>

**[3]** Vestergaard ET et al. Acute effects of ghrelin on glucose and lipid metabolism. Journal of Clinical Endocrinology and Metabolism 93, 438–444 (2008).  
<https://doi.org/10.1210/jc.2007-2018>

**[4]** Lee C et al. Mitochondrial peptide MOTS-c and metabolic homeostasis. Cell Metabolism 21, 443–454 (2015). Mechanistic and animal work.  
<https://doi.org/10.1016/j.cmet.2015.02.009>

**[5]** US Food and Drug Administration. Compounding substances with potential safety risks. MOTs-C entry. Safety uncertainty and immunogenicity. Accessed 22 December 2026.  
<https://www.fda.gov/drugs/human-drug-compounding/certain-bulk-drug-substances-use-compounding-may-present-significant-safety-risks>

**[6]** Viviani P. Energy Sensing V3. Research framework, 27 April 2026. Parts II and VI.  
<https://github.com/aumara-xyz/energy-sensing/blob/main/ENERGY_SENSING_V3.md>

**[7]** Nauck MA et al. GLP-1 during fasting hyperglycemia in type 2 diabetes. Diabetologia 36, 741–744 (1993).  
<https://doi.org/10.1007/BF00401145>

**[8]** Retnakaran R et al. Liraglutide and pancreatic beta-cell function in early diabetes. Diabetes Care 37, 3270–3278 (2014). LIBRA trial.  
<https://doi.org/10.2337/dc14-0893>

**[9]** RISE Consortium. Beta-cell function following withdrawal of treatment in adults. Diabetes Care 42, 1742–1751 (2019). RISE Adult Medication Study.  
<https://doi.org/10.2337/dc19-0556>

**[10]** Weng J et al. Intensive insulin therapy in newly diagnosed type 2 diabetes. Lancet 371, 1753–1760 (2008). Randomized multicenter trial.  
<https://doi.org/10.1016/S0140-6736(08)60762-X>

**[11]** Bunck MC et al. Beta-cell function after three years of exenatide or glargine. Diabetes Care 34, 2041–2047 (2011). Extension analysis.  
<https://doi.org/10.2337/dc11-0291>

## Mathematics and verification

**[12]** Viviani P. The Next Measurement. Research trilogy, 21 December 2026. Paper II, sections 1–4, and Paper III, section 6. Author-supplied draft. The assumptions and derivations used here appear in full in this paper.

**[13]** Viviani P. Observability of corner-glued cubic grids. Public mathematics preprint, 21 December 2026. Sections 2–3.  
<https://github.com/aumara-xyz/golden-horizon-principle/blob/main/research/corner-glued-grids/paper.md>

**[14]** Hausdorff F. Summationsmethoden und Momentfolgen II. Mathematische Zeitschrift 9 (1921). The moment problem on a bounded interval.  
<https://doi.org/10.1007/BF01279032>

**[15]** Bertsimas D, Popescu I. Optimal inequalities in probability theory. SIAM Journal on Optimization 15, 780–804 (2005).  
<https://doi.org/10.1137/S1052623401399903>

**[16]** Biedermann S, Dette H, Pepelyshev A. Optimal discrimination designs for exponential regression models. Journal of Statistical Planning and Inference 137, 2579–2592 (2007).  
<https://doi.org/10.1016/j.jspi.2006.03.015>

**[17]** Karp M et al. Interpretation of the oral glucose tolerance test. Diabetologia 8 (1972). Table 1, group 1.  
<https://doi.org/10.1007/BF01212163>

**[18]** Wopereis S et al. The PhenFlex mixed meal challenge. Genes & Nutrition 12, 21 (2017). Group-level time courses.  
<https://doi.org/10.1186/s12263-017-0570-6>

**[19]** Wu Y, Yang P. Chebyshev polynomials, moment matching, and optimal estimation of the unseen. Annals of Statistics 47 (2019). Related approximation and moment techniques in a different problem.  
<https://doi.org/10.1214/17-AOS1665>

## Additional translational references

- **[20]** Lincoff AM et al. SELECT. [NEJM](https://doi.org/10.1056/NEJMoa2307563).
- **[21]** Perkovic V et al. FLOW. [NEJM](https://doi.org/10.1056/NEJMoa2403347).
- **[22]** Sanyal AJ et al. ESSENCE phase 3 interim analysis. [NEJM](https://doi.org/10.1056/NEJMoa2413258).
- **[23]** Edison P et al. ELAD. [Nature Medicine](https://doi.org/10.1038/s41591-025-04106-7).
- **[24]** evoke and evoke+ investigators. [The Lancet](https://doi.org/10.1016/S0140-6736(26)00459-9).
- **[25]** Meissner WG et al. Lixisenatide in early Parkinson’s disease. [NEJM](https://doi.org/10.1056/NEJMoa2312323).
- **[26]** Vijiaratnam N et al. Exenatide-PD3. [The Lancet](https://doi.org/10.1016/S0140-6736(24)02808-3).
- **[27]** Hendershot CS et al. Semaglutide in adults with alcohol use disorder. [JAMA Psychiatry](https://doi.org/10.1001/jamapsychiatry.2024.4789).
- **[28]** Klionsky DJ et al. Guidelines for the use and interpretation of assays for monitoring autophagy, 4th edition. [Autophagy](https://doi.org/10.1080/15548627.2020.1797280).
- **[29]** Son SM et al. p300 nucleocytoplasmic shuttling and mTORC1 in Hutchinson-Gilford progeria syndrome. [Nature Cell Biology](https://doi.org/10.1038/s41556-023-01338-y).

## Version and provenance

This is the integrated manuscript. It preserves the technical treatment from [Energy Sensing IV](https://github.com/aumara-xyz/golden-horizon-principle/blob/main/research/energy-sensing-iv/Energy-Sensing-IV.md) inside the broader V3 hypothesis, with one abstract, one evidence map and one decision framework. The earlier documents remain historical versions. Clinical literature is selectively reviewed; this is not a systematic review. The rank calculations and numerical examples are descriptive or model-conditional, not estimates of clinical utility.
