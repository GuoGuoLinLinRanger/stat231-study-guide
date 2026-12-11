# STAT 231 — Complete Course Scope & Final-Exam Study Pack

> **Source & honesty note.** This document was distilled from the official STAT 231 (University of Waterloo, Fall 2026) course notes and the interactive study guide built from them. It is a faithful, complete map of **what the course covered** plus the key theory, formulas, and problem types. It is a *study/scope summary*, not a word-for-word transcript of every worked example in the notes — but every **topic, concept, formula family, and question type** that the course taught is listed. If a topic is not in the "Course Coverage Map" below, the course did not cover it.

---

## INSTRUCTIONS FOR AN AI TUTOR (e.g. Gemini) — read first

You are helping a student prepare for the **STAT 231 final exam (cumulative, Mon Dec 14 2026)**. Use this document as the **authoritative and complete scope of the course**.

- **Only quiz on topics that appear in the "Course Coverage Map" below.** Do not introduce material the course did not cover.
- **Chapter 3 was NOT taught this term — never ask about it.** (It covered probability-model topics the instructor skipped.)
- The final **focuses on Chapters 5–8** but is **cumulative**: Chapters 5, 6, and 7 explicitly build on Chapters 2 and 4, so questions may require pre-midterm tools (likelihood, MLE, pivotal quantities, the t/χ² distributions).
- The exam **provides a formula sheet** (the student cannot bring their own), so when testing, emphasize **choosing the right method, setting up the problem, interpreting results, and degrees-of-freedom reasoning** over rote formula recall.
- There are **one or two R questions**: the student is given **R output** and must read/interpret it — **never** asked to write R code.
- Favor questions that test **recognizing which technique applies**, **interpreting results in words** (strength of evidence, confidence statements), and the **conceptual traps** listed per chapter.

---

## Course Coverage Map (the exact scope — what WAS taught)

**Chapter 1 — Summarizing & Describing Data**
- 1.1 Language of statistics: unit, population, process, sample, variate, attribute; variate types (continuous, discrete, nominal, ordinal); response vs explanatory
- 1.2 Measures of location: mean, median, mode; order statistics
- 1.3 Measures of variability: range, sample variance (÷ n−1), standard deviation
- 1.4 Quantiles, quartiles, IQR, five-number summary
- 1.5 Measures of shape: skewness, kurtosis
- 1.6 Graphical summaries: relative-frequency/density histogram, bar & pie charts, empirical CDF, boxplot (+ outlier rule), run chart, scatterplot
- 1.7 Relationships between two variates: sample correlation r; two-way tables; relative risk
- 1.8 Descriptive statistics vs statistical inference (inductive vs deductive); the three inference problems (estimation, testing, prediction)
- 1.9 Types of empirical study: sample survey, observational, experimental

**Chapter 2 — Statistical Models & Maximum Likelihood**
- 2.1 Statistical models; families f(y;θ); parameter space; model fitting; standard families (Binomial, Poisson, Geometric, Exponential, Gaussian)
- 2.2 Parameter, estimator (random), estimate (number); statistic
- 2.3 The likelihood function L(θ); i.i.d. product form
- 2.4 Maximum likelihood; relative likelihood R(θ); log-likelihood ℓ(θ)
- 2.5 Finding an MLE (the recipe); boundary cases (Uniform)
- 2.6 Invariance property
- 2.7 Checking the model: histogram vs pdf, empirical vs fitted CDF, observed vs expected frequencies, QQ-plot
- 2.8 Combining likelihoods from independent studies

**Chapter 3 — NOT COVERED this term. Do not test.**

**Chapter 4 — Estimation: Sampling Distributions & Intervals**
- 4.1 Target vs study population; the estimator as a random variable
- 4.2 Sampling distributions; the Central Limit Theorem
- 4.3 Likelihood intervals (interval estimation from R(θ))
- 4.4 Confidence intervals & pivotal quantities; coverage; interpretation
- 4.5 The chi-squared and t distributions
- 4.6 Likelihood ratio → confidence interval; relationship between likelihood intervals and CIs
- 4.7 Confidence intervals in the Gaussian model (μ and σ, both unknown)
- 4.8 Approximate CIs via CLT (Poisson, Exponential, Binomial proportion); sample-size determination; exact exponential interval

