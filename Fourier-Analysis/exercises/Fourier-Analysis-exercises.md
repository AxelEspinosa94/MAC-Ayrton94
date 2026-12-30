
---
title: "Fourier Analysis — Exercises"
subtitle: "Extraordinary-exam level · Units 1–5 · with [PY] computer exercises"
author: "Análisis de Fourier · MAC, FES Acatlán"
---

> **How to use this set.** Exercises without a tag are meant to be solved **by hand**, at the level of an extraordinary exam (show every step). Exercises marked **[PY]** are computer exercises in Python (NumPy/SciPy/SymPy); they verify, extend or visualize the hand results. Exercises marked $\star$ are harder. Convention: $\hat f(\omega) = \int_{-\infty}^{\infty}f(t)e^{-i\omega t}dt$; the DFT is $X_k = \sum_{n=0}^{N-1}x_ne^{-2\pi ikn/N}$. Full solutions are in the companion file.

# Unit 1 — Fourier Series

**1.1** Find the fundamental period, or show that the function is not periodic:
(a) $\sin 3x + \cos 2x$; (b) $\sin^2x$; (c) $\cos{\frac{x}{2}} + \sin{\frac{x}{3}}$; (d) $\sin{x} + \sin{\sqrt{2x}}$; (e) $\lvert\sin x\rvert$.

(a) $f(x+T)= \sin{(3(x+T))} + \cos{(2(x+T))}=\sin{(3x+3T)} + \cos{(2x+2T)}$

$\sin{(3x)}$ has a period $\frac{2}{3}\pi$, while $\cos{(2x)}$ has period $m\pi$, since $m$ must be positive it can be 2 which is shared with $\sin$, therefore $T=2\pi$

(b) $\sin{(x+T)}^{2}$, where $\sin$ has a period of $\pi$, therefore $T=\pi$

(c) Periods $4\pi$ and $6\pi$; least common multiple **$T = 12\pi$.**

(d) Periods $2\pi$ and $\sqrt2\pi$, ratio $\sqrt2$ irrational: **not periodic.** (If $T$ were a period of $h = \sin x + \sin\sqrt2x$, it would also be a period of $h'' = -\sin x - 2\sin\sqrt2x$, hence of $h + h'' = -\sin\sqrt2x$ and of $2h + h'' = \sin x$. So $T \in \sqrt2\pi\mathbb Z$ and $T \in 2\pi\mathbb Z$, impossible for $T \ne 0$ because $\sqrt2$ is irrational.)

(e) $\lvert\sin(x + \pi)\rvert = \lvert-\sin x\rvert = \lvert\sin x\rvert$, and no smaller $T > 0$ works ($\lvert\sin x\rvert$ vanishes only at multiples of $\pi$): **$T = \pi$.**

---

**1.2** Prove that if $f$ is $T$-periodic and integrable, then $\int_a^{a+T}f(x)\,dx = \int_0^Tf(x)\,dx$ for every $a$.

Let $a = kT + r$ with $k \in \mathbb Z$, $0 \le r < T$. Then

$$
\int_a^{a+T}f = \int_a^{(k+1)T}f + \int_{(k+1)T}^{a+T}f
$$

In the second integral let $x = y + T$: 

$$
\int_{kT}^{a}f(y + T)dy = \int_{kT}^a f(y)dy
$$

Because f is T-periodic

So the total is $\int_{kT}^{(k+1)T}f$, and with $x = y + kT$ this equals $\int_0^Tf$. ∎

---

**1.3** Prove the orthogonality relation $\int_{-\pi}^{\pi}\sin mx\sin nx\,dx = \pi\delta_{mn}$ for integers $m, n \ge 1$.

$$
\sin mx\sin nx = \frac12[\cos(m - n)x - \cos(m + n)x]
$$

For $m \ne n$ both $m - n$ and $m + n$ are nonzero integers and 

$$
\int_{-\pi}^{\pi}\cos kx\,dx = \left[\frac{\sin kx}{k}\right]_{-\pi}^{\pi} = 0
$$

so the integral is 0. For $m = n$: 

$$
\frac12\int_{-\pi}^{\pi}(1 - \cos 2nx)dx = \pi
$$

---

**1.4** Find the Fourier series on $(-\pi, \pi)$ of $f(x) = x$. To what value does the series converge at $x = \pi$? Use the series at $x = \frac{\pi}{2}$ to obtain the Leibniz series $1 - \frac13 + \frac15 - \cdots$.

$f(x) = x$ is odd, so $a_n = 0$ and

$$
b_n = \frac{2}{\pi}\int_0^\pi x\sin nx\,dx = \frac2\pi\left[-\frac{x\cos nx}{n} + \frac{\sin nx}{n^2}\right]_0^\pi = \frac2\pi\cdot\frac{-\pi(-1)^n}{n} = \frac{2(-1)^{n+1}}{n}
$$

$$
x \sim 2\sum_{n=1}^\infty\frac{(-1)^{n+1}}{n}\sin nx = 2\left(\sin x - \frac{\sin 2x}{2} + \frac{\sin 3x}{3} - \cdots\right)
$$

At $x = \pi$ the periodic extension jumps from $\pi$ to $-\pi$; by Dirichlet's theorem the series converges to the midpoint $\frac{\pi + (-\pi)}{2} = 0$ (indeed every term is $\sin n\pi = 0$).

At $x = \frac\pi2$ (point of continuity): $\sin\frac{n\pi}{2} = 0, 1, 0, -1, \dots$ for $n$ even, $1 \bmod 4$, $3 \bmod 4$. Only odd $n = 2k - 1$ survive, with $(-1)^{n+1} = 1$ and $\sin\frac{(2k-1)\pi}{2} = (-1)^{k+1}$:

$$
\frac\pi2 = 2\left(1 - \frac13 + \frac15 - \cdots\right)\ \Longrightarrow\ 1 - \frac13 + \frac15 - \cdots = \frac\pi4
$$

---

**1.5** Find the Fourier series of $f(x) = x^2$ on $[-\pi, \pi]$, extended $2\pi$-periodically. Use it to prove
$$\sum_{n=1}^{\infty}\frac{1}{n^2} = \frac{\pi^2}{6},\qquad \sum_{n=1}^{\infty}\frac{(-1)^{n+1}}{n^2} = \frac{\pi^2}{12}.$$

$x^2$ is even: $b_n = 0$, 

$$
a_0 = \frac2\pi\int_0^\pi x^2dx = \frac{2\pi^2}{3}
$$

