
---

# **Statistics I — Extraordinary Exam Level Exercises**
*Units 2–6, aligned with the Statistics I compendium. Worked solutions are in the separate solutions file.*

> Hand exercises can be solved with the critical values listed in the **table at the end of this file** (they are exactly the ones needed). Exercises marked **[R]** are for the computer; they use R, but Excel or Python work too. Unless stated otherwise, use $\alpha = 0.05$.

---

# **Unit 2 — Functions of Random Variables**

---

### **Exercise 2.1 — CDF method**

**a)** $U \sim U(0,1)$. Find the distribution of $Y = -2\ln U$. Which known distribution is it?

For $y\gt 0$

$F_Y = \mathbf{P}(Y\leq y)=\mathbf{P}(-2\ln{(U)}\leq y)=\mathbf{P}(\ln{(U)}\gt -\frac{y}{2})=\mathbf{P}(U\gt e^{-y/2})=1-e^{-y/2}$

$f_{Y}(y)=\frac{1}{2}e^{-y/2}$, which is a Gamma(2,2)

**b)** $X$ has pdf $f(x) = 2x$, $0 < x < 1$. Find the pdf of $Y = 1/X$ and check that it integrates to 1.

The support of $Y = 1/X$ is $y > 1$. For $y > 1$:

$$
F_Y(y) = P\left(\tfrac{1}{X} \le y\right) = P\left(X \ge \tfrac{1}{y}\right) = \int_{1/y}^1 2x\,dx = 1 - \frac{1}{y^2},\qquad f_Y(y) = \frac{2}{y^3},\; y > 1.
$$

Check: $\int_1^\infty 2y^{-3}\,dy = \left[-y^{-2}\right]_1^\infty = 1$ ✓.

**c)** $Z \sim N(0,1)$. Show that $Y = Z^2$ has a chi-square distribution with 1 degree of freedom.

$F_Y(y) = \Phi(\sqrt y) - \Phi(-\sqrt y)$ and differentiating,

$$
f_Y(y) = \frac{2\phi(\sqrt y)}{2\sqrt y} = \frac{1}{\sqrt{2\pi}}y^{-1/2}e^{-y/2},\quad y > 0,
$$

which is the $\chi^2_1$ density ($\Gamma(\frac{1}{2}) = \sqrt\pi$, so $\frac{1}{2^{1/2}\Gamma(1/2)} = \frac{1}{\sqrt{2\pi}}$).

**d)** $X_1, X_2 \stackrel{iid}{\sim} U(0,1)$. Find the CDF and pdf of $Y = X_1 + X_2$.

$F_Y(y)$ is the area of the part of the unit square under the line $x_1 + x_2 = y$:

- $0 \le y \le 1$: a triangle with legs $y$: $F_Y(y) = \frac{y^2}{2}$, $f_Y(y) = y$.
- $1 < y \le 2$: the square minus the upper triangle with legs $2 - y$: $F_Y(y) = 1 - \frac{(2 - y)^2}{2}$, $f_Y(y) = 2 - y$.

$F_Y = 0$ for $y < 0$ and $1$ for $y > 2$.

**e)** $X_1, X_2 \stackrel{iid}{\sim} \text{Exp}(1)$. Find the pdf of $Y = X_1/X_2$.

For $y > 0$:

$$
F_Y(y) = P(X_1 \le yX_2) = \int_0^\infty e^{-x_2}\left(1 - e^{-yx_2}\right)dx_2 = 1 - \frac{1}{1 + y} = \frac{y}{1 + y},
$$

$$
f_Y(y) = \frac{1}{(1 + y)^2},\quad y > 0.
$$

(This is an $F(2,2)$ distribution: $X_i \sim \text{Exp}(1)$ means $2X_i \sim \chi^2_2$.)

---

### **Exercise 2.2 — Transformation method**

**a)** $X \sim \text{Exp}$ with rate $\lambda$ ($f(x) = \lambda e^{-\lambda x}$). Find the pdf of $Y = \sqrt{X}$.

$y = \sqrt x$ is increasing on $x > 0$, inverse $x = y^2$, $\frac{dx}{dy} = 2y$:

$$
f_Y(y) = \lambda e^{-\lambda y^2}\cdot 2y = 2\lambda y\,e^{-\lambda y^2},\quad y > 0
$$

(a Rayleigh distribution).

**b)** $X \sim U(-1, 2)$. Find the pdf of $Y = X^2$. (Careful: the transformation is not monotone, and the number of preimages changes with $y$.)

$f_X(x) = \frac{1}{3}$ on $(-1, 2)$, so $Y = X^2 \in [0, 4)$. The inverses are $x = \pm\sqrt y$, with $\left|\frac{dx}{dy}\right| = \frac{1}{2\sqrt y}$.

- $0 < y < 1$: both $\sqrt y$ and $-\sqrt y$ are in $(-1, 2)$:
$$
f_Y(y) = 2\cdot\frac{1}{3}\cdot\frac{1}{2\sqrt y} = \frac{1}{3\sqrt y}.
$$
- $1 \le y < 4$: only $\sqrt y$ is in $(-1, 2)$:
$$
f_Y(y) = \frac{1}{3}\cdot\frac{1}{2\sqrt y} = \frac{1}{6\sqrt y}.
$$

Check: $\int_0^1 \frac{dy}{3\sqrt y} + \int_1^4 \frac{dy}{6\sqrt y} = \frac{2}{3} + \frac{1}{3}(2 - 1) = 1$ ✓.

**c)** $X_1, X_2 \stackrel{iid}{\sim} \text{Exp}(1)$. Find the joint pdf of $U = X_1 + X_2$ and $V = X_1/(X_1 + X_2)$, and deduce the marginal distributions. Are $U$ and $V$ independent?

Inverse: $x_1 = uv$, $x_2 = u(1 - v)$, $|J| = u$ (Example 2.7 of the notes). The support $x_1 > 0$, $x_2 > 0$ becomes $u > 0$, $0 < v < 1$:

$$
f_{U,V}(u, v) = e^{-u}\,u = \underbrace{u e^{-u}}_{u > 0}\cdot\underbrace{1}_{0 < v < 1}.
$$

$U \sim \text{Gamma}(2, 1)$, $V \sim U(0, 1)$, and since the joint pdf factors over a rectangular support, they are **independent**.

**d)** $X_1, X_2 \stackrel{iid}{\sim} U(0,1)$. Use an auxiliary variable to find the pdf of $Z = X_1X_2$.

Auxiliary $W = X_2$. Inverse: $x_1 = z/w$, $x_2 = w$;

$$
J = \det\begin{pmatrix} 1/w & -z/w^2 \\ 0 & 1 \end{pmatrix} = \frac{1}{w}.
$$

Support: $0 < z/w < 1$ and $0 < w < 1$, i.e. $0 < z < w < 1$. Then $f_{Z,W}(z, w) = \frac{1}{w}$ there, and

$$
f_Z(z) = \int_z^1 \frac{dw}{w} = -\ln z,\quad 0 < z < 1.
$$

**e)** $X \sim N(\mu, \sigma^2)$. Find the pdf of $Y = e^X$ (the lognormal distribution).

$y = e^x$ is increasing, $x = \ln y$, $\frac{dx}{dy} = \frac{1}{y}$:

$$
f_Y(y) = \frac{1}{y\,\sigma\sqrt{2\pi}}\exp\left\{-\frac{(\ln y - \mu)^2}{2\sigma^2}\right\},\quad y > 0.
$$

---

### **Exercise 2.3 — Moment-generating functions**

