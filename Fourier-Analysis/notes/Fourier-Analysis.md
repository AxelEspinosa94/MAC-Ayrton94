
---
title: "Fourier Analysis"
subtitle: "Theorems, Methods and Computation — Compendium for the extraordinary exam"
author: "Análisis de Fourier · MAC, FES Acatlán · Units 1–5"
---

> **Conventions.** Fourier series are written on an interval of length $2L$ (most often $2\pi$, with $L = \pi$). The Fourier transform is
> $$\hat f(\omega) = \mathcal F\{f\}(\omega) = \int_{-\infty}^{\infty} f(t)\,e^{-i\omega t}\,dt,\qquad f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty}\hat f(\omega)\,e^{i\omega t}\,d\omega.$$
> Other books put $\frac{1}{\sqrt{2\pi}}$ in front of both integrals, or use $e^{-2\pi i\xi t}$ with no constants; the theory is identical, only the constants in the formulas move. Each unit ends with a **With the computer** section in Python (NumPy, SciPy, SymPy, Matplotlib); Mathematica/WolframAlpha equivalents are listed in the last appendix.

# Unit 1 — Fourier Series

## 1.1 Periodic functions

A function $f\colon \mathbb R \to \mathbb C$ is **periodic with period $T > 0$** if $f(x + T) = f(x)$ for all $x$. The smallest such $T$ (if it exists) is the **fundamental period**.

**Properties**

1. If $T$ is a period, so is $kT$ for every positive integer $k$.
2. Sums, products and quotients of $T$-periodic functions are $T$-periodic. $\sin(ax)$ and $\cos(ax)$ have fundamental period $2\pi/\lvert a\rvert$. A sum of functions with periods $T_1$, $T_2$ is periodic iff $T_1/T_2$ is rational, and then a period is the least common multiple ($\sin x + \sin\sqrt 2x$ is **not** periodic).
3. The integral over **any** interval of length $T$ is the same:
$$\int_a^{a+T} f(x)\,dx = \int_0^T f(x)\,dx.$$
4. The derivative of a periodic function is periodic; an antiderivative $F(x) = \int_0^x f$ is periodic iff $\int_0^T f = 0$.
5. Any function on $[-L, L)$ extends to a $2L$-periodic function on $\mathbb R$ (its **periodic extension**).

A function is **piecewise continuous** on $[a, b]$ if it has finitely many discontinuities, all of them jumps (finite one-sided limits $f(x^\pm)$); **piecewise smooth** if moreover $f'$ is piecewise continuous. These are the functions for which the classical theorems below hold.

## 1.2 Orthogonality of sines and cosines

For integers $m, n \ge 0$:

$$
\int_{-\pi}^{\pi}\cos mx\cos nx\,dx = \begin{cases} 0, & m \ne n \\ \pi, & m = n \ge 1 \\ 2\pi, & m = n = 0 \end{cases}
\qquad
\int_{-\pi}^{\pi}\sin mx\sin nx\,dx = \begin{cases} 0, & m \ne n \\ \pi, & m = n \ge 1 \end{cases}
$$

$$
\int_{-\pi}^{\pi}\sin mx\cos nx\,dx = 0\quad\text{for all } m, n.
$$

*Proof:* product-to-sum formulas, e.g. $\cos mx\cos nx = \frac{1}{2}[\cos(m-n)x + \cos(m+n)x]$, and $\int_{-\pi}^{\pi}\cos kx\,dx = 0$ for $k \ne 0$.

So $\{1, \cos x, \sin x, \cos 2x, \sin 2x, \dots\}$ is an **orthogonal system** for the inner product $\langle f, g\rangle = \int_{-\pi}^{\pi}f\bar g$. On $[-L, L]$ the same holds for $\cos\frac{n\pi x}{L}$, $\sin\frac{n\pi x}{L}$, with $\pi$ replaced by $L$.

## 1.3 The trigonometric Fourier series

The **Fourier series** of a $2L$-periodic, integrable $f$ is

$$
f(x) \sim \frac{a_0}{2} + \sum_{n=1}^{\infty}\left(a_n\cos\frac{n\pi x}{L} + b_n\sin\frac{n\pi x}{L}\right),
$$

with the **Euler–Fourier formulas**

$$
a_n = \frac{1}{L}\int_{-L}^{L}f(x)\cos\frac{n\pi x}{L}\,dx\ (n \ge 0),\qquad
b_n = \frac{1}{L}\int_{-L}^{L}f(x)\sin\frac{n\pi x}{L}\,dx\ (n \ge 1).
$$

**Where they come from:** if $f$ equals the series and term-by-term integration is allowed, multiply by $\cos\frac{m\pi x}{L}$ and integrate: orthogonality kills every term but one. Writing $\frac{a_0}{2}$ makes the formula for $a_0$ the same as for $a_n$; $\frac{a_0}{2}$ is the **mean value** of $f$ over a period. The integrals may be taken over any interval of length $2L$ (property 3).

The symbol $\sim$ means "has the series": whether and how the series converges to $f$ is the subject of 1.9.

**Example 1.1 (square wave).** $f(x) = -1$ on $(-\pi, 0)$, $1$ on $(0, \pi)$. $f$ is odd, so $a_n = 0$ and

$$
b_n = \frac{2}{\pi}\int_0^\pi\sin nx\,dx = \frac{2}{\pi n}\left(1 - (-1)^n\right) = \begin{cases} \frac{4}{\pi n}, & n \text{ odd} \\ 0, & n \text{ even} \end{cases}
\qquad
f(x) \sim \frac{4}{\pi}\sum_{k=1}^{\infty}\frac{\sin(2k-1)x}{2k - 1}.
$$

![Partial sums of the square wave: the overshoot near the jumps does not disappear (Gibbs phenomenon), while the Fejér means converge without overshoot.](fig/gibbs.png){width=100%}

**Useful integrals:** $\int x\cos nx\,dx = \frac{x\sin nx}{n} + \frac{\cos nx}{n^2}$, $\int x\sin nx\,dx = -\frac{x\cos nx}{n} + \frac{\sin nx}{n^2}$; $\sin n\pi = 0$, $\cos n\pi = (-1)^n$, $\cos\frac{n\pi}{2} = 0, -1, 0, 1, \dots$; integrate polynomials times trig functions with the **tabular** method.

## 1.4 Even and odd functions; half-range expansions

- If $f$ is **even** ($f(-x) = f(x)$): $b_n = 0$ and $a_n = \frac{2}{L}\int_0^L f(x)\cos\frac{n\pi x}{L}\,dx$ (**cosine series**).
- If $f$ is **odd** ($f(-x) = -f(x)$): $a_n = 0$ and $b_n = \frac{2}{L}\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$ (**sine series**).

(even × even = even, odd × odd = even, even × odd = odd; $\int_{-L}^L \text{odd} = 0$.) Every function is the sum of its even and odd parts, $\frac{f(x) + f(-x)}{2} + \frac{f(x) - f(-x)}{2}$.

**Half-range expansions.** A function given only on $(0, L)$ can be expanded as

- a **cosine series** (extend it as an even function to $(-L, L)$, then periodically): converges to the even extension;
- a **sine series** (odd extension): converges to the odd extension; the natural choice for problems with $u(0) = u(L) = 0$.

Both represent $f$ on $(0, L)$ but differ outside. The even extension of a continuous $f$ is continuous, so cosine series usually converge faster (coefficients $O(1/n^2)$ instead of $O(1/n)$).

## 1.5 Uniqueness theorem

**Theorem 1.2 (Uniqueness).** If two piecewise continuous $2L$-periodic functions $f$ and $g$ have the same Fourier coefficients, then $f = g$ at every point where both are continuous. Equivalently: if all the Fourier coefficients of a continuous periodic function are 0, the function is identically 0.

*Proof idea:* by Fejér's theorem (1.8) the Cesàro means of the series of $f - g$, which are all 0, converge to $f - g$ at points of continuity.

**Consequences**

- The Fourier series of a **trigonometric polynomial** is itself: rewrite $\sin^3 x$, $\cos^4 x$, $\sin x\cos 2x$, … with trigonometric identities and you have the series, with no integrals.
- If a trigonometric series converges uniformly to $f$, it is the Fourier series of $f$.

## 1.6 Mean square error and Parseval's theorem

Let $S_N$ be the $N$-th partial sum and let $T_N$ be **any** trigonometric polynomial of degree $\le N$. The mean square error satisfies

$$
\int_{-L}^{L}\lvert f - T_N\rvert^2\,dx \;\ge\; \int_{-L}^{L}\lvert f - S_N\rvert^2\,dx = \int_{-L}^{L}f^2\,dx - L\left[\frac{a_0^2}{2} + \sum_{n=1}^N\left(a_n^2 + b_n^2\right)\right].
$$

**The partial sum is the best approximation in mean square** among all trigonometric polynomials of degree $N$ (it is the orthogonal projection onto their span). Since the error is $\ge 0$:

**Bessel's inequality:** $\displaystyle\frac{a_0^2}{2} + \sum_{n=1}^{\infty}\left(a_n^2 + b_n^2\right) \le \frac{1}{L}\int_{-L}^{L}f^2\,dx$; in particular $a_n, b_n \to 0$.

**Theorem 1.3 (Parseval).** For every square-integrable $f$ the error tends to 0 (the trigonometric system is **complete**) and

$$
\frac{1}{L}\int_{-L}^{L}\lvert f(x)\rvert^2\,dx = \frac{a_0^2}{2} + \sum_{n=1}^{\infty}\left(a_n^2 + b_n^2\right).
$$

Interpretation: the energy (mean square value) of the signal equals the sum of the energies of its harmonics. **Use in exercises:** compute sums of numerical series, e.g. from $x = 2\sum\frac{(-1)^{n+1}}{n}\sin nx$: $\frac{1}{\pi}\int_{-\pi}^{\pi}x^2\,dx = \frac{2\pi^2}{3} = \sum\frac{4}{n^2}$, so $\sum\frac{1}{n^2} = \frac{\pi^2}{6}$.

## 1.7 Complex form of the Fourier series

Using $\cos\theta = \frac{e^{i\theta} + e^{-i\theta}}{2}$, $\sin\theta = \frac{e^{i\theta} - e^{-i\theta}}{2i}$:

$$
f(x) \sim \sum_{n=-\infty}^{\infty}c_n\,e^{in\pi x/L},\qquad c_n = \frac{1}{2L}\int_{-L}^{L}f(x)\,e^{-in\pi x/L}\,dx.
$$

