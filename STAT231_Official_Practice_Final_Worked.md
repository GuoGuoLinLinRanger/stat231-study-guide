# STAT 231 — Official Practice Final, Worked & Taught (Ch 5–8 focus)

> Built from the official **Practice Questions for Final Exam** (Boudreau & Dawoud, Fall 2026) and the instructor's **Solutions** (C. Boudreau, updated Dec 11 2026). Every number here was re-checked and matches the official solution. The final is **Mon Dec 14 2026**; a formula sheet is **provided** in the exam, so the skill being tested is *choosing the method, the degrees of freedom, and the interpretation* — which is exactly what this walks through.

## For an AI tutor (Gemini): how to use this file
Quiz the student on the **methods** below (two-way goodness-of-fit, two-sample Gaussian tests/CIs, simple linear regression, reading `lm()` output, two-proportion CLT intervals and pooled tests, and causation/confounding). These are the Chapter 5–8 techniques the final emphasizes. Give them *new-number* versions of these five questions and check their setup, degrees of freedom, and interpretation sentence. Do **not** ask about Chapter 3 (not covered). The course convention on the formula sheet: the subscript on $t_{n;p}$, $z_p$, $\chi^2_{n;p}$ **is the confidence level** — e.g. $t_{13;0.95}=2.16$ already is the two-sided 95% value, so do not re-split to 0.975.

---

## The five later-chapter methods (quick toolkit)

| Method | When | Core formula | df |
|---|---|---|---|
| **Two-way independence test** | counts cross-classified by two variables | $e_{ij}=\dfrac{r_i c_j}{n}$; $\lambda=2\sum\sum y_{ij}\ln\dfrac{y_{ij}}{e_{ij}}$ | $(a-1)(b-1)$ |
| **Two-sample Gaussian (common σ)** | compare two means, equal-variance assumed | pool $s_p^2=\dfrac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$; $d=\dfrac{|\bar y-\bar x|}{s_p\sqrt{1/n_1+1/n_2}}$ | $n_1+n_2-2$ |
| **Simple linear regression** | fit $Y=\beta_0+\beta_1x+R$ | $\hat\beta_1=\dfrac{S_{xy}}{S_{xx}}$, $\hat\beta_0=\bar y-\hat\beta_1\bar x$; test slope $d=\dfrac{|\hat\beta_1|}{s_e/\sqrt{\sum(x_i-\bar x)^2}}$ | $n-2$ |
| **Reading `lm()`** | fill missing output | t value = Estimate ÷ Std.Error; Residual df $=n-2$ | $n-2$ |
| **Two proportions (CLT)** | compare two Binomial rates | CI: $(\hat\theta_1-\hat\theta_2)\pm 1.96\sqrt{\tfrac{\hat\theta_1(1-\hat\theta_1)}{n_1}+\tfrac{\hat\theta_2(1-\hat\theta_2)}{n_2}}$; **pooled** test uses $\hat\theta_p=\tfrac{y_1+y_2}{n_1+n_2}$ | normal |
| **Causation** | "does X cause Y?" | observational ⇒ association only; name a **confounder** | — |

**Universal finish:** every test ends with a *sentence* (strength of evidence / what it means), and every CI with an interpretation in context.

---

## Question 1 — Two-way table + causation (Ch 7 & 8)

**Setup.** 700 adults, vaccination status × flu. People *chose* whether to vaccinate.

| | Flu | No flu | Total |
|---|---|---|---|
| Vaccinated | 18 | 382 | 400 |
| Not vaccinated | 33 | 267 | 300 |
| Total | 51 | 649 | 700 |

**What it tests:** a test of **independence** in a 2×2 table (Ch 7), then a **causation** critique (Ch 8).

**(a) Hypotheses + expected counts.**
- $H_0:\ \theta_{ij}=\alpha_i\beta_j$ for all $(i,j)$ (vaccination status and flu are **independent**); $H_a:\ \theta_{ij}\neq\alpha_i\beta_j$ for one or more pair. Here $\alpha_i=P(\text{row }i)$, $\beta_j=P(\text{col }j)$.
- Expected $e_{ij}=\dfrac{r_i c_j}{n}$: $e_{11}=\dfrac{400\cdot51}{700}=29.14$, $e_{12}=\dfrac{400\cdot649}{700}=370.86$, $e_{21}=\dfrac{300\cdot51}{700}=21.86$, $e_{22}=\dfrac{300\cdot649}{700}=278.14$. (Check: $29.14+370.86=400$ ✓.)