**a)** Identify the distribution (with its parameters, mean and variance) that has each mgf:

1. $M(t) = (0.3 + 0.7e^t)^{10}$
2. $M(t) = e^{3(e^t - 1)}$
3. $M(t) = e^{2t + 8t^2}$
4. $M(t) = (1 - 3t)^{-4}$

| mgf | Distribution | Mean | Variance |
|---|---|---|---|
| $(0.3 + 0.7e^t)^{10}$ | $\text{Bin}(10, 0.7)$ | 7 | 2.1 |
| $e^{3(e^t - 1)}$ | $\text{Poisson}(3)$ | 3 | 3 |
| $e^{2t + 8t^2}$ | $N(2, 16)$ (since $\frac{\sigma^2}{2} = 8$) | 2 | 16 |
| $(1 - 3t)^{-4}$ | $\text{Gamma}(4, 3)$ | 12 | 36 |

**b)** $X_1, \dots, X_n \stackrel{iid}{\sim} \text{Poisson}(\lambda)$. Find the distribution of $\sum X_i$.

$M_{\sum X_i}(t) = \left[e^{\lambda(e^t - 1)}\right]^n = e^{n\lambda(e^t - 1)}$: $\sum X_i \sim \text{Poisson}(n\lambda)$.

**c)** $X_1, \dots, X_n \stackrel{iid}{\sim} \text{Exp}$ with mean $\theta$. Find the distribution of $\sum X_i$ and show that $\dfrac{2}{\theta}\sum X_i \sim \chi^2_{2n}$.

$M_{\sum X_i}(t) = (1 - \theta t)^{-n}$: $\sum X_i \sim \text{Gamma}(n, \theta)$. For $W = \frac{2}{\theta}\sum X_i$:

$$
M_W(t) = M_{\sum X_i}\left(\tfrac{2t}{\theta}\right) = (1 - 2t)^{-n} = (1 - 2t)^{-2n/2},
$$

the mgf of $\chi^2_{2n}$. ∎

**d)** $X \sim N(1, 4)$ and $Y \sim N(-2, 9)$ are independent. Find the distribution of $W = 3X - 2Y + 1$ and compute $P(W > 20)$.

By the mgf of a linear combination of independent normals:

$$
E[W] = 3(1) - 2(-2) + 1 = 8,\qquad \operatorname{Var}(W) = 9(4) + 4(9) = 72.
$$

$W \sim N(8, 72)$, and

$$
P(W > 20) = P\left(Z > \frac{12}{\sqrt{72}}\right) = P(Z > 1.41) = 1 - 0.9207 = 0.0793\quad(0.0786).
$$

**e)** $X_1, \dots, X_r$ are iid geometric (number of trials until the first success, probability $p$). Find the distribution of their sum.

$M_{X_i}(t) = \dfrac{pe^t}{1 - qe^t}$, so $M_{\sum X_i}(t) = \left(\dfrac{pe^t}{1 - qe^t}\right)^r$: negative binomial (number of trials until the $r$-th success).

**f)** Use the mgf of $\chi^2_\nu$ to find its mean and variance.

$M(t) = (1 - 2t)^{-\nu/2}$.

$$
M'(t) = \nu(1 - 2t)^{-\nu/2 - 1},\qquad M''(t) = \nu(\nu + 2)(1 - 2t)^{-\nu/2 - 2}.
$$

$E[X] = M'(0) = \nu$, $E[X^2] = \nu^2 + 2\nu$, $\operatorname{Var}(X) = 2\nu$.

---

### **Exercise 2.4 — Order statistics**

**a)** $X_1, \dots, X_5 \stackrel{iid}{\sim} U(0,1)$. Find the pdfs of the minimum, the maximum and the median, and their expected values. Compute $P(Y_{(5)} > 0.9)$.

| Statistic | pdf | Distribution | Mean |
|---|---|---|---|
| $Y_{(1)}$ | $5(1 - y)^4$ | $\text{Beta}(1, 5)$ | $\frac{1}{6}$ |
| $Y_{(3)}$ (median) | $\frac{5!}{2!\,2!}y^2(1 - y)^2 = 30y^2(1 - y)^2$ | $\text{Beta}(3, 3)$ | $\frac{1}{2}$ |
| $Y_{(5)}$ | $5y^4$ | $\text{Beta}(5, 1)$ | $\frac{5}{6}$ |

$$
P(Y_{(5)} > 0.9) = 1 - 0.9^5 = 0.40951.
$$

**b)** A device has 4 independent components whose lifetimes are exponential with mean 1000 hours.
1. If the components are in **series**, find the distribution of the device's lifetime and the probability that it lasts more than 200 hours.

Series: lifetime $Y_{(1)}$. Each component has rate $\frac{1}{1000}$, so $Y_{(1)} \sim \text{Exp}$ with rate $\frac{4}{1000}$, i.e. **mean 250 hours**.

$$
P(Y_{(1)} > 200) = e^{-200/250} = e^{-0.8} = 0.4493.
$$

2. If they are in **parallel**, find the probability that the device fails before 1000 hours.

Parallel: lifetime $Y_{(4)}$.

$$
P(Y_{(4)} \le 1000) = \left(1 - e^{-1}\right)^4 = 0.6321^4 = 0.1597.
$$

**c)** For a sample of size $n$ from $U(0,1)$, find the pdf of the range $R = Y_{(n)} - Y_{(1)}$. For $n = 3$, compute $P(R < 0.5)$.

Joint pdf of the minimum and maximum: $f(y_1, y_n) = n(n-1)(y_n - y_1)^{n-2}$, $0 < y_1 < y_n < 1$.

Take $R = Y_{(n)} - Y_{(1)}$, $V = Y_{(1)}$: $y_1 = v$, $y_n = r + v$, $|J| = 1$; support $0 < v < 1 - r$, $0 < r < 1$.

$$
f_R(r) = \int_0^{1 - r} n(n-1)r^{n-2}\,dv = n(n-1)r^{n-2}(1 - r),\quad 0 < r < 1
$$

($R \sim \text{Beta}(n - 1, 2)$). For $n = 3$:

$$
P(R < 0.5) = \int_0^{0.5} 6r(1 - r)\,dr = \left[3r^2 - 2r^3\right]_0^{0.5} = 0.75 - 0.25 = 0.5.
$$

**d)** $X_1, \dots, X_n \stackrel{iid}{\sim} U(0, \theta)$. Find $E[Y_{(n)}]$ and $\operatorname{Var}(Y_{(n)})$.

$f_{Y_{(n)}}(y) = \dfrac{ny^{n-1}}{\theta^n}$, $0 < y < \theta$.

$$
E[Y_{(n)}] = \int_0^\theta \frac{ny^n}{\theta^n}dy = \frac{n\theta}{n + 1},\qquad E[Y_{(n)}^2] = \frac{n\theta^2}{n + 2},
$$

$$
\operatorname{Var}(Y_{(n)}) = \frac{n\theta^2}{n + 2} - \frac{n^2\theta^2}{(n + 1)^2} = \frac{n\theta^2}{(n + 1)^2(n + 2)}.
$$

---

### **Exercise 2.5 — $t$, $\chi^2$ and $F$**

**a)** $Z_1, Z_2, Z_3, Z_4 \stackrel{iid}{\sim} N(0,1)$. Give the distribution (with degrees of freedom) of:

1. $Z_1^2 + Z_2^2 + Z_3^2 + Z_4^2$

$\chi^2_4$ (sum of 4 squared standard normals).