and integrating by parts twice (tabular method):

$$
a_n = \frac2\pi\int_0^\pi x^2\cos nx\,dx = \frac2\pi\left[\frac{x^2\sin nx}{n} + \frac{2x\cos nx}{n^2} - \frac{2\sin nx}{n^3}\right]_0^\pi = \frac2\pi\cdot\frac{2\pi(-1)^n}{n^2} = \frac{4(-1)^n}{n^2}
$$

$$
x^2 = \frac{\pi^2}{3} + 4\sum_{n=1}^\infty\frac{(-1)^n}{n^2}\cos nx,\qquad -\pi \le x \le \pi
$$

Equality holds everywhere because the periodic extension is continuous and piecewise smooth (Theorem 1.7).

- At $x = \pi$: $\cos n\pi = (-1)^n$, so $\pi^2 = \frac{\pi^2}{3} + 4\sum\frac{1}{n^2}$, giving $\sum\frac1{n^2} = \frac{\pi^2}{6}$.
- At $x = 0$: $0 = \frac{\pi^2}{3} + 4\sum\frac{(-1)^n}{n^2}$, giving $\sum\frac{(-1)^{n+1}}{n^2} = \frac{\pi^2}{12}$.

---

**1.6** Find the Fourier series of $f(x) = \lvert x\rvert$ on $[-\pi, \pi]$. Does it converge uniformly? Why? Deduce $\sum_{k=1}^{\infty}\frac{1}{(2k-1)^2} = \frac{\pi^2}{8}$.

$\lvert x\rvert$ is even: $a_0 = \frac2\pi\int_0^\pi x\,dx = \pi$, and

$$
a_n = \frac2\pi\int_0^\pi x\cos nx\,dx = \frac2\pi\left[\frac{x\sin nx}{n} + \frac{\cos nx}{n^2}\right]_0^\pi = \frac{2((-1)^n - 1)}{\pi n^2} = \begin{cases} -\frac{4}{\pi n^2}, & n\text{ odd} \\ 0, & n\text{ even}\end{cases}
$$

$$
\lvert x\rvert = \frac\pi2 - \frac4\pi\sum_{k=1}^\infty\frac{\cos(2k-1)x}{(2k-1)^2}
$$

**Uniform convergence: yes.** The periodic extension is continuous (no jump at $\pm\pi$ because $\lvert-\pi\rvert = \lvert\pi\rvert$) and piecewise smooth (Theorem 1.7); alternatively, Weierstrass M-test with $M_k = \frac{4}{\pi(2k-1)^2}$.

At $x = 0$: 

$0 = \frac\pi2 - \frac4\pi\sum\frac1{(2k-1)^2}$, so $\sum\frac{1}{(2k-1)^2} = \frac{\pi^2}{8}$

---

**1.7** Let $f(x) = x$ for $0 < x < 2$, extended with period 2 (sawtooth). Find its Fourier series and sketch the function to which the series converges on $[-2, 4]$.

Period $2L = 2$, $L = 1$; integrate over $(0, 2)$:

$a_0 = \int_{0}^{2}x\,dx = 2$; 

$$
a_n = \int_0^2x\cos n\pi x\,dx = \left[\frac{x\sin n\pi x}{n\pi} + \frac{\cos n\pi x}{n^2\pi^2}\right]_0^2 = 0
$$

$$
b_n = \int_0^2x\sin n\pi x\,dx = \left[-\frac{x\cos n\pi x}{n\pi} + \frac{\sin n\pi x}{n^2\pi^2}\right]_0^2 = -\frac{2}{n\pi}
$$

$$
f(x) \sim 1 - \frac2\pi\sum_{n=1}^\infty\frac{\sin n\pi x}{n}
$$

(Check: $f - 1$ is odd about $x = 1$.) The sum is the sawtooth rising from 0 to 2 on each interval $(2k, 2k + 2)$, and at the jumps $x = 0, \pm2, 4$ it equals the midpoint **1**. On $[-2, 4]$: three "teeth" $(-2, 0), (0, 2), (2, 4)$ with value 1 at $x = -2, 0, 2, 4$.

---

**1.8** Let $f(x) = \sin x$ on $(0, \pi)$.
(a) Find its half-range **cosine** series.

Even extension: $\lvert\sin x\rvert$ on $(-\pi, \pi)$. $a_0 = \frac2\pi\int_0^\pi\sin x\,dx = \frac4\pi$. For $n \ne 1$, using $\sin x\cos nx = \frac12[\sin(1+n)x + \sin(1-n)x]$:

$$
a_n = \frac1\pi\int_0^\pi[\sin(1+n)x + \sin(1-n)x]dx = \frac1\pi\left[\frac{1 - (-1)^{n+1}}{1+n} + \frac{1 - (-1)^{n+1}}{1-n}\right] = \frac{2(1 + (-1)^n)}{\pi(1 - n^2)}
$$

For $n$ odd ($n \ne 1$) this is 0, and $a_1 = \frac2\pi\int_0^\pi\sin x\cos x\,dx = 0$. For $n = 2k$: $a_{2k} = \frac{4}{\pi(1 - 4k^2)}$.

$$
\sin x = \frac2\pi - \frac4\pi\sum_{k=1}^\infty\frac{\cos 2kx}{4k^2 - 1},\qquad 0 \le x \le \pi
$$

(b) What is its half-range **sine** series? (No integrals needed: explain.)

The odd extension of $\sin x$ from $(0, \pi)$ is $\sin x$ itself, which is already a (one-term) sine series. By uniqueness the sine series is just $\sin x$: $b_1 = 1$, $b_n = 0$ for $n \ge 2$.

(c) Sketch both extensions on $(-2\pi, 2\pi)$.

The even extension is $\lvert\sin x\rvert$ (arches, period $\pi$, corners at multiples of $\pi$); the odd extension is $\sin x$ (smooth, period $2\pi$).

---

**1.9** Find the half-range cosine and sine series of $f(x) = x$ on $(0, \pi)$. Which converges faster, and why?

*Cosine series* (even extension $= \lvert x\rvert$): from 1.6, $x = \frac\pi2 - \frac4\pi\sum\frac{\cos(2k-1)x}{(2k-1)^2}$.

*Sine series* (odd extension $= x$): from 1.4, $x = 2\sum\frac{(-1)^{n+1}}{n}\sin nx$.