**(b) LR statistic, df, p-value.**
$$\lambda=2\sum_i\sum_j y_{ij}\ln\frac{y_{ij}}{e_{ij}}=2\Big[18\ln\tfrac{18}{29.14}+382\ln\tfrac{382}{370.86}+33\ln\tfrac{33}{21.86}+267\ln\tfrac{267}{278.14}\Big]=10.63.$$
df $=(a-1)(b-1)=(2-1)(2-1)=1$. $p=P(\chi^2_1\ge10.63)<0.005$ ⇒ **reject $H_0$**: vaccination status and catching the flu are **not independent**.

**(c) Proportion with flu in each group.**
$P(\text{flu}\mid\text{vaccinated})=\dfrac{18}{400}=0.045=4.5\%$; $P(\text{flu}\mid\text{not vaccinated})=\dfrac{33}{300}=0.11=11\%$.

**(d) Does it show the vaccine *causes* lower flu?** **No.** The study is **observational** — people chose whether to vaccinate. A plausible **confounder is health-consciousness**: people who get vaccinated may also wash their hands more and avoid sick contacts, which lowers flu risk on its own. So the association need not be causal.

---

## Question 2 — Two-sample Gaussian, common σ (Ch 6 / Ch 5)

**Setup.** Battery lifetimes. Brand Y: $n=8$, mean $42.1$, s.d. $3.4$. Brand X: $n=7$, mean $38.6$, s.d. $3.9$. Assume Gaussian with a **common** $\sigma$.

**(a) Pooled variance + equal-variance check.**
$$s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}=\frac{7(3.4^2)+6(3.9^2)}{8+7-2}=\frac{80.92+91.26}{13}=13.24.$$
Check ratio $\dfrac{s_2^2}{s_1^2}=\dfrac{15.21}{11.56}=1.32\ (<4)$ ⇒ equal-variance assumption is **very reasonable**.

**(b) Do both brands last the same time? (two-sided)**
$$d=\frac{|\bar y-\bar x|}{s_p\sqrt{1/n_1+1/n_2}}=\frac{|42.1-38.6|}{\sqrt{13.24}\,\sqrt{1/8+1/7}}=1.858,\quad t(13).$$
$p=2\big(1-P(t_{13}\le1.858)\big)\approx 2(1-0.95)=0.10$. Since $p\approx0.10>0.05$, **fail to reject $H_0$** — no evidence the brands differ.

**(c) Brand X claims longer: test $H_0:\mu_Y=\mu_X$ vs $H_1:\mu_Y>\mu_X$ (one-sided).**
Same statistic **without** the absolute value: $d=\dfrac{\bar y-\bar x}{s_p\sqrt{1/n_1+1/n_2}}=1.858$. One-sided ⇒ reject only when $d$ is large: $p=P(t_{13}>1.858)<0.05$ ⇒ **reject $H_0$**. Brand Y lasts **longer** than Brand X.

**(d) 95% CI for $\mu_Y-\mu_X$.**
$$\bar y-\bar x\pm t_{13;0.95}\,s_p\sqrt{\tfrac1{n_1}+\tfrac1{n_2}}=3.5\pm 2.16\sqrt{13.24}\sqrt{\tfrac18+\tfrac17}=3.5\pm4.068=[-0.57,\ 7.57].$$

**(e) Why no contradiction between (b) and (c)?** (b) is **two-sided**, (c) is **one-sided**. The two-sided $p\approx0.10$ is just above the 5% threshold; the one-sided test puts all 5% in one tail, so its $p\approx0.043<0.05$. A one-sided test is more powerful *when the effect is in the hypothesized direction*, so it can reject while the two-sided test does not — no contradiction.

---

## Question 3 — Simple linear regression (Ch 6)

**Setup.** 12 students: hours studied $x$ vs quiz score $y$ (out of 100), $Y_i\sim N(\beta_0+\beta_1x_i,\sigma^2)$. $n=12$, $\sum x_i=75$, $\sum y_i=833$, $\sum(x_i-\bar x)^2=88.25$, $S_{xy}=309.7511$, $S_{yy}=1098.9211$.