2. $\dfrac{Z_1}{\sqrt{(Z_2^2 + Z_3^2 + Z_4^2)/3}}$

$t_3$: numerator $N(0,1)$, denominator $\sqrt{\chi^2_3/3}$, independent.

3. $\dfrac{Z_1^2 + Z_2^2}{Z_3^2 + Z_4^2}$

$F(2, 2)$: $\dfrac{(Z_1^2 + Z_2^2)/2}{(Z_3^2 + Z_4^2)/2}$.

4. $\dfrac{3Z_1^2}{Z_2^2 + Z_3^2 + Z_4^2}$

$F(1, 3)$: $\dfrac{Z_1^2/1}{(Z_2^2 + Z_3^2 + Z_4^2)/3}$ (it is also the square of the $t_3$ variable in 2).

**b)** Prove that if $T \sim t_\nu$ then $T^2 \sim F(1, \nu)$.

$T = \dfrac{Z}{\sqrt{V/\nu}}$ with $Z \sim N(0,1)$ and $V \sim \chi^2_\nu$ independent, so

$$
T^2 = \frac{Z^2/1}{V/\nu},
$$

where $Z^2 \sim \chi^2_1$ is independent of $V$: by definition $T^2 \sim F(1, \nu)$. ∎

**c)** Prove that if $F \sim F(\nu_1, \nu_2)$ then $1/F \sim F(\nu_2, \nu_1)$, and use it to find the value $c$ with $P\big(F(5, 10) < c\big) = 0.05$.

$F = \dfrac{U/\nu_1}{V/\nu_2}$ implies $\dfrac{1}{F} = \dfrac{V/\nu_2}{U/\nu_1} \sim F(\nu_2, \nu_1)$. ∎

$$
0.05 = P\big(F(5,10) < c\big) = P\left(\frac{1}{F(5,10)} > \frac{1}{c}\right) = P\left(F(10,5) > \frac{1}{c}\right)
\Rightarrow \frac{1}{c} = F_{0.05}(10, 5) = 4.74,
$$

so $c = 0.211$.

**d)** Using the table: find $\chi^2_{0.05,10}$, $t_{0.025,15}$, and $P(\chi^2_{12} > 21.026)$.

$\chi^2_{0.05,10} = 18.307$; $t_{0.025,15} = 2.131$; $P(\chi^2_{12} > 21.026) = 0.05$.

**e)** Derive the pdf of $T = Z/\sqrt{V/\nu}$ ($Z \sim N(0,1)$ and $V \sim \chi^2_\nu$ independent) using the transformation method with auxiliary variable $W = V$.

Joint pdf of $(Z, V)$:

$$
f(z, v) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}\cdot\frac{v^{\nu/2 - 1}e^{-v/2}}{2^{\nu/2}\Gamma(\nu/2)},\quad v > 0.
$$

Inverse of $T = Z/\sqrt{V/\nu}$, $W = V$: $z = t\sqrt{w/\nu}$, $v = w$, $|J| = \sqrt{w/\nu}$. Then

$$
f_T(t) = \frac{1}{\sqrt{2\pi\nu}\,2^{\nu/2}\Gamma(\nu/2)}\int_0^\infty w^{\frac{\nu+1}{2} - 1}\exp\left\{-\frac{w}{2}\left(1 + \frac{t^2}{\nu}\right)\right\}dw.
$$

The integral is a gamma integral with $\alpha = \frac{\nu+1}{2}$ and scale $\beta = \dfrac{2}{1 + t^2/\nu}$:

$$
\int_0^\infty (\cdots)\,dw = \Gamma\left(\tfrac{\nu+1}{2}\right)\left(\frac{2}{1 + t^2/\nu}\right)^{(\nu+1)/2}.
$$

Since $\dfrac{2^{(\nu+1)/2}}{\sqrt 2\,2^{\nu/2}} = 1$:

$$
f_T(t) = \frac{\Gamma\left(\frac{\nu+1}{2}\right)}{\sqrt{\nu\pi}\,\Gamma\left(\frac{\nu}{2}\right)}\left(1 + \frac{t^2}{\nu}\right)^{-(\nu+1)/2},\quad -\infty < t < \infty.\ ∎
$$

---

### **Exercise 2.6 [R] — Checking derivations by simulation**

**a)** Simulate 100 000 values of $Y = -2\ln U$ and compare their histogram with the $\chi^2_2$ density.

**b)** Simulate 10 000 maxima of samples of size 5 from $U(0,1)$; compare the empirical mean and $P(Y_{(5)} > 0.9)$ with the exact values of 2.4(a).

**c)** Simulate $T = Z/\sqrt{V/3}$ and check that its empirical 0.975 quantile is close to `qt(0.975, 3)`.

---

# **Unit 3 — Sampling Distributions**

---

### **Exercise 3.1**
A random sample of size 25 is taken from $N(50, 100)$. Find $P(48 < \bar X < 53)$.

$\bar X \sim N\left(50, \frac{100}{25}\right) = N(50, 4)$, so $\sigma_{\bar X} = 2$:

$$
P(48 < \bar X < 53) = P(-1 < Z < 1.5) = 0.9332 - 0.1587 = 0.7745.
$$


### **Exercise 3.2**
How large must a sample from a population with $\sigma = 10$ be so that $P(\lvert\bar X - \mu\rvert < 2) \ge 0.95$ (assume normality or a large $n$)?

$$
P\left(\lvert Z\rvert < \frac{2}{10/\sqrt n}\right) \ge 0.95 \iff \frac{2\sqrt n}{10} \ge 1.96 \iff n \ge (9.8)^2 = 96.04.
$$

$n = 97$.

### **Exercise 3.3 — Central limit theorem**

**a)** The lifetime of a bulb has mean 800 hours and standard deviation 40 hours (distribution unknown). Find the probability that the mean lifetime of 64 bulbs is less than 790 hours.

By the CLT, $\bar X \approx N\left(800, \frac{40^2}{64}\right)$, $\sigma_{\bar X} = 5$:

$$
P(\bar X < 790) = P(Z < -2) = 0.0228.
$$

**b)** An elevator holds at most 2600 kg. Passengers' weights have mean 70 kg and standard deviation 12 kg. If 36 people get in, what is the probability that the limit is exceeded?

The limit is exceeded if $\sum X_i > 2600$, i.e. $\bar X > 72.22$. $\sigma_{\bar X} = 12/6 = 2$:

$$
P(\bar X > 72.22) = P\left(Z > \frac{72.22 - 70}{2}\right) = P(Z > 1.11) = 1 - 0.8665 = 0.1335\quad(0.1333).
$$

(Equivalently, $\sum X_i \approx N(2520, 72^2)$ and $z = \frac{80}{72}$.)

**c)** Why is the CLT needed in (a) and (b), but not in Exercise 3.1?

In 3.1 the population is normal, so $\bar X$ is exactly normal for any $n$. In 3.3 the population distribution is unknown; only the CLT (large $n$) guarantees that $\bar X$ is approximately normal.


---

### **Exercise 3.4 — Normal approximation to the binomial**
$X \sim \text{Bin}(100, 0.3)$. Approximate $P(X \ge 35)$ with continuity correction. (The exact value is 0.1629.)

$np = 30$, $np(1-p) = 21$, both $\ge 5$.

$$
P(X \ge 35) \approx P\left(Z \ge \frac{34.5 - 30}{\sqrt{21}}\right) = P(Z \ge 0.98) = 1 - 0.8365 = 0.1635
$$

(exact binomial: 0.1629; very close).