**Chapter 5 — Hypothesis Testing**
- 5.1 Logic of a test: test statistic / discrepancy measure, p-value, strength-of-evidence scale
- 5.2 Tests in the Gaussian model: mean (σ known → z; σ unknown → t); standard deviation (χ²)
- 5.3 Likelihood ratio test — one parameter (Λ = −2 ln R ∼ χ²(1))
- 5.4 Likelihood ratio test — multiparameter (χ²(k−p)); comparing two means/rates
- CI ↔ test duality

**Chapter 6 — Gaussian Response Models & Regression**
- Simple linear regression model Y = α + βx + R, R ∼ G(0,σ)
- Fitting: least squares = MLE; estimators β̂, α̂; s_e² (÷ n−2)
- Inference for the slope: distribution, CI, test of β = 0 (t(n−2))
- Mean response CI vs prediction interval (the +1)
- Model checking with residuals (standardized residuals, residual plots, QQ)
- Comparing two population means: independent samples (pooled s_p², t(n₁+n₂−2)); paired data (differences, t(n−1))
- Reading R lm() / summary() output

**Chapter 7 — Multinomial Models & Goodness of Fit**
- 7.1 The two test statistics: likelihood-ratio λ = 2 Σ y ln(y/e); Pearson d = Σ (y−e)²/e; degrees of freedom df = k−1−p
- 7.2 Goodness of fit for a distribution (with/without estimated parameters); expected counts ≥ 5 rule
- 7.3 Two-way (contingency) tables: test of independence; expected e_ij = r_i c_j / n; df = (a−1)(b−1); homogeneity design

**Chapter 8 — Causal Relationships**
- 8.1 Association vs causation; confounding variables
- 8.2–8.3 Experimental vs observational studies; randomization; blinding, placebo, double-blind
- 8.4 The clofibrate study (the adherer trap); Simpson's paradox; criteria for causation from observational data

**Cross-cutting:** reading R output (t-test, lm(), chisq.test); using the provided formula sheet correctly.

---

## Exam logistics (facts)
- **Final:** Monday Dec 14, 2026, 4:00–6:30 pm, STC (0010/0020/1012), assigned seating.
- **Cumulative**, all chapters except Ch 3; focus on Ch 5+.
- **Formula sheet provided** (own sheet not allowed).
- **1–2 R questions:** read provided output, no code writing.
- Bring calculator + Watcard.

---

## How to study & where marks hide

| Chapter | Conceptually hard? | Mechanically hard? | Where you win/lose marks |
|---|---|---|---|
| 5 Testing | Yes (mental shift) | No | Interpreting the p-value & picking the statistic — **master first** |
| 6 Regression | No ("line + noise") | Yes (formula-heavy) | Choosing the right interval/df; reading residuals |
| 7 Goodness of fit | Low | Low (recipe) | Degrees of freedom; where expected counts come from |
| 8 Causation | Easy to grasp | None | **Precise wording** — all theory, no formulas |

**Study order:** Ch 5 logic → Ch 7 (reuses it) → Ch 6 (grind interval/df choice) → Ch 8 (conceptual).

**Five universal moves (every question):** (1) name the model/distribution; (2) classify the task — point estimate, interval, or test (prediction is its own category); (3) pick the tool (z/t/χ², or −2 ln R, or Σ(y−e)²/e); (4) count degrees of freedom deliberately; (5) answer in words (strength of evidence / confidence statement).

---

## Chapter 1 — Describing data (refresher)
- **Centre/spread:** $\bar y=\frac1n\sum y_i$; $s^2=\frac{1}{n-1}\sum(y_i-\bar y)^2=\frac{1}{n-1}(\sum y_i^2-n\bar y^2)$; $s=\sqrt{s^2}$. Mean is outlier-sensitive; median robust. **Mean > median ⇒ right-skew.**
- **The three sums (Ch 6 depends on these):** $S_{xx}=\sum(x_i-\bar x)^2$, $S_{yy}=\sum(y_i-\bar y)^2$, $S_{xy}=\sum(x_i-\bar x)(y_i-\bar y)$. Correlation $r=S_{xy}/\sqrt{S_{xx}S_{yy}}\in[-1,1]$ = **linear** strength only ($r=0$ ≠ unrelated; correlation ≠ causation).
- **Quantiles:** position $m=(n+1)p$; interpolate if not whole. Five-number summary; IQR; outliers beyond $q_{.25}-1.5\,$IQR or $q_{.75}+1.5\,$IQR.
- **Study types:** survey / observational / experimental (only experiments → causation).

