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

### Exam-day reminders
- **Name the test first**, then plug in. Two-way → $(a-1)(b-1)$ df; two-sample → $n_1+n_2-2$; regression/slope → $n-2$.
- On the formula sheet, $t_{n;p}$ / $z_p$ / $\chi^2_{n;p}$ have the **confidence level** as the subscript — don't re-split to 0.975.
- **Pooled** s.e. for a two-proportion *test* (common $\theta$ under $H_0$); **unpooled** for a two-proportion *CI*.
- One-sided vs two-sided: halve the p-value only when the alternative points one way.
- Every answer gets a **sentence**: strength of evidence, or the interval in context.
- **Causation** needs a randomized experiment; from observational data, always name a confounder.