---

### **Exercise 3.5**
40% of the voters in a city support a proposal. In a random sample of 400 voters, what is the probability that more than 45% support it?

$\hat p \approx N\left(0.4, \frac{0.4(0.6)}{400}\right)$, standard error $\sqrt{0.0006} = 0.0245$:

$$
P(\hat p > 0.45) = P\left(Z > \frac{0.05}{0.0245}\right) = P(Z > 2.04) = 1 - 0.9793 = 0.0207.
$$

---

### **Exercise 3.6 — Sample variance**
A sample of size 16 is drawn from $N(\mu, 9)$.

**a)** Find $E[S^2]$ and $\operatorname{Var}(S^2)$.

$E[S^2] = 9$; $\operatorname{Var}(S^2) = \dfrac{2\sigma^4}{n - 1} = \dfrac{2(81)}{15} = 10.8$.

**b)** Find $c$ such that $P(S^2 > c) = 0.05$.

$P(S^2 > c) = P\left(\chi^2_{15} > \frac{15c}{9}\right) = 0.05 \Rightarrow \frac{15c}{9} = 24.996 \Rightarrow c = 15.0$.

**c)** Find $P(S^2 < 4.356)$.

$P(S^2 < 4.356) = P\left(\chi^2_{15} < \frac{15(4.356)}{9}\right) = P(\chi^2_{15} < 7.26) = 0.05$ (since $\chi^2_{0.95,15} = 7.261$).

---

### **Exercise 3.7 — Student's $t$**
A sample of 9 observations from a normal population with $\mu = 20$ has $s = 3$. Using the $t$ distribution, between which two table values does $P(\bar X > 22)$ lie? Why can't the normal distribution be used here?

$T = \dfrac{\bar X - 20}{S/\sqrt 9} \sim t_8$. With $s = 3$, $\bar x = 22$ corresponds to $t = \frac{2}{3/3} = 2$.

$t_{0.05,8} = 1.860 < 2 < 2.306 = t_{0.025,8}$, so $0.025 < P(T > 2) < 0.05$ (exact 0.0403).

$\sigma$ is unknown and estimated by $s$ from a small sample ($n = 9$): the standardized mean follows $t_8$, which has heavier tails than $N(0,1)$; using $Z$ would underestimate the probability.

---

### **Exercise 3.8 — Two samples**
Independent samples of sizes $n_1 = 10$ and $n_2 = 8$ come from normal populations with the same variance. Find $P\left(S_1^2/S_2^2 > 3.68\right)$.

With $\sigma_1^2 = \sigma_2^2$, $\dfrac{S_1^2}{S_2^2} \sim F(9, 7)$, and $F_{0.05}(9, 7) = 3.68$:

$$
P\left(\frac{S_1^2}{S_2^2} > 3.68\right) = 0.05.
$$

---

### **Exercise 3.9 — Proofs**

**a)** Show that for any population with mean $\mu$ and variance $\sigma^2$, $E[\bar X] = \mu$, $\operatorname{Var}(\bar X) = \sigma^2/n$ and $E[S^2] = \sigma^2$.

Linearity and independence:

$$
E[\bar X] = \frac{1}{n}\sum E[X_i] = \mu,\qquad \operatorname{Var}(\bar X) = \frac{1}{n^2}\sum\operatorname{Var}(X_i) = \frac{\sigma^2}{n}.
$$

For $S^2$: $\sum(X_i - \bar X)^2 = \sum X_i^2 - n\bar X^2$, and $E[X_i^2] = \sigma^2 + \mu^2$, $E[\bar X^2] = \frac{\sigma^2}{n} + \mu^2$:

$$
E\left[\sum(X_i - \bar X)^2\right] = n(\sigma^2 + \mu^2) - (\sigma^2 + n\mu^2) = (n - 1)\sigma^2,
$$

so $E[S^2] = \sigma^2$. ∎

**b)** Assuming Theorem 3.4, show that $T = \dfrac{\bar X - \mu}{S/\sqrt n} \sim t_{n-1}$.

$Z = \frac{\bar X - \mu}{\sigma/\sqrt n} \sim N(0,1)$ and $V = \frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}$ are independent (because $\bar X$ and $S^2$ are). Then

$$
\frac{Z}{\sqrt{V/(n-1)}} = \frac{(\bar X - \mu)/(\sigma/\sqrt n)}{S/\sigma} = \frac{\bar X - \mu}{S/\sqrt n} \sim t_{n-1}.\ ∎
$$

### **Exercise 3.10 [R] — Simulation**

**a)** For an exponential population with mean 1, simulate 10 000 sample means for $n = 1, 5, 30$ and compare their histograms with the normal approximation given by the CLT.

**b)** In Exercise 3.3(b), suppose the weights follow a gamma distribution with mean 70 and standard deviation 12. Estimate by simulation the probability that 36 people exceed 2600 kg and compare with the CLT answer.

---

# **Unit 4 — Sampling**

> Use the bound $B = 2\sqrt{\hat V}$ unless a confidence level is given.

---

### **Exercise 4.1 — Simple random sampling**

**a)** In a residential area with $N = 1000$ households, an SRS of $n = 50$ households gives an average of $\bar y = 12.5$ hours of TV per week, with $s^2 = 16$. Estimate the mean and the total number of hours, with bounds on the error of estimation.

$$
\hat V(\bar y) = \left(1 - \frac{50}{1000}\right)\frac{16}{50} = 0.95(0.32) = 0.304,\qquad B = 2\sqrt{0.304} = 1.10.
$$

Mean: $12.5 \pm 1.10$ hours. Total: $\hat\tau = 1000(12.5) = 12\,500$ hours, with $B = 1000(1.10) = 1103$ hours.

**b)** In an SRS of 100 students from a school of 2000, 37 use public transport. Estimate the proportion and place a bound on the error.

$\hat p = 0.37$;

$$
\hat V(\hat p) = \left(1 - \frac{100}{2000}\right)\frac{0.37(0.63)}{99} = 0.002237,\qquad B = 2\sqrt{0.002237} = 0.095.
$$

$0.37 \pm 0.095$

---

### **Exercise 4.2 — Sample size**

**a)** We want to estimate the mean of a variable in a population of $N = 1500$ with a bound $B = 1$. From experience, the values range from about 20 to 60. How large must the SRS be?

$\sigma \approx \frac{60 - 20}{4} = 10$, $D = \frac{B^2}{4} = 0.25$:

$$
n = \frac{1500(100)}{1499(0.25) + 100} = \frac{150\,000}{474.75} = 315.96 \Rightarrow n = 316.
$$

**b)** A survey will estimate the proportion of $N = 2000$ employees who agree with a new policy, with a bound $B = 0.05$. Nothing is known about $p$. Find $n$.

$p = 0.5$ (conservative), $D = \frac{0.05^2}{4} = 0.000625$:

$$
n = \frac{2000(0.25)}{1999(0.000625) + 0.25} = \frac{500}{1.4994} = 333.5 \Rightarrow n = 334.
$$

**c)** Repeat (b) with 95% confidence ($z = 1.96$) first for an infinite population, then applying the finite population correction.

$n_0 = \dfrac{1.96^2(0.25)}{0.05^2} = 384.16 \Rightarrow 385$ for an infinite population. With the correction: $n = \dfrac{384.16}{1 + 384.16/2000} = 322.3 \Rightarrow 323$. (Slightly smaller than in (b) because $z = 1.96 < 2$.)

---

### **Exercise 4.3 — Stratified sampling**