## Chapter 2 — Likelihood & MLE (refresher, but foundational)
- **Objects:** $L(\theta)=\prod f(y_i;\theta)$ (data fixed, θ varies); $\ell=\ln L$; $R(\theta)=L(\theta)/L(\hat\theta)\in(0,1]$.
- **MLE recipe:** write $L$ → $\ell=\ln L$ (drop constants) → solve $\ell'(\theta)=0$ → confirm max ($\ell''<0$). Boundary (Uniform(0,θ)): reason from shape ⇒ $\hat\theta=y_{(n)}$.
- **MLE table:** Binomial $\hat\theta=y/m$; Poisson & Exponential $\hat\theta=\bar y$; Gaussian $\hat\mu=\bar y,\ \hat\sigma=\sqrt{\frac1n\sum(y_i-\bar y)^2}$ (**÷ n**, unlike descriptive $s^2$); Uniform $\hat\theta=\max y_i$; Multinomial $\hat\theta_j=y_j/n$.
- **Invariance:** MLE of $g(\theta)=g(\hat\theta)$. **Combine studies:** $L=L_1L_2$. **Model check:** QQ-plot straight ⇒ Gaussian reasonable (S-shape = kurtosis, bend = skew).

## Chapter 4 — Sampling distributions & intervals (refresher, but foundational)
- **Key idea:** the estimate wobbles (sampling distribution); report an interval from a **pivotal quantity** whose distribution is known. Ch 5 reuses these pivotals to test.
- $\bar Y\sim G(\mu,\sigma/\sqrt n)$ (Gaussian); **CLT:** $\frac{\sqrt n(\bar Y-\mu)}{\sigma}\approx G(0,1)$ for large n, almost any data. Spread ∝ $1/\sqrt n$.

| Estimating | Pivotal | Interval |
|---|---|---|
| μ, σ known | $\frac{\bar Y-\mu}{\sigma/\sqrt n}\sim G(0,1)$ | $\bar y\pm 1.96\,\sigma/\sqrt n$ (95%) |
| μ, σ unknown (usual) | $\frac{\bar Y-\mu}{S/\sqrt n}\sim t(n-1)$ | $\bar y\pm a\,s/\sqrt n$, $a=t_{n-1}$ |
| σ or σ² | $\frac{(n-1)S^2}{\sigma^2}\sim\chi^2(n-1)$ | asymmetric cut-offs |
| future Y (prediction) | $\frac{Y-\bar Y}{S\sqrt{1+1/n}}\sim t(n-1)$ | $\bar y\pm a\,s\sqrt{1+1/n}$ (wider) |
| proportion/rate, large n | CLT normal approx | $\hat\theta\pm a\sqrt{\widehat{\text{var}}}$ |

- **t vs χ²:** $t(k)$ symmetric, heavy tails, → G(0,1) — for a **mean, σ unknown**. $\chi^2(k)$ lopsided on $[0,∞)$, mean k — for a **variance**, and (Ch 5/7) likelihood-ratio/goodness-of-fit.
- **Trap:** "95% confident" describes the **recipe**, not a probability about your one computed interval. (Becomes the CI↔test duality in Ch 5.)
- Sample size for half-width d: $n\ge(1.96\sigma/d)^2$; proportion worst case $n\ge(1.96/2d)^2$.

## Chapter 5 — Hypothesis Testing (exam focus)
- **Logic:** assume $H_0$; build a test statistic $D$ ($0$ = agree, big = disagree); **p-value** $=P(D\ge d;H_0)$ = chance of data this extreme if the claim is true. Small p ⇒ evidence against $H_0$.
- **Strength scale:** p>0.10 none · 0.05–0.10 weak · 0.01–0.05 evidence · 0.001–0.01 strong · ≤0.001 very strong. Always say "…against $H_0$."
- **Gaussian tests:** mean — $\frac{|\bar y-\mu_0|}{\sigma/\sqrt n}$ (z) or $\frac{|\bar y-\mu_0|}{s/\sqrt n}$ (t(n−1)); two-sided $p=2P(T\ge d)$. SD — $U=\frac{(n-1)s^2}{\sigma_0^2}\sim\chi^2(n-1)$, asymmetric ⇒ $p=\min(2P(U\ge u),2P(U\le u))$.
- **LRT (one param):** $\Lambda=-2\ln R(\theta_0)\sim\chi^2(1)$; $p\approx 2[1-P(Z\le\sqrt\lambda)]$. *Why:* R scores claim vs best fit; −2 ln makes it "0 good, big bad"; large-n ⇒ χ². df = how many values $H_0$ fixes.
- **LRT (multiparameter):** $\lambda=2[\ell(\hat\theta)-\ell(\hat\theta_0)]\sim\chi^2(k-p)$; df = free params − params free under $H_0$. (Two Poisson means ⇒ df 1.)
- **CI ↔ test:** $\theta_0$ outside the 95% CI ⇔ p<0.05.
- **Traps:** one- vs two-sided (match $H_A$); p is NOT $P(H_0$ true); big p never "proves" $H_0$; significance ≠ importance (pair with a CI); χ²(1) exact only for Gaussian known-σ.

