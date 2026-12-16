
---

# **Probability Distributions — Formulary**
*Statistics I (MAC, FES Acatlán). Discrete and continuous distributions: CDF, PMF/PDF with indicator function, parameter restrictions, MGF, moments and variance.*

---

# **Table of Contents**

- [Notation and general facts](#notation-and-general-facts)
- [Discrete distributions](#discrete-distributions)
  - [Discrete uniform](#discrete-uniform) · [Bernoulli](#bernoulli) · [Binomial](#binomial) · [Geometric](#geometric) · [Negative binomial](#negative-binomial) · [Hypergeometric](#hypergeometric) · [Poisson](#poisson)
- [Continuous distributions](#continuous-distributions)
  - [Uniform](#uniform) · [Exponential](#exponential) · [Gamma](#gamma) · [Chi-square](#chi-square) · [Beta](#beta) · [Normal](#normal) · [Lognormal](#lognormal) · [Weibull](#weibull) · [Student's t](#students-t) · [F (Fisher–Snedecor)](#f-fishersnedecor) · [Pareto](#pareto) · [Cauchy](#cauchy)
- [Summary tables](#summary-tables)
- [Relations between distributions](#relations-between-distributions)

---

# **Notation and general facts**

- **Indicator function** *(función indicadora)*: $\mathbb{1}_A(x) = 1$ if $x \in A$ and $0$ otherwise. Writing it in the PMF/PDF states the **support** in the same formula, e.g. $f(x) = \lambda e^{-\lambda x}\,\mathbb{1}_{(0,\infty)}(x)$.
- $\mathbb{N}_0 = \{0, 1, 2, \dots\}$; $q = 1 - p$ throughout.
- **CDF** *(función de distribución)*: $F(x) = P(X \le x)$. For a discrete $X$ it is a step function, $F(x) = \sum_{k \le x} p(k)$; for a continuous $X$, $F(x) = \int_{-\infty}^x f(t)\,dt$ and $f = F'$.
- **MGF** *(función generadora de momentos)*: $M_X(t) = E\left[e^{tX}\right]$, when finite on an interval around $t = 0$. Then $E[X^k] = M_X^{(k)}(0)$.
- **Moments:** $\mu_1' = E[X]$, $\mu_2' = E[X^2]$, and
$$\operatorname{Var}(X) = E[X^2] - (E[X])^2 \quad\Longleftrightarrow\quad E[X^2] = \operatorname{Var}(X) + (E[X])^2.$$
- **Linear transformations:** $E[aX + b] = aE[X] + b$, $\operatorname{Var}(aX + b) = a^2\operatorname{Var}(X)$, $M_{aX+b}(t) = e^{bt}M_X(at)$.
- **Special functions:** $\Gamma(\alpha) = \int_0^\infty x^{\alpha-1}e^{-x}dx$, $\Gamma(n) = (n-1)!$, $\Gamma(\alpha+1) = \alpha\Gamma(\alpha)$, $\Gamma(\tfrac12) = \sqrt\pi$; $B(\alpha,\beta) = \int_0^1 x^{\alpha-1}(1-x)^{\beta-1}dx = \dfrac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}$; $\Phi$ = standard normal CDF.

> **Parametrizations vary between books.** Where two are common (geometric, negative binomial, exponential, gamma), both are given. Check the one your professor uses: the formulas for the mean change.

---

# **Discrete distributions**

---

## **Discrete uniform**

$X \sim \text{U}\{1, \dots, N\}$: each of $N$ equally likely values.

| | |
|---|---|
| **Parameters** | $N \in \{1, 2, \dots\}$ |
| **PMF** | $p(x) = \dfrac{1}{N}\,\mathbb{1}_{\{1,\dots,N\}}(x)$ |
| **CDF** | $F(x) = 0$ for $x < 1$; $\ \dfrac{\lfloor x \rfloor}{N}$ for $1 \le x < N$; $\ 1$ for $x \ge N$ |
| **MGF** | $M(t) = \dfrac{1}{N}\displaystyle\sum_{k=1}^{N} e^{kt} = \dfrac{e^{t}\left(e^{Nt} - 1\right)}{N\left(e^{t} - 1\right)},\ t \ne 0$; $\ M(0) = 1$ |
| **$E[X]$** | $\dfrac{N + 1}{2}$ |
| **$E[X^2]$** | $\dfrac{(N + 1)(2N + 1)}{6}$ |
| **$\operatorname{Var}(X)$** | $\dfrac{N^2 - 1}{12}$ |

On $\{a, a+1, \dots, b\}$ with $N = b - a + 1$ values: $E[X] = \frac{a+b}{2}$, $\operatorname{Var}(X) = \frac{N^2 - 1}{12}$.

## **Bernoulli**

$X \sim \text{Ber}(p)$: one trial, $X = 1$ (success) with probability $p$.

| | |
|---|---|
| **Parameters** | $0 \le p \le 1$ |
| **PMF** | $p(x) = p^{x}(1-p)^{1-x}\,\mathbb{1}_{\{0,1\}}(x)$ |
| **CDF** | $F(x) = 0$ for $x < 0$; $\ 1 - p$ for $0 \le x < 1$; $\ 1$ for $x \ge 1$ |
| **MGF** | $M(t) = 1 - p + pe^{t} = q + pe^t,\ t \in \mathbb{R}$ |
| **$E[X]$** | $p$ |
| **$E[X^2]$** | $p$ (since $X^2 = X$) |
| **$\operatorname{Var}(X)$** | $p(1 - p) = pq$ |

## **Binomial**

$X \sim \text{Bin}(n, p)$: number of successes in $n$ independent Bernoulli($p$) trials.

| | |
|---|---|
| **Parameters** | $n \in \{1, 2, \dots\}$, $0 \le p \le 1$ |
| **PMF** | $p(x) = \dbinom{n}{x}p^{x}(1-p)^{n-x}\,\mathbb{1}_{\{0,1,\dots,n\}}(x)$ |
| **CDF** | $F(x) = \displaystyle\sum_{k=0}^{\lfloor x \rfloor}\binom{n}{k}p^k q^{n-k}$ for $0 \le x < n$ (no closed form; use tables) |
| **MGF** | $M(t) = \left(q + pe^{t}\right)^{n},\ t \in \mathbb{R}$ |
| **$E[X]$** | $np$ |
| **$E[X^2]$** | $npq + n^2p^2$ |
| **$\operatorname{Var}(X)$** | $np(1 - p) = npq$ |

## **Geometric**

Two conventions. Both have the **memoryless property**: $P(X > s + t \mid X > s) = P(X > t)$.

**(a) Number of trials until the first success** (support $1, 2, \dots$):

| | |
|---|---|
| **Parameters** | $0 < p \le 1$ |
| **PMF** | $p(x) = (1-p)^{x-1}p\,\mathbb{1}_{\{1,2,\dots\}}(x)$ |
| **CDF** | $F(x) = 1 - q^{\lfloor x \rfloor}$ for $x \ge 1$; $\ 0$ for $x < 1$ |
| **MGF** | $M(t) = \dfrac{pe^{t}}{1 - qe^{t}},\ t < -\ln q$ |
| **$E[X]$** | $\dfrac{1}{p}$ |
| **$E[X^2]$** | $\dfrac{2 - p}{p^2} = \dfrac{1 + q}{p^2}$ |
| **$\operatorname{Var}(X)$** | $\dfrac{q}{p^2} = \dfrac{1 - p}{p^2}$ |

**(b) Number of failures before the first success** (support $0, 1, 2, \dots$), $Y = X - 1$:

| | |
|---|---|
| **PMF** | $p(y) = (1-p)^{y}p\,\mathbb{1}_{\mathbb{N}_0}(y)$ |
| **CDF** | $F(y) = 1 - q^{\lfloor y \rfloor + 1}$ for $y \ge 0$ |
| **MGF** | $M(t) = \dfrac{p}{1 - qe^{t}},\ t < -\ln q$ |
| **$E[Y]$** | $\dfrac{q}{p}$ |
| **$E[Y^2]$** | $\dfrac{q(1 + q)}{p^2}$ |
| **$\operatorname{Var}(Y)$** | $\dfrac{q}{p^2}$ (same as (a)) |

## **Negative binomial**

Generalizes the geometric ($r = 1$) to the $r$-th success.

**(a) Number of trials until the $r$-th success** (support $r, r+1, \dots$), also called **Pascal**:

| | |
|---|---|
| **Parameters** | $r \in \{1, 2, \dots\}$, $0 < p \le 1$ |
| **PMF** | $p(x) = \dbinom{x-1}{r-1}p^{r}(1-p)^{x-r}\,\mathbb{1}_{\{r, r+1, \dots\}}(x)$ |
| **CDF** | $F(x) = \displaystyle\sum_{k=r}^{\lfloor x \rfloor}\binom{k-1}{r-1}p^r q^{k-r}$ (no closed form) |
| **MGF** | $M(t) = \left(\dfrac{pe^{t}}{1 - qe^{t}}\right)^{r},\ t < -\ln q$ |
| **$E[X]$** | $\dfrac{r}{p}$ |
| **$E[X^2]$** | $\dfrac{rq + r^2}{p^2}$ |
| **$\operatorname{Var}(X)$** | $\dfrac{rq}{p^2} = \dfrac{r(1 - p)}{p^2}$ |

**(b) Number of failures before the $r$-th success** (support $0, 1, \dots$), $Y = X - r$:

| | |
|---|---|
| **PMF** | $p(y) = \dbinom{y + r - 1}{y}p^{r}(1-p)^{y}\,\mathbb{1}_{\mathbb{N}_0}(y)$ |
| **MGF** | $M(t) = \left(\dfrac{p}{1 - qe^{t}}\right)^{r},\ t < -\ln q$ |
| **$E[Y]$** | $\dfrac{rq}{p}$ |
| **$E[Y^2]$** | $\dfrac{rq(1 + rq)}{p^2}$ |
| **$\operatorname{Var}(Y)$** | $\dfrac{rq}{p^2}$ |

A negative binomial (a) is the sum of $r$ independent geometric (a) variables, which explains the $r$-th power in the MGF and the factor $r$ in the mean and variance.

## **Hypergeometric**

$X \sim \text{HG}(N, K, n)$: number of successes in $n$ draws **without replacement** from a population of $N$ items with $K$ successes.

| | |
|---|---|
| **Parameters** | $N \in \{1, 2, \dots\}$, $K \in \{0, \dots, N\}$, $n \in \{0, \dots, N\}$ |
| **PMF** | $p(x) = \dfrac{\dbinom{K}{x}\dbinom{N-K}{n-x}}{\dbinom{N}{n}}\,\mathbb{1}_{\{\max(0,\,n-N+K),\,\dots,\,\min(n,\,K)\}}(x)$ |
| **CDF** | $F(x) = \displaystyle\sum_{k \le x} p(k)$ (no closed form) |
| **MGF** | exists (finite support) but has **no simple closed form**; compute $E$ and $\operatorname{Var}$ directly |
| **$E[X]$** | $n\dfrac{K}{N}$ |
| **$E[X^2]$** | $\operatorname{Var}(X) + \left(\dfrac{nK}{N}\right)^2$ |
| **$\operatorname{Var}(X)$** | $n\dfrac{K}{N}\left(1 - \dfrac{K}{N}\right)\dfrac{N - n}{N - 1}$ |

With $p = K/N$ the mean is the binomial $np$, and the variance is $npq$ times the **finite population correction** $\frac{N-n}{N-1}$. If $N$ is large compared to $n$, $\text{HG}(N, K, n) \approx \text{Bin}(n, K/N)$.

## **Poisson**

$X \sim \text{Poi}(\lambda)$: number of events in a fixed interval when they occur at a constant mean rate $\lambda$.

| | |
|---|---|
| **Parameters** | $\lambda > 0$ |
| **PMF** | $p(x) = \dfrac{e^{-\lambda}\lambda^{x}}{x!}\,\mathbb{1}_{\mathbb{N}_0}(x)$ |
| **CDF** | $F(x) = e^{-\lambda}\displaystyle\sum_{k=0}^{\lfloor x \rfloor}\frac{\lambda^k}{k!}$ for $x \ge 0$ (no closed form; use tables) |
| **MGF** | $M(t) = \exp\!\left(\lambda\left(e^{t} - 1\right)\right),\ t \in \mathbb{R}$ |
| **$E[X]$** | $\lambda$ |
| **$E[X^2]$** | $\lambda + \lambda^2$ |
| **$\operatorname{Var}(X)$** | $\lambda$ |

Mean = variance is the signature of the Poisson. Binomial approximation: if $n$ is large and $p$ small, $\text{Bin}(n, p) \approx \text{Poi}(np)$.

---

# **Continuous distributions**

---

## **Uniform**

$X \sim \text{U}(a, b)$.

| | |
|---|---|
| **Parameters** | $-\infty < a < b < \infty$ |
| **PDF** | $f(x) = \dfrac{1}{b - a}\,\mathbb{1}_{(a,b)}(x)$ |
| **CDF** | $F(x) = 0$ for $x < a$; $\ \dfrac{x - a}{b - a}$ for $a \le x \le b$; $\ 1$ for $x > b$ |
| **MGF** | $M(t) = \dfrac{e^{tb} - e^{ta}}{t(b - a)},\ t \ne 0$; $\ M(0) = 1$ |
| **$E[X]$** | $\dfrac{a + b}{2}$ |
| **$E[X^2]$** | $\dfrac{a^2 + ab + b^2}{3}$ |
| **$\operatorname{Var}(X)$** | $\dfrac{(b - a)^2}{12}$ |

**Probability integral transform:** if $X$ is continuous with CDF $F$, then $F(X) \sim \text{U}(0,1)$; conversely $F^{-1}(U)$ has CDF $F$ (simulation).

## **Exponential**

Waiting time between events of a Poisson process. Memoryless: $P(X > s + t \mid X > s) = P(X > t)$.

**Rate parametrization** $X \sim \text{Exp}(\lambda)$:

| | |
|---|---|
| **Parameters** | $\lambda > 0$ (rate) |
| **PDF** | $f(x) = \lambda e^{-\lambda x}\,\mathbb{1}_{(0,\infty)}(x)$ |
| **CDF** | $F(x) = \left(1 - e^{-\lambda x}\right)\mathbb{1}_{[0,\infty)}(x)$ |
| **MGF** | $M(t) = \dfrac{\lambda}{\lambda - t},\ t < \lambda$ |
| **$E[X]$** | $\dfrac{1}{\lambda}$ |
| **$E[X^2]$** | $\dfrac{2}{\lambda^2}$ |
| **$\operatorname{Var}(X)$** | $\dfrac{1}{\lambda^2}$ |

**Scale (mean) parametrization** $\beta = 1/\lambda$ (Wackerly, Mood): $f(x) = \dfrac{1}{\beta}e^{-x/\beta}\,\mathbb{1}_{(0,\infty)}(x)$, $F(x) = 1 - e^{-x/\beta}$, $M(t) = (1 - \beta t)^{-1}$ for $t < 1/\beta$, $E[X] = \beta$, $E[X^2] = 2\beta^2$, $\operatorname{Var}(X) = \beta^2$.

## **Gamma**

**Scale parametrization** $X \sim \text{Gamma}(\alpha, \beta)$ (Wackerly, Mood):

| | |
|---|---|
| **Parameters** | $\alpha > 0$ (shape), $\beta > 0$ (scale) |
| **PDF** | $f(x) = \dfrac{1}{\Gamma(\alpha)\beta^{\alpha}}\,x^{\alpha-1}e^{-x/\beta}\,\mathbb{1}_{(0,\infty)}(x)$ |
| **CDF** | $F(x) = \dfrac{\gamma(\alpha, x/\beta)}{\Gamma(\alpha)}$ (lower incomplete gamma; no closed form in general). For integer $\alpha$ (**Erlang**): $F(x) = 1 - \displaystyle\sum_{k=0}^{\alpha-1}e^{-x/\beta}\frac{(x/\beta)^k}{k!}$, $x \ge 0$ |
| **MGF** | $M(t) = (1 - \beta t)^{-\alpha},\ t < 1/\beta$ |
| **$E[X]$** | $\alpha\beta$ |
| **$E[X^2]$** | $\alpha(\alpha + 1)\beta^2$ |
| **$\operatorname{Var}(X)$** | $\alpha\beta^2$ |

**Rate parametrization** $\lambda = 1/\beta$: $f(x) = \dfrac{\lambda^\alpha}{\Gamma(\alpha)}x^{\alpha-1}e^{-\lambda x}$, $M(t) = \left(\dfrac{\lambda}{\lambda - t}\right)^{\alpha}$, $E[X] = \dfrac{\alpha}{\lambda}$, $\operatorname{Var}(X) = \dfrac{\alpha}{\lambda^2}$.

Special cases: $\text{Gamma}(1, \beta) = \text{Exp}$ (mean $\beta$); $\text{Gamma}(\nu/2, 2) = \chi^2_\nu$. General moments: $E[X^k] = \beta^k\dfrac{\Gamma(\alpha + k)}{\Gamma(\alpha)}$.

## **Chi-square**

$X \sim \chi^2_\nu$, i.e. $\text{Gamma}(\alpha = \nu/2,\ \beta = 2)$.

| | |
|---|---|
| **Parameters** | $\nu > 0$ (degrees of freedom; usually $\nu \in \{1, 2, \dots\}$) |
| **PDF** | $f(x) = \dfrac{1}{2^{\nu/2}\,\Gamma(\nu/2)}\,x^{\nu/2 - 1}e^{-x/2}\,\mathbb{1}_{(0,\infty)}(x)$ |
| **CDF** | $F(x) = \dfrac{\gamma(\nu/2, x/2)}{\Gamma(\nu/2)}$ (use tables) |
| **MGF** | $M(t) = (1 - 2t)^{-\nu/2},\ t < 1/2$ |
| **$E[X]$** | $\nu$ |
| **$E[X^2]$** | $\nu(\nu + 2)$ |
| **$\operatorname{Var}(X)$** | $2\nu$ |

## **Beta**

$X \sim \text{Beta}(\alpha, \beta)$: proportions and probabilities on $(0,1)$.

| | |
|---|---|
| **Parameters** | $\alpha > 0$, $\beta > 0$ |
| **PDF** | $f(x) = \dfrac{1}{B(\alpha, \beta)}\,x^{\alpha-1}(1 - x)^{\beta-1}\,\mathbb{1}_{(0,1)}(x)$ |
| **CDF** | $F(x) = I_x(\alpha, \beta) = \dfrac{1}{B(\alpha,\beta)}\displaystyle\int_0^x t^{\alpha-1}(1-t)^{\beta-1}dt$ (regularized incomplete beta; polynomial when $\alpha, \beta$ are integers) |
| **MGF** | exists for all $t$ but has no elementary closed form: $M(t) = 1 + \displaystyle\sum_{k=1}^{\infty}\left(\prod_{r=0}^{k-1}\frac{\alpha + r}{\alpha + \beta + r}\right)\frac{t^k}{k!}$ |
| **$E[X]$** | $\dfrac{\alpha}{\alpha + \beta}$ |
| **$E[X^2]$** | $\dfrac{\alpha(\alpha + 1)}{(\alpha + \beta)(\alpha + \beta + 1)}$ |
| **$\operatorname{Var}(X)$** | $\dfrac{\alpha\beta}{(\alpha + \beta)^2(\alpha + \beta + 1)}$ |

$\text{Beta}(1,1) = \text{U}(0,1)$. The $k$-th order statistic of $n$ i.i.d. $\text{U}(0,1)$ variables is $\text{Beta}(k,\ n - k + 1)$.

## **Normal**

$X \sim N(\mu, \sigma^2)$.

| | |
|---|---|
| **Parameters** | $\mu \in \mathbb{R}$, $\sigma^2 > 0$ |
| **PDF** | $f(x) = \dfrac{1}{\sigma\sqrt{2\pi}}\exp\!\left(-\dfrac{(x - \mu)^2}{2\sigma^2}\right)\mathbb{1}_{\mathbb{R}}(x)$ |
| **CDF** | $F(x) = \Phi\!\left(\dfrac{x - \mu}{\sigma}\right)$ (no closed form; use the $Z$ table) |
| **MGF** | $M(t) = \exp\!\left(\mu t + \dfrac{\sigma^2t^2}{2}\right),\ t \in \mathbb{R}$ |
| **$E[X]$** | $\mu$ |
| **$E[X^2]$** | $\sigma^2 + \mu^2$ |
| **$\operatorname{Var}(X)$** | $\sigma^2$ |

**Standardization:** $Z = \dfrac{X - \mu}{\sigma} \sim N(0, 1)$, with $M_Z(t) = e^{t^2/2}$, $\Phi(-z) = 1 - \Phi(z)$. Central moments: $E[(X-\mu)^3] = 0$, $E[(X-\mu)^4] = 3\sigma^4$.

## **Lognormal**

$X \sim \text{LN}(\mu, \sigma^2)$ when $\ln X \sim N(\mu, \sigma^2)$ ($\mu, \sigma^2$ are the parameters of $\ln X$, **not** of $X$).

| | |
|---|---|
| **Parameters** | $\mu \in \mathbb{R}$, $\sigma^2 > 0$ |
| **PDF** | $f(x) = \dfrac{1}{x\,\sigma\sqrt{2\pi}}\exp\!\left(-\dfrac{(\ln x - \mu)^2}{2\sigma^2}\right)\mathbb{1}_{(0,\infty)}(x)$ |
| **CDF** | $F(x) = \Phi\!\left(\dfrac{\ln x - \mu}{\sigma}\right),\ x > 0$ |
| **MGF** | **does not exist** ($E[e^{tX}] = \infty$ for every $t > 0$), although all moments are finite |
| **$E[X]$** | $e^{\mu + \sigma^2/2}$ |
| **$E[X^2]$** | $e^{2\mu + 2\sigma^2}$ |
| **$\operatorname{Var}(X)$** | $\left(e^{\sigma^2} - 1\right)e^{2\mu + \sigma^2}$ |

General moments: $E[X^k] = e^{k\mu + k^2\sigma^2/2}$ (the normal MGF of $\ln X$ evaluated at $t = k$).

## **Weibull**

$X \sim \text{Weibull}(k, \lambda)$: lifetimes and reliability.

| | |
|---|---|
| **Parameters** | $k > 0$ (shape), $\lambda > 0$ (scale) |
| **PDF** | $f(x) = \dfrac{k}{\lambda}\left(\dfrac{x}{\lambda}\right)^{k-1}e^{-(x/\lambda)^k}\,\mathbb{1}_{(0,\infty)}(x)$ |
| **CDF** | $F(x) = \left(1 - e^{-(x/\lambda)^k}\right)\mathbb{1}_{[0,\infty)}(x)$ |
| **MGF** | no closed form in general (it exists for $k \ge 1$); use $E[X^n] = \lambda^n\Gamma(1 + n/k)$ |
| **$E[X]$** | $\lambda\,\Gamma\!\left(1 + \tfrac{1}{k}\right)$ |
| **$E[X^2]$** | $\lambda^2\,\Gamma\!\left(1 + \tfrac{2}{k}\right)$ |
| **$\operatorname{Var}(X)$** | $\lambda^2\left[\Gamma\!\left(1 + \tfrac{2}{k}\right) - \Gamma^2\!\left(1 + \tfrac{1}{k}\right)\right]$ |

$k = 1$ gives $\text{Exp}$ with mean $\lambda$.

## **Student's t**

$T \sim t_\nu$, with $T = \dfrac{Z}{\sqrt{V/\nu}}$, $Z \sim N(0,1)$ independent of $V \sim \chi^2_\nu$.

| | |
|---|---|
| **Parameters** | $\nu > 0$ (degrees of freedom) |
| **PDF** | $f(x) = \dfrac{\Gamma\!\left(\frac{\nu + 1}{2}\right)}{\sqrt{\nu\pi}\,\Gamma\!\left(\frac{\nu}{2}\right)}\left(1 + \dfrac{x^2}{\nu}\right)^{-\frac{\nu + 1}{2}}\mathbb{1}_{\mathbb{R}}(x)$ |
| **CDF** | no closed form (use tables) |
| **MGF** | **does not exist** (only moments of order $< \nu$ are finite) |
| **$E[T]$** | $0$ for $\nu > 1$ (undefined for $\nu \le 1$) |
| **$E[T^2]$** | $\dfrac{\nu}{\nu - 2}$ for $\nu > 2$ |
| **$\operatorname{Var}(T)$** | $\dfrac{\nu}{\nu - 2}$ for $\nu > 2$ ($\infty$ for $1 < \nu \le 2$) |

As $\nu \to \infty$, $t_\nu \to N(0,1)$. $t_1$ is the standard Cauchy.

## **F (Fisher–Snedecor)**

$X \sim F_{d_1, d_2}$, with $X = \dfrac{U/d_1}{V/d_2}$, $U \sim \chi^2_{d_1}$ independent of $V \sim \chi^2_{d_2}$.

| | |
|---|---|
| **Parameters** | $d_1 > 0$, $d_2 > 0$ (numerator and denominator degrees of freedom) |
| **PDF** | $f(x) = \dfrac{\Gamma\!\left(\frac{d_1 + d_2}{2}\right)}{\Gamma\!\left(\frac{d_1}{2}\right)\Gamma\!\left(\frac{d_2}{2}\right)}\left(\dfrac{d_1}{d_2}\right)^{d_1/2}x^{d_1/2 - 1}\left(1 + \dfrac{d_1}{d_2}x\right)^{-\frac{d_1 + d_2}{2}}\mathbb{1}_{(0,\infty)}(x)$ |
| **CDF** | no closed form (use tables) |
| **MGF** | **does not exist** |
| **$E[X]$** | $\dfrac{d_2}{d_2 - 2}$ for $d_2 > 2$ |
| **$E[X^2]$** | $\dfrac{d_2^2\,(d_1 + 2)}{d_1(d_2 - 2)(d_2 - 4)}$ for $d_2 > 4$ |
| **$\operatorname{Var}(X)$** | $\dfrac{2d_2^2\,(d_1 + d_2 - 2)}{d_1(d_2 - 2)^2(d_2 - 4)}$ for $d_2 > 4$ |

Useful: $\dfrac{1}{X} \sim F_{d_2, d_1}$, so $F_{1-\alpha;\,d_1, d_2} = \dfrac{1}{F_{\alpha;\,d_2, d_1}}$ (lower critical values from the table); $T \sim t_\nu \Rightarrow T^2 \sim F_{1,\nu}$.

## **Pareto**

$X \sim \text{Pareto}(\alpha, x_m)$: heavy-tailed incomes, sizes.

| | |
|---|---|
| **Parameters** | $\alpha > 0$ (shape), $x_m > 0$ (scale, minimum value) |
| **PDF** | $f(x) = \dfrac{\alpha\,x_m^{\alpha}}{x^{\alpha + 1}}\,\mathbb{1}_{[x_m,\infty)}(x)$ |
| **CDF** | $F(x) = \left(1 - \left(\dfrac{x_m}{x}\right)^{\alpha}\right)\mathbb{1}_{[x_m,\infty)}(x)$ |
| **MGF** | **does not exist** for $t > 0$ |
| **$E[X]$** | $\dfrac{\alpha\,x_m}{\alpha - 1}$ for $\alpha > 1$ |
| **$E[X^2]$** | $\dfrac{\alpha\,x_m^2}{\alpha - 2}$ for $\alpha > 2$ |
| **$\operatorname{Var}(X)$** | $\dfrac{\alpha\,x_m^2}{(\alpha - 1)^2(\alpha - 2)}$ for $\alpha > 2$ |

## **Cauchy**

$X \sim \text{Cauchy}(x_0, \gamma)$: the standard counterexample.

| | |
|---|---|
| **Parameters** | $x_0 \in \mathbb{R}$ (location), $\gamma > 0$ (scale) |
| **PDF** | $f(x) = \dfrac{1}{\pi\gamma\left[1 + \left(\frac{x - x_0}{\gamma}\right)^2\right]}\,\mathbb{1}_{\mathbb{R}}(x)$ |
| **CDF** | $F(x) = \dfrac12 + \dfrac{1}{\pi}\arctan\!\left(\dfrac{x - x_0}{\gamma}\right)$ |
| **MGF** | **does not exist** (characteristic function: $e^{ix_0t - \gamma\lvert t\rvert}$) |
| **$E[X]$** | **does not exist** ($\int \lvert x\rvert f(x)\,dx = \infty$) |
| **$E[X^2]$** | $\infty$ |
| **$\operatorname{Var}(X)$** | does not exist |

The mean of $n$ i.i.d. Cauchy variables is again Cauchy with the same parameters: the law of large numbers and the CLT do **not** apply. The ratio of two independent $N(0,1)$ is standard Cauchy.

---

# **Summary tables**

## **Discrete**

| Distribution | Support | $E[X]$ | $\operatorname{Var}(X)$ | MGF $M(t)$ |
|---|---|---|---|---|
| $\text{U}\{1..N\}$ | $1, \dots, N$ | $\frac{N+1}{2}$ | $\frac{N^2-1}{12}$ | $\frac{e^t(e^{Nt}-1)}{N(e^t-1)}$ |
| $\text{Ber}(p)$ | $0, 1$ | $p$ | $pq$ | $q + pe^t$ |
| $\text{Bin}(n,p)$ | $0, \dots, n$ | $np$ | $npq$ | $(q + pe^t)^n$ |
| $\text{Geo}(p)$, trials | $1, 2, \dots$ | $\frac1p$ | $\frac{q}{p^2}$ | $\frac{pe^t}{1 - qe^t}$ |
| $\text{Geo}(p)$, failures | $0, 1, \dots$ | $\frac qp$ | $\frac{q}{p^2}$ | $\frac{p}{1 - qe^t}$ |
| $\text{NB}(r,p)$, trials | $r, r+1, \dots$ | $\frac rp$ | $\frac{rq}{p^2}$ | $\left(\frac{pe^t}{1 - qe^t}\right)^r$ |
| $\text{NB}(r,p)$, failures | $0, 1, \dots$ | $\frac{rq}{p}$ | $\frac{rq}{p^2}$ | $\left(\frac{p}{1 - qe^t}\right)^r$ |
| $\text{HG}(N,K,n)$ | see above | $\frac{nK}{N}$ | $n\frac KN\left(1-\frac KN\right)\frac{N-n}{N-1}$ | — |
| $\text{Poi}(\lambda)$ | $0, 1, \dots$ | $\lambda$ | $\lambda$ | $e^{\lambda(e^t - 1)}$ |

## **Continuous**

| Distribution | Support | $E[X]$ | $\operatorname{Var}(X)$ | MGF $M(t)$ |
|---|---|---|---|---|
| $\text{U}(a,b)$ | $(a, b)$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | $\frac{e^{tb} - e^{ta}}{t(b-a)}$ |
| $\text{Exp}(\lambda)$ (rate) | $(0, \infty)$ | $\frac1\lambda$ | $\frac{1}{\lambda^2}$ | $\frac{\lambda}{\lambda - t}$ |
| $\text{Gamma}(\alpha,\beta)$ (scale) | $(0, \infty)$ | $\alpha\beta$ | $\alpha\beta^2$ | $(1 - \beta t)^{-\alpha}$ |
| $\chi^2_\nu$ | $(0, \infty)$ | $\nu$ | $2\nu$ | $(1 - 2t)^{-\nu/2}$ |
| $\text{Beta}(\alpha,\beta)$ | $(0, 1)$ | $\frac{\alpha}{\alpha+\beta}$ | $\frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$ | no closed form |
| $N(\mu,\sigma^2)$ | $\mathbb{R}$ | $\mu$ | $\sigma^2$ | $e^{\mu t + \sigma^2t^2/2}$ |
| $\text{LN}(\mu,\sigma^2)$ | $(0, \infty)$ | $e^{\mu + \sigma^2/2}$ | $(e^{\sigma^2}-1)e^{2\mu+\sigma^2}$ | — |
| $\text{Weibull}(k,\lambda)$ | $(0, \infty)$ | $\lambda\Gamma(1+\frac1k)$ | $\lambda^2[\Gamma(1+\frac2k) - \Gamma^2(1+\frac1k)]$ | no closed form |
| $t_\nu$ | $\mathbb{R}$ | $0$ ($\nu>1$) | $\frac{\nu}{\nu-2}$ ($\nu>2$) | — |
| $F_{d_1,d_2}$ | $(0, \infty)$ | $\frac{d_2}{d_2-2}$ | $\frac{2d_2^2(d_1+d_2-2)}{d_1(d_2-2)^2(d_2-4)}$ | — |
| $\text{Pareto}(\alpha,x_m)$ | $[x_m, \infty)$ | $\frac{\alpha x_m}{\alpha-1}$ | $\frac{\alpha x_m^2}{(\alpha-1)^2(\alpha-2)}$ | — |
| $\text{Cauchy}(x_0,\gamma)$ | $\mathbb{R}$ | — | — | — |

"—" means it does not exist (or has no closed form, for the hypergeometric MGF).

---

# **Relations between distributions**

| Relation | Use |
|---|---|
| $X_1, \dots, X_n \overset{iid}{\sim} \text{Ber}(p) \Rightarrow \sum X_i \sim \text{Bin}(n, p)$ | binomial as a sum (MGF: $(q+pe^t)^n$) |
| $X_i \sim \text{Bin}(n_i, p)$ independent $\Rightarrow \sum X_i \sim \text{Bin}(\sum n_i, p)$ | same $p$ needed |
| $X_i \sim \text{Poi}(\lambda_i)$ independent $\Rightarrow \sum X_i \sim \text{Poi}(\sum \lambda_i)$ | MGFs multiply |
| $r$ i.i.d. geometric (trials) $\Rightarrow$ negative binomial (trials) with parameter $r$ | |
| $\text{Bin}(n,p) \approx \text{Poi}(np)$, $n$ large, $p$ small | rule of thumb: $n \ge 20$, $p \le 0.05$ |
| $\text{Bin}(n,p) \approx N(np, npq)$, with continuity correction | $np \ge 5$ and $nq \ge 5$ |
| $X_i \overset{iid}{\sim} \text{Exp}(\text{mean } \beta) \Rightarrow \sum_{i=1}^n X_i \sim \text{Gamma}(n, \beta)$ | Erlang |
| $X_i \sim \text{Gamma}(\alpha_i, \beta)$ independent $\Rightarrow \sum X_i \sim \text{Gamma}(\sum\alpha_i, \beta)$ | same scale needed |
| $Z \sim N(0,1) \Rightarrow Z^2 \sim \chi^2_1$; $\ Z_1, \dots, Z_\nu$ i.i.d. $\Rightarrow \sum Z_i^2 \sim \chi^2_\nu$ | |
| $X_i \sim N(\mu_i, \sigma_i^2)$ independent $\Rightarrow \sum a_iX_i \sim N\left(\sum a_i\mu_i,\ \sum a_i^2\sigma_i^2\right)$ | linear combinations stay normal |
| Normal sample: $\bar X \sim N(\mu, \sigma^2/n)$, $\ \dfrac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}$, independent | basis of Unit 3 |
| $\dfrac{\bar X - \mu}{S/\sqrt n} \sim t_{n-1}$ | inference on $\mu$ with $\sigma$ unknown |
| $\dfrac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2} \sim F_{n_1-1,\,n_2-1}$ | comparing two variances |
| $X \sim \text{U}(0,1) \Rightarrow -\ln X \sim \text{Exp}(1)$ | transformation method |
| $X \sim \text{Gamma}(\alpha, \theta)$, $Y \sim \text{Gamma}(\beta, \theta)$ independent $\Rightarrow \frac{X}{X+Y} \sim \text{Beta}(\alpha, \beta)$ | |
| Central Limit Theorem: $\dfrac{\bar X - \mu}{\sigma/\sqrt n} \xrightarrow{d} N(0,1)$ if $\sigma^2 < \infty$ | fails for Cauchy |

**MGF uniqueness theorem:** if $M_X(t) = M_Y(t)$ on an interval around 0, then $X$ and $Y$ have the same distribution. This is how most of the relations above are proved: compute the MGF of the sum (product of MGFs for independent variables) and recognize the result in this formulary.