**a)** A company has three regions with $N_1 = 400$, $N_2 = 300$, $N_3 = 300$ stores. A stratified sample with $n_1 = 20$, $n_2 = 15$, $n_3 = 15$ gives weekly sales (thousands of pesos):

| Stratum | $\bar y_h$ | $s_h$ |
|---|---|---|
| 1 | 12.5 | 4.2 |
| 2 | 20.1 | 7.9 |
| 3 | 16.3 | 5.6 |

Estimate the mean weekly sales per store and the total for the company, with bounds.

$N = 1000$, $W_h = 0.4, 0.3, 0.3$.

$$
\bar y_{st} = 0.4(12.5) + 0.3(20.1) + 0.3(16.3) = 5.00 + 6.03 + 4.89 = 15.92.
$$

| Stratum | $W_h^2$ | $1 - n_h/N_h$ | $s_h^2/n_h$ | Term |
|---|---|---|---|---|
| 1 | 0.16 | 0.95 | $17.64/20 = 0.882$ | 0.1341 |
| 2 | 0.09 | 0.95 | $62.41/15 = 4.161$ | 0.3557 |
| 3 | 0.09 | 0.95 | $31.36/15 = 2.091$ | 0.1788 |

$\hat V(\bar y_{st}) = 0.6686$, $B = 2\sqrt{0.6686} = 1.64$.

Mean sales per store: $15.92 \pm 1.64$ thousand pesos. Total: $\hat\tau = 1000(15.92) = 15\,920$ thousand pesos, with $B = 1000(1.64) = 1635$ thousand pesos.

**b)** For a future survey, the standard deviations are expected to be $\sigma_1 = 5$, $\sigma_2 = 15$, $\sigma_3 = 10$. Allocate a sample of $n = 100$ with proportional allocation and with Neyman allocation.

Proportional: $n_h = 100(0.4, 0.3, 0.3) = 40, 30, 30$.

Neyman: $N_h\sigma_h = 2000, 4500, 3000$ (sum 9500):

$$
n_h = 100\left(\tfrac{2000}{9500}, \tfrac{4500}{9500}, \tfrac{3000}{9500}\right) = 21.1, 47.4, 31.6 \Rightarrow 21, 47, 32.
$$

Neyman takes many more units from stratum 2, the most variable.

**c)** Find the total sample size needed to estimate the mean with $B = 1$ using proportional allocation and using Neyman allocation, and allocate the Neyman sample.

$D = \frac{1}{4}$, $N^2D = 250\,000$, $\sum N_h\sigma_h^2 = 400(25) + 300(225) + 300(100) = 107\,500$.

*Proportional:* $\sum N_h^2\sigma_h^2/w_h = N\sum N_h\sigma_h^2 = 1000(107\,500)$:

$$
n = \frac{107\,500\,000}{250\,000 + 107\,500} = 300.7 \Rightarrow 301.
$$

*Neyman:* $\left(\sum N_h\sigma_h\right)^2 = 9500^2 = 90\,250\,000$:

$$
n = \frac{90\,250\,000}{357\,500} = 252.4 \Rightarrow 253,
$$

allocated as $253(0.2105, 0.4737, 0.3158) = 53, 120, 80$.

Neyman allocation needs about 48 fewer stores for the same precision.

---

### **Exercise 4.4 — Cluster sampling**
A city has $N = 50$ blocks. An SRS of $n = 5$ blocks is taken and every household in them is interviewed about weekly spending on food (hundreds of pesos):

| Block | Households $m_i$ | Total spending $y_i$ |
|---|---|---|
| 1 | 8 | 96 |
| 2 | 12 | 121 |
| 3 | 4 | 42 |
| 4 | 6 | 84 |
| 5 | 10 | 107 |

**a)** Estimate the mean spending per household with a bound (the total number of households in the city is unknown).

$\sum y_i = 450$, $\sum m_i = 40$, $\bar m = 8$:

$$
\bar y = \frac{450}{40} = 11.25\ \text{(hundreds of pesos per household)}.
$$

Residuals $y_i - 11.25m_i$: $6,\; -14,\; -3,\; 16.5,\; -5.5$; sum of squares $543.5$:

$$
s_r^2 = \frac{543.5}{4} = 135.875,\qquad
\hat V(\bar y) = \left(1 - \frac{5}{50}\right)\frac{135.875}{5(8^2)} = 0.3821,\qquad B = 2\sqrt{0.3821} = 1.24.
$$

$11.25 \pm 1.24$ hundred pesos per household ($\bar M$ estimated by $\bar m = 8$).

**b)** It is then learned that the city has $M = 400$ households. Estimate the total spending with a bound.

$\hat\tau = M\bar y = 400(11.25) = 4500$; with $\bar M = 400/50 = 8$ (same value), $B = 400(1.236) = 495$. Total: $4500 \pm 495$ hundred pesos.

**c)** Estimate the total **without** using $M$ (with $N\bar y_t$) and compare the bounds.

$\bar y_t = 450/5 = 90$, $\hat\tau = 50(90) = 4500$. $s_t^2 = \frac{1}{4}(6^2 + 31^2 + 48^2 + 6^2 + 17^2) = 906.5$:

$$
\hat V(\hat\tau) = 50^2(0.9)\frac{906.5}{5} = 407\,925,\qquad B = 2\sqrt{407\,925} = 1277.
$$

Same estimate, but a bound **2.6 times larger**: the totals $y_i$ vary a lot because the blocks have different sizes, while the ratio estimator uses the sizes $m_i$ to remove that source of variation.

---

### **Exercise 4.5 — Systematic sampling**
An auditor wants a 1-in-$k$ systematic sample of 40 invoices from a file of 960.

**a)** Find $k$ and explain how to select the sample.

$k = 960/40 = 24$. Choose a random number $r$ between 1 and 24 and take invoices $r, r + 24, r + 48, \dots, r + 936$ (40 invoices)

**b)** The sample gives $\bar y = 254.3$ and $s = 61.2$ pesos. Estimate the mean amount per invoice and the total amount of the file, with bounds.

$$
\hat V(\bar y) \approx \left(1 - \frac{40}{960}\right)\frac{61.2^2}{40} = 89.73,\qquad B = 2\sqrt{89.73} = 18.95.
$$

Mean: $254.3 \pm 18.95$ pesos. Total: $960(254.3) = 244\,128$ pesos with $B = 960(18.95) = 18\,188$ pesos.

**c)** In which situation would this systematic sample be dangerous?

If the file has a **periodic** pattern with period equal to (or a multiple of) 24, e.g. invoices filed daily with 24 per day and large invoices always in the same position: all sampled invoices would be in the same phase and the estimate could be badly biased with an underestimated variance.

---

### **Exercise 4.6 — Multistage sampling**
To estimate the total weekly study hours in a district with $N = 20$ schools, 4 schools are chosen by SRS and, in each one, a sample of students:

| School | Students $M_i$ | Sampled $m_i$ | $\bar y_i$ (hours) | $s_i^2$ |
|---|---|---|---|---|
| 1 | 120 | 12 | 6.2 | 2.1 |
| 2 | 80 | 8 | 5.4 | 1.8 |
| 3 | 150 | 15 | 7.1 | 2.6 |
| 4 | 100 | 10 | 6.0 | 2.0 |

Estimate the total and place a bound on the error. Which of the two variance components dominates?

Estimated school totals $M_i\bar y_i$: $744,\; 432,\; 1065,\; 600$ (sum 2841).

$$
\hat\tau = \frac{20}{4}(2841) = 14\,205\ \text{hours}.
$$