The cosine series converges faster (coefficients $O(1/n^2)$, uniformly on $[0, \pi]$) because the even extension is **continuous**; the odd extension jumps at $x = \pm\pi$ (from $\pi$ to $-\pi$), so its coefficients are only $O(1/n)$, it converges to 0 at $x = \pi$ and shows the Gibbs phenomenon there.

---

**1.10** Use the uniqueness theorem (no integrals) to write the Fourier series of

(a) $\sin^3x$

$\sin 3x = 3\sin x - 4\sin^3x$, so $\sin^3x = \frac34\sin x - \frac14\sin 3x$.

(b) $\cos^4x$

$$
\cos^4x=\frac{1}{4}\left(1+2\cos{(2x)}+\frac{1}{2}(1+\cos{(4x)})\right)
$$

(c) $\sin x\cos 2x$

$$
\sin x\cos 2x = \frac12[\sin 3x + \sin(-x)] = -\frac12\sin x + \frac12\sin 3x
$$

By the uniqueness theorem these finite sums **are** the Fourier series.

---

**1.11** Apply Parseval's identity to the series of 1.5 to show $\sum\frac{1}{n^4} = \frac{\pi^4}{90}$.

With $a_0 = \frac{2\pi^2}{3}$, $a_n = \frac{4(-1)^n}{n^2}$, $b_n = 0$, and $\frac1\pi\int_{-\pi}^{\pi}x^4dx = \frac{2\pi^4}{5}$:

$$
\frac{2\pi^4}{5} = \frac12\cdot\frac{4\pi^4}{9} + \sum\frac{16}{n^4}\ \Longrightarrow\ 16\sum\frac1{n^4} = \frac{2\pi^4}{5} - \frac{2\pi^4}{9} = \frac{8\pi^4}{45}\ \Longrightarrow\ \sum\frac1{n^4} = \frac{\pi^4}{90}
$$

---

**1.12** For the square wave $f(x) = \operatorname{sgn}(x)$ on $(-\pi, \pi)$, compute the mean square error $E_N = \int_{-\pi}^{\pi}(f - S_N)^2dx$ for $N = 1$ and $N = 3$. Which trigonometric polynomial of degree 1 is closest to $f$ in mean square?

Coefficients: $b_n = \frac{4}{\pi n}$ for odd $n$, 0 otherwise; $\int_{-\pi}^{\pi}f^2 = 2\pi$. By the error formula $E_N = \int f^2 - \pi\sum_{n \le N}(a_n^2 + b_n^2)$:

$$
E_1 = 2\pi - \pi\cdot\frac{16}{\pi^2} = 2\pi - \frac{16}{\pi} \approx 1.190,\qquad E_3 = 2\pi - \frac{16}{\pi}\left(1 + \frac19\right) = 2\pi - \frac{160}{9\pi} \approx 0.624
$$

($E_2 = E_1$ because $b_2 = 0$.) The best degree-1 trigonometric polynomial in mean square is the partial sum $S_1(x) = \frac4\pi\sin x$.

---

**1.13** Find the complex Fourier series of $f(x) = e^x$ on $(-\pi, \pi)$. Then, using Parseval, show that

$$
\sum_{n=-\infty}^{\infty}\frac{1}{1 + n^2} = \pi\coth\pi
$$

$$
c_n = \frac1{2\pi}\int_{-\pi}^{\pi}e^{x}e^{-inx}dx = \frac{1}{2\pi}\left[\frac{e^{(1-in)x}}{1 - in}\right]_{-\pi}^{\pi} = \frac{e^\pi(-1)^n - e^{-\pi}(-1)^n}{2\pi(1 - in)} = \frac{(-1)^n\sinh\pi}{\pi(1 - in)}
$$

(using $e^{\mp in\pi} = (-1)^n$). So

$$
e^x \sim \frac{\sinh\pi}{\pi}\sum_{n=-\infty}^{\infty}\frac{(-1)^n}{1 - in}e^{inx} = \frac{\sinh\pi}{\pi}\sum_n\frac{(-1)^n(1 + in)}{1 + n^2}e^{inx}
$$

Parseval: $\frac1{2\pi}\int_{-\pi}^{\pi}e^{2x}dx = \frac{\sinh 2\pi}{2\pi} = \frac{\sinh\pi\cosh\pi}{\pi}$, and $\sum\lvert c_n\rvert^2 = \frac{\sinh^2\pi}{\pi^2}\sum\frac1{1 + n^2}$. Equating:

$$
\sum_{n=-\infty}^\infty\frac1{1 + n^2} = \frac{\pi\cosh\pi}{\sinh\pi} = \pi\coth\pi \approx 3.1533
$$

---

**1.14** (a) Prove the closed form of the Dirichlet kernel: $D_N(t) = \sum_{n=-N}^Ne^{int} = \dfrac{\sin(N + \frac12)t}{\sin\frac t2}$.

Geometric sum with ratio $e^{it}$: $D_N = e^{-iNt}\frac{e^{i(2N+1)t} - 1}{e^{it} - 1}$. Multiply numerator and denominator by $e^{-it/2}$: $D_N = \frac{e^{i(N + \frac12)t} - e^{-i(N + \frac12)t}}{e^{it/2} - e^{-it/2}} = \frac{\sin(N + \frac12)t}{\sin\frac t2}$.

(b) Prove that $\frac{1}{2\pi}\int_{-\pi}^{\pi}D_N(t)\,dt = 1$.

$$
\frac1{2\pi}\int_{-\pi}^{\pi}\left(1 + 2\sum_{n=1}^N\cos nt\right)dt = \frac{2\pi}{2\pi} + 0 = 1
$$

(c) $\star$ Prove that $\sum_{k=0}^{N}D_k(t) = \dfrac{\sin^2\frac{(N+1)t}{2}}{\sin^2\frac t2}$, and conclude that $F_N \ge 0$.

$$
\sum_{k=0}^N\sin\frac t2\sin(k + \frac12)t = \frac12\sum_{k=0}^{N}[\cos kt - \cos(k+1)t] = \frac12[1 - \cos(N+1)t] = \sin^2\frac{(N+1)t}{2}
$$ 

Dividing by $\sin^2\frac t2$ gives the formula; then $F_N = \frac1{N+1}\sum D_k$ is a square divided by $N + 1$, so $F_N \ge 0$. ∎

---

**1.15** Compute the Fejér means $\sigma_N$ of the series of $f(x) = \cos x + \cos 2x$ for $N = 1, 2, 3$, and check that $\sigma_N \to f$.

For a cosine series, 

$$
\sigma_N = \frac{a_0}2 + \sum_{n=1}^N\left(1 - \frac{n}{N+1}\right)a_n\cos nx
$$