**(a) MLEs of $\beta_0,\beta_1$.** $\hat\beta_1=\dfrac{S_{xy}}{S_{xx}}=\dfrac{309.75}{88.25}=3.51$; $\hat\beta_0=\bar y-\hat\beta_1\bar x=\dfrac{833}{12}-3.51\cdot\dfrac{75}{12}=47.48$. Line: $\hat y=47.48+3.51x$.

**(b) $s_e^2$ (estimate of $\sigma^2$).**
$$s_e^2=\frac{1}{n-2}\Big(S_{yy}-\hat\beta_1 S_{xy}\Big)=\frac{1}{10}\big(1098.92-3.51\cdot309.75\big)=1.17.$$

**(c) Test $H_0:\beta_1=0$.**
$$d=\frac{|\hat\beta_1|}{s_e/\sqrt{\sum(x_i-\bar x)^2}}=\frac{3.51}{\sqrt{1.17}/\sqrt{88.25}}=\frac{3.51}{0.1152}=30.46,\quad t(10).$$
$p=2(1-P(t_{10}<30.46))\approx 0$ ⇒ **reject $H_0$**: very strong evidence of a linear association.

**(d) 95% CI for $\beta_1$.**
$$\hat\beta_1\pm t_{10;0.95}\,\frac{s_e}{\sqrt{\sum(x_i-\bar x)^2}}=3.51\pm2.228\cdot0.1152=3.51\pm0.2565=[3.25,\ 3.77].$$
Each extra hour of study is associated with a mean score between **3.25 and 3.77 points higher**.

**(e) Predict the score of a 25-hour student?** $\bar x=75/12=6.25$, so $x=25$ is **far outside** the observed range — extreme **extrapolation**. The model would give $\hat y=47.48+3.51(25)=135.23$, i.e. **135%**, which is impossible. So **no**, it is not sensible.

---

## Question 4 — Reading `lm()` output (Ch 6)

**Setup.** Monthly electricity cost on house size, $n=25$. Output has blanks:
```
            Estimate Std. Error t value Pr(>|t|)
(Intercept)  10.2000     2.6000    (A)     (B)
size          1.8500     0.4200    (C)     (D)
Residual standard error: 3.1 on (E) degrees of freedom
```

**(a) Fill the blanks.** t value = Estimate ÷ Std.Error ⇒ $(A)=10.2/2.6=3.92$, $(C)=1.85/0.42=4.40$. Residual df $(E)=n-2=23$. From a $t_{23}$ table, both $(B)$ and $(D)$ are tiny two-sided p-values ($<0.001$) — the coefficients are highly significant.

**(b) 95% CI for the slope.** The slope's Std.Error already **is** $\sqrt{\hat V(\hat\beta_1)}=s_e/\sqrt{\sum(x_i-\bar x)^2}=0.42$. So
$$\hat\beta_1\pm t_{23;0.95}\cdot0.42=1.85\pm2.069\cdot0.42=1.85\pm0.8688=[0.98,\ 2.72].$$

**(c) Find $S_{xx}$.** With $S_{xx}=\tfrac1{n-1}\sum(x_i-\bar x)^2$ and $\hat V(\hat\beta_1)=\dfrac{s_e^2}{(n-1)S_{xx}}=0.42^2$:
$$S_{xx}=\frac{s_e^2}{(n-1)\,0.42^2}=\frac{3.1^2}{24\cdot0.42^2}=2.27.$$

**(d) Interpret the intercept.** $\hat\beta_0$ is the average monthly cost for a house of **0** square feet — not meaningful here (no house has size 0).

---

## Question 5 — Two proportions (Ch 5)

**Setup.** Design 1 shown to 150 visitors, 84 sign up; Design 2 to another 150, 66 sign up. $Y_1\sim\text{Bin}(150,\theta_1)$, $Y_2\sim\text{Bin}(150,\theta_2)$, independent; $\tilde\theta_j=Y_j/n_j$.

**(a) Variance of the difference.** By independence and $\text{Var}(Y_j)=n_j\theta_j(1-\theta_j)$:
$$\text{Var}(\tilde\theta_1-\tilde\theta_2)=\frac{\text{Var}(Y_1)}{n_1^2}+\frac{\text{Var}(Y_2)}{n_2^2}=\frac{\theta_1(1-\theta_1)}{n_1}+\frac{\theta_2(1-\theta_2)}{n_2}.$$