Between component: $s_b^2 = 72\,188.25$ (sample variance of the four totals):

$$
20^2\left(1 - \frac{4}{20}\right)\frac{72\,188.25}{4} = 5\,775\,060.
$$

Within component, $M_i^2\left(1 - \frac{m_i}{M_i}\right)\frac{s_i^2}{m_i}$: school 1: $14400(0.9)\frac{2.1}{12} = 2268$; school 2: $6400(0.9)\frac{1.8}{8} = 1296$; school 3: $22500(0.9)\frac{2.6}{15} = 3510$; school 4: $10000(0.9)\frac{2.0}{10} = 1800$. Sum $8874$, times $\frac{N}{n} = 5$: $44\,370$.

$$
\hat V(\hat\tau) = 5\,775\,060 + 44\,370 = 5\,819\,430,\qquad B = 2\sqrt{5\,819\,430} = 4825.
$$

Total: $14\,205 \pm 4825$ hours. The **between-schools** component is over 99% of the variance: the schools differ mainly in size, so it would pay to sample more schools (or to use their sizes, with a ratio estimator or PPS sampling) rather than more students per school.

---

### **Exercise 4.7 — Identify the design**
Name the sampling design and say whether it is probabilistic:

**a)** A pollster interviews the first 200 people who walk out of a subway station.

Convenience: non-probabilistic.

**b)** A factory inspects every 50th item on the production line, starting with a randomly chosen item among the first 50.

Systematic 1-in-50: probabilistic.

**c)** A ministry chooses 30 schools at random and gives a test to all students in them.

Cluster (one stage; schools are clusters of students): probabilistic.

**d)** A study divides the population into urban and rural areas and draws an SRS from each.

Stratified: probabilistic.

**e)** Interviewers must survey 50 men and 50 women, chosen as they wish.

Quota: non-probabilistic.

**f)** A study on drug users asks each participant to refer other users.

Snowball: non-probabilistic.

**g)** States are chosen at random, then municipalities inside the chosen states, then households inside those municipalities.

Multistage (three stages): probabilistic.

---

### **Exercise 4.8 [R] — Sample sizes and selection**

**a)** Write R functions for the sample sizes of 4.2 and check your answers.

**b)** Select an SRS of 50 households from a frame of 1000 and a systematic 1-in-24 sample from 960 invoices.

**c)** Build an artificial population of 1000 values in three strata with very different means and compare, by simulation, the variance of $\bar y$ under SRS and under stratified sampling with proportional allocation (same $n = 50$).

---

# **Unit 5 — Point and Interval Estimation**

---

### **Exercise 5.1 — Unbiasedness and efficiency**
$X_1, \dots, X_n$ ($n \ge 3$) is a sample from a population with mean $\mu$ and variance $\sigma^2$. Consider

$$
\hat\mu_1 = \bar X,\qquad \hat\mu_2 = \frac{X_1 + X_n}{2},\qquad \hat\mu_3 = \frac{X_1 + 2X_2}{3},\qquad \hat\mu_4 = \frac{X_1 + X_2 + X_3}{2}.
$$

Which are unbiased? Find their variances and the efficiency of $\hat\mu_2$ relative to $\hat\mu_1$. Which ones are consistent?

| Estimator | Mean | Unbiased? | Variance |
|---|---|---|---|
| $\hat\mu_1 = \bar X$ | $\mu$ | yes | $\sigma^2/n$ |
| $\hat\mu_2 = \frac{X_1 + X_n}{2}$ | $\mu$ | yes | $\sigma^2/2$ |
| $\hat\mu_3 = \frac{X_1 + 2X_2}{3}$ | $\mu$ | yes | $\frac{1 + 4}{9}\sigma^2 = \frac{5}{9}\sigma^2$ |
| $\hat\mu_4 = \frac{X_1 + X_2 + X_3}{2}$ | $\frac{3}{2}\mu$ | no (bias $\frac{\mu}{2}$) | $\frac{3}{4}\sigma^2$ |

Efficiency of $\hat\mu_2$ relative to $\hat\mu_1$: $\dfrac{\operatorname{Var}(\hat\mu_1)}{\operatorname{Var}(\hat\mu_2)} = \dfrac{\sigma^2/n}{\sigma^2/2} = \dfrac{2}{n}$; for $n = 10$, $\hat\mu_2$ is only 20% as efficient as $\bar X$.

Only $\bar X$ is consistent: the variances of $\hat\mu_2$ and $\hat\mu_3$ do not go to 0 (they use a fixed number of observations), and $\hat\mu_4$ is biased as well.

---

### **Exercise 5.2 — Estimating $\theta$ in $U(0, \theta)$**
Compare $\hat\theta_1 = 2\bar X$, $\hat\theta_2 = Y_{(n)}$ and $\hat\theta_3 = \frac{n+1}{n}Y_{(n)}$: bias, variance, MSE and consistency. Which would you use?

Using $E[\bar X] = \theta/2$, $\operatorname{Var}(X) = \theta^2/12$ and Exercise 2.4(d):

| Estimator | Bias | Variance | MSE |
|---|---|---|---|
| $2\bar X$ | 0 | $\dfrac{\theta^2}{3n}$ | $\dfrac{\theta^2}{3n}$ |
| $Y_{(n)}$ | $-\dfrac{\theta}{n+1}$ | $\dfrac{n\theta^2}{(n+1)^2(n+2)}$ | $\dfrac{2\theta^2}{(n+1)(n+2)}$ |
| $\frac{n+1}{n}Y_{(n)}$ | 0 | $\dfrac{\theta^2}{n(n+2)}$ | $\dfrac{\theta^2}{n(n+2)}$ |

(MSE of $Y_{(n)}$: $\frac{n\theta^2}{(n+1)^2(n+2)} + \frac{\theta^2}{(n+1)^2} = \frac{\theta^2(2n + 2)}{(n+1)^2(n+2)}$.)

All three MSEs go to 0, so all three are **consistent**. For $n > 1$:

- $\frac{1}{n(n+2)} < \frac{1}{3n}$ because $n + 2 > 3$;
- $\frac{1}{n(n+2)} < \frac{2}{(n+1)(n+2)}$ because $n + 1 < 2n$.

**Use $\frac{n+1}{n}Y_{(n)}$**: unbiased and with MSE of order $1/n^2$ instead of $1/n$ (it is the UMVUE).

---

### **Exercise 5.3 — MSE and admissibility**
For a sample from $N(\mu, \sigma^2)$ consider the estimators $cS^2$ of $\sigma^2$.

**a)** Find $\operatorname{MSE}(cS^2)$ and the value of $c$ that minimizes it.

$E[cS^2] = c\sigma^2$, $\operatorname{Var}(cS^2) = \frac{2c^2\sigma^4}{n - 1}$:

$$
\operatorname{MSE}(cS^2) = \sigma^4\left[\frac{2c^2}{n - 1} + (c - 1)^2\right].
$$

Derivative in $c$: $\frac{4c}{n-1} + 2(c - 1) = 0 \Rightarrow c = \dfrac{n - 1}{n + 1}$.

**b)** Compare the MSE of $S^2$ and of the MLE $\hat\sigma^2 = \frac{n-1}{n}S^2$.

$$
\operatorname{MSE}(S^2) = \frac{2\sigma^4}{n - 1},\qquad
\operatorname{MSE}(\hat\sigma^2) = \sigma^4\left[\frac{2(n-1)}{n^2} + \frac{1}{n^2}\right] = \frac{(2n - 1)\sigma^4}{n^2}.
$$