Here $a_1 = a_2 = 1$:

$$
\begin{aligned}
\sigma_1 = \frac12\cos x \\
\sigma_2 = \frac23\cos x + \frac13\cos 2x \\
\sigma_3 = \frac34\cos x + \frac12\cos 2x
\end{aligned}
$$

in general ($N \ge 2$) 

$$
\sigma_N = \frac{N}{N+1}\cos x + \frac{N - 1}{N + 1}\cos 2x \to \cos x + \cos 2x
$$ 

uniformly, as Fejér's theorem predicts (the partial sums equal $f$ from $N = 2$ on, while the means approach it more slowly, at rate $O(1/N)$).

---

**1.16** (a) Verify the Riemann–Lebesgue lemma directly for $f(x) = x$ on $[0, 1]$: compute $\int_0^1x\sin\lambda x\,dx$ and its limit as $\lambda \to \infty$.

$$
\int_0^1x\sin\lambda x\,dx = \left[-\frac{x\cos\lambda x}{\lambda} + \frac{\sin\lambda x}{\lambda^2}\right]_0^1 = -\frac{\cos\lambda}{\lambda} + \frac{\sin\lambda}{\lambda^2}
$$

whose absolute value is at most $\frac1\lambda + \frac1{\lambda^2} \to 0$.

(b) Can $\sum_{n=1}^{\infty}\sin nx$ be the Fourier series of an integrable function? Why?