## Chapter 6 — Regression (exam focus)
- **Model & assumptions:** $Y_i=\alpha+\beta x_i+R_i$, $R_i\sim G(0,\sigma)$; assumes (1) straight line, (2) constant-size noise, (3) Gaussian noise, (4) independence. Checked via residuals.
- **Fit (least squares = MLE):** $\hat\beta=S_{xy}/S_{xx}$, $\hat\alpha=\bar y-\hat\beta\bar x$, $s_e^2=\frac{1}{n-2}(S_{yy}-\hat\beta S_{xy})$. Line through $(\bar x,\bar y)$. **Use t(n−2)** (two parameters fitted).
- **Slope inference:** $\frac{\hat\beta-\beta}{s_e/\sqrt{S_{xx}}}\sim t(n-2)$; CI $\hat\beta\pm a\,s_e/\sqrt{S_{xx}}$; test of no-relationship $H_0:\beta=0$ via $d=\frac{|\hat\beta|}{s_e/\sqrt{S_{xx}}}$.
- **Mean response vs prediction at $x_0$** (centred at $\hat\mu(x_0)=\hat\alpha+\hat\beta x_0$): mean CI $\hat\mu\pm a\,s_e\sqrt{\frac1n+\frac{(x_0-\bar x)^2}{S_{xx}}}$; prediction $\hat\mu\pm a\,s_e\sqrt{1+\frac1n+\frac{(x_0-\bar x)^2}{S_{xx}}}$. The **+1** = one individual's own noise ⇒ prediction always wider, never shrinks; both narrowest at $\bar x$.
- **Residuals:** $\hat r_i=y_i-\hat\mu_i$; standardized should look like G(0,1) scatter. Arch ⇒ non-linear; fan ⇒ non-constant variance; curved QQ ⇒ non-Gaussian.
- **Two groups:** independent → pooled $s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$, then $t(n_1+n_2-2)$. Paired (same unit) → differences $d_i$, one-sample $t(n-1)$.
- **Reading lm():** Estimate = $\hat\beta$; Std.Error = $s_e/\sqrt{S_{xx}}$; t value = Est/SE; Pr(>|t|) = p for β=0; Residual SE = $s_e$ on n−2 df.
- **Traps:** t(n−2) not t(n−1); mean-CI ≠ prediction interval; paired ≠ independent; never extrapolate; interpret slope in context.

## Chapter 7 — Goodness of Fit (exam focus)
- **Idea:** counts in k boxes; a model predicts expected counts $e_j$; compare observed vs expected.
- **Statistics:** $\lambda=2\sum y_j\ln(y_j/e_j)$ and $d=\sum\frac{(y_j-e_j)^2}{e_j}$; both $\sim\chi^2$(df); $p=P(W\ge\text{obs})=$ `1-pchisq(stat,df)`.
- **Degrees of freedom:** $\boxed{df=k-1-p}$ — $-1$ because counts sum to n; $-p$ one per parameter estimated to build $e_j$. Fully-specified fit ⇒ k−1; Poisson/Exp fit ⇒ k−2; two-way table ⇒ (a−1)(b−1).
- **Expected counts:** $e_j=n\hat\theta_j$ from $H_0$. Two-way independence $e_{ij}=r_ic_j/n$ (because independence ⇒ P(row)P(col)); homogeneity gives same counts/test.
- **Traps:** count p correctly; expected counts from $H_0$ not the data; every expected ≥ 5 (combine small cells, recount k); log = ln; big statistic ⇒ reject, small never "proves."