$\frac{2n - 1}{n^2} < \frac{2}{n - 1} \iff (2n - 1)(n - 1) < 2n^2 \iff -3n + 1 < 0$, true for all $n \ge 1$: the biased MLE has **smaller** MSE than $S^2$.

**c)** Under squared error loss, is $S^2$ admissible?

No. Under squared error loss the risk is the MSE, and $\hat\sigma^2$ (or $\frac{n-1}{n+1}S^2$) has smaller risk for **every** $\sigma^2$, so it dominates $S^2$: $S^2$ is inadmissible. (Unbiasedness has a price in MSE.)

---

### **Exercise 5.4 — Fisher information and Cramér–Rao**

**a)** For $X \sim \text{Poisson}(\lambda)$, find $I(\lambda)$, the Cramér–Rao bound for unbiased estimators of $\lambda$, and show that $\bar X$ is efficient.

$\ln f = -\lambda + x\ln\lambda - \ln x!$; $\dfrac{\partial^2}{\partial\lambda^2}\ln f = -\dfrac{x}{\lambda^2}$.

$$
I(\lambda) = \frac{E[X]}{\lambda^2} = \frac{1}{\lambda},\qquad \text{CRLB} = \frac{\lambda}{n}.
$$

$\bar X$ is unbiased with $\operatorname{Var}(\bar X) = \lambda/n$: it attains the bound, so it is efficient.

**b)** Same for $X \sim \text{Exp}$ with mean $\theta$.

$\ln f = -\ln\theta - \dfrac{x}{\theta}$; $\dfrac{\partial^2}{\partial\theta^2}\ln f = \dfrac{1}{\theta^2} - \dfrac{2x}{\theta^3}$.

$$
I(\theta) = -\frac{1}{\theta^2} + \frac{2\theta}{\theta^3} = \frac{1}{\theta^2},\qquad \text{CRLB} = \frac{\theta^2}{n} = \operatorname{Var}(\bar X).
$$

$\bar X$ is efficient.

**c)** For $X \sim \text{Bernoulli}(p)$, find the bound for unbiased estimators of $\tau(p) = p(1-p)$.

$I(p) = \dfrac{1}{p(1-p)}$ and $\tau'(p) = 1 - 2p$:

$$
\operatorname{Var}(\hat\tau) \ge \frac{(1 - 2p)^2\,p(1-p)}{n}.
$$

**d)** Why does the Cramér–Rao bound not apply to $U(0, \theta)$?

The support $(0, \theta)$ depends on $\theta$, so differentiation under the integral sign fails (a regularity condition). Indeed $\frac{n+1}{n}Y_{(n)}$ has variance $\frac{\theta^2}{n(n+2)}$, smaller than any bound of order $1/n$ for large $n$.

---

### **Exercise 5.5 — Maximum likelihood**

**a)** Find the MLE of $\lambda$ for an exponential sample with rate $\lambda$, and the MLE of $P(X > 1)$.

**b)** Find the MLEs of $\mu$ and $\sigma^2$ for a normal sample.

**c)** Find the MLE of $\theta$ for a sample from $U(0, \theta)$.

**d)** $f(x;\theta) = \theta x^{\theta - 1}$, $0 < x < 1$, $\theta > 0$. Find the MLE and evaluate it for the sample $0.85, 0.62, 0.91, 0.77, 0.70$.

### **Exercise 5.6 — Method of moments**

**a)** Find the moment estimator of $\theta$ for the model of 5.5(d) and evaluate it with the same data.

**b)** Find the moment estimators of $\alpha$ and $\beta$ for $\text{Gamma}(\alpha, \beta)$ and evaluate them for the sample $2.1, 3.5, 1.8, 4.2, 2.9, 3.3, 2.5, 3.7$.

**c)** Find the moment estimator of $\theta$ in $U(0, \theta)$. Is it always a sensible estimate? (Consider the sample $1, 2, 9$.)

### **Exercise 5.7 — Least squares**

**a)** Fit $y = \beta_0 + \beta_1x$ by least squares to the data

| $x$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $y$ | 2.1 | 3.9 | 6.2 | 7.8 | 10.1 |

and estimate the error variance.

**b)** Show that the least squares estimator of $\mu$ in the model $Y_i = \mu + \varepsilon_i$ is $\bar Y$.

### **Exercise 5.8 — Bayesian estimation**

**a)** A coin has unknown probability $p$ of heads, with prior $\text{Beta}(2, 2)$. In 10 tosses there are 7 heads. Find the posterior and the Bayes estimate under squared error loss. Compare with the MLE.

**b)** The number of calls per minute is $\text{Poisson}(\lambda)$, with prior $\text{Gamma}(3, \text{rate } 1)$. In 4 minutes there were $2, 5, 3, 2$ calls. Find the posterior and the Bayes estimate.

**c)** $X_1, \dots, X_{16} \sim N(\mu, 4)$, prior $\mu \sim N(10, 1)$, observed $\bar x = 12$. Find the posterior distribution of $\mu$.

### **Exercise 5.9 — Sufficiency**
Use the factorization criterion to find a sufficient statistic for:

**a)** $\text{Poisson}(\lambda)$

**b)** $N(\mu, \sigma^2)$ with $\sigma^2$ known

**c)** $U(0, \theta)$

**d)** $f(x;\theta) = \theta x^{\theta - 1}$, $0 < x < 1$

**e)** $N(\mu, \sigma^2)$, both unknown

### **Exercise 5.10 — Rao–Blackwell**

**a)** $X_1, \dots, X_n \sim \text{Bernoulli}(p)$. $X_1$ is unbiased for $p$. Compute $E[X_1 \mid \sum X_i = t]$ and compare variances.

**b)** $X_1, \dots, X_n \sim \text{Poisson}(\lambda)$. $I(X_1 = 0)$ is unbiased for $e^{-\lambda} = P(X = 0)$. Compute $E[I(X_1 = 0) \mid \sum X_i = t]$.

### **Exercise 5.11 — Confidence intervals**
Find 95% confidence intervals for:

**a)** $\mu$, with $n = 25$, $\bar x = 78.3$, normal population with $\sigma = 6$.

**b)** $\mu$, with $n = 12$, $\bar x = 15.8$, $s = 2.4$, normal population.

**c)** $\sigma^2$ and $\sigma$ with the data of (b).

**d)** $p$, if 180 out of 500 people interviewed prefer a brand.

**e)** $\mu_1 - \mu_2$ for two normal populations with equal variances: $n_1 = 10$, $\bar x_1 = 85.2$, $s_1 = 4.1$; $n_2 = 12$, $\bar x_2 = 81.6$, $s_2 = 4.8$. Is there evidence of a difference?

**f)** $\sigma_1^2/\sigma_2^2$, with $s_1^2 = 24.5$ ($n_1 = 11$) and $s_2^2 = 10.2$ ($n_2 = 9$). Is the equal-variance assumption reasonable?

### **Exercise 5.12 — Pivotal method**

**a)** The lifetimes of 10 components are exponential with mean $\theta$; their sum is 52.3 years. Find a pivot and a 95% confidence interval for $\theta$.

**b)** A sample of 5 from $U(0, \theta)$ has maximum 8.2. Show that $Y_{(5)}/\theta$ is a pivot and find the shortest 95% interval of the form $\left(y_{(5)}, y_{(5)}/c\right)$.

### **Exercise 5.13 — Error bound and sample size**
How many observations are needed to estimate a mean within 0.5 units with 95% confidence if $\sigma = 3$? What happens to $n$ if the error must be halved?