No. Its coefficients are $b_n = 1$, which do not tend to 0; by the Riemann–Lebesgue lemma the coefficients of any integrable function tend to 0. (Bessel's inequality also rules it out for square-integrable functions.)

---

**1.17** Let $f$ be the $2\pi$-periodic function with $f(x) = 0$ on $(-\pi, 0)$ and $f(x) = x$ on $[0, \pi)$.
(a) Find its Fourier series.

$a_0 = \frac1\pi\int_0^\pi x\,dx = \frac\pi2$; 

$$
a_n = \frac1\pi\int_0^\pi x\cos nx\,dx = \frac{(-1)^n - 1}{\pi n^2}
$$ 

$$
b_n = \frac1\pi\int_0^\pi x\sin nx\,dx = \frac{(-1)^{n+1}}{n}
$$

$$
f(x) \sim \frac\pi4 + \sum_{n=1}^\infty\left[\frac{(-1)^n - 1}{\pi n^2}\cos nx + \frac{(-1)^{n+1}}{n}\sin nx\right] = \frac\pi4 - \frac2\pi\sum_{k}\frac{\cos(2k-1)x}{(2k-1)^2} + \sum_n\frac{(-1)^{n+1}}n\sin nx
$$

(b) State to which value the series converges at $x = 0$, $x = \pi$ and $x = \frac{\pi}{2}$ (justify with the convergence theorem).

$f$ is piecewise smooth, so Dirichlet's theorem applies. 

At $x = 0$, $f$ is continuous ($f(0^-) = f(0^+) = 0$): the series gives **0**. 

At $x = \pi$ the extension jumps from $\pi$ to $f(-\pi^+) = 0$: the series gives $\frac{\pi + 0}{2}$, that is, **$\frac\pi2$**. 

At $x = \frac\pi2$ ($f$ continuous): **$\frac\pi2$**.

(c) Without computing anything, say whether the coefficients decay like $1/n$ or $1/n^2$.

The periodic extension has a jump (at $x = \pi$), so the coefficients decay like $1/n$ (visible in $b_n$).

---

**1.18** $\star$ (Localization) Let $f(x) = x^2$ on $[-\pi, \pi]$ and $g$ a $2\pi$-periodic function equal to $x^2$ on $(-\frac12, \frac12)$ but arbitrary (piecewise smooth) elsewhere. What can you say about the Fourier series of $g$ at $x = 0$ and at $x = \frac14$? Are the coefficients of $f$ and $g$ equal?

$f$ and $g$ coincide on $(-\frac12, \frac12)$, a neighborhood of $0$ and of $\frac14$. By the principle of localization, the Fourier series of $g$ at $x = 0$ and $x = \frac14$ behaves as the series of $f$: it converges to $f(0) = 0$ and $f(\frac14) = \frac1{16}$. The coefficients are, in general, **different** (they depend on the values on the whole period); only the limit of the partial sums at those points is the same.

---

**1.19** Find the double Fourier series of $f(x, y) = xy$ on $(-\pi, \pi)^2$.

$f(x, y) = x\cdot y$ is separable and odd in each variable, so only $\sin mx\sin ny$ terms appear, with coefficient 

$$\frac{1}{\pi^2}\iint xy\sin mx\sin ny = \left(\frac1\pi\int x\sin mx\right)\left(\frac1\pi\int y\sin ny\right) = \frac{2(-1)^{m+1}}{m}\cdot\frac{2(-1)^{n+1}}{n}
$$

$$
xy \sim 4\sum_{m=1}^\infty\sum_{n=1}^\infty\frac{(-1)^{m+n}}{mn}\sin mx\sin ny
$$

---

**1.20** Find the double sine series of $f(x, y) = 1$ on $(0, \pi) \times (0, \pi)$.

$B_{mn} = \frac4{\pi^2}\int_0^\pi\sin mx\,dx\int_0^\pi\sin ny\,dy = \frac4{\pi^2}\cdot\frac{1 - (-1)^m}{m}\cdot\frac{1 - (-1)^n}{n}$:
$$1 = \frac{16}{\pi^2}\sum_{m,n\text{ odd}}\frac{\sin mx\sin ny}{mn},\qquad 0 < x, y < \pi.$$
(It is the product of the 1-D square-wave series $\frac4\pi\sum_{\text{odd}}\frac{\sin mx}{m}$ in $x$ and in $y$.)

---

**1.21** [PY] Compute numerically $a_0, \dots, a_5$ for $f(x) = x^2$ on $[-\pi, \pi]$ with `scipy.integrate.quad` and compare with your answer to 1.5.

**1.22** [PY] For the square wave, compute $\max S_N$ on $(0, \frac{\pi}{2})$ and its location for $N = 11, 51, 201, 1001$. Compare the location with $\frac{\pi}{N + 1}$ and the value with $\frac{2}{\pi}\operatorname{Si}(\pi) \approx 1.1790$. What does this say about uniform convergence?

**1.23** [PY] Check numerically the sums $\zeta(2)$, $\zeta(4)$ and $\sum_{n \in \mathbb Z}\frac{1}{1 + n^2}$ obtained in 1.5, 1.11 and 1.13. How large is the error with $10^6$ terms? Explain the size of the error.

# Unit 2 — Orthogonal Polynomials

**2.1** Apply Gram–Schmidt to $1, x, x^2$ on $[-1, 1]$ with weight $w = 1$. Compare the result with $P_0, P_1, P_2$.

$\varphi_0 = 1$, $\lVert\varphi_0\rVert^2 = 2$.

$\varphi_1 = x - \frac{\langle x, 1\rangle}{2}\cdot 1 = x$ (since $\int_{-1}^1x = 0$); $\lVert\varphi_1\rVert^2 = \frac23$.

$\varphi_2 = x^2 - \frac{\langle x^2, 1\rangle}{2} - \frac{\langle x^2, x\rangle}{2/3}x = x^2 - \frac{2/3}{2} - 0 = x^2 - \frac13$.

Comparison: $P_0 = \varphi_0$, $P_1 = \varphi_1$, $P_2 = \frac32\varphi_2 = \frac12(3x^2 - 1)$. Gram–Schmidt gives the Legendre polynomials up to the normalization $P_n(1) = 1$.

---

**2.2** Find the generalized Fourier coefficients of $f(x) = \lvert x\rvert$ in the Legendre polynomials up to $P_4$, and write the best approximation of degree 4 in mean square.

$\lvert x\rvert$ is even, so only even $n$: 

$$
c_n = \frac{2n+1}{2}\int_{-1}^1\lvert x\rvert P_n = (2n + 1)\int_0^1xP_n\,dx
$$

- $c_0 = \int_0^1x\,dx = \frac12$.
- $c_2 = 5\int_0^1x\cdot\frac{3x^2 - 1}{2}dx = \frac52\left(\frac34 - \frac12\right) = \frac58$.
- $c_4 = 9\int_0^1x\cdot\frac{35x^4 - 30x^2 + 3}{8}dx = \frac98\left(\frac{35}{6} - \frac{30}{4} + \frac32\right) = \frac98\left(-\frac16\right) = -\frac{3}{16}$.

$$
\lvert x\rvert \approx \frac12P_0 + \frac58P_2 - \frac3{16}P_4 = \frac{15}{128} + \frac{105}{64}x^2 - \frac{105}{128}x^4
$$

(Expanding: $\frac12 + \frac58\cdot\frac{3x^2-1}2 - \frac3{16}\cdot\frac{35x^4 - 30x^2 + 3}{8}$.) This is the best degree-4 polynomial approximation in mean square on $[-1, 1]$.

---

**2.3** Write $x^3$ and $x^4$ as combinations of Legendre polynomials (no integrals).

Solve from the top degree down. $P_3 = \frac{5x^3 - 3x}{2}$ gives $x^3 = \frac25P_3 + \frac35x = \frac35P_1 + \frac25P_3$. $P_4 = \frac{35x^4 - 30x^2 + 3}8$ gives $x^4 = \frac{8P_4 + 30x^2 - 3}{35}$

and with $x^2 = \frac{P_0 + 2P_2}{3}$: $x^4 = \frac8{35}P_4 + \frac{10(P_0 + 2P_2) - 3P_0}{35} = \frac15P_0 + \frac47P_2 + \frac8{35}P_4$.

---

**2.4** Using Rodrigues' formula, compute $P_2$ and $P_3$. Verify that $P_3$ satisfies Legendre's equation with $n = 3$.

$P_2 = \frac1{8}\frac{d^2}{dx^2}(x^4 - 2x^2 + 1) = \frac18(12x^2 - 4) = \frac{3x^2 - 1}{2}$.

$P_3 = \frac1{48}\frac{d^3}{dx^3}(x^6 - 3x^4 + 3x^2 - 1) = \frac1{48}(120x^3 - 72x) = \frac{5x^3 - 3x}{2}$.

Check with $y = \frac{5x^3 - 3x}2$, $y' = \frac{15x^2 - 3}2$, $y'' = 15x$:

$$
(1 - x^2)15x - 2x\cdot\frac{15x^2 - 3}{2} + 12\cdot\frac{5x^3 - 3x}{2} = 15x - 15x^3 - 15x^3 + 3x + 30x^3 - 18x = 0
$$

---

**2.5** From the generating function $g(x, t) = (1 - 2xt + t^2)^{-1/2}$:

(a) prove $P_n(1) = 1$ and $P_n(-1) = (-1)^n$;

$g(1, t) = (1 - 2t + t^2)^{-1/2} = \frac1{1 - t} = \sum t^n$, so $P_n(1) = 1$. $g(-1, t) = \frac1{1 + t} = \sum(-1)^nt^n$, so $P_n(-1) = (-1)^n$.

(b) prove $P_{2n}(0) = \dfrac{(-1)^n(2n)!}{4^n(n!)^2}$ and $P_{2n+1}(0) = 0$;

$g(0, t) = (1 + t^2)^{-1/2} = \sum_k\binom{-1/2}{k}t^{2k}$ and $\binom{-1/2}{k} = \frac{(-\frac12)(-\frac32)\cdots(-\frac{2k-1}{2})}{k!} = (-1)^k\frac{1\cdot3\cdots(2k-1)}{2^kk!} = (-1)^k\frac{(2k)!}{4^k(k!)^2}$. Only even powers appear, so $P_{2k+1}(0) = 0$ and $P_{2k}(0) = \frac{(-1)^k(2k)!}{4^k(k!)^2}$ (e.g. $P_2(0) = -\frac12$, $P_4(0) = \frac38$).

(c) $\star$ derive the recurrence $(n+1)P_{n+1} = (2n+1)xP_n - nP_{n-1}$.

$\frac{\partial g}{\partial t} = \frac{x - t}{(1 - 2xt + t^2)^{3/2}}$, so $(1 - 2xt + t^2)\sum nP_nt^{n-1} = (x - t)\sum P_nt^n$. Coefficient of $t^n$:
$(n+1)P_{n+1} - 2xnP_n + (n - 1)P_{n-1} = xP_n - P_{n-1}$, i.e. $(n + 1)P_{n+1} = (2n + 1)xP_n - nP_{n-1}$

---

**2.6** Using the recurrence, compute $P_4$ and $P_5$ from $P_0, \dots, P_3$.

$n = 3$: $4P_4 = 7xP_3 - 3P_2 = \frac{35x^4 - 21x^2}{2} - \frac{9x^2 - 3}{2} = \frac{35x^4 - 30x^2 + 3}{2}$, so $P_4 = \frac{35x^4 - 30x^2 + 3}{8}$.
$n = 4$: $5P_5 = 9xP_4 - 4P_3 = \frac{315x^5 - 270x^3 + 27x}{8} - \frac{80x^3 - 48x}{8}$, so $P_5 = \frac{63x^5 - 70x^3 + 15x}{8}$.

---

**2.7** Prove that $\int_{-1}^1P_n(x)\,q(x)\,dx = 0$ for every polynomial $q$ of degree less than $n$.

$\{P_0, \dots, P_{n-1}\}$ are $n$ polynomials of degrees $0, \dots, n - 1$, hence a basis of polynomials of degree $< n$: $q = \sum_{k<n}d_kP_k$. Then $\int P_nq = \sum d_k\int P_nP_k = 0$ by orthogonality. ∎ *(Alternative with Rodrigues: integrate by parts $n$ times; the boundary terms vanish because $(x^2-1)^n$ has zeros of order $n$ at $\pm1$, and $q^{(n)} = 0$.)*

---

**2.8** (Chebyshev) Using $T_n(\cos\theta) = \cos n\theta$:

(a) derive $T_{n+1} = 2xT_n - T_{n-1}$ and compute $T_0, \dots, T_4$;

$$
\cos{((n+1)\theta)} + \cos{((n-1)\theta)} = 2\cos{(\theta)}\cos{(n\theta)}
$$

with $x = \cos\theta$: $T_{n+1} + T_{n-1} = 2xT_n$. 

$T_0 = 1$, $T_1 = x$, $T_2 = 2x^2 - 1$, $T_3 = 4x^3 - 3x$, $T_4 = 8x^4 - 8x^2 + 1$.

(b) find the zeros of $T_n$;

$\cos{(n\theta)} = 0 \iff \theta = \frac{(2k-1)\pi}{2n}$: zeros $x_k = \cos{\left(\frac{(2k-1)\pi}{2n}\right)}$, $k = 1, \dots, n$ (all distinct, in $(-1, 1)$).

(c) write $x^3$ in terms of $T_0, \dots, T_3$;

$T_3 = 4x^3 - 3x$

$T_1 = x$

$$
\Rightarrow T_3 = 4x^{3} -3T_1
$$

$$
\Rightarrow x^{3} = \frac{T_3+3T_1}{4}
$$

(d) prove the orthogonality $\int_{-1}^1\frac{T_mT_n}{\sqrt{1 - x^2}}dx = 0$ ($m \ne n$) with the substitution $x = \cos{(\theta)}$.

$x = \cos{(\theta)}$, $dx = -\sin{(\theta)}\,d\theta$, $\sqrt{1 - x^2} = \sin{(\theta)}$: 

$$
\int_{-1}^1\frac{T_mT_n}{\sqrt{1-x^2}}dx = \int_0^\pi\cos m\theta\cos n\theta\,d\theta = 0
$$ 

for $m \ne n$ (orthogonality of cosines on $[0, \pi]$).

---

**2.9** $\star$ (Minimax) Among all monic cubic polynomials, which one has the smallest maximum of $\lvert p(x)\rvert$ on $[-1, 1]$? What is that maximum? Use it to find the best uniform approximation of $x^3$ on $[-1, 1]$ by polynomials of degree $\le 2$.

The monic cubic of smallest sup-norm on $[-1, 1]$ is $2^{-2}T_3 = x^3 - \frac34x$, with maximum $\frac14$ (attained with alternating signs at $x = \pm1, \pm\frac12$). *Why:* if a monic cubic $p$ had $\max\lvert p\rvert < \frac14$, then $\frac14T_3 - p$ (degree $\le 2$) would alternate in sign at the 4 extrema of $T_3$, so it would have 3 zeros, hence be identically 0, a contradiction.
For any $q$ of degree $\le 2$, $x^3 - q$ is a monic cubic, so $\max\lvert x^3 - q\rvert \ge \frac14$, with equality iff $x^3 - q = x^3 - \frac34x$. **Best uniform approximation: $q(x) = \frac34x$, error $\frac14$.**

---

**2.10** (Laguerre) Using Rodrigues' formula $L_n = \frac{e^x}{n!}\frac{d^n}{dx^n}(x^ne^{-x})$, compute $L_0, L_1, L_2$ and verify that $\int_0^\infty L_1L_2e^{-x}dx = 0$ and $\int_0^\infty L_2^2e^{-x}dx = 1$. (Use $\int_0^\infty x^ke^{-x}dx = k!$.)

$$
L_0 = 1.\quad L_1 = e^x(xe^{-x})' = e^x(1 - x)e^{-x} = 1 - x
$$

$$
L_2 = \frac{e^x}2(x^2e^{-x})'' = \frac{e^x}{2}(2 - 4x + x^2)e^{-x} = \frac{x^2 - 4x + 2}2
$$

$L_1L_2 = \frac{-x^3 + 5x^2 - 6x + 2}{2}$, and with 

$$
\int_0^\infty x^ke^{-x} = k!:\quad \frac{-6 + 10 - 6 + 2}{2} = 0
$$

$L_2^2 = \frac{x^4 - 8x^3 + 20x^2 - 16x + 4}{4}$: $\frac{24 - 48 + 40 - 16 + 4}{4} = 1$ ✓.

---

**2.11** (Hermite) 

(a) Expand the generating function $e^{2xt - t^2}$ to obtain $H_0, \dots, H_3$.

$e^{2xt}e^{-t^2} = \left(1 + 2xt + 2x^2t^2 + \frac43x^3t^3 + \cdots\right)\left(1 - t^2 + \cdots\right)$. 

Coefficients: $t^0$: 1; $t^1$: $2x$; $t^2$: $2x^2 - 1$; 

$t^3$: $\frac43x^3 - 2x$. Multiplying by $n!$: $H_0 = 1$, 

$H_1 = 2x$, $H_2 = 4x^2 - 2$, $H_3 = 8x^3 - 12x$.

(b) Differentiating the generating function, prove $H_n' = 2nH_{n-1}$ and $H_{n+1} = 2xH_n - 2nH_{n-1}$.

$\partial_xg = 2tg$: $\sum H_n'\frac{t^n}{n!} = \sum 2H_n\frac{t^{n+1}}{n!}$; coefficient of $t^n$: $\frac{H_n'}{n!} = \frac{2H_{n-1}}{(n-1)!}$, so $H_n' = 2nH_{n-1}$.