Relations: $c_0 = \frac{a_0}{2}$, $c_n = \frac{a_n - ib_n}{2}$, $c_{-n} = \frac{a_n + ib_n}{2}$ ($n \ge 1$); conversely $a_n = c_n + c_{-n}$, $b_n = i(c_n - c_{-n})$. For real $f$, $c_{-n} = \overline{c_n}$. The functions $e^{in\pi x/L}$ are orthogonal: $\int_{-L}^{L}e^{im\pi x/L}\overline{e^{in\pi x/L}}\,dx = 2L\,\delta_{mn}$.

**Parseval (complex form):** $\displaystyle\frac{1}{2L}\int_{-L}^{L}\lvert f\rvert^2\,dx = \sum_{n=-\infty}^{\infty}\lvert c_n\rvert^2$.

The sequence $(c_n)$ is the **spectrum** of $f$: $\lvert c_n\rvert$ is the amplitude of frequency $n\pi/L$. The complex form is usually shorter to compute (one integral instead of two) and leads to the Fourier transform (Unit 3) and the DFT (Unit 4).

## 1.8 Summability: the Dirichlet and Fejér kernels

**Partial sums as convolutions.** On $[-\pi, \pi]$, substituting the coefficients into $S_N(x) = \sum_{\lvert n\rvert \le N}c_ne^{inx}$:

$$
S_N(x) = \frac{1}{2\pi}\int_{-\pi}^{\pi}f(x - t)\,D_N(t)\,dt,\qquad
D_N(t) = \sum_{n=-N}^{N}e^{int} = 1 + 2\sum_{n=1}^{N}\cos nt = \frac{\sin\left(N + \frac{1}{2}\right)t}{\sin\frac{t}{2}}.
$$

$D_N$ is the **Dirichlet kernel** (closed form: geometric sum). Properties: even, $2\pi$-periodic, $\frac{1}{2\pi}\int_{-\pi}^{\pi}D_N = 1$, $D_N(0) = 2N + 1$; but it **takes negative values** and $\frac{1}{2\pi}\int_{-\pi}^{\pi}\lvert D_N\rvert \sim \frac{4}{\pi^2}\ln N \to \infty$ (Lebesgue constants). This is why partial sums can misbehave (Gibbs, divergence for some continuous functions).

**Cesàro (Fejér) means.** Average the partial sums:

$$
\sigma_N(x) = \frac{S_0 + S_1 + \cdots + S_N}{N + 1} = \sum_{\lvert n\rvert \le N}\left(1 - \frac{\lvert n\rvert}{N + 1}\right)c_ne^{inx} = \frac{1}{2\pi}\int_{-\pi}^{\pi}f(x - t)F_N(t)\,dt,
$$

$$
F_N(t) = \frac{1}{N + 1}\sum_{k=0}^{N}D_k(t) = \frac{1}{N + 1}\left(\frac{\sin\frac{(N+1)t}{2}}{\sin\frac{t}{2}}\right)^2.
$$

The **Fejér kernel** is a **good kernel** (approximate identity): $F_N \ge 0$, $\frac{1}{2\pi}\int F_N = 1$, and for every $\delta > 0$, $\int_{\delta \le \lvert t\rvert \le \pi}F_N \to 0$.

![Dirichlet and Fejér kernels: both concentrate at 0, but only the Fejér kernel is non-negative.](fig/kernels.png){width=80%}

**Theorem 1.4 (Fejér).** If $f$ is continuous and $2\pi$-periodic, $\sigma_N \to f$ **uniformly**. If $f$ is piecewise continuous, $\sigma_N(x) \to \frac{f(x^+) + f(x^-)}{2}$ at every point. Consequences: uniqueness (1.5) and the **Weierstrass approximation theorem** (trigonometric polynomials are dense in the continuous periodic functions).

## 1.9 Convergence of Fourier series

**Lemma 1.5 (Riemann–Lebesgue).** If $f$ is integrable on $[a, b]$, then
$$\lim_{\lambda \to \infty}\int_a^b f(x)\cos\lambda x\,dx = \lim_{\lambda \to \infty}\int_a^b f(x)\sin\lambda x\,dx = 0.$$
In particular the Fourier coefficients tend to 0. *Idea:* for a step function integrate directly (gives $O(1/\lambda)$); approximate an integrable function by step functions. For $C^1$ functions, integrate by parts.

**Principle of localization.** The convergence (and the limit) of the Fourier series of $f$ at a point $x_0$ depends only on the values of $f$ in an arbitrarily small neighborhood of $x_0$: if $f = g$ near $x_0$, the series of $f$ and $g$ both converge or both diverge at $x_0$, to the same value. *(It follows from Riemann–Lebesgue applied to $\frac{f(x_0 - t) - g(x_0 - t)}{\sin(t/2)}$, which vanishes near $t = 0$.)* Note: the coefficients themselves depend on all of $f$.