### **Exercise 5.14 [R] — Estimation with software**

**a)** Find numerically (with `optim`) the MLEs of the gamma parameters for the data of 5.6(b) and compare with the moment estimates.

**b)** Compute the intervals of 5.11 in R.

**c)** Estimate by simulation the actual coverage of the 95% $t$ interval when the population is normal and when it is exponential, for $n = 10$.

---

# **Unit 6 — Hypothesis Testing**

---

### **Exercise 6.1 — Errors and power with the binomial**
To test $H_0\colon p = 0.5$ against $H_1\colon p > 0.5$ with $n = 20$ trials, we reject $H_0$ if $X \ge 15$. Find $\alpha$, and $\beta$ and the power when $p = 0.7$.

### **Exercise 6.2 — Power function**
$X_1, \dots, X_{16} \sim N(\mu, 16)$. To test $H_0\colon \mu = 10$ vs $H_1\colon \mu > 10$ at $\alpha = 0.05$:

**a)** Find the critical region in terms of $\bar x$.

**b)** Find the power at $\mu = 11$ and $\mu = 12$, and write the power function.

**c)** Find the sample size such that $\beta(12) = 0.10$.

### **Exercise 6.3 — Neyman–Pearson**
$X_1, \dots, X_{10}$ are exponential with mean $\theta$.

**a)** Find the most powerful test of level 0.05 for $H_0\colon \theta = 2$ vs $H_1\colon \theta = 4$.

**b)** Find its power.

**c)** Is the test uniformly most powerful for $H_1\colon \theta > 2$? And for $H_1\colon \theta \ne 2$?

### **Exercise 6.4 — Neyman–Pearson (normal variance)**
$X_1, \dots, X_n \sim N(0, \sigma^2)$. Find the form of the most powerful test for $H_0\colon \sigma^2 = \sigma_0^2$ vs $H_1\colon \sigma^2 = \sigma_1^2 > \sigma_0^2$ and the critical value at level $\alpha$.

### **Exercise 6.5 — Likelihood ratio**
$X_1, \dots, X_n \sim N(\mu, \sigma^2)$ with $\sigma^2$ known. Find the generalized likelihood ratio test for $H_0\colon \mu = \mu_0$ vs $H_1\colon \mu \ne \mu_0$, and show that it is the two-tailed $z$ test. What is the exact distribution of $-2\ln\lambda$?

### **Exercise 6.6 — One-sample tests**
In each case state the hypotheses, compute the statistic, decide and give the $p$-value (or bounds for it).

**a)** A machine fills bags of 500 g; $\sigma = 15$ g. A sample of 36 bags has $\bar x = 495.2$ g. Is the machine out of adjustment?

**b)** A new fertilizer is claimed to give a mean yield above 12 tons/ha. 10 plots give $\bar x = 12.6$, $s = 1.8$ (normal yields). Is the claim supported?

**c)** A supplier claims at most 5% of defective items. In a sample of 200, 16 are defective. Test the claim.

**d)** The variance of a part's diameter must not exceed 0.04 mm². A sample of 15 parts gives $s^2 = 0.068$. Is the specification violated?

### **Exercise 6.7 — Two-sample tests**

**a)** Two methods of teaching; known $\sigma_1 = 4$, $\sigma_2 = 5$. Samples: $n_1 = 40$, $\bar x_1 = 72.3$; $n_2 = 50$, $\bar x_2 = 70.1$. Is there a difference?

**b)** Two diets (normal, equal variances): $n_1 = 10$, $\bar x_1 = 85.2$, $s_1 = 4.1$; $n_2 = 12$, $\bar x_2 = 81.6$, $s_2 = 4.8$. Test whether diet 1 gives a larger mean.

**c)** Two suppliers (normal, variances not assumed equal): $n_1 = 8$, $\bar x_1 = 24.5$, $s_1 = 2.0$; $n_2 = 10$, $\bar x_2 = 20.1$, $s_2 = 5.5$. Is there a difference in means?

**d)** Eight workers were timed before and after a training course; the differences (before − after, minutes) are $3.1, 1.8, -0.4, 2.6, 2.2, 0.9, 3.5, 1.5$. Did the training reduce the time?

**e)** 45 of 150 customers in store A and 30 of 160 in store B bought a promoted item. Do the proportions differ?

**f)** With the data of Exercise 5.11(f), $s_1^2 = 24.5$ ($n_1 = 11$), $s_2^2 = 10.2$ ($n_2 = 9$), test $H_0\colon \sigma_1^2 = \sigma_2^2$ against a two-sided alternative.

### **Exercise 6.8 [R] — Tests with software**

**a)** Redo 6.6(c) with `binom.test` (exact) and 6.7(e) with `prop.test`. Compare with the hand results.

**b)** With `power.t.test`, find the sample size for a one-sided one-sample $t$ test with $\delta = 2$, $\sigma = 4$, $\alpha = 0.05$ and power 0.90, and compare with 6.2(c).

**c)** Estimate by simulation the true type I error of the $t$ test ($\alpha = 0.05$, $n = 10$) when the population is (i) normal and (ii) exponential.

---

# **Critical values needed**

| Value | | Value | |
|---|---|---|---|
| $\Phi(1.5) = 0.9332$ | $\Phi(1) = 0.8413$ | $z_{0.05} = 1.645$ | $z_{0.025} = 1.960$ |
| $\Phi(2) = 0.9772$ | $\Phi(2.04) = 0.9793$ | $z_{0.10} = 1.282$ | $\Phi(1.11) = 0.8665$ |
| $\Phi(0.98) = 0.8365$ | $\Phi(1.41) = 0.9207$ | $\Phi(1.92) = 0.9726$ | $\Phi(1.95) = 0.9744$ |
| $\Phi(2.32) = 0.9898$ | $\Phi(2.31) = 0.9896$ | $\Phi(0.36) = 0.6406$ | $\Phi(0.65) = 0.7422$ |
| $t_{0.05,8} = 1.860$ | $t_{0.025,8} = 2.306$ | $t_{0.05,9} = 1.833$ | $t_{0.10,9} = 1.383$ |
| $t_{0.025,11} = 2.201$ | $t_{0.025,15} = 2.131$ | $t_{0.05,20} = 1.725$ | $t_{0.025,20} = 2.086$ |
| $t_{0.05,7} = 1.895$ | $t_{0.005,7} = 3.499$ | $t_{0.001,7} = 4.785$ | $t_{0.01,11} = 2.718$ |
| $\chi^2_{0.05,10} = 18.307$ | $\chi^2_{0.05,12} = 21.026$ | $\chi^2_{0.05,15} = 24.996$ | $\chi^2_{0.95,15} = 7.261$ |
| $\chi^2_{0.975,15} = 6.262$ | $\chi^2_{0.99,15} = 5.229$ | $\chi^2_{0.025,11} = 21.920$ | $\chi^2_{0.975,11} = 3.816$ |
| $\chi^2_{0.05,14} = 23.685$ | $\chi^2_{0.025,14} = 26.119$ | $\chi^2_{0.025,20} = 34.170$ | $\chi^2_{0.975,20} = 9.591$ |
| $\chi^2_{0.05,20} = 31.410$ | $P(\chi^2_{20} > 15.705) = 0.735$ | $F_{0.05}(9,7) = 3.68$ | $F_{0.05}(10,5) = 4.74$ |
| $F_{0.025}(10,8) = 4.30$ | $F_{0.025}(8,10) = 3.85$ | | |