## Chapter 8 — Causation (exam focus — all wording, no formulas)
- **Association ≠ causation.** Three reasons two things move together: (1) x causes y; (2) y causes x; (3) a confounder z causes both.
- **Confounding:** a lurking variable that affects the response AND is tied to the explanatory variable, faking a non-causal association (ice-cream sales vs drownings ← hot weather). Often unmeasured in observational data.
- **Why randomization works (state precisely):** assigning treatment by coin flip **balances all confounders — even unknown ones — across the groups**, so the only systematic difference is the treatment ⇒ any outcome difference is caused by it. **Placebo** separates the real effect from the "being treated" effect; **double-blind** removes expectation bias in patient and evaluator.
- **Experimental vs observational:** experimental sets x (ideally random) ⇒ can establish cause; observational merely observes x ⇒ association only.
- **Simpson's paradox:** a confounder strong enough to reverse the pooled conclusion (grad admissions by department). Find the lurking subgroup variable.
- **Clofibrate adherer trap:** drug = placebo overall, but faithful "adherers" did better — and so did faithful placebo-takers. Adherence is self-selected (confounded); splitting by chosen behaviour discards randomization.
- **Observational causation criteria:** large effect, dose–response, consistency across studies, correct time order, plausible mechanism.
- **Traps:** never claim causation from observational data; "associated" ≠ "causes"; name the specific confounder and mechanism.

---

## Exam Playbook — question types → technique

**The R question:** given output (t-test / lm() / chisq.test), identify what was run, locate estimate / SE / statistic / df / p-value, then answer (CI = estimate ± a·SE, or read p and state strength).

### Ch 5 — Testing
- Test a mean μ=μ₀ → $\frac{|\bar y-\mu_0|}{s/\sqrt n}$; z if σ known else t(n−1); two-sided p=2P(T≥d).
- Test a SD σ=σ₀ → $U=\frac{(n-1)s^2}{\sigma_0^2}\sim\chi^2(n-1)$; double the smaller tail.
- LRT one param → find θ̂; λ=−2 ln R(θ₀) ∼ χ²(1); p=2[1−P(Z≤√λ)].
- Compare two rates/means → maximise free & restricted; λ=2[ℓ(θ̂)−ℓ(θ̂₀)] ∼ χ²(k−p).
- "Is θ₀ plausible?" → CI↔test: outside 95% CI ⇔ p<0.05.
- Interpret a p-value → strength table + "evidence against H₀" + pair with CI.

### Ch 6 — Regression
- Fit the line → β̂=S_xy/S_xx, α̂=ȳ−β̂x̄.
- "Any relationship?" β=0 → d=|β̂|/(s_e/√S_xx) ∼ t(n−2).
- CI for slope → β̂ ± a·s_e/√S_xx.
- Mean response vs prediction → recognise which; prediction adds +1 (wider); narrowest at x̄.
- Residual-plot comment → arch=non-linear, fan=non-constant variance, curved QQ=non-Gaussian.
- Two groups → pooled s_p², t(n₁+n₂−2). Paired → differences, one-sample t(n−1).
- Read lm() → Estimate=β̂; Pr(>|t|)=p for β=0.

### Ch 7 — Goodness of fit
- Fully-specified fit (fair die) → e_j=n·p_j; df=k−1.
- Estimate a parameter (Poisson fit) → θ̂=ȳ first; df=k−2; combine cells so e≥5.
- Two-way independence → e_ij=r_i c_j/n; df=(a−1)(b−1).
- Homogeneity → same test.
- Read chisq.test → pull stat+df; p=1-pchisq(stat,df).

### Ch 8 — Causation
- "Can we conclude cause?" → identify design; observational ⇒ name a confounder; experiment ⇒ cause defensible.
- "Why randomize?" → balances all confounders (even unknown) ⇒ only difference is the treatment.
- Simpson's paradox → find the lurking subgroup variable; pooled result misleading.
- Adherer-style critique → self-selected ⇒ confounded; randomization lost.
- Define/distinguish terms → experimental (sets x) vs observational; placebo/double-blind remove expectation bias.

---

## Exam-day recognition checklist
- **Counts in categories?** → Ch 7 goodness of fit (χ², df=k−1−p).
- **Two variables, a line/scatter?** → Ch 6 regression (t(n−2); mean vs prediction).
- **A claim about one/two means or a rate?** → Ch 5 test (pick z/t/LRT; strength table).
- **"Does X cause Y / is this study valid?"** → Ch 8 (design + confounder, precise words).
- **"Which values are believable / give a range?"** → Ch 4 interval (which pivotal?).
- **"Best estimate of θ?"** → Ch 2 MLE (recipe or table; invariance for functions).
- **Always:** name the model → classify the task → pick the tool → count df → answer in words.

---

*Companion to the interactive STAT 231 study guide. Final: Mon Dec 14, 2026.*
