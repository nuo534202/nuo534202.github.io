---
layout: post
title: "STAT3003 Survey Sampling｜Final Practice Test (Chapters 4–9)"
tags: [期末复习]
permalink: /misc/ss_review_practice.html
---

**120 minutes suggested · 80 marks.** Complete Parts A–C before reading the [answer key](#answer-key-and-worked-solutions). The optional tasks are unscored. A calculator is sufficient for the scored test. Use the specified approximations, retain intermediate precision, and round required sample sizes up after completing the calculation.

For two-sided 95% normal intervals use $z_{0.025}=1.960$. Here $z_q$ denotes the standard normal critical value with right-tail area $q$, and $\Phi$ denotes the standard normal CDF. Any additional critical values are supplied in the question. [Course outline](/misc/ss_review_outline.html) · [Study guide](/misc/ss_review_guide.html)

## Part A — Multiple choice (24 marks)

Choose one answer per question. Each question is worth 2 marks.

### A1. Probability sampling

Which condition is required for a probability sample designed to represent every element of the target population?

- **A.** Every possible sample has the same probability.
- **B.** All sampled elements must respond.
- **C.** Every population element has the same first-order inclusion probability.
- **D.** Each element has a known, strictly positive inclusion probability under the selection design.

### A2. Periodicity and EPSEM

A plant lists 600 readings in a repeating sequence of six machines. It takes every sixth reading after a uniform random start from 1 to 6. Which statement is correct?

- **A.** Each reading has inclusion probability $1/6$, and the sample contains readings from just one machine.
- **B.** The design is SRS without replacement of 100 readings.
- **C.** Every selected sample contains readings from all six machines.
- **D.** Readings from later machines have smaller first-order inclusion probabilities.

### A3. Stratification

A bike-share system needs estimates for each of its four depot types. Each depot type has a complete list, and a small type would contribute very few records under an overall SRS. Which plan best serves the stated need?

- **A.** Randomly select two of the four types and use every record in those types.
- **B.** Open a survey link for all depots and keep the first 100 responses.
- **C.** Randomly sample independently within every type, setting adequate sizes for the separate estimates.
- **D.** Use an overall SRS and assign each record to a type after sampling, relying on chance to provide adequate sizes.

### A4. Nonprobability methods

Interviewers are told to obtain 40 tenants and 60 owners. They speak to readily available visitors until each count is reached. Which method is this?

- **A.** Stratified random sampling.
- **B.** Quota sampling.
- **C.** Systematic random sampling.
- **D.** Snowball sampling.

### A5. Standard deviation, standard error, and simulation

Under independent sampling with fixed population variance, increasing the per-sample size from 25 to 100 has which effect on $SE(\bar X)$?

- **A.** It remains the same unless the number of Monte Carlo repetitions also changes.
- **B.** It is multiplied by two.
- **C.** It is divided by four.
- **D.** It is divided by two.

### A6. Central limit theorem

Which statement is accurate for an independent sample from a right-skewed population with finite variance?

- **A.** For sufficiently large $n$, the sampling distribution of the standardized mean can be approximately normal.
- **B.** Once $n\ge30$, individual observations are normally distributed.
- **C.** The sample mean stops being a random variable once $n\ge30$.
- **D.** Increasing the number of simulations makes the true sampling distribution narrower.

### A7. Interpreting a confidence interval

Which interpretation of a 95% confidence procedure is correct under its assumptions?

- **A.** About 95% of individual observations lie inside every computed interval.
- **B.** Approximately 95% of intervals formed in repeated samples contain the fixed population parameter.
- **C.** The next sample estimate is necessarily within the current interval.
- **D.** The current sample mean equals the population mean with probability 0.95.

### A8. Bootstrap studentization

For a bootstrap $t$ interval for the mean, what should be computed in bootstrap repetition $b$?

- **A.** $(\bar x_b^*-\mu)/s$.
- **B.** $(\bar x-\bar x_b^*)/(s/\sqrt n)$.
- **C.** $(\bar x_b^*-\bar x)/(s_b^*/\sqrt n)$.
- **D.** $\bar x_b^*$ alone.

### A9. A suitable critical value

Twelve independent observations come from a normal population with unknown standard deviation. Which procedure is exact under this model for a two-sided confidence interval for the mean?

- **A.** Use $z_{\alpha/2}$ with $s/\sqrt{12}$.
- **B.** Use $t_{\alpha/2,12}$ with $s/\sqrt{12}$.
- **C.** Use $t_{\alpha/2,11}$ with $s/12$.
- **D.** Use $t_{\alpha/2,11}$ with $s/\sqrt{12}$.

### A10. Defining power

A test of $H_0:\mu=100$ has power 0.80 at $\mu=106$. Which statement follows?

- **A.** At the specified true mean of 106, the probability of failing to reject is 0.20.
- **B.** There is an 80% posterior probability that $H_0$ is false.
- **C.** The Type I error probability is 0.20.
- **D.** The same power holds at every alternative mean.

### A11. Planning a proportion study

With an unknown population proportion and no useful prior data, why is $p_*=0.5$ commonly used for planning a Wald-interval sample size?

- **A.** It minimizes the planned sample size.
- **B.** It forces every realized sample to contain equal numbers of successes and failures.
- **C.** It maximizes the Bernoulli variance $p_*(1-p_*)$.
- **D.** It yields a zero estimated standard error.

### A12. Cluster design and precision

Two cluster samples plan the same total number of interviews and have the same positive intracluster correlation. Under the equal-size approximation, which grouping gives the smaller design effect?

- **A.** 8 clusters with 20 interviews in each.
- **B.** 20 clusters with 8 interviews in each.
- **C.** They give the same design effect.
- **D.** It depends only on the confidence level.

## Part B — Short answer (16 marks)

Each question is worth 4 marks. Explain the mechanism behind each answer.

### B1. Two-stage selection probabilities and weighting

A regional library network selects 5 of its 20 branches by SRS. Within each selected branch, it selects 6 staff members by SRS. One branch has 12 staff members and another has 48.

1. Compute the overall inclusion probability for a named staff member in each branch.
2. State whether staff in the two branches have equal inclusion probabilities. Give one design change that would make them equal, or describe how the existing design can be accounted for in estimation.

### B2. A sampling distribution by enumeration

A finite population contains four response times $\{1,3,7,9\}$ minutes. Take an unordered SRS of size 2 without replacement.

1. List the six sample means, retaining repetitions, and compute their expected value.
2. Find $\Pr(|\bar X-\mu|\le1)$ and the standard error of $\bar X$. Explain why a single sample mean can differ from $\mu$ even under this design.

### B3. Choosing the resampling calculation

A researcher has a small independent sample of repair costs with a long right tail. She wants a bootstrap $t$ interval for the mean and a percentile bootstrap interval for the median. Describe one iteration of resampling, the number of observations drawn per resample, and what is stored for each method. Explain how each set of stored values becomes an interval.

### B4. Comparing designs through simulation

Two 95% interval procedures are compared on the same known finite population. Both use samples of 40 and 1,000 repetitions. The results are:

| Design and interval | RMSE | Average half-width | Empirical coverage |
| --- | ---: | ---: | ---: |
| SRS | 3.2 | 6.7 | 0.956 |
| Stratified | 2.4 | 4.1 | 0.897 |

1. Explain how RMSE and empirical coverage were computed.
2. If the study requires coverage close to 95%, what does this evidence suggest? Also explain one way the finding could change if the stratified interval is recalibrated.

## Part C — Calculations (40 marks)

Each question is worth 8 marks. State the estimand and show your formulas, substitutions and conclusions. Answers using a supplied approximate critical value may differ slightly with rounding.

### C1. A finite-population mean and total

A theater has $N=240$ stage shifts in a season. An SRS without replacement of $n=24$ shifts gives $\bar x=18.40$ kilowatt-hours and $s=4.80$ kilowatt-hours of lighting use per shift.

1. Estimate the mean and construct an approximate 95% $t$ interval using $t_{0.025,23}=2.069$ and $\sqrt{1-n/N}$. **(3 marks)**
2. Estimate total seasonal lighting use and give its 95% interval. **(2 marks)**
3. Plan a new simple random sample whose total margin of error is at most 192 kilowatt-hours. Use 1.960 and treat $s^2$ as a planning estimate of the population variance defined with $N-1$. **(3 marks)**

### C2. Two proportions in one questionnaire

A recycling cooperative has $N=600$ member households. An SRS without replacement of 120 households finds that 36 would use a new glass drop-off point.

1. Give the point estimate and approximate 95% Wald interval using the variance convention $(1-n/N)\hat p(1-\hat p)/n$. Check success and failure counts. **(3 marks)**
2. A new questionnaire should estimate the glass drop-off proportion with a margin of error of 4.5 percentage points. Plan with $p_*=0.30$. A second question should estimate support for a repair café within 6 percentage points, and it has no prior estimate. Use the finite-population planning formula with $N-1$, compute the required size for each, and choose one size for the questionnaire. **(5 marks)**

### C3. Power of a left-tailed mean test

A transit agency wants to detect whether mean transfer time is below 14 minutes. Use the normal model with planning standard deviation 3.2 minutes. Assume independent sampling, negligible FPC, $H_0:\mu\ge14$, $H_1:\mu<14$, and $\alpha=0.05$. Evaluate power at $\mu_1=12.8$. Use $z_{0.05}=1.644854$ and $\Phi^{-1}(0.80)=0.841621$.

1. For $n=36$, find the rejection cutoff on the sample-mean scale and compute the power. You may use $\Phi(0.605146)=0.72746$. **(4 marks)**
2. Find the smallest integer sample size that gives at least 80% power at $\mu_1=12.8$. **(3 marks)**
3. Interpret the power from part 1 in one sentence. **(1 mark)**

### C4. Stratified estimates and cost allocation

A repair service independently selects an SRS without replacement in each of two service regions. In the table, $y$ is completion time in minutes. “Reopened” is recorded as 1 if another visit was required.

| Region | $N_h$ | $n_h$ | $\bar y_h$ | $s_h$ | Number reopened | Unit survey cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| North | 120 | 12 | 32 | 5 | 3 | 4 |
| South | 80 | 16 | 40 | 9 | 8 | 9 |

1. Compute the stratified estimate of the overall mean time and its approximate 95% $z$ interval, with the stratum-specific FPCs. **(3 marks)**
2. Compute the stratified estimate of the overall reopening proportion. Use the slide variance convention $\hat p_h(1-\hat p_h)/n_h$ with each FPC to compute the nominal 95% interval. Identify one warning sign for the normal approximation. **(2 marks)**
3. For a new survey, use $s_h$ as the planning within-region SD. Derive or state the cost-sensitive allocation fractions. Find the trial sample size to target a half-width of 1.50 minutes for an approximate 95% two-sided $z$ interval under those fractions. Give a feasible integer allocation at the rounded total and check its half-width. **(3 marks)**

### C5. PPS, equal probabilities, and clustering

Five community centers (A through E) have 40, 20, 60, 10 and 50 eligible participants, respectively. Each eligible participant belongs to exactly one center. Use single-start systematic PPS to select 3 centers. The observed start is 26, drawn uniformly from the integers 1 through the sampling interval. Select 5 participants by SRS without replacement in each chosen center.

1. List the cumulative ranges, interval, three PPS hits and selected centers. **(3 marks)**
2. Compute the first-stage selection probability of center D and the overall inclusion probability of an eligible participant at D. Is the stated participant design EPSEM across the five centers? **(2 marks)**
3. Assume $\rho=0.10$ in all centers. Ignoring finite-population effects and first-stage dependence for this part, use the equal within-center sample size approximation to compute the design effect and effective sample size for the actual plan. With fixed cost 48 per center and cost 3 per interview, compute the continuous optimum interviews per center. Can that number be used unchanged in all five centers? **(3 marks)**

## Optional practice

### O1. A single-proportion power calculation

A two-sided 5% $z$ test compares a water-saving adoption proportion to $p_0=0.40$. Find its approximate power at $p_1=0.55$ for $n=100$. Identify which standard error determines the rejection thresholds and which one determines the alternative probabilities. You may use $\Phi(1.0850)\approx0.86105$ and $\Phi(-4.9452)\approx0.00000038$, or calculate directly.

### O2. Comparing sampling methods in R or pseudocode

Create a finite population of 24 records, with outcome values $1,\ldots,24$ in that order. Compare SRS without replacement ($n=6$) with systematic sampling (interval 4, uniform start). Describe or implement 1,000 repetitions for each and report how you would compute the RMSE. The four systematic samples can be enumerated. Explain what happens if the outcomes instead alternate between 0 and 1 with the same sampling interval.

### O3. Ratio and regression estimation

This task uses the supplemental syllabus reading. An SRS of building sites gives $\bar x=10$ for floor area in hundreds of square meters and $\bar y=27$ for weekly electricity use in the exercise's units. The population floor-area mean is $\mu_X=12$, and the sample regression slope for electricity on area is $b=1.8$. Compute the ratio-adjusted and regression-adjusted means. State which method fits a strong linear relationship with a material nonzero intercept.

### O4. Power for two independent proportions

Two independent groups will each supply $n$ responses. A two-sided 5% test compares their proportions under a null difference of 0. The planning alternative is a difference of 0.12. Use $SE_0=SE_1=\sqrt{0.50/n}$ as the conservative planning approximation in both models.

1. Find the power for $n=100$ per group.
2. Find the smallest integer $n$ per group with approximately 80% power. You may use a calculator, a standard normal table, or numerical search. Use $\Phi^{-1}(0.80)=0.841621$. To distinguish close candidates, use $\Phi(0.263)\approx0.60372$, $\Phi(-3.657)\approx0.00013$, $\Phi(0.83885)\approx0.79923$, and $\Phi(0.84399)\approx0.80067$.

### O5. Sample size with a small stratum

A housing survey has two strata. Stratum A contains 60 addresses and has pilot proportion 0.50. Stratum B contains 40 addresses and has pilot proportion 0.05. Interview costs are equal. Use the slide planning variance $v_h=p_h^*(1-p_h^*)$ and the stratum-specific FPCs. The target half-width is 0.03 for an approximate 95% $z$ interval for the overall proportion.

1. Find the Neyman allocation fractions and continuous trial sample size. Show which stratum cannot take its trial allocation.
2. Suppose the team fixes that stratum as a census. Find the minimum whole number needed in the remaining stratum, and check the new design's total size and planned half-width.

---

## Answer key and worked solutions

### Part A

| Question | Answer | Reason |
| --- | --- | --- |
| A1 | C | It draws a conclusion about all eligible undergraduates using sample information. |
| A2 | B | ID codes are labels, visit counts are discrete, and Celsius temperatures have equal increments with a conventional zero. |
| A3 | D | The study follows the same households over time and the survey team observes their existing behavior. |
| A4 | A | Cognitive interviewing probes how specific questions are interpreted and answered. |
| A5 | C | Everyone can be sampled. Differential response associated with satisfaction can shift the respondent estimate. |
| A6 | B | A single frame entry covers multiple population elements. |
| A1 | D | A probability design supplies a known positive chance of selection for each target element. Unequal probabilities can be used. |
| A2 | A | Each position has one matching start. An interval equal to the period can keep all observations in one phase. |
| A3 | C | Independently sampling all types permits control of each type's sample size. |
| A4 | B | The subgroup targets are fixed and selection within them uses convenience. |
| A5 | D | $SE(\bar X)=\sigma/\sqrt n$, so its ratio is $\sqrt{25/100}=1/2$. |
| A6 | A | The normal approximation concerns the sampling distribution of the standardized mean. |
| A7 | B | Coverage is a property of the repeated interval procedure. |
| A8 | C | Center at the original estimate and divide by the resample-specific estimated SE. |
| A9 | D | With unknown $\sigma$, the standardized mean using $s$ follows Student's $t$ with $12-1$ degrees of freedom under the stated model. |
| A10 | A | At $\mu=106$, the Type II error probability is $1-0.80=0.20$. |
| A11 | C | $p_*(1-p_*)=0.25-(p_*-0.5)^2$. |
| A12 | B | The formula $1+(m-1)\rho$ is smaller when $m=8$ than when $m=20$. |

### Part B

**B1.** In the 12-staff branch, a named staff member has inclusion probability $(5/20)(6/12)=1/8$. In the 48-staff branch, it is $(5/20)(6/48)=1/32$ (1 mark for each). The design does not give the two staff members equal inclusion probabilities, so it is not EPSEM at the staff level (1). Sampling the same fraction of staff in each selected branch would give equal probabilities, with integer counts handled in the design. Alternatively, use inverse inclusion weights 8 and 32 under the existing design (1).

**B2.** The unordered samples $(1,3),(1,7),(1,9),(3,7),(3,9),(7,9)$ have means $2,4,5,5,6,8$ (1 mark). They are equally likely, with mean $\mu=5$ (1). Four means are within one minute inclusive, so probability $4/6=2/3$ (1). The variance is $(9+1+0+0+1+9)/6=10/3$, giving $SE=\sqrt{10/3}\approx1.826$ minutes. Different samples can contain different times, causing sampling error (1).

**B3.** Resample $n$ observations from the original sample of $n$ with replacement, and repeat $B$ times (1 mark). For the mean, record $T_b^*=(\bar x_b^*-\bar x)/(s_b^*/\sqrt n)$ (1). From its lower and upper quantiles $q_L,q_U$, use $[\bar x-q_U s/\sqrt n,\ \bar x-q_L s/\sqrt n]$ (1). Store the resample median for the second method and use the lower and upper quantiles of those medians directly (1).

**B4.** Compute $\sqrt{\sum_{b=1}^{1000}(\hat\theta_b-\theta)^2/1000}$ for RMSE (1 mark). Coverage is the number of intervals containing the known $\theta$ divided by 1000 (1). The given SRS procedure is close to nominal coverage and the stratified one undercovers despite its smaller RMSE and half-width (1). A design-matched or recalibrated stratified interval might improve coverage, possibly with some increase in width. The point-estimate RMSE is unaffected if the estimator stays the same (1).

### Part C

#### C1. Finite-population mean and total

1. $\hat\mu=\bar x=18.40$, $f=24/240=0.10$. The estimated SE is $(4.80/\sqrt{24})\sqrt{0.90}\approx0.9295$. The half-width is $2.069(0.9295)\approx1.9232$. The 95% mean interval is **$[16.48,20.32]$ kilowatt-hours per shift**.
2. $\hat\tau=240(18.40)=4,416$ kilowatt-hours. Multiply both unrounded endpoints or the half-width by 240 to get **$[3954.44,4877.56]$ kilowatt-hours**.
3. $E_\mu=192/240=0.80$ kilowatt-hours. With the specified $N-1$ variance convention, solve $E_\mu^2\ge 1.96^2(4.80)^2(1/n-1/240)$. First $n_0=(1.96(4.80)/0.80)^2=138.2976$, then $n^*=240n_0/(240+n_0)\approx87.739$. The plan requires **88 shifts**.

#### C2. Two proportions

1. $\hat p=36/120=0.30$. There are 36 successes and 84 failures. The adjusted half-width is $1.960\sqrt{(1-120/600)(0.30)(0.70)/120}=0.07334$. The approximate 95% interval is **$[0.2267,0.3733]$**.
2. Use $n_0=z^2p_*(1-p_*)/E^2$ and $n^*=600n_0/(599+n_0)$. For glass drop-off, $n_0\approx398.3881$ and $n^*\approx239.659$, so **240**. For the repair café, $p_*=0.50$, $n_0\approx266.7778$ and $n^*\approx184.882$, so **185**. Use **240 completed households** for both marginal precision targets.

#### C3. Left-tailed mean test

1. $SE=3.2/\sqrt{36}=0.53333$. At the null boundary, reject for $\bar X<14-1.644854(0.53333)=13.12274$ minutes. At $\mu_1=12.8$ the power is $\Phi((13.12274-12.8)/0.53333)=\Phi(0.605146)\approx\mathbf{0.72746}$.
2. Require $\Phi[-1.644854+1.2\sqrt n/3.2]\ge0.80$. Hence $n\ge[(1.644854+0.841621)(3.2)/1.2]^2\approx43.965$. The smallest size is **44**, with power about 0.80028. At 43 it is about 0.79223.
3. If the true mean is 12.8 minutes, about 72.7% of independent repetitions with 36 observations would reject $H_0$ using this rule.

#### C4. Stratified estimates and cost

1. $W_N=0.60,W_S=0.40$. The estimated mean is $0.6(32)+0.4(40)=\mathbf{35.2}$ minutes. The variance estimate is
   $$
   0.6^2(1-12/120)\frac{5^2}{12}
   +0.4^2(1-16/80)\frac{9^2}{16}=1.323.
   $$
   Half-width $=1.96\sqrt{1.323}=2.2544$, so the interval is **$[32.95,37.45]$ minutes**.
2. $\hat p_N=3/12=0.25,\ \hat p_S=8/16=0.50$. The weighted proportion is $0.6(0.25)+0.4(0.5)=\mathbf{0.35}$. The variance approximation is
   $$
   0.6^2(1-12/120)\frac{0.25(0.75)}{12}
   +0.4^2(1-16/80)\frac{0.50(0.50)}{16}=0.0070625.
   $$
   The half-width is 0.16472 and the nominal interval is **$[0.1853,0.5147]$**. North has only 3 reopenings, so a stratum-level success count is below the usual 5-count heuristic.
3. The allocation scores $N_h s_h/\sqrt{c_h}$ are $(300,240)$ and the fractions are $(5/9,4/9)$. Use
   $$
   n^*=\frac{120^2(5^2)/(5/9)+80^2(9^2)/(4/9)}
   {200^2(1.50/1.960)^2+120(5^2)+80(9^2)}
   \approx55.136 .
   $$
   At $n=56$, allocate **31 North and 25 South**. Replacing the pilot sample sizes by $(31,25)$ in the variance formula with the planning SDs gives a half-width of about **1.482 minutes**, which meets the target.

#### C5. PPS and cluster design

1. The ranges are A 1–40, B 41–60, C 61–120, D 121–130 and E 131–180. The interval is $k=180/3=60$. The hits are 26, 86, 146, selecting **A, C, E**.
2. Ten of the 60 possible random starts produce a hit in D, so its first-stage probability before the start is drawn is $\pi_D=10/60=1/6$. A prespecified participant at D has probability $(1/6)(5/10)=1/12$. Each center size is at most 60, so in any center $i$ the individual probability is $(M_i/60)(5/M_i)=\mathbf{1/12}$. The design is EPSEM. Center C is selected with certainty.
3. For $m=5$, $\mathrm{DEFF}\approx1+(5-1)(0.10)=\mathbf{1.4}$, and $n_{\mathrm{eff}}\approx15/1.4=\mathbf{10.71}$. The continuous optimum under the model is $m^*=\sqrt{48(1-0.10)/(3(0.10))}=\mathbf{12}$. Center D has only 10 eligible participants, so its capacity rules out a common allocation of 12 across all possible samples.

### Optional practice solutions

**O1.** $SE_0=\sqrt{0.40(0.60)/100}\approx0.04899$. The rejection cutoffs are $0.40\pm1.96(0.04899)$, or approximately 0.30398 and 0.49602. The alternative SE is $\sqrt{0.55(0.45)/100}\approx0.04975$. Standardizing the cutoffs around 0.55 gives about $-4.95$ and $-1.09$. Power is $\Phi(-4.95)+1-\Phi(-1.09)\approx0.861$. The cutoff depends on $p_0$, while rejection probabilities at the alternative depend on both the center and SE under $p_1$.

**O2.** The true mean is 12.5. In each of 1,000 rounds, draw six distinct random positions for SRS. For the second method draw a single uniform $r$ from 1 to 4, take positions $r+4j$ for $j=0,\ldots,5$, and compute the mean. Compute RMSE from the two sets of 1,000 sample means against 12.5. The four possible systematic means are 11, 12, 13 and 14, giving exact RMSE $\sqrt{1.25}\approx1.118$. The SRS mean is unbiased and has exact RMSE $\sqrt{(1-6/24)50/6}=2.50$ because the finite-population variance with denominator 23 is 50. For an alternating 0/1 list the systematic means can only be 0 or 1. The true proportion is 0.5 and the systematic RMSE is 0.5. In the alternating case, the SRS RMSE is $\sqrt{0.75/23}\approx0.181$, since the binary finite-population variance is $(24/23)(0.25)$. The changed order-to-outcome relationship reverses the precision advantage.

**O3.** Ratio estimate $(27/10)(12)=32.4$. Regression estimate $27+1.8(12-10)=30.6$. A strong linear relationship with a material intercept supports the regression adjustment.

**O4.** Let $\delta=0.12\sqrt{2n}$. The approximate power is $1-\Phi(1.96-\delta)+\Phi(-1.96-\delta)$. At $n=100$, $\delta\approx1.6971$, giving power about 0.3964. Solve the two-tail equation for 0.80, giving $n^*\approx272.537$, or use the near-tail estimate $[(1.96+0.841621)/(0.12\sqrt2)]^2$ to locate the candidate integers. At 272 the power is about 0.79923 and at 273 it is about 0.80067. Use **273 per group**, for 546 total.

**O5.** The planning variances are $(0.25,0.0475)$. The scores $N_h\sqrt{v_h}$ are $(30,8.718)$, giving $a\approx(0.77484,0.22516)$. Substitute the fractions into $\{\sum_hN_h^2v_h/a_h\}/\{100^2(0.03/1.96)^2+\sum_hN_hv_h\}$ to get $n^*\approx77.903$. It would assign about 60.36 interviews to A, which has capacity 60. Census A, so only B contributes to the variance. Solve
$$
1.96(0.40)\sqrt{0.0475(1/n_B-1/40)}\le0.03
$$
to get $n_B\ge17.913$. With 18 in B and 60 in A the total is **78**, and the half-width is about **0.02987**. This meets the stated planning formula. The small pilot proportion in B also calls for checking actual coverage before relying on the Wald interval.

## Review map

| Chapters | Questions |
| --- | --- |
| 4. Design and EPSEM | A1–A4, B1, B4, C5, O2 |
| 5. Sampling distributions and intervals | A5–A9, B2–B3 |
| 6. Finite-population mean | A9, B4, C1 |
| 7. Total and proportion | A11, C1–C2 |
| 8. Power and stratified means | A3, A10, B4, C3–C4, O1, O4 |
| 9. Stratified proportions, clusters and PPS | A12, B4, C4–C5, O5 |
| Syllabus supplemental reading | O3 |

Question formats were informed by the course assignments and in-class review. [Assignments folder](../assignments/) · [In-class final review](<../assignments/Final Review In-Class Exercise PPT.pdf>)