$\partial_tg = (2x - 2t)g$: $\sum H_{n+1}\frac{t^n}{n!} = 2x\sum H_n\frac{t^n}{n!} - 2\sum H_n\frac{t^{n+1}}{n!}$; coefficient of $t^n$: $H_{n+1} = 2xH_n - 2nH_{n-1}$.

(c) Compute $\int_{-\infty}^{\infty}H_2^2e^{-x^2}dx$. (Use $\int x^{2k}e^{-x^2}dx = \frac{(2k)!}{4^kk!}\sqrt\pi$.)

$H_2^2 = 16x^4 - 16x^2 + 4$; $\int x^4e^{-x^2} = \frac34\sqrt\pi$, $\int x^2e^{-x^2} = \frac12\sqrt\pi$, $\int e^{-x^2} = \sqrt\pi$: $16\cdot\frac34 - 16\cdot\frac12 + 4 = 8$, so $\int H_2^2e^{-x^2} = 8\sqrt\pi$ ($= 2^2\cdot2!\sqrt\pi$ ✓).

---

**2.12** Expand $f(x) = x^2$ in Hermite polynomials and in Laguerre polynomials.

Hermite: $H_2 = 4x^2 - 2$ gives $x^2 = \frac14H_2 + \frac12H_0$.

Laguerre: $x = 1 - L_1$ and $L_2 = \frac{x^2 - 4x + 2}{2}$ give $x^2 = 2L_2 + 4x - 2 = 2L_2 + 4(1 - L_1) - 2 = 2L_0 - 4L_1 + 2L_2$.