**(b) Approximate 95% CI for $\theta_1-\theta_2$ (CLT).** $\hat\theta_1=84/150=0.56$, $\hat\theta_2=66/150=0.44$:
$$(\hat\theta_1-\hat\theta_2)\pm1.96\sqrt{\frac{\hat\theta_1(1-\hat\theta_1)}{n_1}+\frac{\hat\theta_2(1-\hat\theta_2)}{n_2}}=0.12\pm1.96(0.0573)=0.12\pm0.1123=[0.0077,\ 0.2323].$$

**(c) Pooled test $H_0:\theta_1=\theta_2$.** Under $H_0$ both share one $\theta$, best estimated by pooling: $\hat\theta_p=\dfrac{y_1+y_2}{n_1+n_2}=\dfrac{150}{300}=0.5$. Then
$$d=\frac{\hat\theta_1-\hat\theta_2}{\sqrt{\hat\theta_p(1-\hat\theta_p)\left(\tfrac1{n_1}+\tfrac1{n_2}\right)}}=\frac{0.12}{\sqrt{0.5\cdot0.5\,(1/150+1/150)}}=2.08.$$
$p=2(1-P(Z\le2.08))=2(1-0.9812)=0.0376$ ⇒ **reject $H_0$**.
*(Why pool? Under $H_0$ the two groups have the **same** $\theta$, so the most efficient estimate of the common standard error uses all 300 observations.)*

**(d) Conclusion + agreement with the CI.** $p=0.0376<0.05$ ⇒ reject $H_0$: the two designs give **different** sign-up rates. This agrees with the 95% CI, which does **not** include 0 — and *barely* so (it almost includes 0), echoing that $p$ is just under 5%.

---

## Part B — Instructor review session: five more worked demonstrations

*These are the problems from the instructor's final-review session (10 Dec 2026): one per later-chapter method, taught the same way (method first, then every step). Different data from Part A — the same techniques drilled twice. All arithmetic re-checked by computer; one slip on the posted slide is flagged where it occurs.*

**The 5-step hypothesis-test recipe (used in every demo):** (1) propose a **model** indexed by $\theta$; (2) state $H_0$ (and $H_1$); (3) pick a **discrepancy measure** $D(Y)$ with $D=0$ = best agreement, larger = worse, and let $d=D(y)$; (4) compute the **p-value** $=P(D\ge d;H_0)$; (5) **conclude** by strength of evidence ($p>0.10$ none · $0.05$–$0.10$ weak · $0.01$–$0.05$ evidence · $0.001$–$0.01$ strong · $\le0.001$ very strong).

### Demo 1 — Ch 5 · Likelihood ratio test for one parameter
**Setup.** 20 computer power systems are stress-tested at 70 °C; failure times (hours) average $\bar y=934.93$. Is the mean failure time $\theta=1000$?
**Method.** When $H_0$ fixes one parameter $\theta$ of any model, use the LRT: $\Lambda(\theta_0)=-2\ln\frac{L(\theta_0)}{L(\tilde\theta)}\sim\chi^2(1)$; only **large** values are evidence against $H_0$. Failure times are continuous, skewed, $\ge0$ ⇒ **Exponential** model.
1. **Model.** $Y_i\sim\text{Exponential}(\theta)$, $f(y;\theta)=\tfrac1\theta e^{-y/\theta}$, $E(Y)=\theta$; MLE $\hat\theta=\bar y=934.93$.
2. **Hypotheses.** $H_0:\theta=1000$ vs $H_1:\theta\neq1000$.
3. **Statistic.** $L(\theta)=\theta^{-n}e^{-n\bar y/\theta}$, so $\lambda(\theta_0)=-2\big[n\ln\tfrac{\hat\theta}{\theta_0}+n\bar y(\tfrac1{\hat\theta}-\tfrac1{\theta_0})\big]=0.0885$.
4. **p-value.** $\Lambda\sim\chi^2(1)$ ⇒ $p=P(\chi^2_1\ge0.0885)=0.766$.
5. **Conclude.** $p>0.10$ ⇒ **no evidence** against $H_0$; a 1000-hour mean is consistent with the data.

