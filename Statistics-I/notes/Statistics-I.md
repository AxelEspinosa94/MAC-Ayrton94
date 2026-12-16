
---

# **Statistics I — Theorems, Methods and Formulas Compendium**
*Notes for Estadística I (MAC, FES Acatlán), Units 2–6 of the syllabus. Unit 1 (descriptive statistics) is omitted.*

> Notation. $X_1, \dots, X_n$ is a random sample; $\bar X = \frac{1}{n}\sum X_i$ and $S^2 = \frac{1}{n-1}\sum (X_i - \bar X)^2$. $z_\alpha$, $t_{\alpha,\nu}$, $\chi^2_{\alpha,\nu}$ and $F_{\alpha}(\nu_1,\nu_2)$ are **upper** $\alpha$ critical values: $P(Z > z_\alpha) = \alpha$. Exponential and gamma distributions are written with the **scale** (mean) parameter unless stated: $X \sim \text{Gamma}(\alpha, \beta)$ has $f(x) = \frac{x^{\alpha-1}e^{-x/\beta}}{\Gamma(\alpha)\beta^\alpha}$, mean $\alpha\beta$, variance $\alpha\beta^2$.

---

# **Table of Contents**

- [Unit 2 — Functions of random variables](#unit-2--methods-for-functions-of-random-variables)
- [Unit 3 — Sampling distributions](#unit-3--sampling-distributions)
- [Unit 4 — Sampling](#unit-4--sampling)
- [Unit 5 — Point and interval estimation](#unit-5--point-and-interval-estimation)
- [Unit 6 — Hypothesis testing](#unit-6--hypothesis-testing)
- [Appendix A — Distribution table](#appendix-a--distributions-and-mgfs)
- [Appendix B — R and Excel cheat sheet](#appendix-b--r-and-excel-cheat-sheet)
- [Glossary English–Spanish](#glossary-englishspanish)

---

# **Unit 2 — Methods for Functions of Random Variables**

---

## **2.1 Introduction**

Given random variables $X_1, \dots, X_n$ with known joint distribution and a function $Y = g(X_1, \dots, X_n)$, we want the distribution of $Y$. Three general methods:

| Method | Works best when | Key tool |
|---|---|---|
| **CDF (distribution function)** | any $g$; especially max, min, ratios, simple regions | $F_Y(y) = P(g(X) \le y)$, then differentiate |
| **Transformation (change of variable)** | $g$ one-to-one (or piecewise), continuous variables | Jacobian |
| **Moment-generating function** | sums of **independent** variables | $M_{\sum X_i}(t) = \prod M_{X_i}(t)$ and uniqueness |

Plus **order statistics** (2.5), which are a special case of the CDF method.

---

## **2.2 CDF method**

### **Algorithm**

1. Write $F_Y(y) = P(Y \le y) = P(g(X) \le y)$.
2. Describe the event $\{g(X) \le y\}$ in terms of $X$ (solve the inequality; for several variables, find the region in the plane).
3. Compute the probability with $f_X$ (integrate over that region).
4. $f_Y(y) = F_Y'(y)$. State the support of $Y$.

### **Example 2.1 (Exponential from a uniform)**

$U \sim U(0,1)$, $Y = -\ln U$. For $y > 0$:

$$
F_Y(y) = P(-\ln U \le y) = P(U \ge e^{-y}) = 1 - e^{-y}\quad\Rightarrow\quad f_Y(y) = e^{-y}.
$$

$Y \sim \text{Exp}(1)$. In general, if $F$ is a continuous CDF, $F^{-1}(U)$ has CDF $F$: this is the **inverse transform** method used to simulate random variables.

### **Example 2.2 ($Z^2$ is chi-square with 1 degree of freedom)**

$Z \sim N(0,1)$, $Y = Z^2$. For $y > 0$:

$$
F_Y(y) = P(-\sqrt{y} \le Z \le \sqrt{y}) = \Phi(\sqrt{y}) - \Phi(-\sqrt{y}),
$$

$$
f_Y(y) = \phi(\sqrt y)\frac{1}{2\sqrt y} + \phi(-\sqrt y)\frac{1}{2\sqrt y} = \frac{1}{\sqrt{2\pi}}\,y^{-1/2}e^{-y/2},\quad y > 0.
$$

This is $\text{Gamma}(\frac{1}{2}, 2) = \chi^2_1$.

### **Example 2.3 (Two variables: sum of uniforms)**

$X_1, X_2 \stackrel{iid}{\sim} U(0,1)$, $Y = X_1 + X_2$. $F_Y(y)$ is the area of $\{x_1 + x_2 \le y\}$ inside the unit square:

$$
F_Y(y) = \begin{cases} \dfrac{y^2}{2}, & 0 \le y \le 1 \\[4pt] 1 - \dfrac{(2 - y)^2}{2}, & 1 < y \le 2 \end{cases}
\qquad
f_Y(y) = \begin{cases} y, & 0 \le y \le 1 \\ 2 - y, & 1 < y \le 2 \end{cases}
$$

(triangular distribution).

---

## **2.3 Transformation method**

### **Theorem 2.4 (One variable, monotone $g$)**

If $X$ is continuous with pdf $f_X$ and $y = g(x)$ is strictly monotone and differentiable on the support, with inverse $x = h(y)$, then

$$
f_Y(y) = f_X\big(h(y)\big)\,\left|\frac{dh}{dy}\right|.
$$

**Non-monotone $g$:** split the support into pieces where $g$ is monotone, with inverses $h_1, \dots, h_k$, and add:

$$
f_Y(y) = \sum_{i} f_X\big(h_i(y)\big)\left|h_i'(y)\right|
$$

(only the inverses that fall inside the support of $X$ contribute; this can change with $y$).

**Example 2.5.** $X \sim U(0,1)$, $Y = X^3$. $h(y) = y^{1/3}$, $h'(y) = \frac{1}{3}y^{-2/3}$:

$$
f_Y(y) = 1\cdot\tfrac{1}{3}y^{-2/3},\quad 0 < y < 1.
$$

### **Theorem 2.6 (Two variables, Jacobian)**

Let $(X_1, X_2)$ have joint pdf $f$ and let $U_1 = g_1(X_1, X_2)$, $U_2 = g_2(X_1, X_2)$ be a one-to-one transformation with inverse $x_1 = h_1(u_1, u_2)$, $x_2 = h_2(u_1, u_2)$. Then

$$
f_{U_1,U_2}(u_1, u_2) = f\big(h_1, h_2\big)\,|J|,\qquad
J = \det\begin{pmatrix} \dfrac{\partial x_1}{\partial u_1} & \dfrac{\partial x_1}{\partial u_2} \\[6pt] \dfrac{\partial x_2}{\partial u_1} & \dfrac{\partial x_2}{\partial u_2} \end{pmatrix}.
$$

**Algorithm (when only one function $U_1$ is wanted)**

1. Choose an **auxiliary variable** $U_2$ that makes the transformation one-to-one and easy to invert (often $U_2 = X_2$ or $U_2 = X_1 + X_2$).
2. Invert: express $x_1, x_2$ in terms of $u_1, u_2$.
3. Compute the Jacobian of the **inverse** transformation.
4. Write $f_{U_1,U_2}$ and **find the support** in the $(u_1, u_2)$ plane (map each inequality of the original support).
5. Integrate out $u_2$ to obtain the marginal of $U_1$.

### **Example 2.7 (Sum and proportion of exponentials)**

$X_1, X_2 \stackrel{iid}{\sim} \text{Exp}(1)$; $U = X_1 + X_2$, $V = \frac{X_1}{X_1 + X_2}$.

Inverse: $x_1 = uv$, $x_2 = u(1 - v)$;

$$
J = \det\begin{pmatrix} v & u \\ 1 - v & -u \end{pmatrix} = -uv - u + uv = -u,\qquad |J| = u.
$$

$$
f_{U,V}(u,v) = e^{-uv}e^{-u(1-v)}\,u = u e^{-u},\qquad u > 0,\; 0 < v < 1.
$$

It factors: $U \sim \text{Gamma}(2, 1)$, $V \sim U(0,1)$, and they are **independent**. (In general, for independent gammas with the same scale, $\frac{X_1}{X_1 + X_2} \sim \text{Beta}(\alpha_1, \alpha_2)$, independent of the sum.)

### **Convolution formula**

For independent continuous $X, Y$ and $U = X + Y$ (auxiliary $V = Y$, $|J| = 1$):

$$
f_U(u) = \int_{-\infty}^{\infty} f_X(u - y)\,f_Y(y)\,dy.
$$

---

## **2.4 Moment-generating function method**

The **mgf** of $X$ is $M_X(t) = E\left[e^{tX}\right]$, defined for $t$ in an interval around $0$.

### **Properties**

1. $E[X^k] = M_X^{(k)}(0)$.
2. $M_{aX + b}(t) = e^{bt}M_X(at)$.
3. If $X_1, \dots, X_n$ are **independent**, $M_{\sum X_i}(t) = \prod_{i=1}^n M_{X_i}(t)$.
4. **Uniqueness:** if $M_X(t) = M_Y(t)$ on an interval around $0$, then $X$ and $Y$ have the same distribution.

### **Algorithm**

1. Compute $M_Y(t)$ using properties 2 and 3.
2. Recognize it in the mgf table (Appendix A).
3. Conclude by uniqueness.

### **Standard results (all with independence)**

| If $X_i$ are | then |
|---|---|
| $\text{Bin}(n_i, p)$ | $\sum X_i \sim \text{Bin}(\sum n_i, p)$ |
| $\text{Poisson}(\lambda_i)$ | $\sum X_i \sim \text{Poisson}(\sum \lambda_i)$ |
| $N(\mu_i, \sigma_i^2)$ | $\sum a_iX_i + b \sim N\left(\sum a_i\mu_i + b,\; \sum a_i^2\sigma_i^2\right)$ |
| $\text{Gamma}(\alpha_i, \beta)$ (same $\beta$) | $\sum X_i \sim \text{Gamma}(\sum \alpha_i, \beta)$ |
| $\text{Exp}(\beta)$, $n$ of them | $\sum X_i \sim \text{Gamma}(n, \beta)$, and $\dfrac{2}{\beta}\sum X_i \sim \chi^2_{2n}$ |
| $\chi^2_{\nu_i}$ | $\sum X_i \sim \chi^2_{\sum \nu_i}$ |
| $\text{Geom}(p)$ (trials until 1st success), $r$ of them | $\sum X_i \sim \text{NegBin}(r, p)$ |

**Example 2.8.** $X_1, \dots, X_n \stackrel{iid}{\sim} N(\mu, \sigma^2)$. Then

$$
M_{\bar X}(t) = \left[M_X\!\left(\tfrac{t}{n}\right)\right]^n = \left[e^{\mu t/n + \sigma^2t^2/(2n^2)}\right]^n = e^{\mu t + \frac{\sigma^2}{n}\frac{t^2}{2}},
$$

so $\bar X \sim N\left(\mu, \frac{\sigma^2}{n}\right)$.

**Example 2.9.** If $Z_1, \dots, Z_\nu \stackrel{iid}{\sim} N(0,1)$: $M_{Z^2}(t) = (1 - 2t)^{-1/2}$ (from Example 2.2), hence $M_{\sum Z_i^2}(t) = (1 - 2t)^{-\nu/2}$, the mgf of $\chi^2_\nu = \text{Gamma}(\frac{\nu}{2}, 2)$.

> The mgf method gives the distribution of **sums**; it is not useful for products, maxima or ratios (use the CDF or transformation methods).

---

## **2.5 Order statistics**

Sort a sample from a continuous distribution with CDF $F$ and pdf $f$: $Y_{(1)} \le Y_{(2)} \le \cdots \le Y_{(n)}$. $Y_{(1)}$ is the **minimum**, $Y_{(n)}$ the **maximum**.

### **Theorem 2.10**

**Maximum and minimum** (CDF method):

$$
F_{Y_{(n)}}(y) = [F(y)]^n,\qquad f_{Y_{(n)}}(y) = n[F(y)]^{n-1}f(y),
$$

$$
F_{Y_{(1)}}(y) = 1 - [1 - F(y)]^n,\qquad f_{Y_{(1)}}(y) = n[1 - F(y)]^{n-1}f(y).
$$

*Reason:* $Y_{(n)} \le y$ iff **all** $X_i \le y$; $Y_{(1)} > y$ iff all $X_i > y$.

**$k$-th order statistic:**

$$
f_{Y_{(k)}}(y) = \frac{n!}{(k-1)!\,(n-k)!}\,[F(y)]^{k-1}\,[1 - F(y)]^{n-k}\,f(y).
$$

*(Multinomial reasoning: $k-1$ observations below $y$, one at $y$, $n-k$ above.)*

**Joint pdf of the minimum and maximum** ($y_1 < y_n$):

$$
f_{Y_{(1)},Y_{(n)}}(y_1, y_n) = n(n-1)\,[F(y_n) - F(y_1)]^{n-2}f(y_1)f(y_n).
$$

The **range** $R = Y_{(n)} - Y_{(1)}$ is then found by the transformation method.

### **Important cases**

- $X_i \sim U(0,1)$: $Y_{(k)} \sim \text{Beta}(k, n - k + 1)$, $E[Y_{(k)}] = \dfrac{k}{n+1}$; the range $R \sim \text{Beta}(n-1, 2)$.
- $X_i \sim U(0,\theta)$: $E[Y_{(n)}] = \dfrac{n\theta}{n+1}$, $\operatorname{Var}(Y_{(n)}) = \dfrac{n\theta^2}{(n+1)^2(n+2)}$.
- $X_i \sim \text{Exp}$ with rate $\lambda$: $Y_{(1)} \sim \text{Exp}$ with rate $n\lambda$ (mean $\frac{1}{n\lambda}$).

**Reliability.** A **series** system fails when the first component fails (lifetime $Y_{(1)}$); a **parallel** system fails when the last one fails (lifetime $Y_{(n)}$).

---

## **2.6 The $t$, chi-square and $F$ distributions**

### **Chi-square**

**Definition.** If $Z_1, \dots, Z_\nu \stackrel{iid}{\sim} N(0,1)$, then $\chi^2 = \sum Z_i^2 \sim \chi^2_\nu$.

$$
f(x) = \frac{x^{\nu/2 - 1}e^{-x/2}}{2^{\nu/2}\Gamma(\nu/2)},\; x > 0;\qquad E = \nu,\quad \operatorname{Var} = 2\nu,\quad M(t) = (1 - 2t)^{-\nu/2}.
$$

It is $\text{Gamma}(\frac{\nu}{2}, 2)$; additive for independent variables (Example 2.9).

### **Student's $t$**

**Definition.** If $Z \sim N(0,1)$ and $V \sim \chi^2_\nu$ are independent,

$$
T = \frac{Z}{\sqrt{V/\nu}} \sim t_\nu,\qquad
f(t) = \frac{\Gamma\!\left(\frac{\nu+1}{2}\right)}{\sqrt{\nu\pi}\,\Gamma\!\left(\frac{\nu}{2}\right)}\left(1 + \frac{t^2}{\nu}\right)^{-(\nu+1)/2}.
$$

$E[T] = 0$ ($\nu > 1$), $\operatorname{Var}(T) = \frac{\nu}{\nu - 2}$ ($\nu > 2$). Symmetric, heavier tails than $N(0,1)$, and $t_\nu \to N(0,1)$ as $\nu \to \infty$. $t_1$ is the Cauchy distribution (no mean).

**Derivation sketch (transformation method).** Joint pdf of $(Z, V)$ is $\phi(z)f_V(v)$. Take $T = Z/\sqrt{V/\nu}$ and auxiliary $W = V$: $z = t\sqrt{w/\nu}$, $v = w$, $|J| = \sqrt{w/\nu}$. Integrating $w$ out of $\phi\left(t\sqrt{w/\nu}\right)f_V(w)\sqrt{w/\nu}$ is a gamma integral that gives $f(t)$ above.

### **Snedecor's $F$**

**Definition.** If $U \sim \chi^2_{\nu_1}$ and $V \sim \chi^2_{\nu_2}$ are independent,

$$
F = \frac{U/\nu_1}{V/\nu_2} \sim F(\nu_1, \nu_2),\qquad E[F] = \frac{\nu_2}{\nu_2 - 2}\;(\nu_2 > 2).
$$

### **Relations**

- If $F \sim F(\nu_1, \nu_2)$, then $\dfrac{1}{F} \sim F(\nu_2, \nu_1)$. Hence the lower critical value
$$
F_{1-\alpha}(\nu_1, \nu_2) = \frac{1}{F_{\alpha}(\nu_2, \nu_1)}.
$$
- If $T \sim t_\nu$, then $T^2 \sim F(1, \nu)$.
- $\chi^2_\nu / \nu \to 1$ and, for large $\nu$, $\chi^2_\nu \approx N(\nu, 2\nu)$.

---

## **2.7 With software**

Every distribution in R has four functions: `d` (density/pmf), `p` (CDF), `q` (quantile), `r` (random numbers). Names: `norm`, `t`, `chisq`, `f`, `exp`, `gamma`, `beta`, `unif`, `binom`, `pois`.

```r
qnorm(0.975)            # z_{0.025} = 1.959964
qt(0.975, df = 15)      # t_{0.025,15} = 2.131450
qchisq(0.95, df = 10)   # chi^2_{0.05,10} = 18.30704
qf(0.95, 10, 5)         # F_{0.05}(10,5) = 4.735063
pchisq(21.026, 12, lower.tail = FALSE)   # upper tail probability

# Simulation check of a derived distribution: Y = X1 + X2, X_i ~ U(0,1)
set.seed(1)
y <- runif(1e5) + runif(1e5)
hist(y, breaks = 50, freq = FALSE, main = "X1 + X2")
curve(ifelse(x < 1, x, 2 - x), add = TRUE, lwd = 2)

# Order statistic: maximum of 5 uniforms ~ Beta(5, 1)
m <- replicate(1e4, max(runif(5)))
mean(m)                 # close to 5/6
```

Excel equivalents: `NORM.S.INV(0.975)`, `T.INV(0.975; 15)`, `CHISQ.INV.RT(0.05; 10)`, `F.INV.RT(0.05; 10; 5)`, `CHISQ.DIST.RT(x; df)`, and `RAND()` for uniforms (so `-LN(RAND())` simulates an $\text{Exp}(1)$).

---

# **Unit 3 — Sampling Distributions**

---

## **3.1 Random sample**

### **Definition 3.1**

$X_1, \dots, X_n$ is a **random sample** *(muestra aleatoria)* of size $n$ from a population with distribution $F$ if the $X_i$ are **independent and identically distributed** (iid) with distribution $F$. A **statistic** *(estadístico)* is any function of the sample that does not depend on unknown parameters; its distribution is its **sampling distribution**.

For any population with mean $\mu$ and variance $\sigma^2$:

$$
E[\bar X] = \mu,\qquad \operatorname{Var}(\bar X) = \frac{\sigma^2}{n},\qquad E[S^2] = \sigma^2.
$$

*Proof of $E[S^2] = \sigma^2$.* $\sum(X_i - \bar X)^2 = \sum X_i^2 - n\bar X^2$, so
$E\left[\sum(X_i - \bar X)^2\right] = n(\sigma^2 + \mu^2) - n\left(\frac{\sigma^2}{n} + \mu^2\right) = (n-1)\sigma^2$. ∎

$\sigma_{\bar X} = \sigma/\sqrt{n}$ is the **standard error** of the mean.

**Sampling without replacement** from a finite population of size $N$: $\operatorname{Var}(\bar X) = \dfrac{\sigma^2}{n}\cdot\dfrac{N - n}{N - 1}$ (finite population correction, relevant when $n/N > 0.05$).

---

## **3.2 Distribution of $\bar X$ for a normal population**

### **Theorem 3.2**

If $X_1, \dots, X_n$ is a random sample from $N(\mu, \sigma^2)$, then exactly

$$
\bar X \sim N\!\left(\mu, \frac{\sigma^2}{n}\right),\qquad Z = \frac{\bar X - \mu}{\sigma/\sqrt n} \sim N(0,1).
$$

(Proof: Example 2.8.)

---

## **3.3 Central limit theorem**

### **Theorem 3.3 (CLT)**

If $X_1, \dots, X_n$ are iid with mean $\mu$ and finite variance $\sigma^2$, then

$$
\frac{\bar X - \mu}{\sigma/\sqrt n} \xrightarrow{\;d\;} N(0,1)\quad (n \to \infty),
$$

i.e. for large $n$: $\bar X \approx N\left(\mu, \frac{\sigma^2}{n}\right)$ and $\sum X_i \approx N(n\mu, n\sigma^2)$, **whatever the population distribution**.

**Rule of thumb:** $n \ge 30$ is usually enough; less if the population is symmetric, more if it is very skewed.

### **Normal approximation to the binomial**

$X \sim \text{Bin}(n, p)$ is a sum of $n$ Bernoulli variables, so if $np \ge 5$ and $n(1-p) \ge 5$:

$$
X \approx N\big(np,\; np(1-p)\big),\qquad \hat p = \frac{X}{n} \approx N\!\left(p, \frac{p(1-p)}{n}\right).
$$

**Continuity correction:** $P(X \le k) \approx \Phi\!\left(\dfrac{k + 0.5 - np}{\sqrt{np(1-p)}}\right)$, $P(X \ge k) \approx 1 - \Phi\!\left(\dfrac{k - 0.5 - np}{\sqrt{np(1-p)}}\right)$.

---

## **3.4 Distribution of the sample variance**

### **Theorem 3.4**

If $X_1, \dots, X_n$ is a random sample from $N(\mu, \sigma^2)$:

1. $\bar X$ and $S^2$ are **independent**.
2. $\dfrac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}$.
3. $T = \dfrac{\bar X - \mu}{S/\sqrt n} \sim t_{n-1}$.

**Consequences:** $E[S^2] = \sigma^2$ and $\operatorname{Var}(S^2) = \dfrac{2\sigma^4}{n-1}$ (from $\operatorname{Var}(\chi^2_{n-1}) = 2(n-1)$).

*Why 3 holds:* $T = \dfrac{(\bar X - \mu)/(\sigma/\sqrt n)}{\sqrt{\frac{(n-1)S^2/\sigma^2}{n-1}}}$ is $Z/\sqrt{V/(n-1)}$ with $Z$ and $V$ independent by 1.

> Point 2 **requires normality** (unlike the CLT, there is no robust version): with skewed populations the chi-square results for $S^2$ can be badly wrong.

### **Two independent normal samples**

$$
\bar X_1 - \bar X_2 \sim N\!\left(\mu_1 - \mu_2,\; \frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}\right),\qquad
\frac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2} \sim F(n_1 - 1, n_2 - 1).
$$

### **Summary**

| Statistic | Distribution | Conditions |
|---|---|---|
| $\dfrac{\bar X - \mu}{\sigma/\sqrt n}$ | $N(0,1)$ | normal population, or large $n$ (CLT) |
| $\dfrac{\bar X - \mu}{S/\sqrt n}$ | $t_{n-1}$ | normal population ($\approx N(0,1)$ for large $n$) |
| $\dfrac{(n-1)S^2}{\sigma^2}$ | $\chi^2_{n-1}$ | normal population |
| $\dfrac{\hat p - p}{\sqrt{p(1-p)/n}}$ | $\approx N(0,1)$ | $np, n(1-p) \ge 5$ |
| $\dfrac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2}$ | $F(n_1-1, n_2-1)$ | two independent normal samples |

### **With software**

```r
# CLT: means of samples from a skewed Exp(1) population
set.seed(2)
par(mfrow = c(1, 3))
for (n in c(1, 5, 30)) {
  xbar <- replicate(1e4, mean(rexp(n)))
  hist(xbar, breaks = 40, freq = FALSE, main = paste("n =", n))
  curve(dnorm(x, 1, 1/sqrt(n)), add = TRUE, lwd = 2)
}

# (n-1)S^2/sigma^2 ~ chi^2_{n-1} for a normal population
v <- replicate(1e4, 9 * var(rnorm(10, 0, 2)) / 4)
c(mean(v), var(v))     # close to 9 and 18
```

---

# **Unit 4 — Sampling**

---

> Notation for this unit (as in Scheaffer–Mendenhall–Ott, *Elementary Survey Sampling*). Population of $N$ units with values $y_1, \dots, y_N$, mean $\mu$, total $\tau = N\mu$, variance $\sigma^2$. The **bound on the error of estimation** is $B = 2\sqrt{\hat V(\hat\theta)}$ (about 95% confidence); with an explicit confidence level use $z_{\alpha/2}$ instead of 2. The factor $\left(1 - \frac{n}{N}\right)$ is the **finite population correction** (fpc).

## **Design vocabulary**

- **Element:** the object measured. **Population:** the collection of elements. **Sampling unit:** what is selected (an element or a group of elements). **Frame:** the list of sampling units.
- **Probability sampling:** every unit has a known, positive probability of selection, which allows estimating the error. **Non-probability sampling:** it does not.

---

## **4.1 Simple random sampling (SRS)**

### **Definition 4.1**

A sample of size $n$ drawn **without replacement** so that every possible subset of $n$ units has the same probability $1/\binom{N}{n}$ of being chosen. In practice: number the frame $1, \dots, N$ and draw $n$ different random numbers.

### **Estimators**

| Parameter | Estimator | Estimated variance |
|---|---|---|
| Mean $\mu$ | $\bar y = \dfrac{1}{n}\sum y_i$ | $\hat V(\bar y) = \left(1 - \dfrac{n}{N}\right)\dfrac{s^2}{n}$ |
| Total $\tau$ | $\hat\tau = N\bar y$ | $\hat V(\hat\tau) = N^2\left(1 - \dfrac{n}{N}\right)\dfrac{s^2}{n}$ |
| Proportion $p$ | $\hat p = \dfrac{\#\text{ yes}}{n}$ | $\hat V(\hat p) = \left(1 - \dfrac{n}{N}\right)\dfrac{\hat p\hat q}{n - 1}$ |

All three estimators are unbiased. The bound is $B = 2\sqrt{\hat V}$.

---

## **4.2 Sample size**

Choose $n$ so that the bound equals a prescribed $B$, i.e. $2\sqrt{V} = B$.

### **For the mean**

With $D = \dfrac{B^2}{4}$:

$$
n = \frac{N\sigma^2}{(N - 1)D + \sigma^2}.
$$

For the total use $D = \dfrac{B^2}{4N^2}$. For the proportion replace $\sigma^2$ by $pq$:

$$
n = \frac{Npq}{(N - 1)D + pq},\qquad D = \frac{B^2}{4}.
$$

### **Equivalent "two-step" form (confidence $1 - \alpha$)**

$$
n_0 = \left(\frac{z_{\alpha/2}\,\sigma}{B}\right)^2\;\text{(mean)},\qquad n_0 = \frac{z_{\alpha/2}^2\,pq}{B^2}\;\text{(proportion)},\qquad n = \frac{n_0}{1 + n_0/N}.
$$

If $N$ is very large, $n \approx n_0$. **Always round up.**

**Where do $\sigma$ and $p$ come from?** From a pilot sample, a previous study, or:

- $\sigma \approx \dfrac{\text{range}}{4}$ (a rough rule for mound-shaped data);
- $p = 0.5$ when nothing is known (it maximizes $pq$, giving the most conservative $n$).

---

## **4.3 Stratified random sampling**

### **Definition 4.2**

Divide the population into $L$ non-overlapping groups (**strata**) of sizes $N_1, \dots, N_L$ ($\sum N_h = N$) and take an **independent SRS** of size $n_h$ in each stratum.

**Why stratify:** better precision when strata are internally homogeneous; administrative convenience; estimates for each stratum.

### **Estimators**

With $W_h = N_h/N$, stratum means $\bar y_h$ and variances $s_h^2$:

$$
\bar y_{st} = \sum_{h=1}^L W_h\,\bar y_h,\qquad
\hat V(\bar y_{st}) = \sum_{h=1}^L W_h^2\left(1 - \frac{n_h}{N_h}\right)\frac{s_h^2}{n_h}.
$$

$$
\hat\tau_{st} = N\bar y_{st},\qquad \hat V(\hat\tau_{st}) = N^2\hat V(\bar y_{st}).
$$

For proportions replace $\bar y_h$ by $\hat p_h$ and $\frac{s_h^2}{n_h}$ by $\frac{\hat p_h\hat q_h}{n_h - 1}$.

### **Allocation of $n$ among strata**

| Allocation | $n_h$ | When |
|---|---|---|
| **Proportional** | $n\,\dfrac{N_h}{N}$ | variances unknown or similar |
| **Neyman (optimal)** | $n\,\dfrac{N_h\sigma_h}{\sum_k N_k\sigma_k}$ | variances differ, same cost |
| **Optimal with costs** | $n\,\dfrac{N_h\sigma_h/\sqrt{c_h}}{\sum_k N_k\sigma_k/\sqrt{c_k}}$ | cost $c_h$ per unit differs |

Neyman allocation samples more in strata that are **larger** and **more variable** (and cheaper).

### **Total sample size**

With allocation fractions $w_h = n_h/n$ and $D = B^2/4$ (for the mean):

$$
n = \frac{\sum_{h} N_h^2\sigma_h^2 / w_h}{N^2D + \sum_h N_h\sigma_h^2}.
$$

- Proportional ($w_h = N_h/N$): $n = \dfrac{\sum N_h\sigma_h^2}{ND + \frac{1}{N}\sum N_h\sigma_h^2}$.
- Neyman: $n = \dfrac{\left(\sum N_h\sigma_h\right)^2}{N^2D + \sum N_h\sigma_h^2}$.

---

## **4.4 Cluster sampling**

### **Definition 4.3**

The population is divided into $N$ groups (**clusters**, *conglomerados*), e.g. city blocks; take an SRS of $n$ clusters and measure **every** element in the chosen clusters.

**When:** there is no list of elements but there is a list of clusters, or travel costs between elements are high. Clusters should be **internally heterogeneous** (each a miniature of the population), the opposite of strata.

### **Estimators (clusters of unequal sizes)**

Cluster $i$ has $m_i$ elements and total $y_i$. $M = \sum_{i=1}^N m_i$ is the number of elements in the population, $\bar M = M/N$ (if $M$ is unknown, estimate $\bar M$ by $\bar m$).

**Mean per element (ratio estimator):**

$$
\bar y = \frac{\sum_{i=1}^n y_i}{\sum_{i=1}^n m_i},\qquad
\hat V(\bar y) = \left(1 - \frac{n}{N}\right)\frac{1}{n\bar M^2}\,s_r^2,\qquad
s_r^2 = \frac{\sum_{i=1}^n (y_i - \bar y\,m_i)^2}{n - 1}.
$$

**Total:**

- If $M$ is known: $\hat\tau = M\bar y$, $\hat V(\hat\tau) = M^2\hat V(\bar y)$.
- If $M$ is unknown: $\hat\tau = N\bar y_t$ with $\bar y_t = \frac{1}{n}\sum y_i$, $\hat V(\hat\tau) = N^2\left(1 - \frac{n}{N}\right)\frac{s_t^2}{n}$, $s_t^2$ = sample variance of the $y_i$. (This one does not use the sizes $m_i$ and is usually less precise.)

**Proportion:** $a_i$ = number of elements with the attribute in cluster $i$; $\hat p = \sum a_i / \sum m_i$ with the same variance formula (replace $y_i$ by $a_i$).

---

## **4.5 Systematic sampling**

### **Definition 4.4 (1-in-$k$ systematic sample)**

Choose a random start $r$ among the first $k$ units and then take every $k$-th unit: $r, r + k, r + 2k, \dots$. To obtain $n$ from $N$, take $k \le N/n$ (usually $k = \lfloor N/n \rfloor$).

**Estimators:** the same as SRS ($\bar y$, $\hat\tau = N\bar y$, $\hat p$), and the SRS variance formula is used as an approximation:

$$
\hat V(\bar y_{sy}) \approx \left(1 - \frac{n}{N}\right)\frac{s^2}{n}.
$$

| Population order | Systematic vs. SRS |
|---|---|
| Random | equivalent |
| Ordered (trend) | systematic is **better** (it spreads over the range) |
| Periodic, with period a multiple of $k$ | systematic is **much worse** (all units in the same phase) |

Formally, $V(\bar y_{sy}) = \frac{\sigma^2}{n}\left[1 + (n-1)\rho\right]$, where $\rho$ is the intraclass correlation within the systematic samples.

**Advantages:** easy to carry out in the field (every 10th customer, every 50th invoice) and with fewer selection errors.

---

## **4.6 Multistage sampling**

Select **primary units** (clusters) by SRS and, inside each selected primary unit, select a sample of **secondary units** (elements), instead of measuring all of them (that would be cluster sampling). More stages are possible (state → municipality → block → household).

### **Two-stage sampling: unbiased estimator of the total**

$N$ primary units of sizes $M_i$; $n$ primaries sampled; $m_i$ elements sampled in primary $i$, with mean $\bar y_i$ and variance $s_i^2$.

$$
\hat\tau = \frac{N}{n}\sum_{i=1}^n M_i\bar y_i,
$$

$$
\hat V(\hat\tau) = N^2\left(1 - \frac{n}{N}\right)\frac{s_b^2}{n} + \frac{N}{n}\sum_{i=1}^n M_i^2\left(1 - \frac{m_i}{M_i}\right)\frac{s_i^2}{m_i},
$$

where $s_b^2$ is the sample variance of the estimated primary totals $M_i\bar y_i$. The first term is the variance **between** primary units, the second **within** them. The mean per element is $\hat\tau/M$.

---

## **4.7 Non-probability sampling**

| Type | How it works | Main problem |
|---|---|---|
| **Convenience** | whoever is easiest to reach | strong selection bias |
| **Judgment (purposive)** | an expert chooses "typical" units | depends on the expert; error cannot be measured |
| **Quota** | fixed numbers per category (age, sex), chosen freely inside each | looks like stratified, but selection inside the quotas is not random |
| **Snowball** | each respondent recruits others | useful for hidden populations; strongly biased |
| **Volunteer (self-selected)** | people choose to answer (online polls) | those who answer differ systematically |

Without known selection probabilities the sampling error **cannot** be estimated and no confidence statement is valid.

---

## **4.8 With software**

```r
# Sample size for a mean (bound B, sigma, population N); 2 = "two standard errors"
n_mean <- function(N, sigma, B, z = 2) {
  n0 <- (z * sigma / B)^2
  ceiling(n0 / (1 + (n0 - 1) / N))   # equals N*sigma^2 / ((N-1)*D + sigma^2)
}
n_prop <- function(N, B, p = 0.5, z = 2) n_mean(N, sqrt(p * (1 - p)), B, z)

n_mean(1500, 10, 1)      # 316
n_prop(2000, 0.05)       # 334

# Selecting the units
set.seed(3)
sample(1:1000, 50)                          # SRS of 50 from a frame of 1000
k <- 24; start <- sample(1:k, 1)
seq(start, by = k, length.out = 40)         # systematic 1-in-24

# Neyman allocation
Nh <- c(400, 300, 300); sh <- c(5, 15, 10)
round(100 * Nh * sh / sum(Nh * sh))         # 21 47 32
```

Excel: `=ROUNDUP(N*s^2/((N-1)*B^2/4+s^2);0)` for the sample size; `=RANDBETWEEN(1;N)` or sorting by a column of `RAND()` to select an SRS.

---

# **Unit 5 — Point and Interval Estimation**

---

## **5.1 Point estimation**

A **(point) estimator** $\hat\theta = \hat\theta(X_1, \dots, X_n)$ is a statistic used to approximate a parameter $\theta$; its value for a particular sample is an **estimate**. The estimator is a random variable: its quality is judged by its sampling distribution.

---

## **5.2 Properties of estimators**

| Property | Definition |
|---|---|
| **Unbiased** *(insesgado)* | $E[\hat\theta] = \theta$ for all $\theta$. Bias: $b(\hat\theta) = E[\hat\theta] - \theta$ |
| **Asymptotically unbiased** | $b(\hat\theta) \to 0$ as $n \to \infty$ |
| **Consistent** | $\hat\theta_n \xrightarrow{P} \theta$: $P(\lvert\hat\theta_n - \theta\rvert > \varepsilon) \to 0$ for every $\varepsilon > 0$ |
| **Relative efficiency** | for two unbiased estimators, $\operatorname{eff}(\hat\theta_1, \hat\theta_2) = \dfrac{\operatorname{Var}(\hat\theta_2)}{\operatorname{Var}(\hat\theta_1)}$; $> 1$ means $\hat\theta_1$ is better |
| **Efficient** | unbiased and its variance attains the Cramér–Rao bound (5.4) |
| **Sufficient** | contains all the information of the sample about $\theta$ (5.6) |

### **Theorem 5.1 (Sufficient condition for consistency)**

If $\operatorname{MSE}(\hat\theta_n) \to 0$, i.e. $b(\hat\theta_n) \to 0$ and $\operatorname{Var}(\hat\theta_n) \to 0$, then $\hat\theta_n$ is consistent (by Chebyshev's/Markov's inequality).

Examples: $\bar X$ is unbiased and consistent for $\mu$; $S^2$ is unbiased and consistent for $\sigma^2$; $\hat\sigma^2 = \frac{1}{n}\sum(X_i - \bar X)^2$ is biased but consistent.

---

## **5.3 Mean squared error, loss and risk**

$$
\operatorname{MSE}(\hat\theta) = E\left[(\hat\theta - \theta)^2\right] = \operatorname{Var}(\hat\theta) + \left[b(\hat\theta)\right]^2.
$$

*Proof:* add and subtract $E[\hat\theta]$; the cross term has expectation $0$. ∎

A biased estimator can have smaller MSE than an unbiased one (bias–variance trade-off).

### **Decision-theoretic language**

- **Loss function** $L(\theta, \hat\theta) \ge 0$: the cost of estimating $\theta$ by $\hat\theta$. Squared error $L = (\hat\theta - \theta)^2$; absolute error $L = \lvert\hat\theta - \theta\rvert$.
- **Risk:** $R(\theta, \hat\theta) = E_\theta\left[L(\theta, \hat\theta)\right]$. Under squared error, **risk = MSE**.
- $\hat\theta_1$ **dominates** $\hat\theta_2$ if $R(\theta, \hat\theta_1) \le R(\theta, \hat\theta_2)$ for all $\theta$, with strict inequality for some $\theta$.
- An estimator is **admissible** if no other estimator dominates it; otherwise it is **inadmissible**.

**Example 5.2.** Normal sample, estimators $cS^2$ of $\sigma^2$. Using $E[S^2] = \sigma^2$ and $\operatorname{Var}(S^2) = \frac{2\sigma^4}{n-1}$:

$$
\operatorname{MSE}(cS^2) = \sigma^4\left[\frac{2c^2}{n-1} + (c - 1)^2\right],
$$

minimized at $c = \frac{n-1}{n+1}$. So $S^2$ ($c = 1$, MSE $\frac{2\sigma^4}{n-1}$) and the MLE $\hat\sigma^2$ ($c = \frac{n-1}{n}$, MSE $\frac{(2n-1)\sigma^4}{n^2}$) are both dominated by $\frac{1}{n+1}\sum(X_i - \bar X)^2$: under squared loss they are inadmissible.

---

## **5.4 Fisher information and the Cramér–Rao inequality**

### **Definition 5.3 (Fisher information)**

For a pdf/pmf $f(x;\theta)$ (regular: support not depending on $\theta$, differentiation under the integral allowed):

$$
I(\theta) = E\left[\left(\frac{\partial}{\partial\theta}\ln f(X;\theta)\right)^2\right] = -E\left[\frac{\partial^2}{\partial\theta^2}\ln f(X;\theta)\right].
$$

A random sample of size $n$ carries information $I_n(\theta) = nI(\theta)$.

### **Theorem 5.4 (Cramér–Rao lower bound)**

Under regularity conditions, if $\hat\theta$ is an unbiased estimator of $\tau(\theta)$:

$$
\operatorname{Var}(\hat\theta) \ge \frac{[\tau'(\theta)]^2}{nI(\theta)},\qquad\text{in particular}\quad \operatorname{Var}(\hat\theta) \ge \frac{1}{nI(\theta)}\;\text{ for } \tau(\theta) = \theta.
$$

An unbiased estimator attaining the bound is **efficient** (and is then the UMVUE). The **efficiency** of an unbiased $\hat\theta$ is $\dfrac{\text{CRLB}}{\operatorname{Var}(\hat\theta)} \le 1$.

| Model | $I(\theta)$ | CRLB | Efficient estimator |
|---|---|---|---|
| $\text{Bernoulli}(p)$ | $\dfrac{1}{p(1-p)}$ | $\dfrac{p(1-p)}{n}$ | $\bar X$ |
| $\text{Poisson}(\lambda)$ | $\dfrac{1}{\lambda}$ | $\dfrac{\lambda}{n}$ | $\bar X$ |
| $N(\mu, \sigma^2)$, $\sigma^2$ known | $\dfrac{1}{\sigma^2}$ | $\dfrac{\sigma^2}{n}$ | $\bar X$ |
| $\text{Exp}$, mean $\theta$ | $\dfrac{1}{\theta^2}$ | $\dfrac{\theta^2}{n}$ | $\bar X$ |
| $N(\mu, \sigma^2)$, $\mu$ known, $\theta = \sigma^2$ | $\dfrac{1}{2\sigma^4}$ | $\dfrac{2\sigma^4}{n}$ | $\frac{1}{n}\sum(X_i - \mu)^2$ |

> **Not regular:** $U(0,\theta)$ (support depends on $\theta$). The bound does not apply there; indeed $\frac{n+1}{n}Y_{(n)}$ has variance of order $1/n^2$.

---

## **5.5 Methods for finding estimators**

### **5.5.1 Maximum likelihood**

The **likelihood** is the joint pdf seen as a function of $\theta$:

$$
L(\theta) = \prod_{i=1}^n f(x_i;\theta).
$$

The **maximum likelihood estimator** (MLE) $\hat\theta$ maximizes $L(\theta)$, or equivalently $\ell(\theta) = \ln L(\theta)$.

**Algorithm**

1. Write $L(\theta)$ and take logarithms.
2. Solve $\dfrac{\partial\ell}{\partial\theta} = 0$ (one equation per parameter).
3. Check it is a maximum (second derivative $< 0$, or the shape of $\ell$).
4. **If the support depends on $\theta$**, do not differentiate: analyze $L(\theta)$ directly, taking the restrictions on $\theta$ into account.

**Properties**

- **Invariance:** the MLE of $g(\theta)$ is $g(\hat\theta)$.
- For large $n$ (regular models): approximately unbiased, consistent, $\hat\theta \approx N\left(\theta, \frac{1}{nI(\theta)}\right)$ (asymptotically efficient).
- It is a function of any sufficient statistic.

| Model | MLE |
|---|---|
| $\text{Bernoulli}(p)$ | $\hat p = \bar X$ |
| $\text{Poisson}(\lambda)$ | $\hat\lambda = \bar X$ |
| $\text{Exp}$, rate $\lambda$ | $\hat\lambda = 1/\bar X$ |
| $N(\mu, \sigma^2)$ | $\hat\mu = \bar X$, $\hat\sigma^2 = \frac{1}{n}\sum(X_i - \bar X)^2$ |
| $U(0, \theta)$ | $\hat\theta = Y_{(n)} = \max X_i$ |

**Example 5.5 ($U(0,\theta)$).** $L(\theta) = \theta^{-n}$ if $\theta \ge x_i$ for all $i$, i.e. $\theta \ge y_{(n)}$, and $0$ otherwise. $\theta^{-n}$ is decreasing, so the maximum is at the smallest admissible value: $\hat\theta = Y_{(n)}$. (Setting $\ell' = -n/\theta = 0$ has no solution: that is why step 4 matters.)

### **5.5.2 Method of moments**

Equate the first $k$ population moments to the sample moments and solve for the $k$ parameters:

$$
E[X^j] = \mu_j'(\theta_1, \dots, \theta_k) = m_j' = \frac{1}{n}\sum_{i=1}^n X_i^j,\qquad j = 1, \dots, k.
$$

(Equivalently, match the mean and the second **central** moment $\frac{1}{n}\sum(X_i - \bar X)^2$.) Simple and consistent, but often less efficient than the MLE and it may give values outside the parameter space.

| Model | Moment estimator |
|---|---|
| $U(0,\theta)$ | $\tilde\theta = 2\bar X$ |
| $\text{Gamma}(\alpha, \beta)$ | $\tilde\alpha = \dfrac{\bar X^2}{\hat\sigma^2}$, $\tilde\beta = \dfrac{\hat\sigma^2}{\bar X}$, where $\hat\sigma^2 = \frac{1}{n}\sum(X_i - \bar X)^2$ |
| $N(\mu, \sigma^2)$ | $\bar X$, $\hat\sigma^2$ (same as the MLE) |

### **5.5.3 Least squares**

For a model $Y_i = g(x_i;\boldsymbol\beta) + \varepsilon_i$ with errors of mean 0, choose $\boldsymbol\beta$ minimizing the sum of squared errors $\text{SSE}(\boldsymbol\beta) = \sum\left(y_i - g(x_i;\boldsymbol\beta)\right)^2$.

**Simple linear regression** $Y_i = \beta_0 + \beta_1x_i + \varepsilon_i$. Setting the partial derivatives to 0 (normal equations):

$$
\hat\beta_1 = \frac{S_{xy}}{S_{xx}} = \frac{\sum(x_i - \bar x)(y_i - \bar y)}{\sum(x_i - \bar x)^2},\qquad \hat\beta_0 = \bar y - \hat\beta_1\bar x.
$$

$\hat\beta_0$, $\hat\beta_1$ are unbiased; $\hat\sigma^2 = \dfrac{\text{SSE}}{n-2}$ estimates the error variance. With normal errors the least squares estimators coincide with the MLE. (The model $Y_i = \mu + \varepsilon_i$ gives $\hat\mu = \bar y$.)

**Gauss–Markov:** among linear unbiased estimators, least squares has minimum variance (BLUE).

### **5.5.4 Bayesian estimation**

$\theta$ is treated as a random variable with a **prior** distribution $\pi(\theta)$. After observing the data, the **posterior** is

$$
\pi(\theta \mid \mathbf x) = \frac{L(\theta)\,\pi(\theta)}{\int L(\theta)\pi(\theta)\,d\theta} \;\propto\; L(\theta)\,\pi(\theta).
$$

The **Bayes estimator** minimizes the posterior expected loss:

- squared loss → **posterior mean**;
- absolute loss → posterior median.

**Conjugate families** (the posterior is in the same family as the prior):

| Data | Prior | Posterior | Posterior mean |
|---|---|---|---|
| $\text{Bin}(n, p)$, $x$ successes | $\text{Beta}(a, b)$ | $\text{Beta}(a + x,\; b + n - x)$ | $\dfrac{a + x}{a + b + n}$ |
| $\text{Poisson}(\lambda)$, $n$ obs. | $\text{Gamma}(\alpha, \text{rate } \beta)$ | $\text{Gamma}(\alpha + \sum x_i,\; \text{rate } \beta + n)$ | $\dfrac{\alpha + \sum x_i}{\beta + n}$ |
| $N(\mu, \sigma^2)$, $\sigma^2$ known | $N(\mu_0, \tau^2)$ | normal | $\dfrac{\mu_0/\tau^2 + n\bar x/\sigma^2}{1/\tau^2 + n/\sigma^2}$ |

The posterior mean is a **weighted average** of the prior mean and the data estimate; as $n$ grows, the data dominate. In the normal case the posterior variance is $\left(\frac{1}{\tau^2} + \frac{n}{\sigma^2}\right)^{-1}$ (precisions add).

---

## **5.6 Sufficiency, factorization, Rao–Blackwell**

### **Definition 5.6**

A statistic $T = T(X_1, \dots, X_n)$ is **sufficient** for $\theta$ if the conditional distribution of the sample given $T = t$ does not depend on $\theta$.

### **Theorem 5.7 (Factorization criterion, Fisher–Neyman)**

$T$ is sufficient for $\theta$ **iff** the joint pdf factors as

$$
f(x_1, \dots, x_n;\theta) = g\big(T(\mathbf x);\theta\big)\,h(\mathbf x),
$$

where $h$ does not depend on $\theta$.

| Model | Sufficient statistic |
|---|---|
| $\text{Bernoulli}(p)$, $\text{Poisson}(\lambda)$, $\text{Exp}$ | $\sum X_i$ |
| $N(\mu, \sigma^2)$, $\sigma^2$ known | $\sum X_i$ |
| $N(\mu, \sigma^2)$, both unknown | $\left(\sum X_i, \sum X_i^2\right)$, equivalently $(\bar X, S^2)$ |
| $U(0, \theta)$ | $Y_{(n)}$ |
| $f(x;\theta) = \theta x^{\theta - 1}$, $0 < x < 1$ | $\prod X_i$ |

Any one-to-one function of a sufficient statistic is sufficient.

### **Theorem 5.8 (Rao–Blackwell)**

If $\hat\theta$ is unbiased for $\theta$ and $T$ is sufficient, then $\theta^* = E[\hat\theta \mid T]$ is

1. a statistic (it does not depend on $\theta$, because $T$ is sufficient),
2. unbiased, and
3. $\operatorname{Var}(\theta^*) \le \operatorname{Var}(\hat\theta)$.

So conditioning on a sufficient statistic never hurts. If $T$ is also **complete**, $\theta^*$ is the unique **minimum variance unbiased estimator** (UMVUE): **Lehmann–Scheffé** theorem. (For the usual exponential families — binomial, Poisson, normal, exponential, gamma — the natural sufficient statistic is complete.)

**Practical recipe for the UMVUE:** find a complete sufficient statistic $T$ and a function of $T$ that is unbiased (directly, or as $E[\text{simple unbiased estimator} \mid T]$).

---

## **5.7 Interval estimation**

A **confidence interval** with **confidence coefficient** $1 - \alpha$ is a pair of statistics $(L, U)$ with

$$
P(L \le \theta \le U) = 1 - \alpha\quad\text{for all }\theta.
$$

**Interpretation:** the procedure captures $\theta$ in $100(1-\alpha)\%$ of repeated samples. Once computed, a particular interval either contains $\theta$ or not; the 95% refers to the method, not to that interval.

---

## **5.8 Pivotal method**

A **pivot** is a function $Q(X_1, \dots, X_n;\theta)$ whose distribution is **completely known** (it does not depend on $\theta$ or other unknown parameters).

**Algorithm**

1. Find a pivot $Q$.
2. Find $a, b$ with $P(a \le Q \le b) = 1 - \alpha$ (usually equal tails $\alpha/2$).
3. Solve the inequalities $a \le Q \le b$ for $\theta$.

### **Standard intervals**

| Parameter | Conditions | Pivot | Interval $100(1-\alpha)\%$ |
|---|---|---|---|
| $\mu$ | normal, $\sigma$ known (or large $n$) | $\dfrac{\bar X - \mu}{\sigma/\sqrt n} \sim N(0,1)$ | $\bar x \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt n}$ |
| $\mu$ | normal, $\sigma$ unknown | $\dfrac{\bar X - \mu}{S/\sqrt n} \sim t_{n-1}$ | $\bar x \pm t_{\alpha/2,n-1}\dfrac{s}{\sqrt n}$ |
| $p$ | large $n$ | $\dfrac{\hat p - p}{\sqrt{p(1-p)/n}} \approx N(0,1)$ | $\hat p \pm z_{\alpha/2}\sqrt{\dfrac{\hat p\hat q}{n}}$ |
| $\sigma^2$ | normal | $\dfrac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}$ | $\left(\dfrac{(n-1)s^2}{\chi^2_{\alpha/2,n-1}},\; \dfrac{(n-1)s^2}{\chi^2_{1-\alpha/2,n-1}}\right)$ |
| $\mu_1 - \mu_2$ | normal, $\sigma_i$ known | $Z$ | $(\bar x_1 - \bar x_2) \pm z_{\alpha/2}\sqrt{\dfrac{\sigma_1^2}{n_1} + \dfrac{\sigma_2^2}{n_2}}$ |
| $\mu_1 - \mu_2$ | normal, $\sigma_1 = \sigma_2$ unknown | $t_{n_1+n_2-2}$ | $(\bar x_1 - \bar x_2) \pm t_{\alpha/2,n_1+n_2-2}\,s_p\sqrt{\dfrac{1}{n_1} + \dfrac{1}{n_2}}$ |
| $p_1 - p_2$ | large samples | $\approx N(0,1)$ | $(\hat p_1 - \hat p_2) \pm z_{\alpha/2}\sqrt{\dfrac{\hat p_1\hat q_1}{n_1} + \dfrac{\hat p_2\hat q_2}{n_2}}$ |
| $\sigma_1^2/\sigma_2^2$ | normal | $\dfrac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2} \sim F(n_1-1, n_2-1)$ | $\left(\dfrac{s_1^2/s_2^2}{F_{\alpha/2}(n_1-1,n_2-1)},\; \dfrac{s_1^2}{s_2^2}F_{\alpha/2}(n_2-1,n_1-1)\right)$ |

with the **pooled variance** $s_p^2 = \dfrac{(n_1-1)s_1^2 + (n_2-1)s_2^2}{n_1 + n_2 - 2}$.

**Less standard pivots**

- **Exponential with mean $\theta$:** $\dfrac{2\sum X_i}{\theta} \sim \chi^2_{2n}$, so $\left(\dfrac{2\sum x_i}{\chi^2_{\alpha/2,2n}},\; \dfrac{2\sum x_i}{\chi^2_{1-\alpha/2,2n}}\right)$.
- **$U(0,\theta)$:** $Q = Y_{(n)}/\theta$ has CDF $q^n$ on $(0,1)$; $P\left(\alpha^{1/n} \le Q \le 1\right) = 1 - \alpha$ gives the (shortest) interval $\left(y_{(n)},\; y_{(n)}\,\alpha^{-1/n}\right)$.
- **Paired data:** apply the one-sample $t$ interval to the differences $d_i = x_i - y_i$.

---

## **5.9 Confidence, error bound and significance**

- **Confidence coefficient** $1 - \alpha$: the probability that the procedure covers $\theta$. **Significance level** $\alpha$: the probability that it misses.
- **Bound on the error of estimation** (margin of error): for the mean, $E = z_{\alpha/2}\dfrac{\sigma}{\sqrt n}$; with probability $1 - \alpha$, $\lvert\bar X - \mu\rvert \le E$.
- The interval is **narrower** when $n$ grows (as $1/\sqrt n$), when $\sigma$ is smaller, or when the confidence is lower. To halve the error, quadruple $n$.
- **Sample size** for a given $E$: $n = \left(\dfrac{z_{\alpha/2}\,\sigma}{E}\right)^2$; for a proportion $n = \dfrac{z_{\alpha/2}^2\,pq}{E^2}$ (round up; $p = 0.5$ if unknown). Same formulas as in 4.2 with an infinite population.
- **One-sided bounds:** use $z_\alpha$ (or $t_\alpha$) instead of $z_{\alpha/2}$, e.g. a lower bound $\bar x - z_\alpha\frac{\sigma}{\sqrt n}$.

---

## **5.10 With software**

```r
x <- c(2.1, 3.5, 1.8, 4.2, 2.9, 3.3, 2.5, 3.7)

# Interval for mu (t) and for sigma^2 (chi-square)
t.test(x, conf.level = 0.95)$conf.int
n <- length(x); s2 <- var(x)
c((n - 1) * s2 / qchisq(0.975, n - 1), (n - 1) * s2 / qchisq(0.025, n - 1))

# Proportion (Wald interval, as in the table) and R's own version
phat <- 180 / 500
phat + c(-1, 1) * qnorm(0.975) * sqrt(phat * (1 - phat) / 500)
prop.test(180, 500, correct = FALSE)$conf.int      # Wilson interval: slightly different

# Maximum likelihood by numerical optimization: gamma (shape, scale)
negll <- function(p) -sum(dgamma(x, shape = p[1], scale = p[2], log = TRUE))
optim(c(1, 1), negll, method = "L-BFGS-B", lower = c(1e-6, 1e-6))$par

# Least squares
xx <- 1:5; yy <- c(2.1, 3.9, 6.2, 7.8, 10.1)
coef(lm(yy ~ xx))

# Coverage of the t interval, by simulation
covered <- replicate(1e4, {
  s <- rnorm(10, 50, 8)
  ci <- t.test(s)$conf.int
  ci[1] <= 50 && 50 <= ci[2]
})
mean(covered)            # close to 0.95
```

Excel: `CONFIDENCE.NORM(alpha; sigma; n)` and `CONFIDENCE.T(alpha; s; n)` return the margin of error; `SLOPE`, `INTERCEPT` or `LINEST` for least squares.

---

# **Unit 6 — Hypothesis Testing**

---

## **6.1 Elements of a hypothesis test**

### **6.1.1 Null and alternative hypotheses**

- **Null hypothesis** $H_0$: the claim tested, usually "no effect / no difference", e.g. $H_0\colon \theta = \theta_0$.
- **Alternative** $H_1$ (or $H_a$): what we want to show: $\theta > \theta_0$ (right-tailed), $\theta < \theta_0$ (left-tailed) or $\theta \ne \theta_0$ (two-tailed).
- A hypothesis is **simple** if it fixes the distribution completely ($\theta = 5$), **composite** otherwise ($\theta > 5$).

The conclusion is "reject $H_0$" or "do not reject $H_0$" (never "accept $H_0$": lack of evidence is not proof).

### **6.1.2 Type I and type II errors**

| Decision \ Truth | $H_0$ true | $H_0$ false |
|---|---|---|
| Reject $H_0$ | **Type I error** (prob. $\alpha$) | correct (prob. $1 - \beta$ = power) |
| Do not reject $H_0$ | correct | **Type II error** (prob. $\beta$) |

- $\alpha = P(\text{reject } H_0 \mid H_0 \text{ true})$: the **significance level** *(nivel de significancia)*, fixed in advance (0.05, 0.01).
- $\beta = \beta(\theta_1) = P(\text{not reject } H_0 \mid \theta = \theta_1)$: depends on the true value $\theta_1$.
- For fixed $n$, decreasing $\alpha$ increases $\beta$; increasing $n$ decreases both.

### **6.1.3 Critical region**

A test is defined by a **test statistic** $T$ and a **critical (rejection) region** $C$: reject $H_0$ iff $T \in C$. The boundary is the **critical value**. Its location follows $H_1$: right tail for $>$, left tail for $<$, both tails (with $\alpha/2$ each) for $\ne$.

**$p$-value:** the probability, under $H_0$, of a test statistic at least as extreme as the one observed. Reject $H_0$ at level $\alpha$ iff $p\text{-value} \le \alpha$. For two-tailed tests, the $p$-value is twice the one-tail probability.

### **6.1.4 Power of a test**

The **power function** is

$$
\pi(\theta) = P(\text{reject } H_0 \mid \theta) = P_\theta(T \in C).
$$

$\pi(\theta_0) = \alpha$ (simple $H_0$), and $\pi(\theta_1) = 1 - \beta(\theta_1)$ for $\theta_1$ in $H_1$. A good test has $\pi$ small on $H_0$ and large on $H_1$.

**Example 6.1 ($z$ test, right-tailed).** $N(\mu, \sigma^2)$, $\sigma$ known, $H_0\colon \mu = \mu_0$ vs $H_1\colon \mu > \mu_0$. Reject if $\bar x > c = \mu_0 + z_\alpha\frac{\sigma}{\sqrt n}$.

$$
\pi(\mu) = P\left(\bar X > c \mid \mu\right) = 1 - \Phi\!\left(\frac{c - \mu}{\sigma/\sqrt n}\right) = 1 - \Phi\!\left(z_\alpha - \frac{\mu - \mu_0}{\sigma/\sqrt n}\right).
$$

**Sample size for given $\alpha$ and $\beta$** at $\mu_1 = \mu_0 + \delta$ (one-tailed):

$$
n = \left(\frac{(z_\alpha + z_\beta)\,\sigma}{\delta}\right)^2
$$

(two-tailed: replace $z_\alpha$ by $z_{\alpha/2}$).

### **6.1.5 Neyman–Pearson lemma**

### **Theorem 6.2 (Neyman–Pearson)**

To test **simple** $H_0\colon \theta = \theta_0$ against **simple** $H_1\colon \theta = \theta_1$ at level $\alpha$, the **most powerful** test rejects $H_0$ when

$$
\frac{L(\theta_0)}{L(\theta_1)} \le k,
$$

with $k$ chosen so that $P\left(\frac{L(\theta_0)}{L(\theta_1)} \le k \;\middle|\; \theta_0\right) = \alpha$. No other test of size $\le \alpha$ has larger power at $\theta_1$.

**Algorithm**

1. Write the ratio $\Lambda = L(\theta_0)/L(\theta_1)$ and simplify.
2. Show that "$\Lambda \le k$" is equivalent to "$T \ge c$" (or $\le c$) for a simple statistic $T$ (often the sufficient statistic). Track the sign of $\theta_1 - \theta_0$ when taking logarithms.
3. Find $c$ from the distribution of $T$ under $H_0$: $P(T \ge c \mid \theta_0) = \alpha$.

**Example 6.3.** $N(\mu, \sigma^2)$, $\sigma$ known, $H_0\colon \mu = \mu_0$ vs $H_1\colon \mu = \mu_1 > \mu_0$.

$$
\frac{L(\mu_0)}{L(\mu_1)} = \exp\left\{-\frac{1}{2\sigma^2}\left[\sum(x_i - \mu_0)^2 - \sum(x_i - \mu_1)^2\right]\right\}
= \exp\left\{-\frac{\mu_1 - \mu_0}{\sigma^2}\sum x_i + \text{const}\right\}.
$$

Since $\mu_1 - \mu_0 > 0$, the ratio is small when $\sum x_i$ (equivalently $\bar x$) is large: reject when $\bar x > \mu_0 + z_\alpha\frac{\sigma}{\sqrt n}$, the $z$ test.

### **6.1.6 Uniformly most powerful tests and the likelihood ratio**

A test is **uniformly most powerful (UMP)** of level $\alpha$ if it is most powerful against **every** $\theta$ in a composite $H_1$.

- If the most powerful test from Neyman–Pearson has a critical region that does **not depend on $\theta_1$** (only on the side $\theta_1 > \theta_0$), it is UMP for the one-sided alternative. This holds whenever the family has a **monotone likelihood ratio** in a statistic $T$ (Karlin–Rubin), e.g. one-parameter exponential families.
- For **two-sided** alternatives a UMP test usually does **not** exist: the best region for $\mu_1 > \mu_0$ is the right tail and for $\mu_1 < \mu_0$ the left tail.

### **Generalized likelihood ratio test (GLRT)**

For $H_0\colon \theta \in \Omega_0$ vs $H_1\colon \theta \in \Omega \setminus \Omega_0$:

$$
\lambda(\mathbf x) = \frac{\displaystyle\max_{\theta \in \Omega_0} L(\theta)}{\displaystyle\max_{\theta \in \Omega} L(\theta)} = \frac{L(\hat\theta_0)}{L(\hat\theta)},\qquad 0 \le \lambda \le 1,
$$

and reject $H_0$ when $\lambda \le k$. ($\hat\theta_0$ is the MLE restricted to $H_0$, $\hat\theta$ the unrestricted MLE.)

- The $z$, $t$, $\chi^2$ and $F$ tests of 6.2–6.3 are all GLRTs.
- **Wilks:** under $H_0$ and for large $n$, $-2\ln\lambda \approx \chi^2_r$, where $r$ is the number of parameters fixed by $H_0$.

---

## **6.2 One-sample tests**

**General procedure**

1. State $H_0$ and $H_1$; fix $\alpha$.
2. Choose the test statistic according to the parameter and the conditions.
3. Determine the critical region (or compute the $p$-value).
4. Compute the statistic and decide.
5. Conclude **in the context** of the problem.

| Parameter | Conditions | Statistic under $H_0$ |
|---|---|---|
| $\mu$ | normal, $\sigma$ known | $Z = \dfrac{\bar X - \mu_0}{\sigma/\sqrt n} \sim N(0,1)$ |
| $\mu$ | any population, $n \ge 30$ | $Z = \dfrac{\bar X - \mu_0}{S/\sqrt n} \approx N(0,1)$ |
| $\mu$ | normal, $\sigma$ unknown, small $n$ | $T = \dfrac{\bar X - \mu_0}{S/\sqrt n} \sim t_{n-1}$ |
| $p$ | $np_0, n(1-p_0) \ge 5$ | $Z = \dfrac{\hat p - p_0}{\sqrt{p_0(1-p_0)/n}} \approx N(0,1)$ |
| $p$ | small $n$ | exact binomial: $X \sim \text{Bin}(n, p_0)$ |
| $\sigma^2$ | normal | $\chi^2 = \dfrac{(n-1)S^2}{\sigma_0^2} \sim \chi^2_{n-1}$ |

Rejection regions at level $\alpha$ (for $Z$; same with $t_{\alpha,n-1}$ for $T$):

| $H_1$ | Reject if | For $\chi^2$: reject if |
|---|---|---|
| $\theta > \theta_0$ | $Z > z_\alpha$ | $\chi^2 > \chi^2_{\alpha,n-1}$ |
| $\theta < \theta_0$ | $Z < -z_\alpha$ | $\chi^2 < \chi^2_{1-\alpha,n-1}$ |
| $\theta \ne \theta_0$ | $\lvert Z\rvert > z_{\alpha/2}$ | $\chi^2 > \chi^2_{\alpha/2}$ or $\chi^2 < \chi^2_{1-\alpha/2}$ |

**Duality with intervals:** a two-tailed test at level $\alpha$ rejects $H_0\colon \theta = \theta_0$ iff $\theta_0$ lies outside the $100(1-\alpha)\%$ confidence interval.

---

## **6.3 Two-sample tests**

| Parameter | Conditions | Statistic under $H_0\colon \Delta = \Delta_0$ |
|---|---|---|
| $\mu_1 - \mu_2$ | independent, $\sigma_1, \sigma_2$ known (or both $n_i \ge 30$ with $s_i$) | $Z = \dfrac{(\bar X_1 - \bar X_2) - \Delta_0}{\sqrt{\sigma_1^2/n_1 + \sigma_2^2/n_2}}$ |
| $\mu_1 - \mu_2$ | normal, $\sigma_1 = \sigma_2$ unknown | $T = \dfrac{(\bar X_1 - \bar X_2) - \Delta_0}{S_p\sqrt{1/n_1 + 1/n_2}} \sim t_{n_1+n_2-2}$ |
| $\mu_1 - \mu_2$ | normal, $\sigma_1 \ne \sigma_2$ unknown (Welch) | $T = \dfrac{(\bar X_1 - \bar X_2) - \Delta_0}{\sqrt{S_1^2/n_1 + S_2^2/n_2}} \approx t_\nu$ |
| $\mu_D$ | **paired** data, differences normal | $T = \dfrac{\bar D - \Delta_0}{S_D/\sqrt n} \sim t_{n-1}$ |
| $p_1 - p_2$ | large samples, $H_0\colon p_1 = p_2$ | $Z = \dfrac{\hat p_1 - \hat p_2}{\sqrt{\hat p(1-\hat p)\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}}$, $\hat p = \dfrac{x_1 + x_2}{n_1 + n_2}$ |
| $\sigma_1^2/\sigma_2^2$ | normal, $H_0\colon \sigma_1^2 = \sigma_2^2$ | $F = \dfrac{S_1^2}{S_2^2} \sim F(n_1 - 1, n_2 - 1)$ |

**Welch's degrees of freedom:**

$$
\nu = \frac{\left(\dfrac{s_1^2}{n_1} + \dfrac{s_2^2}{n_2}\right)^2}{\dfrac{(s_1^2/n_1)^2}{n_1 - 1} + \dfrac{(s_2^2/n_2)^2}{n_2 - 1}}
$$

(round **down** when using tables).

**F test, practical trick:** put the larger sample variance in the numerator; for a two-tailed test reject if $F > F_{\alpha/2}(\nu_1, \nu_2)$.

**Independent or paired?** Paired when each observation in one sample has a natural partner in the other (same subject before/after, twins, same piece measured by two instruments). Pairing removes the variability between subjects; analyzing paired data as independent loses power.

---

## **With software**

```r
x1 <- c(85, 88, 79, 90, 84, 87, 81, 86, 83, 89)
x2 <- c(80, 78, 84, 76, 82, 79, 85, 81, 77, 83, 80, 86)

t.test(x1, mu = 82, alternative = "greater")          # one-sample t
t.test(x1, x2, var.equal = TRUE)                      # pooled two-sample t
t.test(x1, x2)                                        # Welch (default in R)
var.test(x1, x2)                                      # F test for variances
prop.test(c(45, 30), c(150, 160), correct = FALSE)    # two proportions (reports chi^2 = z^2)
binom.test(16, 200, p = 0.05, alternative = "greater")  # exact binomial

# z test (no built-in function in base R)
z <- (495.2 - 500) / (15 / sqrt(36)); 2 * pnorm(-abs(z))

# Power and sample size
power.t.test(delta = 2, sd = 4, sig.level = 0.05, power = 0.90, type = "one.sample",
             alternative = "one.sided")

# Type I error rate by simulation
rej <- replicate(1e4, t.test(rnorm(15, 10, 3), mu = 10)$p.value < 0.05)
mean(rej)                # close to 0.05
```

Excel: `T.TEST(range1; range2; tails; type)` returns the $p$-value (type 1 paired, 2 equal variances, 3 unequal); `Z.TEST(range; mu0; sigma)` gives a one-tailed $p$-value; `F.TEST(range1; range2)` a two-tailed $p$-value; the Analysis ToolPak has the same tests with full output.

---

# **Appendix A — Distributions and mgfs**

| Distribution | pmf / pdf | Mean | Variance | mgf $M(t)$ |
|---|---|---|---|---|
| $\text{Bin}(n, p)$ | $\binom{n}{x}p^xq^{n-x}$ | $np$ | $npq$ | $(q + pe^t)^n$ |
| $\text{Geom}(p)$, $x = 1, 2, \dots$ | $q^{x-1}p$ | $\frac{1}{p}$ | $\frac{q}{p^2}$ | $\dfrac{pe^t}{1 - qe^t}$ |
| $\text{NegBin}(r, p)$ | $\binom{x-1}{r-1}p^rq^{x-r}$ | $\frac{r}{p}$ | $\frac{rq}{p^2}$ | $\left(\dfrac{pe^t}{1 - qe^t}\right)^r$ |
| $\text{Poisson}(\lambda)$ | $\dfrac{e^{-\lambda}\lambda^x}{x!}$ | $\lambda$ | $\lambda$ | $e^{\lambda(e^t - 1)}$ |
| $U(a, b)$ | $\frac{1}{b-a}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | $\dfrac{e^{tb} - e^{ta}}{t(b-a)}$ |
| $N(\mu, \sigma^2)$ | $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}$ | $\mu$ | $\sigma^2$ | $e^{\mu t + \sigma^2t^2/2}$ |
| $\text{Exp}$, mean $\beta$ | $\frac{1}{\beta}e^{-x/\beta}$ | $\beta$ | $\beta^2$ | $(1 - \beta t)^{-1}$ |
| $\text{Gamma}(\alpha, \beta)$ | $\frac{x^{\alpha-1}e^{-x/\beta}}{\Gamma(\alpha)\beta^\alpha}$ | $\alpha\beta$ | $\alpha\beta^2$ | $(1 - \beta t)^{-\alpha}$ |
| $\chi^2_\nu$ | $\text{Gamma}(\frac{\nu}{2}, 2)$ | $\nu$ | $2\nu$ | $(1 - 2t)^{-\nu/2}$ |
| $\text{Beta}(\alpha, \beta)$ | $\frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}x^{\alpha-1}(1-x)^{\beta-1}$ | $\frac{\alpha}{\alpha+\beta}$ | $\frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$ | — |

Useful integral: $\displaystyle\int_0^\infty x^{\alpha-1}e^{-x/\beta}\,dx = \Gamma(\alpha)\beta^\alpha$, with $\Gamma(n) = (n-1)!$ and $\Gamma(\frac{1}{2}) = \sqrt\pi$.

---

# **Appendix B — R and Excel cheat sheet**

| Task | R | Excel |
|---|---|---|
| $P(Z \le z)$ | `pnorm(z)` | `NORM.S.DIST(z; TRUE)` |
| $z_\alpha$ | `qnorm(1 - a)` | `NORM.S.INV(1 - a)` |
| $t_{\alpha,\nu}$ | `qt(1 - a, nu)` | `T.INV(1 - a; nu)` |
| $\chi^2_{\alpha,\nu}$ | `qchisq(1 - a, nu)` | `CHISQ.INV.RT(a; nu)` |
| $F_\alpha(\nu_1,\nu_2)$ | `qf(1 - a, n1, n2)` | `F.INV.RT(a; n1; n2)` |
| Binomial $P(X \le k)$ | `pbinom(k, n, p)` | `BINOM.DIST(k; n; p; TRUE)` |
| Mean, variance | `mean(x)`, `var(x)` | `AVERAGE`, `VAR.S` |
| Random sample of units | `sample(1:N, n)` | `RANDBETWEEN`, sort by `RAND()` |
| Simulation | `replicate(B, expr)` | fill a column with `RAND()`-based formulas |

---

# **Glossary English–Spanish**

| English | Spanish |
|---|---|
| random sample | muestra aleatoria |
| statistic / estimator | estadístico / estimador |
| sampling distribution | distribución muestral |
| moment-generating function | función generadora de momentos |
| order statistics | estadísticos de orden |
| chi-square, Student's $t$, Snedecor's $F$ | ji-cuadrada, $t$ de Student, $F$ de Snedecor |
| central limit theorem | teorema central del límite |
| finite population correction | factor de corrección por población finita |
| bound on the error of estimation | límite (cota) para el error de estimación |
| stratified / cluster / systematic / multistage sampling | muestreo estratificado / por conglomerados / sistemático / por etapas |
| unbiased, consistent, efficient, sufficient | insesgado, consistente, eficiente, suficiente |
| mean squared error, loss, risk | error cuadrático medio, función de pérdida, riesgo |
| maximum likelihood, method of moments, least squares | máxima verosimilitud, método de momentos, mínimos cuadrados |
| prior / posterior | distribución a priori / a posteriori |
| pivot, confidence interval | pivote (cantidad pivotal), intervalo de confianza |
| null / alternative hypothesis | hipótesis nula / alterna |
| type I / type II error, power | error tipo I / tipo II, potencia |
| critical region, significance level | región crítica, nivel de significancia |
| uniformly most powerful, likelihood ratio | uniformemente más potente, razón (radio) de verosimilitud |

---