**2.13** [PY] Compute the Legendre coefficients of $\lvert x\rvert$ up to $P_6$ with SymPy and the mean square error of the approximations of degree 0, 2, 4, 6. Does the error tend to 0? How fast?

**2.14** [PY] Generate $H_0, \dots, H_5$ with the recurrence of 2.11 and verify with SymPy the orthogonality and the norms $\lVert H_n\rVert^2 = 2^nn!\sqrt\pi$ for $n \le 3$.

# Unit 3 — The Fourier and Laplace Transforms

**3.1** Compute the Fourier transforms of:
(a) $f(t) = 1$ for $\lvert t\rvert < a$, 0 otherwise; (b) $e^{-a\lvert t\rvert}$ ($a > 0$); (c) $e^{-at}u(t)$; (d) the triangle $1 - \lvert t\rvert$ for $\lvert t\rvert < 1$, 0 otherwise.

**3.2** Using the inversion formula and 3.1(a), prove the Dirichlet integral $\int_0^\infty\frac{\sin x}{x}dx = \frac{\pi}{2}$.

**3.3** Using duality and 3.1(b), find the Fourier transform of $\frac{1}{1 + t^2}$. Then, with the shift property, find the transform of $\frac{1}{t^2 + 2t + 2}$.

**3.4** Write the Fourier integral representation of $f(x) = e^{-x}$ for $x > 0$, $f(x) = e^{x}$ for $x < 0$, and deduce $\int_0^\infty\frac{\cos\omega x}{1 + \omega^2}d\omega = \frac{\pi}{2}e^{-\lvert x\rvert}$.

**3.5** Find the Fourier cosine and sine transforms of $e^{-at}$, $t > 0$.

**3.6** Given $\mathcal F\{e^{-t^2/2}\} = \sqrt{2\pi}e^{-\omega^2/2}$, use properties to find the transforms of
(a) $e^{-t^2}$; (b) $e^{-(t-3)^2/2}$; (c) $t\,e^{-t^2/2}$; (d) $e^{-t^2/2}\cos 5t$.

**3.7** Use Plancherel's identity to evaluate
(a) $\displaystyle\int_{-\infty}^{\infty}\frac{\sin^2 a\omega}{\omega^2}d\omega$; (b) $\displaystyle\int_{-\infty}^{\infty}\frac{d\omega}{(a^2 + \omega^2)^2}$.

**3.8** Use the Fourier transform to find a bounded solution of $y - y'' = \delta(t)$, and then the solution of $y - y'' = f(t)$ for a general integrable $f$.

**3.9** $\star$ Solve the heat equation $u_t = ku_{xx}$, $-\infty < x < \infty$, $u(x, 0) = f(x)$, with the Fourier transform in $x$. Write $u$ as a convolution and identify the heat kernel.

**3.10** Compute directly the convolutions, and check the convolution theorem for (b):
(a) $\operatorname{rect} * \operatorname{rect}$, where $\operatorname{rect}(t) = 1$ for $\lvert t\rvert < \frac12$;
(b) $e^{-t}u(t) * e^{-2t}u(t)$.

**3.11** Find the region of convergence of the Laplace transform and the transform of
(a) $e^{3t}$; (b) $t\,e^{-2t}$; (c) $\cosh t$; (d) the two-sided transform of $e^{-\lvert t\rvert}$.

**3.12** Explain why $F(s) = \dfrac{s^2}{s^2 + 1}$ is not the Laplace transform of a piecewise continuous function of exponential order.

**3.13** Find $\mathcal L^{-1}$ using the **residue theorem** (Bromwich inversion):
(a) $\dfrac{1}{(s+1)(s+2)}$; (b) $\dfrac{1}{(s^2 + 1)^2}$; (c) $\dfrac{s + 3}{s(s+1)^2}$; (d) $\dfrac{1}{s^2(s + 1)}$.

**3.14** Use the convolution theorem to find $\mathcal L^{-1}\left\{\dfrac{1}{s^2(s^2 + 1)}\right\}$ and check with partial fractions.

**3.15** Solve the Volterra integral equation $y(t) = t + \int_0^t\sin(t - \tau)\,y(\tau)\,d\tau$.