**Theorem 1.6 (Dirichlet, pointwise convergence).** If $f$ is $2L$-periodic and piecewise smooth, its Fourier series converges at **every** $x$ to
$$\frac{f(x^+) + f(x^-)}{2},$$
i.e. to $f(x)$ at points of continuity and to the **midpoint of the jump** at discontinuities. (Don't forget the jumps of the periodic extension at $\pm L$.)

**Theorem 1.7 (Uniform convergence).** If $f$ is **continuous** (including $f(-L) = f(L)$) and piecewise smooth, the series converges absolutely and uniformly to $f$, and $\sum(\lvert a_n\rvert + \lvert b_n\rvert) < \infty$.

**Gibbs phenomenon.** Near a jump of size $J$, the partial sums overshoot by about $0.0895\,J$ (about 9% of the jump) on each side, however large $N$ is; the overshoot moves toward the jump but does not shrink. Convergence is therefore not uniform near jumps. Fejér means do not overshoot.

**Smoothness vs. decay of coefficients**

| $f$ (periodic extension) | Coefficients |
|---|---|
| has jumps | $O(1/n)$ |
| continuous, $f'$ has jumps | $O(1/n^2)$ |
| $f, f', \dots, f^{(k-1)}$ continuous, $f^{(k)}$ piecewise continuous | $O(1/n^{k+1})$ |
| infinitely differentiable / analytic | faster than any power / geometric |

**Term-by-term operations.** A Fourier series (of a piecewise continuous function) can always be **integrated** term by term (the result converges to $\int f$, adding $\frac{a_0}{2}x$ if $a_0 \ne 0$). It can be **differentiated** term by term if $f$ is continuous, periodic and piecewise smooth (then the derivative series is the series of $f'$).

## 1.10 Fourier series in two dimensions

For $f(x, y)$, $2\pi$-periodic in each variable (on the square $Q = [-\pi, \pi]^2$):

$$
f(x, y) \sim \sum_{m=-\infty}^{\infty}\sum_{n=-\infty}^{\infty}c_{mn}\,e^{i(mx + ny)},\qquad c_{mn} = \frac{1}{4\pi^2}\iint_Q f(x, y)\,e^{-i(mx + ny)}\,dx\,dy.
$$

Real form on a rectangle $[-a, a] \times [-b, b]$: products $\cos\frac{m\pi x}{a}\cos\frac{n\pi y}{b}$, $\cos\cdot\sin$, $\sin\cdot\cos$, $\sin\cdot\sin$, with coefficients $\frac{1}{ab}\iint f\cdot(\text{product})$ (and factors $\frac{1}{2}$ when $m$ or $n$ is 0). Typical case: a **double sine series** on $(0, a) \times (0, b)$,

$$
f(x, y) = \sum_{m,n \ge 1}B_{mn}\sin\frac{m\pi x}{a}\sin\frac{n\pi y}{b},\qquad B_{mn} = \frac{4}{ab}\int_0^b\!\!\int_0^a f(x, y)\sin\frac{m\pi x}{a}\sin\frac{n\pi y}{b}\,dx\,dy,
$$

used for vibrating membranes and heat in plates. **Separable** functions $f = g(x)h(y)$ have $c_{mn} = g_mh_n$ (product of the 1-D coefficients). Parseval: $\frac{1}{4\pi^2}\iint_Q\lvert f\rvert^2 = \sum\sum\lvert c_{mn}\rvert^2$.

## 1.11 With the computer

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

def fourier_coeffs(f, N, L=np.pi):
    """a_0..a_N, b_1..b_N of a 2L-periodic f by numerical integration."""
    a = [quad(lambda x: f(x)*np.cos(n*np.pi*x/L), -L, L, limit=200)[0]/L for n in range(N+1)]
    b = [0] + [quad(lambda x: f(x)*np.sin(n*np.pi*x/L), -L, L, limit=200)[0]/L for n in range(1, N+1)]
    return np.array(a), np.array(b)

def partial_sum(a, b, x, L=np.pi):
    s = a[0]/2 + 0*x
    for n in range(1, len(a)):
        s += a[n]*np.cos(n*np.pi*x/L) + b[n]*np.sin(n*np.pi*x/L)
    return s

f = lambda x: np.sign(x)
a, b = fourier_coeffs(f, 51)
x = np.linspace(-np.pi, np.pi, 20001)
S = partial_sum(a, b, x)
print(S.max())                                   # 1.179: overshoot about 9% of the jump 2 (Gibbs)
plt.plot(x, S); plt.plot(x, f(x), "k"); plt.show()

# Parseval check for f(x) = x:  (1/pi) * int x^2 = sum of b_n^2, with b_n = 2(-1)^(n+1)/n
a, b = fourier_coeffs(lambda x: x, 20)            # numerical coefficients agree with the formula
print(np.allclose(b[1:], [2*(-1)**(n+1)/n for n in range(1, 21)]))      # True
n = np.arange(1, 100001)
print(2*np.pi**2/3, np.sum(4/n**2))               # 6.57974 vs 6.57970 (tail ~ 4/N)
```

With SymPy, `sympy.fourier_series(f, (x, -pi, pi)).truncate(n)` gives symbolic partial sums. See the Computer Lab appendix for kernels, Cesàro means and 2-D series.

# Unit 2 — Orthogonal Polynomials

## 2.1 Orthogonal functions

On an interval $(a, b)$ with a **weight** $w(x) > 0$, define the inner product and norm

$$
\langle f, g\rangle_w = \int_a^b f(x)\,\overline{g(x)}\,w(x)\,dx,\qquad \lVert f\rVert_w = \sqrt{\langle f, f\rangle_w}.
$$

A family $\{\varphi_n\}$ is **orthogonal** if $\langle\varphi_m, \varphi_n\rangle_w = 0$ for $m \ne n$, and **orthonormal** if moreover $\lVert\varphi_n\rVert_w = 1$ (divide each function by its norm).

**Gram–Schmidt.** From any independent sequence $v_0, v_1, \dots$ (e.g. $1, x, x^2, \dots$):

$$
\varphi_0 = v_0,\qquad \varphi_n = v_n - \sum_{k=0}^{n-1}\frac{\langle v_n, \varphi_k\rangle_w}{\langle\varphi_k, \varphi_k\rangle_w}\varphi_k.
$$

Applied to $1, x, x^2, \dots$ it produces the classical families, up to constant factors:

| Interval | Weight | Family |
|---|---|---|
| $[-1, 1]$ | $1$ | Legendre $P_n$ |
| $[-1, 1]$ | $(1 - x^2)^{-1/2}$ | Chebyshev $T_n$ |
| $[0, \infty)$ | $e^{-x}$ | Laguerre $L_n$ |
| $(-\infty, \infty)$ | $e^{-x^2}$ | Hermite $H_n$ |

**General facts** for any family of orthogonal polynomials ($p_n$ of exact degree $n$):

1. $p_n$ is orthogonal to **every** polynomial of degree $< n$.
2. They satisfy a **three-term recurrence** $p_{n+1}(x) = (\alpha_nx + \beta_n)p_n(x) - \gamma_np_{n-1}(x)$ (because $xp_n$ is orthogonal to $p_0, \dots, p_{n-2}$).
3. $p_n$ has $n$ **real, simple zeros**, all inside $(a, b)$ (the basis of Gaussian quadrature).

## 2.2 Expansions in orthogonal functions: generalized Fourier coefficients

If $f = \sum c_n\varphi_n$ (orthogonal family), taking inner products gives the **generalized Fourier coefficients**

$$
c_n = \frac{\langle f, \varphi_n\rangle_w}{\lVert\varphi_n\rVert_w^2}\qquad\left(c_n = \langle f, \varphi_n\rangle_w\ \text{if orthonormal}\right).
$$

Everything of 1.6 carries over:

- **Best approximation:** $\sum_{n=0}^{N}c_n\varphi_n$ minimizes $\lVert f - \sum_{n=0}^N d_n\varphi_n\rVert_w$ over all choices of $d_n$ (orthogonal projection).
- **Bessel:** $\sum\lvert c_n\rvert^2\lVert\varphi_n\rVert_w^2 \le \lVert f\rVert_w^2$.
- The family is **complete** if the error tends to 0 for every $f$ with $\lVert f\rVert_w < \infty$; then **Parseval** holds with equality, and $\langle f, \varphi_n\rangle = 0$ for all $n$ implies $f = 0$. The four classical families are complete in their spaces.

The trigonometric system is the case $\varphi_n = e^{inx}$, $w = 1$ on $[-\pi, \pi]$. Orthogonal families also arise as eigenfunctions of **Sturm–Liouville problems** $(p\,y')' + q\,y + \lambda w\,y = 0$: the ODEs in the table of 2.4.

## 2.3 Legendre polynomials

**Definition (Rodrigues' formula):**
$$P_n(x) = \frac{1}{2^nn!}\frac{d^n}{dx^n}\left(x^2 - 1\right)^n.$$

$P_0 = 1$, $P_1 = x$, $P_2 = \frac{1}{2}(3x^2 - 1)$, $P_3 = \frac{1}{2}(5x^3 - 3x)$, $P_4 = \frac{1}{8}(35x^4 - 30x^2 + 3)$.

**Legendre's equation:** $(1 - x^2)y'' - 2xy' + n(n+1)y = 0$, i.e. $\left((1 - x^2)y'\right)' + n(n+1)y = 0$; $P_n$ is its polynomial (bounded on $[-1,1]$) solution.

**Generating function:**
$$g(x, t) = \frac{1}{\sqrt{1 - 2xt + t^2}} = \sum_{n=0}^{\infty}P_n(x)\,t^n\qquad(\lvert t\rvert < 1).$$

**Recurrence relations**

$$
(n + 1)P_{n+1}(x) = (2n + 1)\,x\,P_n(x) - n\,P_{n-1}(x),
$$
$$
P_{n+1}'(x) - P_{n-1}'(x) = (2n + 1)P_n(x),\qquad P_{n+1}'(x) - xP_n'(x) = (n + 1)P_n(x).
$$

(The first comes from differentiating $g$ in $t$: $(1 - 2xt + t^2)g_t = (x - t)g$, and comparing coefficients of $t^n$.)

**Orthogonality:**
$$\int_{-1}^{1}P_m(x)P_n(x)\,dx = \frac{2}{2n + 1}\,\delta_{mn}.$$

**Special values:** $P_n(1) = 1$, $P_n(-1) = (-1)^n$ (put $x = \pm 1$ in $g$); $P_n(-x) = (-1)^nP_n(x)$; $P_{2k+1}(0) = 0$, $P_{2k}(0) = \frac{(-1)^k(2k)!}{4^k(k!)^2}$; $\lvert P_n(x)\rvert \le 1$ on $[-1, 1]$.

**Legendre series:** $f(x) = \sum c_nP_n(x)$ with $c_n = \frac{2n + 1}{2}\int_{-1}^{1}f(x)P_n(x)\,dx$. A polynomial of degree $m$ has a **finite** expansion (up to $P_m$), obtained more easily by solving from the highest power down: $x^2 = \frac{1}{3}P_0 + \frac{2}{3}P_2$, $x^3 = \frac{3}{5}P_1 + \frac{2}{5}P_3$. For even $f$ only even $n$ appear.

![Legendre and Chebyshev polynomials of degree 0 to 4 on [-1, 1].](fig/polys.png){width=100%}

## 2.4 Chebyshev, Laguerre and Hermite polynomials

| | Chebyshev $T_n$ | Laguerre $L_n$ | Hermite $H_n$ |
|---|---|---|---|
| Interval, weight | $[-1,1]$, $\frac{1}{\sqrt{1-x^2}}$ | $[0,\infty)$, $e^{-x}$ | $\mathbb R$, $e^{-x^2}$ |
| Definition / Rodrigues | $T_n(\cos\theta) = \cos n\theta$ | $\frac{e^x}{n!}\frac{d^n}{dx^n}(x^ne^{-x})$ | $(-1)^ne^{x^2}\frac{d^n}{dx^n}e^{-x^2}$ |
| Generating function | $\frac{1 - xt}{1 - 2xt + t^2} = \sum T_nt^n$ | $\frac{e^{-xt/(1-t)}}{1 - t} = \sum L_nt^n$ | $e^{2xt - t^2} = \sum H_n\frac{t^n}{n!}$ |
| Recurrence | $T_{n+1} = 2xT_n - T_{n-1}$ | $(n+1)L_{n+1} = (2n+1-x)L_n - nL_{n-1}$ | $H_{n+1} = 2xH_n - 2nH_{n-1}$ |
| Derivative | — | $xL_n' = nL_n - nL_{n-1}$ | $H_n' = 2nH_{n-1}$ |
| ODE | $(1-x^2)y'' - xy' + n^2y = 0$ | $xy'' + (1-x)y' + ny = 0$ | $y'' - 2xy' + 2ny = 0$ |
| $\lVert p_n\rVert^2$ | $\pi$ ($n = 0$), $\frac{\pi}{2}$ ($n \ge 1$) | $1$ | $2^nn!\sqrt\pi$ |
| First ones | $1,\ x,\ 2x^2-1,\ 4x^3-3x$ | $1,\ 1-x,\ \frac{x^2-4x+2}{2}$ | $1,\ 2x,\ 4x^2-2,\ 8x^3-12x$ |

**Chebyshev.** Since $T_n(\cos\theta) = \cos n\theta$, a Chebyshev series in $x$ is a cosine series in $\theta$ (substitute $x = \cos\theta$). $\lvert T_n\rvert \le 1$; zeros $x_k = \cos\frac{(2k-1)\pi}{2n}$; extrema $\cos\frac{k\pi}{n}$. **Minimax property:** $2^{1-n}T_n$ is the monic polynomial of degree $n$ with the smallest maximum absolute value on $[-1, 1]$ (namely $2^{1-n}$). Chebyshev expansions give nearly optimal uniform approximations (used in numerical libraries); interpolating at the Chebyshev zeros avoids Runge's phenomenon. Also $U_n$ (second kind, weight $\sqrt{1-x^2}$).

**Laguerre.** Appear in the hydrogen atom and in problems on $[0, \infty)$ (Laplace-type integrals). The Laguerre functions $e^{-x/2}L_n(x)$ are orthonormal on $[0, \infty)$ with weight 1.

**Hermite.** Appear in the quantum harmonic oscillator (eigenfunctions $H_n(x)e^{-x^2/2}$), in probability (the "probabilists'" version $He_n$, weight $e^{-x^2/2}$, $He_{n+1} = xHe_n - nHe_{n-1}$) and as **eigenfunctions of the Fourier transform**: $\mathcal F\{H_n(t)e^{-t^2/2}\} = \sqrt{2\pi}(-i)^nH_n(\omega)e^{-\omega^2/2}$.

**How to derive properties from a generating function:** expand in powers of $t$ to get the first polynomials; differentiate in $t$ to get the recurrence; differentiate in $x$ to get derivative formulas; put special values of $x$ to get $p_n(1)$, $p_n(0)$, etc.

## 2.5 With the computer

```python
import sympy as sp
x, t = sp.symbols("x t")
[sp.expand(sp.legendre(n, x)) for n in range(5)]       # also chebyshevt, laguerre, hermite

# Check the Legendre recurrence for n = 1..6
all(sp.expand((n+1)*sp.legendre(n+1, x) - (2*n+1)*x*sp.legendre(n, x) + n*sp.legendre(n-1, x)) == 0
    for n in range(1, 7))                               # True

# Generating function -> first polynomials
sp.series(1/sp.sqrt(1 - 2*x*t + t**2), t, 0, 4).removeO().collect(t)

# Gram-Schmidt with a weight: reproduces Hermite (up to constants)
def gram_schmidt(w, a, b, N):
    ip = lambda f, g: sp.integrate(f*g*w, (x, a, b))
    phis = []
    for n in range(N):
        p = x**n - sum(ip(x**n, q)/ip(q, q)*q for q in phis)
        phis.append(sp.expand(p))
    return phis
gram_schmidt(sp.exp(-x**2), -sp.oo, sp.oo, 4)          # [1, x, x**2 - 1/2, x**3 - 3x/2]  (= H_n / 2^n)
```

`scipy.special.eval_legendre`, `eval_chebyt`, `eval_laguerre`, `eval_hermite` evaluate them numerically; `numpy.polynomial.legendre.legfit` computes least squares Legendre fits.

# Unit 3 — The Fourier and Laplace Transforms

## 3.1 Integral transforms and kernels

An **integral transform** maps a function $f(t)$ to
$$F(s) = \int_a^b K(s, t)\,f(t)\,dt,$$
where $K$ is the **kernel**. A good transform turns a hard operation (derivative, convolution, PDE) into an easy one (multiplication, algebra) and has an inversion formula.

| Transform | Kernel | Interval |
|---|---|---|
| Fourier | $e^{-i\omega t}$ | $(-\infty, \infty)$ |
| Fourier cosine / sine | $\cos\omega t$, $\sin\omega t$ | $(0, \infty)$ |
| Laplace | $e^{-st}$ | $(0, \infty)$ |
| Mellin | $t^{s-1}$ | $(0, \infty)$ |
| Hankel | $t\,J_\nu(st)$ | $(0, \infty)$ |

## 3.2 The Fourier integral and the Fourier transform

Start from the complex series of a $2L$-periodic $f$, write $\omega_n = n\pi/L$, $\Delta\omega = \pi/L$:

$$
f(x) = \sum_n\left[\frac{1}{2\pi}\int_{-L}^{L}f(t)e^{-i\omega_nt}dt\right]e^{i\omega_nx}\,\Delta\omega \xrightarrow{L \to \infty} \frac{1}{2\pi}\int_{-\infty}^{\infty}\left[\int_{-\infty}^{\infty}f(t)e^{-i\omega t}dt\right]e^{i\omega x}\,d\omega.
$$

The discrete spectrum becomes continuous: non-periodic functions are superpositions of **all** frequencies.

**Theorem 3.1 (Fourier integral theorem).** If $f$ is piecewise smooth on every bounded interval and absolutely integrable ($\int\lvert f\rvert < \infty$), then for every $x$
$$\frac{f(x^+) + f(x^-)}{2} = \frac{1}{2\pi}\int_{-\infty}^{\infty}\hat f(\omega)e^{i\omega x}\,d\omega\quad\text{(principal value)}.$$

Real form: $f(x) = \int_0^\infty\left[A(\omega)\cos\omega x + B(\omega)\sin\omega x\right]d\omega$ with $A(\omega) = \frac{1}{\pi}\int f(t)\cos\omega t\,dt$, $B(\omega) = \frac{1}{\pi}\int f(t)\sin\omega t\,dt$. For even $f$ only the **cosine integral**, for odd $f$ only the **sine integral**, giving the Fourier cosine and sine transforms $\hat f_c(\omega) = \int_0^\infty f(t)\cos\omega t\,dt$, $\hat f_s(\omega) = \int_0^\infty f(t)\sin\omega t\,dt$.

## 3.3 The inversion formula

$$
\hat f(\omega) = \int_{-\infty}^{\infty}f(t)e^{-i\omega t}\,dt\qquad\Longleftrightarrow\qquad f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty}\hat f(\omega)e^{i\omega t}\,d\omega,
$$

valid in the sense of Theorem 3.1. If $\hat f = \hat g$ then $f = g$ (wherever both are continuous): **uniqueness**, which allows using tables in both directions. Inverting a transform directly is also a classical way to **evaluate definite integrals** (e.g. $\int_{-\infty}^{\infty}\frac{\sin a\omega}{\omega}d\omega = \pi$, from the rectangle pulse at $t = 0$).

![The rectangular pulse and its transform: a short pulse in time has a wide spectrum.](fig/rect_sinc.png){width=95%}

## 3.4 Properties of the Fourier transform

Let $\hat f = \mathcal F\{f\}$, $a \in \mathbb R$, $c \ne 0$.

| Property | $f(t)$ | $\hat f(\omega)$ |
|---|---|---|
| Linearity | $\alpha f + \beta g$ | $\alpha\hat f + \beta\hat g$ |
| Time shift | $f(t - a)$ | $e^{-ia\omega}\hat f(\omega)$ |
| Frequency shift (modulation) | $e^{iat}f(t)$ | $\hat f(\omega - a)$ |
| | $f(t)\cos at$ | $\frac{1}{2}\left[\hat f(\omega - a) + \hat f(\omega + a)\right]$ |
| Scaling | $f(ct)$ | $\frac{1}{\lvert c\rvert}\hat f\left(\frac{\omega}{c}\right)$ |
| Conjugation | $\overline{f(t)}$ | $\overline{\hat f(-\omega)}$ |
| Duality (symmetry) | $\hat f(t)$ | $2\pi f(-\omega)$ |
| Derivative | $f'(t)$ | $i\omega\hat f(\omega)$ |
| Multiplication by $t$ | $t\,f(t)$ | $i\,\hat f'(\omega)$ |
| Convolution | $(f * g)(t)$ | $\hat f(\omega)\hat g(\omega)$ |
| Product | $f(t)g(t)$ | $\frac{1}{2\pi}(\hat f * \hat g)(\omega)$ |

**Symmetry:** $f$ real and even ⟹ $\hat f$ real and even; $f$ real and odd ⟹ $\hat f$ purely imaginary and odd; $f$ real ⟹ $\hat f(-\omega) = \overline{\hat f(\omega)}$ (so $\lvert\hat f\rvert$ is even).

**Basic transforms** ($a > 0$):

| $f(t)$ | $\hat f(\omega)$ |
|---|---|
| $1$ for $\lvert t\rvert < a$, $0$ otherwise | $\dfrac{2\sin a\omega}{\omega}$ |
| $1 - \lvert t\rvert$ for $\lvert t\rvert < 1$ (triangle) | $\dfrac{2(1 - \cos\omega)}{\omega^2} = \dfrac{4\sin^2(\omega/2)}{\omega^2}$ |
| $e^{-a\lvert t\rvert}$ | $\dfrac{2a}{a^2 + \omega^2}$ |
| $e^{-at}u(t)$ | $\dfrac{1}{a + i\omega}$ |
| $\dfrac{1}{a^2 + t^2}$ | $\dfrac{\pi}{a}e^{-a\lvert\omega\rvert}$ |
| $e^{-at^2}$ | $\sqrt{\dfrac{\pi}{a}}\,e^{-\omega^2/4a}$ |
| $\dfrac{\sin at}{\pi t}$ | $1$ for $\lvert\omega\rvert < a$, $0$ otherwise |
| $\delta(t - t_0)$ | $e^{-i\omega t_0}$ |
| $1$ | $2\pi\delta(\omega)$ |
| $\cos\omega_0t$ | $\pi[\delta(\omega - \omega_0) + \delta(\omega + \omega_0)]$ |

($u$ is the unit step. The last three are transforms in the sense of distributions.) The Gaussian $e^{-t^2/2}$ is (up to $\sqrt{2\pi}$) its own transform.

**Uncertainty principle.** A function and its transform cannot both be concentrated: $\left(\int t^2\lvert f\rvert^2\right)\left(\int\omega^2\lvert\hat f\rvert^2\right) \ge \frac{\pi}{2}\left(\int\lvert f\rvert^2\right)^2$, with equality only for Gaussians (scaling property: compress in time, expand in frequency).

## 3.5 Parseval's theorem and Plancherel's identity

**Theorem 3.2.** For $f, g \in L^1 \cap L^2$:
$$\int_{-\infty}^{\infty}f(t)\overline{g(t)}\,dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}\hat f(\omega)\overline{\hat g(\omega)}\,d\omega\quad\text{(Parseval)},\qquad \int_{-\infty}^{\infty}\lvert f(t)\rvert^2\,dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}\lvert\hat f(\omega)\rvert^2\,d\omega\quad\text{(Plancherel)}.$$

The total **energy** is the same in time and frequency; $\lvert\hat f(\omega)\rvert^2$ is the **energy spectral density**. Plancherel's theorem extends $\mathcal F$ to all of $L^2$ as a bijection that preserves norms (up to $2\pi$). Use in exercises: evaluate integrals like $\int\frac{\sin^2 a\omega}{\omega^2}d\omega = \pi a$ or $\int\frac{d\omega}{(a^2 + \omega^2)^2} = \frac{\pi}{2a^3}$.

## 3.6 Transforms of derivatives

If $f, f', \dots, f^{(n)}$ are absolutely integrable and $f^{(k)} \to 0$ as $\lvert t\rvert \to \infty$:
$$\mathcal F\{f^{(n)}\} = (i\omega)^n\hat f(\omega).$$
(Integrate by parts; the boundary terms vanish.) Dually, $\mathcal F\{t^nf(t)\} = i^n\hat f^{(n)}(\omega)$.

**Applications**

- **Linear ODEs on the whole line:** $y - y'' = f$ becomes $(1 + \omega^2)\hat y = \hat f$, so $\hat y = \frac{\hat f}{1 + \omega^2}$ and $y = \frac{1}{2}e^{-\lvert t\rvert} * f$ (the Green's function is $\frac{1}{2}e^{-\lvert t\rvert}$).
- **Heat equation on the line:** $u_t = ku_{xx}$, $u(x, 0) = f(x)$. Transforming in $x$: $\hat u_t = -k\omega^2\hat u$, so $\hat u(\omega, t) = \hat f(\omega)e^{-k\omega^2t}$ and
$$u(x, t) = \frac{1}{\sqrt{4\pi kt}}\int_{-\infty}^{\infty}f(y)\,e^{-(x - y)^2/4kt}\,dy\quad\text{(convolution with the heat kernel)}.$$
- **Smoothness ↔ decay:** if $f$ has $n$ integrable derivatives, $\hat f(\omega) = o(\lvert\omega\rvert^{-n})$ (the transform version of 1.9).

## 3.7 The convolution theorem

The **convolution** of $f$ and $g$ is
$$(f * g)(t) = \int_{-\infty}^{\infty}f(\tau)\,g(t - \tau)\,d\tau.$$
It is commutative, associative and bilinear, and $f * \delta = f$.

**Theorem 3.3.** $\mathcal F\{f * g\} = \hat f\,\hat g$, and $\mathcal F\{fg\} = \frac{1}{2\pi}\hat f * \hat g$.

*Proof:* $\int\int f(\tau)g(t - \tau)e^{-i\omega t}\,d\tau\,dt$; substitute $t = \tau + s$ (Fubini): $\int f(\tau)e^{-i\omega\tau}d\tau\int g(s)e^{-i\omega s}ds$. ∎

**Uses:** inverse transforms of products ($\mathcal F^{-1}\{\hat f\hat g\} = f * g$), solving ODEs/PDEs (output = input convolved with the Green's function), and computing convolutions as products (the idea behind fast convolution with the FFT, Unit 4).

## 3.8 The Laplace transform: domain and analyticity

$$
F(s) = \mathcal L\{f\}(s) = \int_0^\infty f(t)\,e^{-st}\,dt,\qquad s = \sigma + i\omega \in \mathbb C.
$$

(See the Laplace transform notes of ED II for tables and properties: shifting theorems, derivatives, step and impulse functions.)

- **Domain:** if $f$ is piecewise continuous and of exponential order $\alpha$ ($\lvert f(t)\rvert \le Me^{\alpha t}$), the integral converges absolutely in the **half-plane** $\operatorname{Re}s > \alpha$. The infimum $\sigma_c$ of such values is the **abscissa of convergence**; the region of convergence is a half-plane $\operatorname{Re}s > \sigma_c$.
- **Analyticity:** $F$ is **analytic** in $\operatorname{Re}s > \sigma_c$, and it may be differentiated under the integral sign: $F'(s) = -\mathcal L\{tf(t)\}$. Its singularities (e.g. poles) lie in $\operatorname{Re}s \le \sigma_c$. Also $F(s) \to 0$ as $\operatorname{Re}s \to \infty$ (so $s$ or $\frac{s^2}{s+1}$ are not Laplace transforms of ordinary functions).
- **Relation with Fourier:** for $f = 0$ when $t < 0$, $F(\sigma + i\omega) = \mathcal F\{f(t)e^{-\sigma t}\}(\omega)$: the Laplace transform is the Fourier transform of $f$ damped by $e^{-\sigma t}$, which is why it exists for growing functions. If $\sigma_c < 0$, then $\hat f(\omega) = F(i\omega)$.
- **Two-sided Laplace transform** $\int_{-\infty}^{\infty}f(t)e^{-st}dt$: its region of convergence is a vertical **strip** $\sigma_1 < \operatorname{Re}s < \sigma_2$ (e.g. for $e^{-\lvert t\rvert}$: $-1 < \operatorname{Re}s < 1$, transform $\frac{2}{1 - s^2}$).

## 3.9 The inversion formula for the Laplace transform

**Theorem 3.4 (Bromwich integral).** If $F = \mathcal L\{f\}$ with abscissa $\sigma_c$, then for any $\gamma > \sigma_c$ and $t > 0$,
$$f(t) = \frac{1}{2\pi i}\int_{\gamma - i\infty}^{\gamma + i\infty}F(s)\,e^{st}\,ds\quad\left(\text{at jumps: } \tfrac{f(t^+) + f(t^-)}{2}\right).$$

It follows from the Fourier inversion formula applied to $f(t)e^{-\gamma t}$. The vertical line (**Bromwich contour**) must lie to the right of all singularities of $F$.

## 3.10 The convolution theorem for the Laplace transform

For functions vanishing on $t < 0$ the convolution is $(f * g)(t) = \int_0^t f(\tau)g(t - \tau)\,d\tau$, and
$$\mathcal L\{f * g\} = F(s)\,G(s).$$
Uses: inverse transforms of products, **Volterra integral equations** $y(t) = h(t) + \int_0^t k(t - \tau)y(\tau)d\tau$ (transform: $Y = H + KY$), and the response of linear systems $y = h * x$ (Unit 5).

## 3.11 The residue theorem applied to Fourier and Laplace transforms

**Residues (review).** At a simple pole $z_0$: $\operatorname{Res} = \lim_{z \to z_0}(z - z_0)F(z)$, or $\frac{P(z_0)}{Q'(z_0)}$ for $F = P/Q$. At a pole of order $m$: $\operatorname{Res} = \frac{1}{(m-1)!}\lim_{z \to z_0}\frac{d^{m-1}}{dz^{m-1}}\left[(z - z_0)^mF(z)\right]$. **Residue theorem:** $\oint_C F = 2\pi i\sum\operatorname{Res}$ (poles inside $C$, counterclockwise).

**Laplace inversion.** Close the Bromwich line with a large arc to the **left**. If $F(s) \to 0$ uniformly on the arc (e.g. $F$ rational with degree of denominator > degree of numerator), the arc contributes nothing (Jordan's lemma), and
$$f(t) = \sum_{\text{all poles } s_k \text{ of } F}\operatorname{Res}\left[F(s)e^{st},\ s_k\right],\quad t > 0.$$
This gives partial fractions automatically, including repeated and complex poles. E.g. $F = \frac{1}{(s^2+1)^2}$: double poles at $\pm i$ give $f(t) = \frac{1}{2}(\sin t - t\cos t)$.

**Fourier integrals of rational functions.** For $\int_{-\infty}^{\infty}R(x)e^{i\omega x}dx$ with $R = P/Q$, $\deg Q \ge \deg P + 1$, no real poles:

- $\omega > 0$: close in the **upper** half-plane (there $\lvert e^{i\omega z}\rvert = e^{-\omega\operatorname{Im}z} \le 1$): $\int = 2\pi i\sum_{\operatorname{Im}z_k > 0}\operatorname{Res}\left[R(z)e^{i\omega z}, z_k\right]$.
- $\omega < 0$: close in the **lower** half-plane: $\int = -2\pi i\sum_{\operatorname{Im}z_k < 0}\operatorname{Res}$.

**Jordan's lemma** guarantees that the arc integral tends to 0. For the transform $\hat f(\omega) = \int f(t)e^{-i\omega t}dt$ the roles of the half-planes are exchanged (close **below** for $\omega > 0$). Example: $\int\frac{e^{i\omega x}}{x^2 + a^2}dx = 2\pi i\frac{e^{-a\omega}}{2ia} = \frac{\pi}{a}e^{-a\omega}$ ($\omega > 0$), hence $\frac{\pi}{a}e^{-a\lvert\omega\rvert}$ for all $\omega$.

## 3.12 With the computer

```python
import sympy as sp
t, w, s = sp.symbols("t omega s", real=True)
a = sp.symbols("a", positive=True)
F = sp.integrate(sp.exp(-a*sp.Abs(t))*sp.exp(-sp.I*w*t), (t, -sp.oo, sp.oo))
sp.simplify(F)                                          # 2a/(a^2 + omega^2) (piecewise output)
sp.fourier_transform(sp.exp(-t**2), t, w)               # careful: SymPy uses e^{-2 pi i x k}!
sp.inverse_laplace_transform((s + 3)/(s*(s + 1)**2), s, t)

s_ = sp.symbols("s")
G = 1/(s_**2 + 1)**2*sp.exp(s_*t)
sum(sp.residue(G, s_, p) for p in (sp.I, -sp.I)).simplify()   # (sin t - t cos t)/2
```

Warning: `sympy.fourier_transform` uses the convention $\int f(x)e^{-2\pi ikx}dx$; to get ours, substitute $k = \omega/2\pi$ (or integrate directly as above).

# Unit 4 — Discrete Transforms and the Fast Fourier Transform

## 4.1 The Fourier transform of a discrete function (DTFT)

For a sequence $x[n]$, $n \in \mathbb Z$ (e.g. samples $x[n] = f(nT_s)$), the **discrete-time Fourier transform** is
$$X(\omega) = \sum_{n=-\infty}^{\infty}x[n]\,e^{-i\omega n},\qquad x[n] = \frac{1}{2\pi}\int_{-\pi}^{\pi}X(\omega)\,e^{i\omega n}\,d\omega.$$

- $X$ is **$2\pi$-periodic** in $\omega$ (frequencies $\omega$ and $\omega + 2\pi$ are indistinguishable for sequences); converges for $\sum\lvert x[n]\rvert < \infty$.
- Properties parallel 3.4: shift $x[n - m] \leftrightarrow e^{-i\omega m}X$, modulation, convolution $\sum_kx[k]y[n - k] \leftrightarrow XY$, Parseval $\sum\lvert x[n]\rvert^2 = \frac{1}{2\pi}\int_{-\pi}^{\pi}\lvert X\rvert^2$.
- Examples: $a^nu[n]$ ($\lvert a\rvert < 1$) $\leftrightarrow \frac{1}{1 - ae^{-i\omega}}$; the rectangle $x[n] = 1$ for $\lvert n\rvert \le M$ $\leftrightarrow \frac{\sin(M + \frac{1}{2})\omega}{\sin\frac{\omega}{2}}$ (the Dirichlet kernel!).

## 4.2 Duality between the DTFT and Fourier series

The DTFT **is** a Fourier series, read backwards: $X(\omega)$ is a $2\pi$-periodic function of $\omega$ whose Fourier coefficients (with the sign convention $e^{-i\omega n}$) are the samples $x[n]$; the inverse DTFT is the coefficient formula.

| | Fourier series | DTFT |
|---|---|---|
| "Time" domain | periodic, continuous $f(x)$ | discrete, aperiodic $x[n]$ |
| "Frequency" domain | discrete, aperiodic $c_n$ | periodic, continuous $X(\omega)$ |

General principle: **discrete in one domain ⟺ periodic in the other**. Hence every theorem about Fourier series (Parseval, convergence, Gibbs, Dirichlet and Fejér kernels) is a theorem about the DTFT. The Fourier transform (continuous ↔ continuous) and the DFT (discrete and periodic ↔ discrete and periodic) complete the picture.

**Sampling.** If $x[n] = f(nT_s)$, the DTFT is the periodized spectrum:
$$X(\omega T_s) = \frac{1}{T_s}\sum_k\hat f\left(\omega - \frac{2\pi k}{T_s}\right).$$
**Sampling theorem (Shannon–Nyquist):** if $\hat f(\omega) = 0$ for $\lvert\omega\rvert > \Omega$ (band-limited) and $\frac{2\pi}{T_s} > 2\Omega$ (sampling rate above twice the highest frequency), the copies do not overlap and $f$ is recovered exactly:
$$f(t) = \sum_nf(nT_s)\,\operatorname{sinc}\left(\frac{t - nT_s}{T_s}\right),\quad \operatorname{sinc}x = \frac{\sin\pi x}{\pi x}.$$
Otherwise the copies overlap: **aliasing** (a frequency $f_0$ above $f_s/2$ appears as $\lvert f_0 - kf_s\rvert$).

## 4.3 The discrete Fourier series and the discrete Fourier transform (DFT)

For an $N$-periodic sequence (or a finite one, $x_0, \dots, x_{N-1}$), with $W_N = e^{-2\pi i/N}$:

$$
X_k = \sum_{n=0}^{N-1}x_n\,W_N^{nk} = \sum_{n=0}^{N-1}x_n\,e^{-2\pi ikn/N},\qquad k = 0, 1, \dots, N - 1.
$$

**Matrix form:** $\mathbf X = F_N\mathbf x$ with $(F_N)_{kn} = W_N^{kn}$. For $N = 4$ ($W_4 = -i$):

$$
F_4 = \begin{pmatrix} 1 & 1 & 1 & 1 \\ 1 & -i & -1 & i \\ 1 & -1 & 1 & -1 \\ 1 & i & -1 & -i \end{pmatrix}.
$$

- $X_k$ samples the DTFT of the finite sequence at $\omega_k = \frac{2\pi k}{N}$.
- For samples taken at rate $f_s$ ($T_s = 1/f_s$), bin $k$ corresponds to the frequency $f_k = \frac{kf_s}{N}$; the **resolution** is $\frac{f_s}{N} = \frac{1}{NT_s}$ (the inverse of the recording length). Bins $k > N/2$ represent negative frequencies $f_k - f_s$.
- $X_k$ is $N$-periodic in $k$; for real $x$, $X_{N-k} = \overline{X_k}$ (only half the spectrum is independent).
- Approximating the Fourier transform: $\hat f\left(\frac{2\pi k}{NT_s}\right) \approx T_s\,X_k$ (for $f$ sampled on $[0, NT_s)$).
- The DFT also approximates Fourier series coefficients: if $x_n = f\left(\frac{2\pi n}{N}\right)$, then $c_k \approx \frac{X_k}{N}$ (trapezoidal rule), with aliasing of high frequencies.

## 4.4 The inverse DFT and cyclic convolution

$$
x_n = \frac{1}{N}\sum_{k=0}^{N-1}X_k\,W_N^{-nk},\qquad F_N^{-1} = \frac{1}{N}\overline{F_N}.
$$

(The columns of $F_N$ are orthogonal: $\sum_{n}W_N^{n(k - j)} = N\delta_{kj}$.)

**Properties**

| Property | Sequence | DFT |
|---|---|---|
| Cyclic shift | $x_{(n - m) \bmod N}$ | $W_N^{km}X_k$ |
| Modulation | $W_N^{-nm}x_n$ | $X_{(k - m) \bmod N}$ |
| Parseval | $\sum\lvert x_n\rvert^2$ | $\frac{1}{N}\sum\lvert X_k\rvert^2$ |
| Cyclic convolution | $(x \circledast y)_n = \sum_{m=0}^{N-1}x_m\,y_{(n - m) \bmod N}$ | $X_kY_k$ |

**Cyclic vs. linear convolution.** The DFT computes **cyclic** convolution (indices wrap around). To obtain the ordinary (linear) convolution of sequences of lengths $L$ and $M$, **zero-pad** both to length $N \ge L + M - 1$; then the cyclic and linear convolutions coincide. With FFTs this costs $O(N\log N)$ instead of $O(LM)$: **fast convolution**.

## 4.5 The fast Fourier transform (FFT)

Computing the DFT directly takes $N^2$ complex multiplications. The **Cooley–Tukey radix-2 FFT** ($N = 2^m$) splits the sum into even and odd indices (**decimation in time**):

$$
X_k = \underbrace{\sum_{r=0}^{N/2-1}x_{2r}W_{N/2}^{rk}}_{E_k} + W_N^k\underbrace{\sum_{r=0}^{N/2-1}x_{2r+1}W_{N/2}^{rk}}_{O_k}.
$$

$E$ and $O$ are DFTs of length $N/2$ (periodic with period $N/2$), and $W_N^{k + N/2} = -W_N^k$, so

$$
X_k = E_k + W_N^kO_k,\qquad X_{k + N/2} = E_k - W_N^kO_k,\qquad k = 0, \dots, \tfrac{N}{2} - 1.
$$

This pair of operations is the **butterfly**. Applying the split recursively ($\log_2N$ stages of $N/2$ butterflies) costs about $\frac{N}{2}\log_2N$ multiplications: for $N = 1024$, about 5 000 instead of about 1 000 000.

- **Bit reversal:** after full decimation, the inputs appear in bit-reversed order (for $N = 8$: $0, 4, 2, 6, 1, 5, 3, 7$); iterative implementations reorder them first and then do the stages in place.
- **Decimation in frequency (Sande–Tukey):** split the *outputs* into even and odd $k$ instead; same cost, bit reversal at the output.
- **Other radices** (4, split-radix) and mixed-radix algorithms handle $N$ not a power of 2 (FFTW, NumPy).

**Example ($N = 4$, $\mathbf x = (1, 2, 3, 4)$).** Even part $(1, 3)$: $E = (4, -2)$. Odd part $(2, 4)$: $O = (6, -2)$. With $W_4^0 = 1$, $W_4^1 = -i$:
$X_0 = 4 + 6 = 10$, $X_1 = -2 + (-i)(-2) = -2 + 2i$, $X_2 = 4 - 6 = -2$, $X_3 = -2 - 2i$.

## 4.6 Two-dimensional discrete and fast transforms

For an $M \times N$ array (an image):
$$X_{kl} = \sum_{m=0}^{M-1}\sum_{n=0}^{N-1}x_{mn}\,e^{-2\pi i(km/M + ln/N)}.$$

It is **separable**: compute the 1-D DFT of every row, then of every column (or $X = F_Mx F_N$ in matrix form). With FFTs the cost is $O(MN\log(MN))$. The low frequencies (near $(0,0)$, or the center after `fftshift`) hold the smooth content of an image, the high ones the edges and noise; **filtering an image** = multiplying its 2-D DFT by a mask and inverting. JPEG compression uses the closely related 2-D **discrete cosine transform** on $8 \times 8$ blocks.

## 4.7 With the computer

```python
import numpy as np

def fft_rec(x):
    """Recursive radix-2 decimation-in-time FFT (len(x) a power of 2)."""
    x = np.asarray(x, complex); N = len(x)
    if N == 1:
        return x
    E, O = fft_rec(x[0::2]), fft_rec(x[1::2])
    W = np.exp(-2j*np.pi*np.arange(N//2)/N)
    return np.concatenate([E + W*O, E - W*O])

x = np.array([1, 2, 3, 4])
fft_rec(x), np.fft.fft(x)                 # both [10, -2+2j, -2, -2-2j]

fs, N = 1000, 1000                        # 1 s sampled at 1 kHz
t = np.arange(N)/fs
sig = np.sin(2*np.pi*50*t) + 0.5*np.sin(2*np.pi*120*t) + 0.8*np.random.randn(N)
X = np.fft.rfft(sig); f = np.fft.rfftfreq(N, 1/fs)
f[np.argsort(np.abs(X))[-2:]]             # the two peaks: 120 and 50 Hz

# Fast linear convolution with zero padding
a, b = np.random.rand(300), np.random.rand(200)
L = len(a) + len(b) - 1
np.allclose(np.fft.ifft(np.fft.fft(a, L)*np.fft.fft(b, L)).real, np.convolve(a, b))   # True
```

![A sum of two sinusoids buried in noise is invisible in time but obvious in the spectrum.](fig/dft.png){width=100%}

# Unit 5 — Applications

## 5.1 Linear systems: frequency spectra, transfer functions and filters

A system $x \mapsto y = \mathcal T[x]$ is **linear and time-invariant** (LTI) if it respects superposition and delaying the input delays the output. Then:

- It is a **convolution** with its **impulse response** $h = \mathcal T[\delta]$: $y(t) = (h * x)(t)$.
- **Complex exponentials are eigenfunctions:** $\mathcal T[e^{i\omega t}] = \hat h(\omega)e^{i\omega t}$. So the system acts in frequency by multiplication: $\hat y(\omega) = H(\omega)\hat x(\omega)$, where $H = \hat h$ is the **frequency response**. $\lvert H(\omega)\rvert$ is the **gain** (amplitude response), $\arg H(\omega)$ the **phase shift**: the input $\cos\omega_0t$ produces $\lvert H(\omega_0)\rvert\cos(\omega_0t + \arg H(\omega_0))$.
- The **transfer function** $H(s) = \mathcal L\{h\}(s) = \frac{Y(s)}{X(s)}$ (zero initial conditions). For a system described by $a_ny^{(n)} + \cdots + a_0y = b_mx^{(m)} + \cdots + b_0x$: $H(s) = \frac{b_ms^m + \cdots + b_0}{a_ns^n + \cdots + a_0}$, and $H(\omega) = H(s)|_{s = i\omega}$.
- **Causal** iff $h(t) = 0$ for $t < 0$. **BIBO stable** iff $\int\lvert h\rvert < \infty$; for rational $H(s)$: all **poles in $\operatorname{Re}s < 0$**.

The **spectrum** of a signal is $\hat x(\omega)$ (amplitude $\lvert\hat x\rvert$ and phase); for periodic signals, the line spectrum $\lvert c_n\rvert$ (Unit 1).

**Filters** are LTI systems designed to keep some frequencies and reject others:

| Filter | Ideal frequency response |
|---|---|
| Low-pass | $H = 1$ for $\lvert\omega\rvert < \omega_c$, $0$ otherwise |
| High-pass | $H = 0$ for $\lvert\omega\rvert < \omega_c$, $1$ otherwise |
| Band-pass | $H = 1$ for $\omega_1 < \lvert\omega\rvert < \omega_2$ |
| Band-stop (notch) | removes a band (e.g. 60 Hz hum) |

The ideal low-pass has $h(t) = \frac{\sin\omega_ct}{\pi t}$: it is **not causal** (it reacts before the input arrives), so real filters only approximate it. **RC low-pass** ($RCy' + y = x$): $H(\omega) = \frac{1}{1 + i\omega RC}$, $h(t) = \frac{1}{RC}e^{-t/RC}u(t)$; gain $\frac{1}{\sqrt{1 + (\omega RC)^2}}$, which equals $\frac{1}{\sqrt 2}$ ($-3$ dB) at the **cutoff** $\omega_c = 1/RC$ and decays like $1/\omega$ (−20 dB per decade). Higher-order designs (Butterworth, Chebyshev — the polynomials of Unit 2!) give sharper cutoffs.

![Frequency response of the RC low-pass filter (logarithmic frequency axis).](fig/rc.png){width=100%}

**Discrete filters.** $y[n] = \sum_kh[k]x[n - k]$ with $H(\omega)$ the DTFT of $h$. Moving average of length $M$: $H(\omega) = \frac{1}{M}\sum_{k=0}^{M-1}e^{-i\omega k}$, $\lvert H\rvert = \left\lvert\frac{\sin(M\omega/2)}{M\sin(\omega/2)}\right\rvert$ (a crude low-pass).

## 5.2 Signal transmission and processing: modulation, identification, noise

**Amplitude modulation (AM).** To transmit a message $m(t)$ band-limited to $\lvert\omega\rvert < W$, multiply it by a carrier $\cos\omega_ct$ with $\omega_c \gg W$:
$$\mathcal F\{m(t)\cos\omega_ct\} = \frac{1}{2}\left[\hat m(\omega - \omega_c) + \hat m(\omega + \omega_c)\right]$$
(the modulation property). The message spectrum is moved to around $\pm\omega_c$; different stations use different carriers (frequency-division multiplexing). **Demodulation:** multiplying again by $\cos\omega_ct$ gives $\frac{1}{2}m(t) + \frac{1}{2}m(t)\cos 2\omega_ct$; a low-pass filter keeps $\frac{1}{2}m(t)$. FM, QAM and OFDM (Wi-Fi, 4G) refine the same idea; OFDM is literally implemented with FFTs.

**Signal identification.** A signal can be identified by its spectral signature: peaks of $\lvert X_k\rvert$ give its frequencies (vibration analysis, speech formants, musical pitch). To detect a **known** waveform $s(t)$ in noise, correlate: the **matched filter** $h(t) = s(-t)$ maximizes the signal-to-noise ratio (radar, sonar, GPS); correlation is computed with FFTs as $\mathcal F^{-1}\{\hat x\overline{\hat s}\}$.

**Noise.** Random fluctuations superposed on the signal. For a stationary random signal with autocorrelation $R(\tau) = E[x(t)x(t + \tau)]$, the **power spectral density** is $S(\omega) = \hat R(\omega)$ (**Wiener–Khinchin theorem**). **White noise** has a flat PSD (all frequencies equally), so its power spreads over the whole band while a useful signal concentrates in a few frequencies: low-pass or band-pass filtering improves the **signal-to-noise ratio** (SNR $= \frac{\text{signal power}}{\text{noise power}}$, often in dB). The **periodogram** $\frac{1}{N}\lvert X_k\rvert^2$ estimates the PSD from data (noisy; Welch's method averages segments).

## 5.3 The wavelet transform

**Limitation of Fourier analysis:** $\hat f(\omega)$ tells *which* frequencies are present but not *when*: the basis $e^{i\omega t}$ extends over all time. Localized events (a click, an edge, a heartbeat) spread over all frequencies.

**Short-time Fourier transform (STFT):** multiply by a window $g(t - b)$ and transform: a time–frequency picture (spectrogram) with a **fixed** resolution; by the uncertainty principle, good time resolution means poor frequency resolution and vice versa.

**Wavelets** use windows whose size adapts to the frequency. Take a **mother wavelet** $\psi$ with zero mean and good localization, and its dilations/translations $\psi_{a,b}(t) = \frac{1}{\sqrt{\lvert a\rvert}}\psi\left(\frac{t - b}{a}\right)$.

**Continuous wavelet transform:**
$$W_f(a, b) = \int_{-\infty}^{\infty}f(t)\,\overline{\psi_{a,b}(t)}\,dt.$$
Small scale $a$: compressed wavelet, high frequency, sharp time resolution. Large $a$: low frequency, broad in time. It is invertible if $\psi$ satisfies the **admissibility condition** $C_\psi = \int\frac{\lvert\hat\psi(\omega)\rvert^2}{\lvert\omega\rvert}d\omega < \infty$ (which forces $\hat\psi(0) = \int\psi = 0$). Examples: Mexican hat $\psi(t) = (1 - t^2)e^{-t^2/2}$ (second derivative of a Gaussian), Morlet (a Gaussian-windowed complex exponential).

**The Haar wavelet and the discrete wavelet transform.** $\psi(t) = 1$ on $[0, \frac{1}{2})$, $-1$ on $[\frac{1}{2}, 1)$, 0 elsewhere; scaling function $\phi = \mathbf 1_{[0,1)}$. The functions $\psi_{j,k}(t) = 2^{j/2}\psi(2^jt - k)$ form an **orthonormal basis** of $L^2(\mathbb R)$. For a signal of length $2^J$, one level of the (unnormalized) Haar transform replaces pairs $(a, b)$ by
$$\text{average } \frac{a + b}{2},\qquad \text{detail } \frac{a - b}{2},$$
and recurses on the averages ($a = \text{avg} + \text{det}$, $b = \text{avg} - \text{det}$ to invert). The orthonormal version divides by $\sqrt 2$ instead of 2 (and preserves energy). Cost $O(N)$, even faster than the FFT.

**Multiresolution analysis:** a sequence of nested approximation spaces $V_0 \subset V_1 \subset \cdots$ (piecewise constants at scale $2^{-j}$ for Haar); the details $W_j$ fill the gap: $V_{j+1} = V_j \oplus W_j$. Smoother orthogonal wavelets with compact support: **Daubechies** (db2, db4, …).

**Uses:** compression (most detail coefficients of a piecewise smooth signal are tiny; set them to zero: JPEG 2000), **denoising** (threshold the details: noise produces small coefficients everywhere, the signal a few large ones), edge detection, time–frequency analysis of non-stationary signals (EEG, seismic data, finance).

![Haar denoising: keeping only detail coefficients above the threshold sigma*sqrt(2 ln N) removes most of the noise and preserves the jumps.](fig/haar.png){width=90%}

## 5.4 Applications in different disciplines

- **Physics and engineering (classical problems).** *Heat in a rod* $u_t = ku_{xx}$, $u(0, t) = u(L, t) = 0$: $u = \sum b_ne^{-k(n\pi/L)^2t}\sin\frac{n\pi x}{L}$, $b_n$ = sine coefficients of the initial temperature (high harmonics die first). *Vibrating string* (normal modes = harmonics), *membranes* (2-D series), *Laplace's equation* in rectangles and disks; the heat equation on the line by the Fourier transform (3.6). Diffraction: the far-field pattern of an aperture is the Fourier transform of the aperture (Fraunhofer); X-ray crystallography reconstructs crystals from Fourier data. Quantum mechanics: position and momentum wave functions are Fourier pairs (Heisenberg uncertainty = 3.4).
- **Statistics and probability.** The **characteristic function** $\varphi_X(t) = E[e^{itX}] = \int e^{itx}f_X(x)dx$ is a Fourier transform of the density: sums of independent variables ↔ products of characteristic functions (convolution theorem); the CLT is proved by showing $\varphi_{\bar Z_n}(t) \to e^{-t^2/2}$; moments are derivatives at 0. **Spectral analysis of time series:** the periodogram detects hidden periodicities; regression on $\cos\frac{2\pi kt}{N}$, $\sin\frac{2\pi kt}{N}$ is equivalent to the DFT. Kernel density estimation is computed with FFTs.
- **Economics and finance.** Seasonal patterns (12-month, 4-quarter cycles) appear as spectral peaks; seasonal adjustment = removing them (filtering). Business-cycle analysis uses band-pass filters (e.g. periods of 6–32 quarters). Option pricing by Fourier methods (Carr–Madan): the price is an inverse Fourier transform of the characteristic function of the log-price.
- **Biology and medicine.** EEG rhythms are defined by frequency bands (delta < 4 Hz, theta 4–8, alpha 8–13, beta 13–30 Hz); heart-rate variability spectra; circadian rhythm detection; protein-coding regions of DNA show a period-3 peak in their spectrum; MRI images are reconstructed with a 2-D inverse FFT; CT uses the Fourier slice theorem.
- **Computing.** Audio (MP3, equalizers), images (JPEG, filtering), polynomial and big-integer multiplication in $O(N\log N)$ with the FFT, spectral methods for PDEs.

## 5.5 With the computer

```python
import numpy as np
from scipy import signal

# RC low-pass applied to a noisy 5 Hz sine (discretized with scipy.signal)
fs = 1000; t = np.arange(0, 2, 1/fs)
x = np.sin(2*np.pi*5*t) + 0.5*np.random.randn(t.size)
RC = 1/(2*np.pi*20)                                 # cutoff 20 Hz
b, a = signal.bilinear([1], [RC, 1], fs)            # H(s) = 1/(RC s + 1)
y = signal.lfilter(b, a, x)

# Orthonormal Haar transform and inverse
def haar(v):
    v = np.asarray(v, float); details = []
    while len(v) > 1:
        details.insert(0, (v[0::2] - v[1::2])/np.sqrt(2))
        v = (v[0::2] + v[1::2])/np.sqrt(2)
    return v, details
def ihaar(a, details):
    v = a.copy()
    for d in details:
        r = np.empty(2*len(v)); r[0::2] = (v + d)/np.sqrt(2); r[1::2] = (v - d)/np.sqrt(2); v = r
    return v
v = np.random.rand(16); a0, ds = haar(v)
np.allclose(ihaar(a0, ds), v)                        # True (perfect reconstruction)
```

`scipy.signal` also provides `butter`, `freqs`/`freqz` (frequency responses), `welch` (PSD) and `spectrogram` (STFT); `PyWavelets` (`pip install PyWavelets`) has `pywt.wavedec` / `pywt.cwt` for Daubechies and continuous wavelets.

# Appendix A — Computer Lab

*Longer, hands-on versions of the computational topics (1.11, 2.5, Unit 4, 5.5). Run the blocks in order in a Jupyter notebook; each block reuses the previous ones.*

```python
import numpy as np, sympy as sp, matplotlib.pyplot as plt
from scipy.integrate import quad
from scipy import signal
```

## A.1 Partial sums, Gibbs, Fejér and convergence rates

```python
def coeffs_complex(f, N, M=4096):
    """c_{-N..N} of a 2pi-periodic f, from M equally spaced samples via the FFT (trapezoidal rule)."""
    x = 2*np.pi*np.arange(M)/M - np.pi            # samples on [-pi, pi)
    c = np.fft.fft(f(x))/M * np.exp(1j*np.pi*np.arange(M))   # correct for the start at -pi
    n = np.arange(-N, N+1)
    return n, c[n % M]

def S_N(n, c, x):
    return np.real(sum(ck*np.exp(1j*nk*x) for nk, ck in zip(n, c)))

def fejer_mean(n, c, x):
    N = n.max()
    return np.real(sum((1 - abs(nk)/(N+1))*ck*np.exp(1j*nk*x) for nk, ck in zip(n, c)))

sq = lambda x: np.where(x >= 0, 1.0, -1.0)
x = np.linspace(-np.pi, np.pi, 20001)
for N in (10, 50, 200):
    n, c = coeffs_complex(sq, N)
    print(N, S_N(n, c, x).max(), fejer_mean(n, c, x).max())
# the max of S_N stays near 1.179 (Gibbs), the Fejer mean never exceeds 1

# Mean square error vs N for a function with a jump and for a continuous one
for f, name in [(sq, "square"), (np.abs, "|x|")]:
    errs = []
    for N in (8, 16, 32, 64):
        n, c = coeffs_complex(f, N)
        errs.append(np.trapezoid((f(x) - S_N(n, c, x))**2, x))
    print(name, np.round(errs, 6))     # square: halves when N doubles (O(1/N)); |x|: /8 (O(1/N^3))
```

## A.2 Orthogonal polynomial approximation

```python
from numpy.polynomial import legendre as Lg, chebyshev as Ch
from math import factorial
xx = np.linspace(-1, 1, 2001); f = np.exp(xx)
for deg in (2, 4, 6):
    taylor = sum(xx**k/factorial(k) for k in range(deg + 1))      # expansion around 0
    cl = Lg.legfit(xx, f, deg)                                    # least squares = Legendre projection
    print(deg, abs(taylor - f).max(), abs(Lg.legval(xx, cl) - f).max())
# the Legendre (orthogonal) approximation beats Taylor of the same degree by a factor 3 (deg 2) to 30 (deg 6)

# Runge's phenomenon: interpolate 1/(1+25x^2) at equispaced vs Chebyshev nodes
g = lambda x: 1/(1 + 25*x**2); n = 15
eq = np.linspace(-1, 1, n); ch = np.cos((2*np.arange(1, n+1) - 1)*np.pi/(2*n))
for nodes, name in [(eq, "equispaced"), (ch, "Chebyshev")]:
    p = np.polyfit(nodes, g(nodes), n - 1)
    print(name, abs(np.polyval(p, xx) - g(xx)).max())   # large vs small
```

## A.3 Fourier transforms numerically

```python
# Approximate the Fourier transform of e^{-|t|} with the FFT and compare with 2/(1+w^2)
T, N = 80.0, 2**14
t = (np.arange(N) - N//2)*(T/N)
f = np.exp(-np.abs(t))
F = np.fft.fftshift(np.fft.fft(np.fft.ifftshift(f)))*(T/N)
w = np.fft.fftshift(np.fft.fftfreq(N, d=T/N))*2*np.pi
mask = np.abs(w) < 10
print(np.abs(F[mask] - 2/(1 + w[mask]**2)).max())       # ~1e-6

# Convolution theorem: rect * rect = triangle
dt = 0.001; tt = np.arange(-2, 2, dt)
rect = (np.abs(tt) < 0.5).astype(float)
tri = np.convolve(rect, rect, mode="same")*dt
print(abs(tri - np.clip(1 - np.abs(tt), 0, None)).max())   # ~1e-3 (discretization)
```

## A.4 DFT, FFT, aliasing and 2-D transforms

```python
import time
for N in (2**10, 2**12):
    x = np.random.rand(N)
    F = np.exp(-2j*np.pi*np.outer(np.arange(N), np.arange(N))/N)
    t0 = time.perf_counter(); X1 = F @ x; t1 = time.perf_counter()
    X2 = np.fft.fft(x); t2 = time.perf_counter()
    print(N, np.allclose(X1, X2), f"matrix {t1-t0:.4f}s  fft {t2-t1:.6f}s")

# Aliasing: a 60 Hz cosine sampled at 100 Hz looks like 40 Hz
fs = 100; n = np.arange(100)
X = np.abs(np.fft.rfft(np.cos(2*np.pi*60*n/fs)))
np.fft.rfftfreq(100, 1/fs)[X.argmax()]                 # 40.0

# 2-D: low-pass filter an image in the frequency domain
img = np.zeros((128, 128)); img[32:96, 32:96] = 1; img += 0.3*np.random.randn(128, 128)
F2 = np.fft.fftshift(np.fft.fft2(img))
ky, kx = np.indices(img.shape) - 64
F2[np.hypot(kx, ky) > 15] = 0                           # keep low frequencies
smooth = np.fft.ifft2(np.fft.ifftshift(F2)).real
plt.subplot(1, 2, 1); plt.imshow(img, cmap="gray"); plt.subplot(1, 2, 2); plt.imshow(smooth, cmap="gray"); plt.show()
```

## A.5 Filters, modulation and wavelets

```python
fs = 8000; t = np.arange(0, 0.05, 1/fs)
m = np.cos(2*np.pi*200*t)                               # message at 200 Hz
s_am = m*np.cos(2*np.pi*2000*t)                         # carrier 2 kHz
f = np.fft.rfftfreq(t.size, 1/fs)
peaks = f[np.argsort(np.abs(np.fft.rfft(s_am)))[-2:]]
sorted(peaks)                                           # [1800, 2200]: carrier +/- message

b, a = signal.butter(4, 500, fs=fs)                     # demodulation: multiply and low-pass
demod = 2*signal.filtfilt(b, a, s_am*np.cos(2*np.pi*2000*t))
np.abs(demod[50:-50] - m[50:-50]).max()                 # small: message recovered

# Haar denoising (haar / ihaar from 5.5)
rng = np.random.default_rng(0); N = 256; tq = np.arange(N)/N
clean = np.where(tq < .3, 1, np.where(tq < .6, -0.5, 0.5))
noisy = clean + 0.15*rng.standard_normal(N)
a0, ds = haar(noisy); thr = 0.15*np.sqrt(2*np.log(N))
den = ihaar(a0, [np.where(np.abs(d) > thr, d, 0) for d in ds])
np.sqrt(np.mean((noisy - clean)**2)), np.sqrt(np.mean((den - clean)**2))   # error drops roughly by half or more
```

# Appendix B — Quick reference

| Topic | Formula |
|---|---|
| Fourier coefficients ($2L$) | $a_n = \frac{1}{L}\int_{-L}^Lf\cos\frac{n\pi x}{L}$, $b_n = \frac{1}{L}\int_{-L}^Lf\sin\frac{n\pi x}{L}$ |
| Complex coefficients | $c_n = \frac{1}{2L}\int_{-L}^Lf\,e^{-in\pi x/L}$ |
| Parseval (series) | $\frac{1}{L}\int_{-L}^L f^2 = \frac{a_0^2}{2} + \sum(a_n^2 + b_n^2)$ |
| Dirichlet theorem | series → $\frac{f(x^+) + f(x^-)}{2}$ |
| Dirichlet / Fejér kernels | $\frac{\sin(N + \frac12)t}{\sin\frac t2}$, $\frac{1}{N+1}\left(\frac{\sin\frac{(N+1)t}{2}}{\sin\frac t2}\right)^2$ |
| Generalized coefficients | $c_n = \langle f, \varphi_n\rangle_w / \lVert\varphi_n\rVert_w^2$ |
| Legendre | $\int_{-1}^1 P_n^2 = \frac{2}{2n+1}$; $(n+1)P_{n+1} = (2n+1)xP_n - nP_{n-1}$ |
| Fourier transform | $\hat f = \int fe^{-i\omega t}$, $f = \frac{1}{2\pi}\int\hat fe^{i\omega t}$ |
| Plancherel | $\int\lvert f\rvert^2 = \frac{1}{2\pi}\int\lvert\hat f\rvert^2$ |
| Derivative / convolution | $\mathcal F\{f'\} = i\omega\hat f$; $\mathcal F\{f*g\} = \hat f\hat g$ |
| Bromwich / residues | $f(t) = \sum\operatorname{Res}[F(s)e^{st}]$ |
| DFT / IDFT | $X_k = \sum x_nW_N^{nk}$, $x_n = \frac1N\sum X_kW_N^{-nk}$, $W_N = e^{-2\pi i/N}$ |
| FFT butterfly | $X_k = E_k + W_N^kO_k$, $X_{k+N/2} = E_k - W_N^kO_k$ |
| LTI system | $y = h * x$, $\hat y = H\hat x$, $H(s) = Y/X$ |

**Python / Mathematica equivalents**

| Task | Python | Mathematica |
|---|---|---|
| Fourier series | `sympy.fourier_series` | `FourierSeries`, `FourierCoefficient` |
| Fourier transform | `sympy.integrate` (own convention) | `FourierTransform[f, t, w, FourierParameters -> {1, -1}]` |
| Laplace inverse | `sympy.inverse_laplace_transform` | `InverseLaplaceTransform` |
| Orthogonal polynomials | `sympy.legendre`, `chebyshevt`, `laguerre`, `hermite` | `LegendreP`, `ChebyshevT`, `LaguerreL`, `HermiteH` |
| DFT / FFT | `numpy.fft.fft`, `fft2` | `Fourier` (note its normalization) |
| Filters | `scipy.signal` | `ButterworthFilterModel`, `LowpassFilter` |
| Wavelets | `pywt` | `DiscreteWaveletTransform`, `ContinuousWaveletTransform` |

# Appendix C — Glossary English–Spanish

| English | Spanish |
|---|---|
| periodic function, fundamental period | función periódica, periodo fundamental |
| piecewise smooth | suave (diferenciable) por tramos |
| half-range expansion | desarrollo de medio rango |
| mean square error | error cuadrático medio |
| Dirichlet / Fejér kernel | núcleo de Dirichlet / de Fejér |
| Cesàro summability | sumabilidad de Cesàro |
| principle of localization | principio de localización |
| orthogonal polynomials, weight | polinomios ortogonales, función de peso |
| generating function, recurrence | función generatriz, fórmula de recurrencia |
| integral transform, kernel | transformada integral, núcleo |
| convolution | convolución |
| region (abscissa) of convergence | región (abscisa) de convergencia |
| Bromwich integral, residue | integral de Bromwich, residuo |
| discrete-time Fourier transform | transformada de Fourier en tiempo discreto |
| cyclic convolution, zero padding | convolución cíclica, relleno con ceros |
| fast Fourier transform, decimation, butterfly | transformada rápida, diezmado, mariposa |
| sampling, aliasing | muestreo, solapamiento (aliasing) |
| impulse response, transfer function | respuesta al impulso, función de transferencia |
| low-pass filter, cutoff frequency | filtro pasa-bajas, frecuencia de corte |
| amplitude modulation, carrier | modulación de amplitud, portadora |
| noise, power spectral density | ruido, densidad espectral de potencia |
| wavelet, mother wavelet, scale | ondícula (wavelet), wavelet madre, escala |