### Demo 2 — Ch 6 · Two-sample Gaussian, common variance
**Setup.** Directed-reading program. Treatment: $n_1=21$, $\bar y_1=51.48$, $s_1=11.01$. Control: $n_2=23$, $\bar y_2=41.52$, $s_2=17.15$. Do the mean scores differ?
**Method.** Two **independent** groups (not paired), Gaussian, variance unknown but assumed **equal** ⇒ pool into $s_p^2$ and use $d=\frac{|\bar y_1-\bar y_2|}{s_p\sqrt{1/n_1+1/n_2}}\sim t(n_1+n_2-2)$.
1. **Model.** $Y_{1i}\sim G(\mu_1,\sigma)$, $Y_{2i}\sim G(\mu_2,\sigma)$, independent. Paired? No. Equal variance? $s_2^2/s_1^2=2.4<4$, so pooling is fine.
2. **Hypotheses.** $H_0:\mu_1-\mu_2=0$ vs $H_a:\mu_1-\mu_2\neq0$.
3. **Pool, then statistic.** $s_p^2=\frac{20(11.01^2)+22(17.15^2)}{42}=211.788$, so $s_p=\sqrt{211.788}=14.55$. Then $d=\frac{|51.48-41.52|}{14.55\sqrt{1/21+1/23}}=\frac{9.96}{14.55\times0.3018}=\frac{9.96}{4.392}=2.27$.
4. **p-value.** $T\sim t(42)$ ⇒ $p=2P(t_{42}\ge2.27)\approx0.029$.
5. **Conclude.** $0.01<p\le0.05$ ⇒ there **is evidence** against $H_0$: the program raises the mean score.

> ⚠️ **Slip on the posted slide.** The annotated slide shows $d=0.2066$, $p=0.8373$ ("no evidence") — a live-session arithmetic slip: it divided by $s_p^2=211.788$ instead of $s_p=\sqrt{211.788}=14.55$. The correct division is $9.96/(14.55\times0.302)=2.27$, giving $p\approx0.029$. The **method** on the slide is right; only the final number is off, and the real conclusion flips to *evidence the program works* (the classic DRP result). **Always square-root $s_p^2$ before dividing.**

### Demo 3 — Ch 7 · Goodness of fit: is a Poisson model right?
**Setup.** Crosby's points-per-game over $n=783$ games: games with $0,1,2,3,4,5,6,\ge7$ points $=219,259,185,90,24,4,2,0$; mean $\bar x=1.31$. Does Poisson fit?
**Method.** Estimate the parameter, get **expected** counts $e_j=nP(X=j)$, measure fit with $\Lambda=2\sum y_j\ln\frac{y_j}{e_j}$ (or Pearson $D=\sum\frac{(y_j-e_j)^2}{e_j}$). **Merge any cell with expected $<5$**; **df $=k-1-p$** ($k$ = categories after merging, $p$ = estimated parameters).
1. **Model.** $X\sim\text{Poisson}(\mu)$, $f(x;\mu)=\frac{\mu^xe^{-\mu}}{x!}$; $\hat\mu=\bar x=1.31$ ⇒ $p=1$ parameter estimated.
2. **Hypotheses.** $H_0$: a Poisson model is appropriate.
3. **Expected.** $e_0=783e^{-1.31}=211.27$; then $272.76,181.28,79.16,25.92,6.79,1.48,0.28$. The last three are $\le5$ ⇒ **merge $\{5,6,\ge7\}$**: observed $4+2+0=6$, expected $\approx8.55$. Now $k=6$ categories.
4. **Statistic & p-value.** $\lambda=2\sum y_j\ln\frac{y_j}{e_j}=4.057$; df $=6-1-1=4$ ⇒ $p=P(\chi^2_4\ge4.057)=0.398$.
5. **Conclude.** $p>0.10$ ⇒ **no evidence** against Poisson; the model fits.