**3.16** $\star$ Use contour integration (residues and Jordan's lemma) to compute, for $a > 0$ and real $\omega$,
$$\int_{-\infty}^{\infty}\frac{\cos\omega x}{x^2 + a^2}dx.$$

**3.17** [PY] Approximate the Fourier transform of the triangle of 3.1(d) with the FFT and compare with the exact formula; check Plancherel numerically.

# Unit 4 — Discrete Transforms and the FFT

**4.1** Find the DTFT of (a) $x[n] = a^nu[n]$, $\lvert a\rvert < 1$; (b) $x[n] = 1$ for $\lvert n\rvert \le M$, 0 otherwise. Relate (b) with the Dirichlet kernel.

**4.2** Explain the duality between the DTFT and Fourier series: given $X(\omega) = 1 + 2\cos\omega + \cos 2\omega$, find the sequence $x[n]$ by inspection.

**4.3** A signal containing frequencies up to 3 kHz is sampled at $f_s = 8$ kHz. (a) Is it recovered without aliasing? (b) A 60 Hz cosine is sampled at $f_s = 100$ Hz; at which frequency does it appear? (c) What is the frequency resolution of a 2-second recording, and which frequency corresponds to bin $k = 50$ if $f_s = 1000$ Hz?

**4.4** Compute by hand the DFT of $\mathbf x = (1, 2, 3, 4)$ with the matrix $F_4$. Check $X_{N-k} = \overline{X_k}$ and Parseval.

**4.5** Compute the DFT of (a) $\delta = (1, 0, 0, 0)$; (b) $(1, 1, 1, 1)$; (c) $x_n = \cos\frac{2\pi n}{4}$, $n = 0, \dots, 3$.

**4.6** Compute the inverse DFT of $\mathbf X = (4, 0, 0, 0)$ and of $\mathbf X = (0, 4, 0, 0)$.

**4.7** Let $\mathbf x = (1, 2, 0, 0)$ and $\mathbf y = (1, 1, 1, 1)$.
(a) Compute the cyclic convolution $\mathbf x \circledast \mathbf y$ directly.
(b) Check that its DFT equals $X_kY_k$.
(c) Compute the linear convolution of $(1, 2)$ and $(1, 1, 1, 1)$ and explain how to obtain it with DFTs.

**4.8** Compute the FFT of $\mathbf x = (1, 2, 3, 4)$ by decimation in time (show the butterflies) and compare with 4.4.

**4.9** For $N = 8$: (a) write the bit-reversed order of the inputs; (b) draw (or describe) the 3 stages of the radix-2 FFT; (c) how many complex multiplications does the FFT need compared with the direct DFT? Repeat (c) for $N = 1024$.

**4.10** Compute the 2-D DFT of $\begin{pmatrix}1 & 2 \\ 3 & 4\end{pmatrix}$ by rows and then columns.

**4.11** $\star$ Prove the cyclic convolution theorem for the DFT.

**4.12** [PY] Implement a recursive radix-2 FFT that counts multiplications; verify it against `np.fft.fft` for $N = 8$ and $N = 1024$ and compare the count with $\frac{N}{2}\log_2N$ and $N^2$.

**4.13** [PY] For $\mathbf x = (1, 2, 3)$, $\mathbf h = (1, -1, 2)$ compute the cyclic convolution of length 3 with FFTs and the linear convolution with zero padding; compare with `np.convolve` and explain the difference.

# Unit 5 — Applications

**5.1** RC low-pass filter, $RCy' + y = x$.
(a) Find $H(\omega)$ and $h(t)$.
(b) Find the gain and phase at $\omega = 1/RC$. Why is this called the cutoff frequency?
(c) Find the steady-state output for $x(t) = \sin(3t/RC)$.

**5.2** An LTI system is described by $y'' + 3y' + 2y = x$.
(a) Find the transfer function $H(s)$ and the impulse response $h(t)$.
(b) Is it causal? Is it stable?
(c) Find the frequency response and the gain at $\omega = 0$ and as $\omega \to \infty$. What kind of filter is it?

**5.3** Find the impulse response of the ideal low-pass filter with cutoff $\omega_c$ and explain why it cannot be built exactly.

**5.4** (AM) A message $m(t)$ has spectrum supported on $\lvert\omega\rvert \le W$.
(a) Find the spectrum of $s(t) = m(t)\cos\omega_ct$.
(b) Show that $s(t)\cos\omega_ct$ followed by an ideal low-pass filter recovers $\frac12m(t)$. Which condition on $\omega_c$ is needed?
(c) For $m(t) = \cos(2\pi\cdot 200\,t)$ and a 2 kHz carrier, which frequencies does $s$ contain?

**5.5** Find the frequency response of the moving average $y[n] = \frac13(x[n] + x[n-1] + x[n-2])$, its gain at $\omega = 0$ and $\omega = \frac{2\pi}{3}$, and explain why it reduces noise.

**5.6** Compute by hand the (unnormalized) Haar transform of $(4, 6, 10, 12, 8, 6, 5, 5)$ using averages $\frac{a+b}{2}$ and details $\frac{a-b}{2}$. Then set to zero every detail with $\lvert d\rvert \le 1$ and reconstruct. Which features of the signal survive?

**5.7** Show that the Haar wavelet satisfies $\int\psi = 0$, $\int\psi^2 = 1$, and that $\psi_{j,k}(t) = 2^{j/2}\psi(2^jt - k)$ is orthogonal to $\psi_{j,k'}$ for $k \ne k'$ and to $\psi_{j',k'}$ for $j \ne j'$.

**5.8** Compute the Fourier transform of the Mexican hat wavelet $\psi(t) = (1 - t^2)e^{-t^2/2}$ and check the admissibility condition $\hat\psi(0) = 0$.

**5.9** Solve the heat problem $u_t = u_{xx}$, $0 < x < \pi$, $u(0, t) = u(\pi, t) = 0$, $u(x, 0) = x(\pi - x)$.

**5.10** (Statistics) (a) Compute the characteristic function $\varphi(t) = E[e^{itX}]$ of $X \sim N(0, 1)$ using a Fourier transform from the tables. (b) Use the convolution theorem to show that the sum of two independent $N(0,1)$ variables is $N(0, 2)$.

**5.11** (Economics/Biology) Explain how the periodogram is used to detect a seasonal pattern in monthly sales, or the alpha rhythm (8–13 Hz) in an EEG sampled at 256 Hz. Which DFT bins correspond to the alpha band for a 4-second recording?

**5.12** [PY] RC filter with $RC = 10^{-3}$: compute the gain and phase at $\omega = 0.1/RC, 1/RC, 3/RC, 10/RC$ and simulate the response to $\sin(3t/RC)$ with `scipy.signal.lsim`; compare with 5.1(c).

**5.13** [PY] Verify 5.6 with a Haar transform written in NumPy.

**5.14** [PY] Generate 10 years of monthly data $y_n = 50 + 0.3n + 8\cos\frac{2\pi n}{12} + 3\sin\frac{2\pi n}{6} + \text{noise}$; remove the linear trend and use the periodogram to find the hidden periods.

**5.15** [PY] Evaluate the series solution of 5.9 at $x = \frac{\pi}{2}$ for $t = 0, 0.1, 1$ and compare with the one-term approximation for $t = 1$.