### Demo 4 — Ch 7 · Testing independence in a contingency table
**Setup.** 64 triplet-sets by number of boys (3/2/1/0 — four rows) × mother's age (under 30 / over 30). Counts $\left[\begin{smallmatrix}5&6\\8&10\\9&13\\7&6\end{smallmatrix}\right]$; row totals $11,18,22,13$; column totals $29,35$. Is sex split independent of mother's age?
**Method.** $H_0:\theta_{ij}=\alpha_i\beta_j$ (cell prob = row × column). Expected $e_{ij}=\frac{(\text{row total})(\text{col total})}{n}$; statistic $\Lambda=2\sum_i\sum_j y_{ij}\ln\frac{y_{ij}}{e_{ij}}$; **df $=(a-1)(b-1)$**.
1. **Model.** $\vec Y\sim\text{Multinomial}(64;\vec\theta)$, $y_{ij}$ = count in boys-row $i$, age-column $j$.
2. **Hypotheses.** $H_0:\theta_{ij}=\alpha_i\beta_j$ for all $(i,j)$; $H_a:$ at least one $\theta_{ij}\neq\alpha_i\beta_j$.
3. **Expected.** $e_{ij}=\frac{r_ic_j}{n}$: e.g. $e_{11}=\frac{11\times29}{64}=4.98$, $e_{42}=\frac{13\times35}{64}=7.11$; full grid $\left[\begin{smallmatrix}4.98&6.02\\8.16&9.84\\9.97&12.03\\5.89&7.11\end{smallmatrix}\right]$. One expected count dips near 5, so merge two boy-rows (3 effective rows).
4. **Statistic & p-value.** $\lambda=0.557$; with the merge df $=(3-1)(2-1)=2$ ⇒ $p=P(\chi^2_2\ge0.557)=0.757$.
5. **Conclude.** $p>0.10$ ⇒ **no evidence** against independence. *(Full $4\times2$ table, df $=3$: $p\approx0.91$ — same verdict; merging only matters when an expected count is small.)*

### Demo 5 — Ch 6 · Reading `lm()` + slope test + prediction interval
**Setup.** 20 movies: actor value $x$ vs gross $y$, $Y_i\sim G(\alpha+\beta x_i,\sigma)$. R gives $\hat\alpha=32.044$, $\hat\beta=3.624$ (SE $1.270$), residual std error $s_e=100.7$ on 18 df, $S_{xx}=6283.422$, $\bar x=43.03$.
**Method.** Read `lm()`: Estimate $=\hat\beta_j$, Std. Error $=\text{se}(\hat\beta_j)=s_e/\sqrt{S_{xx}}$, t value $=\hat\beta_j/\text{se}$, residual std error $=s_e=\hat\sigma$ on $n-2$ df.
**(a) Adequacy.** Residuals-vs-fitted (want mean 0, constant spread, no pattern) and a normal Q-Q plot (points on the line). Here one movie grosses far above the line (**outlier**) and the Q-Q plot bends in the upper tail (mild non-normality); otherwise acceptable.
**(b) Linear relationship?** $H_0:\beta=0$ vs $H_a:\beta\neq0$. $d=\frac{|\hat\beta|}{s_e/\sqrt{S_{xx}}}=\frac{3.624}{100.7/\sqrt{6283.422}}=\frac{3.624}{1.270}=2.853$, $t(18)$ ⇒ $p=2P(t_{18}\ge2.853)=0.0105$: **evidence** of a linear relationship.
**(c) 95% prediction interval at $x=50$.** $\hat\mu(50)=32.044+3.624(50)=213.244$; a **prediction** interval is $\hat\mu(x)\pm a\,s_e\sqrt{1+\tfrac1n+\tfrac{(x-\bar x)^2}{S_{xx}}}$ with $a=t_{18;0.95}=2.10$:
$$213.244\pm2.10(100.7)\sqrt{1+\tfrac1{20}+\tfrac{(50-43.03)^2}{6283.422}}=213.244\pm217.58=(-4.34,\ 430.83).$$
The band is huge (dips below 0) because gross is highly variable — the extra "$1+$" under the root is what makes a prediction interval far wider than a CI for the mean.

---

### Exam-day reminders
- **Name the test first**, then plug in. Two-way → $(a-1)(b-1)$ df; two-sample → $n_1+n_2-2$; regression/slope → $n-2$.
- **LRT reference distribution:** $\chi^2(1)$ for one parameter · $\chi^2(k-1-p)$ for a fitted count model · $\chi^2((a-1)(b-1))$ for an independence table.
- **Goodness of fit:** merge any cell with expected $<5$ before counting df.
- **Pool then square-root:** $s_p^2$ must become $s_p=\sqrt{s_p^2}$ before you divide.
- **Prediction interval** has an extra $1+$ under the root; a CI for $\mu(x)$ does not.
- On the formula sheet, $t_{n;p}$ / $z_p$ / $\chi^2_{n;p}$ have the **confidence level** as the subscript — don't re-split to 0.975.
- **Pooled** s.e. for a two-proportion *test* (common $\theta$ under $H_0$); **unpooled** for a two-proportion *CI*.
- One-sided vs two-sided: halve the p-value only when the alternative points one way.
- Every answer gets a **sentence**: strength of evidence, or the interval in context.
- **Causation** needs a randomized experiment; from observational data, always name a confounder.
