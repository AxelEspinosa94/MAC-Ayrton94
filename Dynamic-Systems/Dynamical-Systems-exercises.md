
---

# **Dynamical Systems — Extraordinary Exam Level Exercises**
*Units 1–5, aligned with the Dynamical Systems compendium. Worked solutions are in the separate solutions file.*

> Exercises without a mark are solved by hand (sketches included). Exercises marked **[PY]** are for the computer and use the tools of the Computer Lab appendix of the notes (Python with NumPy, SciPy, SymPy and Matplotlib); try them after solving the hand version, since several of them check or extend hand exercises.

---

# **Unit 1 — Introduction**

---

### **Exercise 1.1 — Classification**
For each system state: continuous or discrete, autonomous or not, linear or not, and the dimension of its state space.

**a)** $\ddot\theta + \sin\theta = 0$

**b)** $x_{n+1} = 3.2\,x_n(1 - x_n)$

**c)** $\dot x = -2x + \cos t$

**d)** $\dot x = x(2 - y)$, $\dot y = y(x - 1)$

**e)** $\mathbf x_{n+1} = L\mathbf x_n$, with $L$ a constant $3 \times 3$ matrix

**f)** $\dddot y + t\dot y + y = 0$

| System | Time | Autonomous? | Linear? | Dimension |
|---|---|---|---|---|
| a) $\ddot\theta + \sin\theta = 0$ | continuous | yes | no ($\sin\theta$) | 2 ($\theta$, $\dot\theta$) |
| b) $x_{n+1} = 3.2x_n(1 - x_n)$ | discrete | yes | no | 1 |
| c) $\dot x = -2x + \cos t$ | continuous | **no** (explicit $t$) | yes (affine) | 1 (2 if made autonomous) |
| d) Lotka–Volterra type | continuous | yes | no ($xy$ terms) | 2 |
| e) $\mathbf x_{n+1} = L\mathbf x_n$ | discrete | yes | yes | 3 |
| f) $\dddot y + t\dot y + y = 0$ | continuous | no | yes | 3 |


---

### **Exercise 1.2 — State space**

**a)** Write the damped pendulum $\ddot\theta + 0.5\dot\theta + \sin\theta = 0$ as a first-order system. What is its state space, and what does a point of it represent?

$x_1 = \theta$, $x_2 = \dot\theta$:

$$
\dot x_1 = x_2,\qquad \dot x_2 = -\sin x_1 - 0.5x_2.
$$

State space: the plane $(\theta, \dot\theta)$ (or the cylinder $S^1 \times \mathbb R$, since $\theta$ and $\theta + 2\pi$ are the same position). A point is the angle **and** the angular velocity at one instant: exactly the information needed to predict the future.

**b)** Write $\dot x = -2x + \cos t$ as an autonomous system.

Add $x_2 = t$: $\dot x_1 = -2x_1 + \cos x_2$, $\dot x_2 = 1$ (autonomous in $\mathbb R^2$).

**c)** For $\dot x = y$, $\dot y = -x$, show that the orbits are circles. Distinguish the solution curve of $\mathbf x_0 = (1, 0)$ (in $t, x, y$ space) from its orbit (in the $x, y$ plane).

$\frac{d}{dt}(x^2 + y^2) = 2x\dot x + 2y\dot y = 2xy - 2yx = 0$, so each orbit lies on a circle $x^2 + y^2 = r^2$ (and covers it, since there are no equilibria on it). The solution with $\mathbf x_0 = (1, 0)$ is $(x, y) = (\cos t, -\sin t)$. Its **solution curve** is a helix in $(t, x, y)$ space; its **orbit** is the projection onto the $xy$ plane, the unit circle traversed clockwise.

---

# **Unit 2 — Scalar Differential Equations**

---

### **Exercise 2.1 — Equilibria and first derivative criterion**
Find the equilibria, classify them, and draw the phase line:

**a)** $\dot x = x(1 - x)(x - 2)$

$f(x) = x(1 - x)(x - 2) = -x^3 + 3x^2 - 2x$, $f'(x) = -3x^2 + 6x - 2$.

| $x^*$ | $f'(x^*)$ | Type |
|---|---|---|
| 0 | $-2$ | stable |
| 1 | $1$ | unstable |
| 2 | $-2$ | stable |

Signs: $f > 0$ for $x < 0$, $f < 0$ on $(0, 1)$, $f > 0$ on $(1, 2)$, $f < 0$ for $x > 2$. Phase line: $\rightarrow$ ● $\leftarrow$ ○ $\rightarrow$ ● $\leftarrow$ (bistable: solutions go to 0 or to 2 depending on which side of 1 they start).

**b)** $\dot x = \sin x$

Equilibria $x = k\pi$; $f'(k\pi) = \cos k\pi = (-1)^k$. **Even** $k$ ($0, \pm 2\pi, \dots$): unstable; **odd** $k$ ($\pm\pi, \pm 3\pi, \dots$): stable. Arrows point toward the odd multiples of $\pi$.

**c)** $\dot x = x^2 - 4$

$x = \pm 2$, $f'(x) = 2x$: $x = -2$ stable ($f' = -4$), $x = 2$ unstable ($f' = 4$). Phase line: $\rightarrow$ ● $\leftarrow$ ○ $\rightarrow$ (solutions starting above 2 blow up).

**d)** $\dot x = x^3$

$x = 0$, $f'(0) = 0$: non-hyperbolic. Sign: $x^3 > 0$ for $x > 0$, $< 0$ for $x < 0$: arrows point away from 0 on both sides: **unstable** (repeller).

**e)** $\dot x = x^2(1 - x)$

$x = 0$ (double) and $x = 1$. $f'(x) = 2x - 3x^2$: $f'(1) = -1$, **stable**. $f'(0) = 0$: inconclusive; sign of $f = x^2(1 - x)$: positive on both sides of 0 (near 0). Orbits to the left move right **toward** 0, orbits to the right move **away** from it: **semistable**. Phase line: $\rightarrow$ ◐ $\rightarrow$ ● $\leftarrow$.


---

### **Exercise 2.2 — Phase line and solutions (harvesting)**
A fish population follows $\dot x = x(1 - x) - h$, where $h \ge 0$ is the harvesting rate.

**a)** For $h = 0.16$: equilibria, stability, phase line, and a sketch of solutions $x(t)$ for several initial conditions (indicate inflection points).

$x^2 - x + 0.16 = 0 \Rightarrow x = 0.2,\ 0.8$. $f'(x) = 1 - 2x$: $f'(0.2) = 0.6 > 0$ (**unstable**), $f'(0.8) = -0.6 < 0$ (**stable**).

Phase line: $\leftarrow$ ○ (0.2) $\rightarrow$ ● (0.8) $\leftarrow$.

Solutions: for $x_0 > 0.8$ decreasing to 0.8 (concave up); for $0.2 < x_0 < 0.8$ increasing to 0.8, with an **inflection point at $x = 0.5$** (where $f'(x) = 0$; $\ddot x = f'(x)f(x)$ changes sign); for $x_0 < 0.2$ decreasing, crossing $x = 0$ in finite time (extinction).

**b)** What happens for $h = \frac{1}{4}$ and $h = 0.3$? Draw the bifurcation diagram (equilibria vs. $h$).

Equilibria $x_\pm = \frac{1 \pm \sqrt{1 - 4h}}{2}$ exist only for $h \le \frac{1}{4}$.

- $h = \frac{1}{4}$: a single equilibrium $x = \frac{1}{2}$, **semistable** ($f = -(x - \frac{1}{2})^2 \le 0$: attracts from above, repels below).
- $h = 0.3$: $f(x) \le \frac{1}{4} - 0.3 < 0$ for all $x$: no equilibria, every solution decreases: extinction.

Bifurcation diagram: in the $(h, x)$ plane, the parabola $h = x(1 - x)$ opening to the left; upper branch $x_+$ stable (solid), lower branch $x_-$ unstable (dashed), joining at $(\frac{1}{4}, \frac{1}{2})$: a **saddle-node bifurcation**.

**c)** Interpret the result for a fishery.

Moderate harvesting ($h < \frac{1}{4}$) is sustainable, provided the population stays above the threshold $x_-$. If $h$ exceeds the maximum sustainable yield $\frac{1}{4}$ the fishery collapses, and it does so abruptly: a small increase of $h$ near $\frac{1}{4}$ causes a large qualitative change.

---

### **Exercise 2.3 — Slope field and isoclines**
Consider $\dot x = t - x$.

**a)** Find the isoclines of slopes $-1$, $0$, $1$, $2$ and sketch the slope field.

Isocline of slope $c$: $t - x = c \iff x = t - c$, parallel lines of slope 1.

| $c$ | Isocline |
|---|---|
| $-1$ | $x = t + 1$ |
| $0$ | $x = t$ (nullcline: solutions have a max/min here) |
| $1$ | $x = t - 1$ |
| $2$ | $x = t - 2$ |

Draw each line with short segments of the corresponding slope on it.

**b)** Show that one isocline is itself a solution.

On $x = t - 1$ the field has slope 1, which is also the slope of the line itself: the line is tangent to the field everywhere, so $x(t) = t - 1$ is a solution (check: $\dot x = 1 = t - (t - 1)$ ✓).

**c)** Solve the equation and describe the long-term behavior of all solutions.

Linear equation $\dot x + x = t$: integrating factor $e^t$, $(xe^t)' = te^t$, $xe^t = (t - 1)e^t + C$:

$$
x(t) = t - 1 + Ce^{-t}.
$$

Every solution approaches the line $x = t - 1$ exponentially as $t \to \infty$: it is an attracting solution.

---

### **Exercise 2.4 — Flows**
Find the flow $\varphi_t(x_0)$ and the interval of $t$ where it is defined:

**a)** $\dot x = 2x$

$\varphi_t(x_0)=x_{0}e^{2t},\quad \forall t$

**b)** $\dot x = x^2$

$\varphi_t(x_0)=\frac{x_{0}}{1-x_{0}t},\quad t<\frac{1}{x_{0}}$ if $x_{0}>0$

**c)** $\dot x = 1 + x^2$

$\tan(t + \arctan x_0)\quad \lvert t + \arctan x_0\rvert < \pi/2$

**d)** $\dot x = -x^3$

$\frac{dx}{x^3} = -dt \Rightarrow -\frac{1}{2x^2} = -t - \frac{1}{2x_0^2} \Rightarrow x^2 = \frac{x_0^2}{1 + 2x_0^2t}$:

$$
\varphi_t(x_0) = \frac{x_0}{\sqrt{1 + 2x_0^2t}},
$$

defined for $t > -\frac{1}{2x_0^2}$ (all $t \ge 0$; solutions decay to 0, slowly, like $1/\sqrt{2t}$).

**e)** Verify the group property $\varphi_t \circ \varphi_s = \varphi_{t+s}$ for (b).

$$
\varphi_t(\varphi_s(x)) = \frac{\frac{x}{1 - xs}}{1 - \frac{x}{1 - xs}t} = \frac{x}{1 - xs - xt} = \frac{x}{1 - x(t + s)} = \varphi_{t+s}(x).\ ✓
$$

---

### **Exercise 2.5 — Logistic flow**
**a)** Show that the flow of $\dot x = x(1 - x)$ is $\varphi_t(x_0) = \dfrac{x_0e^t}{1 - x_0 + x_0e^t}$.

Check the equation: with $D = 1 - x_0 + x_0e^t$,

$$
\frac{d}{dt}\varphi_t = \frac{x_0e^tD - x_0e^t\cdot x_0e^t}{D^2} = \frac{x_0e^t(1 - x_0)}{D^2},
$$

$$
\varphi_t(1 - \varphi_t) = \frac{x_0e^t}{D}\cdot\frac{1 - x_0}{D}\ ✓,\qquad \varphi_0(x_0) = \frac{x_0}{1} = x_0\ ✓.
$$

(Derivation: separate with partial fractions, $\frac{1}{x(1-x)} = \frac{1}{x} + \frac{1}{1-x}$, giving $\ln\frac{x}{1-x} = t + \ln\frac{x_0}{1 - x_0}$.)

**b)** Find $\lim_{t \to \infty}\varphi_t(x_0)$ for $x_0 > 0$, and the time at which the solution with $x_0 = -1$ blows up.

For $x_0 > 0$: divide numerator and denominator by $e^t$: $\varphi_t = \frac{x_0}{(1 - x_0)e^{-t} + x_0} \to 1$. For $x_0 = -1$: $\varphi_t = \frac{-e^t}{2 - e^t}$, which goes to $-\infty$ as $t \to \ln 2^-$: blow-up at $t = \ln 2$.

---

### **Exercise 2.6 — Qualitative equivalence**
Group the following flows on $\mathbb R$ into topological equivalence classes. Justify.

$$
\text{(i) } \dot x = x\quad \text{(ii) } \dot x = 3x\quad \text{(iii) } \dot x = -x\quad \text{(iv) } \dot x = x - x^3\quad \text{(v) } \dot x = -x^3\quad \text{(vi) } \dot x = x^2 - 1\quad \text{(vii) } \dot x = x(1 - x)
$$

For the pair (vi)–(vii), give an explicit homeomorphism.

Phase lines:

| Flow | Equilibria (left to right) |
|---|---|
| (i) $\dot x = x$ | 0 repeller |
| (ii) $\dot x = 3x$ | 0 repeller |
| (iii) $\dot x = -x$ | 0 attractor |
| (iv) $\dot x = x - x^3$ | $-1$ attractor, 0 repeller, 1 attractor |
| (v) $\dot x = -x^3$ | 0 attractor (non-hyperbolic, but still attracts all orbits) |
| (vi) $\dot x = x^2 - 1$ | $-1$ attractor, 1 repeller |
| (vii) $\dot x = x(1 - x)$ | 0 repeller, 1 attractor |

**Classes:** $\{$(i), (ii)$\}$; $\{$(iii), (v)$\}$; $\{$(iv)$\}$; $\{$(vi), (vii)$\}$.

(vi) reads "attractor, repeller" and (vii) "repeller, attractor": the same sequence read backwards, so an orientation-**reversing** homeomorphism works. $h(x) = \frac{1 - x}{2}$ sends $-1 \mapsto 1$ and $1 \mapsto 0$ (decreasing, affine, hence a homeomorphism). It maps:

- the equilibrium $-1$ (attractor) to $1$ (attractor), and $1$ (repeller) to $0$ (repeller);
- the orbit $(-1, 1)$ (moving left, toward $-1$) to $(0, 1)$ (moving right, toward 1): time direction preserved ✓;
- the orbit $(1, \infty)$ (moving right, to $+\infty$) to $(-\infty, 0)$ (moving left, to $-\infty$) ✓;
- the orbit $(-\infty, -1)$ (moving right, toward $-1$) to $(1, \infty)$ (moving left, toward 1) ✓.

---

### **Exercise 2.7 — Homeomorphisms and conjugacies**

**a)** Show that $h(x) = \operatorname{sign}(x)\,x^2$ is a homeomorphism of $\mathbb R$ that conjugates $\dot x = x$ with $\dot y = 2y$. Is it a diffeomorphism?

$h$ is continuous, strictly increasing, onto $\mathbb R$, with continuous inverse $h^{-1}(y) = \operatorname{sign}(y)\sqrt{\lvert y\rvert}$: a homeomorphism. Conjugacy:

$$
h(\varphi_t(x)) = h(xe^t) = \operatorname{sign}(x)x^2e^{2t} = e^{2t}h(x) = \psi_t(h(x)).\ ✓
$$

It is **not** a diffeomorphism: $h$ is differentiable with $h'(0) = 0$, so its inverse $\operatorname{sign}(y)\sqrt{\lvert y\rvert}$ is not differentiable at 0. (In fact no diffeomorphism can conjugate them: a smooth conjugacy would preserve the eigenvalue $f'(0)$, here 1 vs 2.)

**b)** Show that $\dot x = x$ and $\dot y = -y$ are not topologically equivalent.

For $\dot x = x$ all orbits other than 0 move **away** from 0; for $\dot y = -y$ they move **toward** 0. A homeomorphism must send the unique equilibrium to the unique equilibrium, and an orbit tending to it in negative time to an orbit tending to it in negative time; but for $\dot y = -y$ no orbit tends to 0 as $t \to -\infty$. So no topological equivalence exists.

**c)** Use the change of variables $y = x^3$ to show that $\dot x = x$ is conjugate to $\dot y = 3y$.

$y = x^3$: $\dot y = 3x^2\dot x = 3x^3 = 3y$. Since $h(x) = x^3$ is a homeomorphism and $y(t) = h(x(t))$ for every solution, $h(\varphi_t(x)) = \psi_t(h(x))$: the flows are conjugate.

---

### **Exercise 2.8 [PY] — Slope fields, phase lines, bifurcations**

**a)** Draw the slope field of $\dot x = t - x$ on $[-2, 4] \times [-3, 4]$ with five solutions on top, and check visually your answer to 2.3.

**b)** Write a function that, given $f(x)$, returns the equilibria and their classification by the first derivative criterion. Apply it to the five equations of Exercise 2.1. What does it report for (d) and (e)?

**c)** Draw the bifurcation diagram of 2.2 (equilibria of $\dot x = x(1 - x) - h$ against $h$), with the stable branch solid and the unstable one dashed.

### **Exercise 2.9 [PY] — Euler vs. Runge–Kutta**
For $\dot x = x(1 - x)$, $x(0) = 0.1$, the exact solution is known (Exercise 2.5).

**a)** Implement Euler's method and RK4 and compute the error at $t = 5$ for $h = 0.5, 0.25, 0.125, 0.0625$.

**b)** By what factor does the error decrease each time $h$ is halved? What does that say about the order of each method?

### **Exercise 2.10 [PY] — Blow-up and the numerical solver**
Integrate $\dot x = x^2$, $x(0) = 1$, on $[0, 2]$ with `solve_ivp`. What happens, and how does it relate to Exercise 2.4(b)?

---

# **Unit 3 — Continuous Linear Systems**

---

### **Exercise 3.1 — Matrix exponential from the definition**

**a)** Compute $e^{tN}$ for $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, $e^{tK}$ for $K = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ and $e^{tD}$ for $D = \operatorname{diag}(1, -2)$, using the series.

- $N^2 = 0$: $e^{tN} = I + tN = \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$.
- $K^2 = -I$, $K^3 = -K$, $K^4 = I$, …:
$$
e^{tK} = I\left(1 - \frac{t^2}{2!} + \frac{t^4}{4!} - \cdots\right) + K\left(t - \frac{t^3}{3!} + \cdots\right) = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}.
$$
- $D^k = \operatorname{diag}(1, (-2)^k)$: $e^{tD} = \operatorname{diag}(e^t, e^{-2t})$.


**b)** With $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ and $B = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$, show that $e^{A+B} \ne e^Ae^B$. Why does the property fail?

$e^A = I + A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, $e^B = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$, so $e^Ae^B = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$.

$A + B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ satisfies $(A + B)^2 = I$, so $e^{A+B} = \cosh(1)I + \sinh(1)(A + B) = \begin{pmatrix} 1.543 & 1.175 \\ 1.175 & 1.543 \end{pmatrix} \ne e^Ae^B$.

The rule $e^{A+B} = e^Ae^B$ requires $AB = BA$; here $AB = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \ne \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix} = BA$.

---

### **Exercise 3.2 — Jordan form and $e^{tA}$**
For each matrix find the Jordan (real canonical) form $J$, a matrix $P$ with $A = PJP^{-1}$, and $e^{tA}$:

**a)** $A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$

$\lambda^2 - 2\lambda - 3 = 0 \Rightarrow \lambda = 3, -1$; eigenvectors $(1, 1)$ and $(1, -1)$.

$$
P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix},\quad J = \begin{pmatrix} 3 & 0 \\ 0 & -1 \end{pmatrix},\quad
e^{tA} = Pe^{tJ}P^{-1} = \frac{1}{2}\begin{pmatrix} e^{3t} + e^{-t} & e^{3t} - e^{-t} \\ e^{3t} - e^{-t} & e^{3t} + e^{-t} \end{pmatrix}.
$$

**b)** $A = \begin{pmatrix} 3 & 1 \\ -1 & 1 \end{pmatrix}$

$\lambda^2 - 4\lambda + 4 = 0 \Rightarrow \lambda = 2$ (double). $A - 2I = \begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}$ has rank 1: one eigenvector $\mathbf v = (1, -1)$. Generalized: $(A - 2I)\mathbf w = \mathbf v \Rightarrow w_1 + w_2 = 1$, take $\mathbf w = (1, 0)$.

$$
P = \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix},\quad J = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}.
$$

Since $(A - 2I)^2 = 0$: $e^{tA} = e^{2t}\left[I + t(A - 2I)\right] = e^{2t}\begin{pmatrix} 1 + t & t \\ -t & 1 - t \end{pmatrix}$.

**c)** $A = \begin{pmatrix} -1 & -2 \\ 2 & -1 \end{pmatrix}$

$\lambda^2 + 2\lambda + 5 = 0 \Rightarrow \lambda = -1 \pm 2i$. For $\lambda = -1 + 2i$: $(A - \lambda I)\mathbf v = \mathbf 0$, first row $-2iv_1 - 2v_2 = 0 \Rightarrow \mathbf v = (1, -i) = (1, 0) + i(0, -1)$.

$$
P = [\mathbf v_1 \mid \mathbf v_2] = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix},\quad J = \begin{pmatrix} -1 & 2 \\ -2 & -1 \end{pmatrix}
$$

(check: $P^{-1}AP = PAP = J$). Then

$$
e^{tA} = Pe^{tJ}P^{-1} = P\,e^{-t}\begin{pmatrix} \cos 2t & \sin 2t \\ -\sin 2t & \cos 2t \end{pmatrix}P = e^{-t}\begin{pmatrix} \cos 2t & -\sin 2t \\ \sin 2t & \cos 2t \end{pmatrix}.
$$

(Check: the derivative at $t = 0$ is $A$ ✓.)

---

### **Exercise 3.3 — Higher dimension**

**a)** Compute $e^{tA}$ for $A = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{pmatrix}$.

$A = 2I + N$ with $N^3 = 0$:

$$
e^{tA} = e^{2t}\left(I + tN + \frac{t^2}{2}N^2\right) = e^{2t}\begin{pmatrix} 1 & t & \frac{t^2}{2} \\ 0 & 1 & t \\ 0 & 0 & 1 \end{pmatrix}.
$$

**b)** Compute $e^{tB}$ for $B = \begin{pmatrix} -1 & 0 & 0 \\ 0 & 0 & -2 \\ 0 & 2 & 0 \end{pmatrix}$ and describe the orbits. Is the origin stable? Asymptotically stable?

$B$ is block-diagonal: $(-1)$ and $\begin{pmatrix} 0 & -2 \\ 2 & 0 \end{pmatrix}$ (eigenvalues $\pm 2i$):

$$
e^{tB} = \begin{pmatrix} e^{-t} & 0 & 0 \\ 0 & \cos 2t & -\sin 2t \\ 0 & \sin 2t & \cos 2t \end{pmatrix}.
$$

Orbits: $x_1 = x_{10}e^{-t} \to 0$ while $(x_2, x_3)$ rotates on a circle of constant radius (counterclockwise, period $\pi$). Orbits spiral onto the $x_2x_3$ plane along cylinders, approaching the circle of their initial radius. The origin is **stable but not asymptotically stable** (eigenvalues $-1, \pm 2i$: the pair with zero real part is semisimple).

---

### **Exercise 3.4 — Initial value problem**
Solve $\dot{\mathbf x} = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}\mathbf x$, $\mathbf x(0) = (1, 0)^{T}$, using $e^{tA}$, and sketch the phase portrait showing this orbit.

$$
\mathbf x(t) = e^{tA}\begin{pmatrix} 1 \\ 0 \end{pmatrix} = \frac{1}{2}\begin{pmatrix} e^{3t} + e^{-t} \\ e^{3t} - e^{-t} \end{pmatrix}.
$$

Phase portrait: **saddle**. Unstable line along $(1, 1)$ ($\lambda = 3$), stable line along $(1, -1)$ ($\lambda = -1$). The orbit starts at $(1, 0)$, between the two lines; for large $t$ it approaches the unstable line $y = x$ going to infinity (first quadrant); for $t \to -\infty$ it is asymptotic to the stable line $y = -x$ (fourth quadrant). Note $x^2 - y^2 = e^{2t}$: the orbit is the right branch of the hyperbola family, parametrized by $t$.


---

### **Exercise 3.5 — Classification and phase portraits**
Classify the origin (type and stability) using the trace–determinant diagram, and sketch the phase portrait:

**a)** $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ **b)** $\begin{pmatrix} -2 & 1 \\ 1 & -2 \end{pmatrix}$ **c)** $\begin{pmatrix} 1 & -5 \\ 1 & -1 \end{pmatrix}$ **d)** $\begin{pmatrix} -1 & 2 \\ -2 & -1 \end{pmatrix}$
**e)** $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ **f)** $\begin{pmatrix} 3 & 0 \\ 0 & 3 \end{pmatrix}$ **g)** $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$

| Matrix | $\tau$ | $\Delta$ | $\tau^2 - 4\Delta$ | Eigenvalues | Type |
|---|---|---|---|---|---|
| a | 2 | $-3$ | 16 | $3, -1$ | **saddle** (unstable) |
| b | $-4$ | 3 | 4 | $-1, -3$ | **stable node** |
| c | 0 | 4 | $-16$ | $\pm 2i$ | **center** (stable, not asymptotically) |
| d | $-2$ | 5 | $-16$ | $-1 \pm 2i$ | **stable spiral** |
| e | 4 | 4 | 0 | $2, 2$ (one eigenvector) | **unstable degenerate node** |
| f | 6 | 9 | 0 | $3, 3$ ($A = 3I$) | **unstable star** |
| g | 2 | 0 | 4 | $2, 0$ | **line of equilibria** (unstable) |

Sketch notes:

- **a:** eigenvectors $(1,1)$ (out) and $(1,-1)$ (in), hyperbolas between.
- **b:** eigenvectors $(1, 1)$ ($\lambda = -1$, slow) and $(1, -1)$ ($\lambda = -3$, fast); orbits enter tangent to $y = x$.
- **c:** ellipses; at $(1, 0)$, $\dot{\mathbf x} = (1, 1)$: counterclockwise.
- **d:** at $(1, 0)$, $\dot{\mathbf x} = (-1, -2)$: clockwise inward spirals.
- **e:** single eigenvector $(1, 0)$; all orbits leave the origin tangent to the $x$-axis and bend.
- **f:** straight rays outward.
- **g:** the line $x + y = 0$ ($\ker A$) consists of equilibria; other orbits are straight lines parallel to $(1, 1)$, moving away from that line ($\lambda = 2$).


---

### **Exercise 3.6 — Stability**
Decide whether the origin is asymptotically stable, stable (not asymptotically) or unstable:

**a)** $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ **b)** $\begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$ **c)** $\begin{pmatrix} 0 & 1 \\ -4 & 0 \end{pmatrix}$ **d)** $\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$ **e)** $\begin{pmatrix} 0 & 0 \\ 0 & -3 \end{pmatrix}$

**a)** $\lambda = 0$ (double) with a Jordan block: $x = x_0 + y_0t$, $y = y_0$. Orbits with $y_0 \ne 0$ go to infinity: **unstable**.

**b)** $A = 0$: every point is an equilibrium; solutions are constant: **stable, not asymptotically**.

**c)** $\lambda = \pm 2i$: center: **stable, not asymptotically**.

**d)** $\lambda = -1$ (double, Jordan block): $\operatorname{Re}\lambda < 0$: **asymptotically stable** (degenerate node; the factor $te^{-t}$ still decays).

**e)** $\lambda = 0, -3$, diagonal (semisimple): the $x$-axis is a line of equilibria, other orbits approach it vertically: **stable, not asymptotically** (the origin attracts only the $y$-axis).


---

### **Exercise 3.7 — Trace–determinant bifurcation diagram**
For $A(a) = \begin{pmatrix} a & 1 \\ -4 & -2 \end{pmatrix}$, $a \in \mathbb R$:

**a)** Express $\tau$ and $\Delta$ in terms of $a$ and draw the curve $(\tau(a), \Delta(a))$ in the trace–determinant plane.

$\tau = a - 2$, $\Delta = -2a + 4 = 4 - 2a$. Eliminating $a = \tau + 2$: $\Delta = -2\tau$, a **straight line** through $(0, 0)$ with slope $-2$, traversed from upper left ($a \to -\infty$) to lower right.

$$
\tau^2 - 4\Delta = (a - 2)^2 - 4(4 - 2a) = a^2 + 4a - 12 = (a + 6)(a - 2).
$$

**b)** Find all values of $a$ where the type of the origin changes, and the type in each interval.

| $a$ | $\tau$ | $\Delta$ | $\tau^2 - 4\Delta$ | Type |
|---|---|---|---|---|
| $a < -6$ | $< 0$ | $> 0$ | $> 0$ | stable node |
| $a = -6$ | $-8$ | 16 | 0 | stable degenerate node |
| $-6 < a < 2$ | $< 0$ | $> 0$ | $< 0$ | stable spiral |
| $a = 2$ | 0 | 0 | 0 | $\lambda = 0$ double: $A^2 = 0$ (nilpotent); the line $2x + y = 0$ is made of equilibria and the other orbits are parallel lines (shear) |
| $a > 2$ | $> 0$ | $< 0$ | $> 0$ | saddle |

Bifurcation values: $a = -6$ (node ↔ spiral, no change of stability) and $a = 2$ (sink ↔ saddle: the curve crosses $\Delta = 0$; at $a = 2$ it passes through the origin of the plane).

---

### **Exercise 3.8 — Topological equivalence**
Which of these systems have topologically equivalent flows?

$$
A_1 = \begin{pmatrix} -1 & 0 \\ 0 & -3 \end{pmatrix},\ 
A_2 = \begin{pmatrix} -1 & 2 \\ -2 & -1 \end{pmatrix},\ 
A_3 = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix},\ 
A_4 = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix},\ 
A_5 = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix},\ 
A_6 = \begin{pmatrix} 3 & 0 \\ 0 & -1 \end{pmatrix}
$$

Hyperbolic classes are determined by the number of eigenvalues with negative real part:

| Matrix | Eigenvalues | # with $\operatorname{Re} < 0$ | Class |
|---|---|---|---|
| $A_1$ | $-1, -3$ | 2 | sink |
| $A_2$ | $-1 \pm 2i$ | 2 | sink |
| $A_3$ | $3, -1$ | 1 | saddle |
| $A_4$ | $2, 2$ | 0 | source |
| $A_5$ | $\pm i$ | — | **non-hyperbolic** (center) |
| $A_6$ | $3, -1$ | 1 | saddle |

**Equivalent:** $A_1 \sim A_2$ (a node and a spiral are topologically equivalent), and $A_3 \sim A_6$. $A_4$ and $A_5$ are each in their own class.

---

### **Exercise 3.9 — Gradient systems**
Decide whether each system is a gradient system. If it is, find the potential $V$, the equilibria and their type, and sketch the level curves of $V$ with the orbits.

**a)** $\dot x = -2x + y$, $\dot y = x - 2y$

$\frac{\partial f}{\partial y} = 1 = \frac{\partial g}{\partial x}$: **gradient**. $-\frac{\partial V}{\partial x} = -2x + y \Rightarrow V = x^2 - xy + h(y)$; $-\frac{\partial V}{\partial y} = x - h'(y) = x - 2y \Rightarrow h = y^2$:

$$
V(x, y) = x^2 - xy + y^2.
$$

Only equilibrium $(0, 0)$, the minimum of $V$ (positive definite quadratic form); eigenvalues of $\begin{pmatrix} -2 & 1 \\ 1 & -2 \end{pmatrix}$: $-1, -3$: **stable node**. Level curves: ellipses with axes along $y = \pm x$; orbits cross them perpendicularly toward the center.

**b)** $\dot x = x - x^3$, $\dot y = -y$

$$
\frac{\partial f}{\partial y}=0=\frac{\partial g}{\partial x}
$$

therefore is gradient.

$$
\begin{align*}
-\frac{\partial V}{\partial x}=x^{3}-x  \\
\Rightarrow V=\frac{x^{4}}{4}-\frac{x^{2}}{2}+h(y)  \\
-\frac{\partial V}{\partial y}=h'(y)=-y \\
\Rightarrow h(y)=\frac{y^{2}}{2}
\end{align*}
$$

$\therefore\quad V=\frac{x^{4}}{4}-\frac{x^{2}}{2}+\frac{y^{2}}{2}$

Equilibria $(0, 0)$, $(\pm 1, 0)$. Jacobian $\operatorname{diag}(1 - 3x^2, -1)$: at $(0, 0)$: $\operatorname{diag}(1, -1)$, **saddle** (saddle point of $V$); at $(\pm 1, 0)$: $\operatorname{diag}(-2, -1)$, **stable nodes** (minima of $V$, a "double well"). The $y$-axis is the stable manifold of the saddle and separates the two basins of attraction.

**c)** $\dot x = y$, $\dot y = -x$

$\frac{\partial f}{\partial y} = 1 \ne -1 = \frac{\partial g}{\partial x}$: **not gradient** (consistent: it is a center with closed orbits, impossible for a gradient system).

---

### **Exercise 3.10 — Non-autonomous linear systems**

**a)** Solve $\dot{\mathbf x} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}\mathbf x + \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ and describe its orbits.

$A^2 = -I$, so $A^{-1} = -A$ and $\mathbf x^* = -A^{-1}\mathbf b = A\mathbf b = (1, 0)$. With $e^{tA} = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}$:

$$
\mathbf x(t) = \begin{pmatrix} 1 \\ 0 \end{pmatrix} + \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}\left(\mathbf x_0 - \begin{pmatrix} 1 \\ 0 \end{pmatrix}\right).
$$

Orbits: circles centered at $(1, 0)$, traversed clockwise with period $2\pi$ (a center shifted to $(1, 0)$).

**b)** Solve $\dot x_1 = -x_1$, $\dot x_2 = -2x_2 + e^{-t}$, with $\mathbf x(0) = (x_{10}, x_{20})$. What happens as $t \to \infty$?

$x_1 = x_{10}e^{-t}$. For $x_2$: integrating factor $e^{2t}$, $(x_2e^{2t})' = e^{t}$, $x_2e^{2t} = e^t + C$:

$$
x_2(t) = e^{-t} + (x_{20} - 1)e^{-2t}.
$$

Both components go to 0: every solution approaches the origin (now along the direction $(x_{10}, 1)$, dominated by $e^{-t}$).

---

### **Exercise 3.11 — Application: damped oscillator**
A mass–spring system satisfies $\ddot x + c\dot x + 4x = 0$, $c \ge 0$.

**a)** Write it as a first-order system and compute $\tau$ and $\Delta$.

$y = \dot x$: $A = \begin{pmatrix} 0 & 1 \\ -4 & -c \end{pmatrix}$, $\tau = -c$, $\Delta = 4$, $\tau^2 - 4\Delta = c^2 - 16$.

**b)** Classify the equilibrium for every $c \ge 0$ and interpret physically (undamped, underdamped, critically damped, overdamped).

| $c$ | Type | Physical behavior |
|---|---|---|
| $0$ | center | undamped: oscillates forever with frequency 2 |
| $0 < c < 4$ | stable spiral | underdamped: decaying oscillations |
| $c = 4$ | stable degenerate node | critically damped: fastest return without oscillating |
| $c > 4$ | stable node | overdamped: slow return without oscillation |

**c)** For $c = 4$, find $e^{tA}$.

$\lambda = -2$ (double), $A + 2I = \begin{pmatrix} 2 & 1 \\ -4 & -2 \end{pmatrix}$, $(A + 2I)^2 = 0$:

$$
e^{tA} = e^{-2t}\left[I + t(A + 2I)\right] = e^{-2t}\begin{pmatrix} 1 + 2t & t \\ -4t & 1 - 2t \end{pmatrix}.
$$

---

### **Exercise 3.12 [PY] — Jordan forms and $e^{tA}$ by computer**

**a)** Use SymPy to obtain the Jordan form and $e^{tA}$ of the three matrices of Exercise 3.2, and compare with your hand results. Why may the matrix $P$ returned by SymPy differ from yours?

**b)** Cross-check each symbolic $e^{tA}$ at $t = 0.7$ against `scipy.linalg.expm`.

### **Exercise 3.13 [PY] — Phase portraits and the trace–determinant plane**

**a)** Draw the phase portraits of the seven matrices of Exercise 3.5 (streamplot plus real eigenvector lines) and compare with your sketches.

**b)** Draw the trace–determinant diagram and the path of $A(a)$ from Exercise 3.7 for $-10 \le a \le 4$. Mark the points $a = -6$ and $a = 2$.

### **Exercise 3.14 [PY] — Gradient system and basins**
For the double-well system of Exercise 3.9(b):

**a)** Plot the level curves of $V$ and the streamplot together.

**b)** Integrate one orbit and verify numerically that $V$ decreases along it.

**c)** Integrate from a $41 \times 41$ grid of initial conditions in $[-2, 2]^2$ and record which equilibrium each one approaches. What separates the two basins?

---

# **Unit 4 — Continuous Nonlinear Systems**

---

### **Exercise 4.1 — Competing species**
$\dot x = x(3 - x - 2y)$, $\dot y = y(2 - x - y)$, $x, y \ge 0$.

**a)** Find the equilibria and classify them by linearization.

$x = 0$ or $x + 2y = 3$; $y = 0$ or $x + y = 2$. Equilibria: $(0, 0)$, $(3, 0)$, $(0, 2)$, and from $x + 2y = 3$, $x + y = 2$: $(1, 1)$.

$$
J = \begin{pmatrix} 3 - 2x - 2y & -2x \\ -y & 2 - x - 2y \end{pmatrix}.
$$

| Equilibrium | $J$ | Eigenvalues | Type |
|---|---|---|---|
| $(0, 0)$ | $\begin{pmatrix} 3 & 0 \\ 0 & 2 \end{pmatrix}$ | $3, 2$ | unstable node |
| $(3, 0)$ | $\begin{pmatrix} -3 & -6 \\ 0 & -1 \end{pmatrix}$ | $-3, -1$ | stable node |
| $(0, 2)$ | $\begin{pmatrix} -1 & 0 \\ -2 & -2 \end{pmatrix}$ | $-1, -2$ | stable node |
| $(1, 1)$ | $\begin{pmatrix} -1 & -2 \\ -1 & -1 \end{pmatrix}$ | $-1 \pm \sqrt 2$ | **saddle** ($\Delta = -1$) |

All are hyperbolic, so by Hartman–Grobman the classification holds for the nonlinear system.

**b)** Draw the nullclines and the phase portrait. What is the biological outcome?

Nullclines: $x$-nullclines $x = 0$ and $x + 2y = 3$; $y$-nullclines $y = 0$ and $x + y = 2$. The two interior lines cross at the saddle $(1, 1)$. The stable manifold of the saddle (a curve through $(1, 1)$ coming from the origin and from infinity) divides the quadrant into two **basins**: initial conditions on one side go to $(3, 0)$ (species $y$ dies out), on the other side to $(0, 2)$ (species $x$ dies out). **Competitive exclusion**: the winner depends on the initial populations; coexistence $(1, 1)$ is unstable.

---

### **Exercise 4.2 — Predator–prey**
$\dot x = x(2 - y)$, $\dot y = y(x - 1)$, $x, y \ge 0$.

**a)** Find and classify the equilibria by linearization. Why is the linearization inconclusive at one of them?

Equilibria $(0, 0)$ and $(1, 2)$. $J = \begin{pmatrix} 2 - y & -x \\ y & x - 1 \end{pmatrix}$.

- $(0, 0)$: $\operatorname{diag}(2, -1)$: **saddle** (the axes are invariant: prey grows alone, predators die alone).
- $(1, 2)$: $\begin{pmatrix} 0 & -1 \\ 2 & 0 \end{pmatrix}$, $\lambda = \pm i\sqrt 2$: **linear center**. It is non-hyperbolic, so Hartman–Grobman does not apply: the nonlinear system could have a center or a spiral there.

**b)** Show that $H(x, y) = x - \ln x + y - 2\ln y$ is constant along orbits and conclude what the orbits look like.

$$
\dot H = \left(1 - \frac{1}{x}\right)\dot x + \left(1 - \frac{2}{y}\right)\dot y = \frac{x - 1}{x}x(2 - y) + \frac{y - 2}{y}y(x - 1) = (x - 1)(2 - y) + (y - 2)(x - 1) = 0.
$$

$H$ is constant along orbits, so they lie on level curves of $H$. $H$ is the sum of $x - \ln x$ (convex, minimum at $x = 1$) and $y - 2\ln y$ (convex, minimum at $y = 2$): it has a strict minimum at $(1, 2)$ and its level curves near it are **closed curves**. Hence $(1, 2)$ is a **nonlinear center** and every orbit in the open quadrant is a closed orbit: periodic oscillations of both populations.

---

### **Exercise 4.3 — When linearization fails**
Consider $\dot x = -y + ax(x^2 + y^2)$, $\dot y = x + ay(x^2 + y^2)$, with $a$ a constant.

**a)** Linearize at the origin and classify.

$J(0, 0) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, $\lambda = \pm i$: linear **center** (counterclockwise), whatever $a$.

**b)** Write the system in polar coordinates and determine the true behavior for $a > 0$, $a = 0$ and $a < 0$.

$r\dot r = x\dot x + y\dot y = a(x^2 + y^2)^2 = ar^4$ and $r^2\dot\theta = x\dot y - y\dot x = x^2 + y^2 = r^2$:

$$
\dot r = ar^3,\qquad \dot\theta = 1.
$$

- $a > 0$: $r$ increases: **unstable spiral** (in fact $r$ blows up in finite time).
- $a = 0$: $r$ constant: true **center**.
- $a < 0$: $r$ decreases to 0 (slowly, $r \sim 1/\sqrt{2\lvert a\rvert t}$): **stable spiral**.

The same linearization (a center) corresponds to three different nonlinear behaviors: for non-hyperbolic equilibria linearization does not decide.

---

### **Exercise 4.4 — The pendulum**
$\dot\theta = \omega$, $\dot\omega = -\sin\theta - c\omega$, $c \ge 0$.

**a)** Find the equilibria and classify them for $c = 0$, $0 < c < 2$ and $c > 2$.

Equilibria: $\omega = 0$, $\sin\theta = 0$: $(k\pi, 0)$. $J = \begin{pmatrix} 0 & 1 \\ -\cos\theta & -c \end{pmatrix}$.

- $k$ **odd** ($\cos\theta = -1$): $J = \begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$, $\Delta = -1 < 0$: **saddle** for every $c$ (inverted pendulum).
- $k$ **even** ($\cos\theta = 1$): $J = \begin{pmatrix} 0 & 1 \\ -1 & -c \end{pmatrix}$, $\tau = -c$, $\Delta = 1$, $\tau^2 - 4\Delta = c^2 - 4$:
    - $c = 0$: linear center (non-hyperbolic; see (b));
    - $0 < c < 2$: **stable spiral** (damped oscillations around the bottom);
    - $c > 2$: **stable node** (overdamped);
    - ($c = 2$: stable degenerate node.)

**b)** For $c = 0$, show that $E = \frac{1}{2}\omega^2 - \cos\theta$ is conserved and conclude that $(0, 0)$ is a nonlinear center.

$\dot E = \omega\dot\omega + \sin\theta\,\dot\theta = \omega(-\sin\theta) + \sin\theta\,\omega = 0$. Near $(0, 0)$, $E \approx -1 + \frac{\omega^2}{2} + \frac{\theta^2}{2}$ has a strict minimum, so its level curves are closed curves around $(0, 0)$: **nonlinear center** (small oscillations are periodic). For larger energies ($E > 1$) the orbits are rotations (the pendulum goes over the top), separated from oscillations by the separatrices through the saddles ($E = 1$).

---

### **Exercise 4.5 — Lyapunov functions**

**a)** Show that the origin of $\dot x = -x + y^2$, $\dot y = -y - xy$ is globally asymptotically stable, using $V = x^2 + y^2$.

**b)** For $\dot x = -x^3 + y$, $\dot y = -x - y^3$: show that linearization is inconclusive, and use a Lyapunov function to decide the stability of the origin.

---

### **Exercise 4.6 — Limit cycle**
$\dot x = x - y - x(x^2 + y^2)$, $\dot y = x + y - y(x^2 + y^2)$.

**a)** Write the system in polar coordinates.

**b)** Find the equilibria and the closed orbits, and determine their stability.

**c)** Solve the radial equation for $r(0) = r_0 > 0$ and verify the limit behavior.

---

### **Exercise 4.7 — Poincaré–Bendixson**
$\dot x = x - y - x(x^2 + 2y^2)$, $\dot y = x + y - y(x^2 + 2y^2)$.

**a)** Show that the origin is the only equilibrium and classify it.

**b)** Find an annulus $r_1 \le r \le r_2$ that is a trapping region, and conclude that there is a closed orbit.

---

### **Exercise 4.8 — No closed orbits**

**a)** Show that $\dot x = y$, $\dot y = -x - y + x^2$ has no closed orbits.

**b)** Explain why the system of Exercise 3.9(b) has no closed orbits, and why the competing species system of 4.1 cannot have closed orbits enclosing only one of its equilibria in the open first quadrant (hint: index of a saddle).

---

### **Exercise 4.9 [PY] — Automatic linearization**

**a)** Write a function that finds the equilibria of a planar system with SymPy, computes the Jacobian at each and classifies them with trace and determinant. Apply it to Exercise 4.1.

**b)** Apply it to the damped pendulum $\dot\theta = \omega$, $\dot\omega = -\sin\theta - 0.5\omega$. Why does `sympy.solve` need help here?

### **Exercise 4.10 [PY] — Van der Pol limit cycle**
$\ddot x - \mu(1 - x^2)\dot x + x = 0$.

**a)** Draw the phase portrait for $\mu = 1$ with orbits starting inside and outside the cycle.

**b)** Estimate numerically the period and the amplitude (maximum of $x$) of the limit cycle for $\mu = 0.1$, $1$ and $3$. How do they change with $\mu$?

### **Exercise 4.11 [PY] — Numerical methods vs. conserved quantities**
For the predator–prey system of 4.2 starting at $(2, 2)$:

**a)** Integrate up to $t = 50$ with Euler ($h = 0.01$) and with `solve_ivp` (`rtol=1e-9`), and compute $H(x, y)$ at the end with both. Compare with $H(2, 2)$.

**b)** Plot both orbits. What qualitative error does Euler make?

### **Exercise 4.12 [PY] — Locating the closed orbit of 4.7**

**a)** Integrate the system of Exercise 4.7 from $(0.01, 0)$ and from $(3, 0)$ and plot both orbits.

**b)** Estimate the minimum and maximum radius of the closed orbit and its period. Are they consistent with the annulus found by hand?

---

# **Unit 5 — Discrete Dynamical Systems**

---

### **Exercise 5.1 — First-order linear equations**

**a)** Solve $x_{n+1} = 0.5x_n + 3$, $x_0 = 10$, find its fixed point and its stability, and draw the cobweb diagram.

**b)** Same for $x_{n+1} = -2x_n + 3$, $x_0 = 2$.

**c)** Solve $x_{n+1} = 2x_n + 3^n$, $x_0 = 0$.

**d)** A loan of \$100 000 at 1% monthly interest is paid in 24 equal monthly payments. Model the debt with a difference equation and find the payment.

---

### **Exercise 5.2 — Nonlinear maps (logistic)**
$f(x) = rx(1 - x)$.

**a)** Find the fixed points and their stability as functions of $r > 0$.

**b)** For $r = 2.5$, draw the cobweb diagram starting at $x_0 = 0.1$.

**c)** For $r = 3.2$, show that the nonzero fixed point is unstable, find the 2-cycle and determine its stability.

---

### **Exercise 5.3 — Higher-order equations**

**a)** Find a closed formula for the Fibonacci numbers ($F_0 = 0$, $F_1 = 1$).

**b)** Solve $x_{n+2} - 4x_{n+1} + 4x_n = 0$, $x_0 = 1$, $x_1 = 4$.

**c)** Solve $x_{n+2} + x_n = 0$, $x_0 = 1$, $x_1 = 1$. Is the solution periodic?

**d)** Solve $x_{n+2} - 5x_{n+1} + 6x_n = 4$, $x_0 = 0$, $x_1 = 1$.

---

### **Exercise 5.4 — Reduction to a system**
Write the Fibonacci recurrence as a system $\mathbf u_{n+1} = A\mathbf u_n$, find the eigenvalues of $A$, and explain why $F_{n+1}/F_n \to \frac{1 + \sqrt5}{2}$.

---

### **Exercise 5.5 — Systems: eigenvalue method**

**a)** $\mathbf x_{n+1} = \begin{pmatrix} 0.8 & 0.3 \\ 0.2 & 0.7 \end{pmatrix}\mathbf x_n$, $\mathbf x_0 = (1, 0)^{T}$. Find $\mathbf x_n$ and its limit. Interpret as a Markov chain.

**b)** $\mathbf x_{n+1} = \begin{pmatrix} 1 & 2 \\ 3 & 0 \end{pmatrix}\mathbf x_n$. Find the general solution, classify the origin and describe the orbits.

---

### **Exercise 5.6 — Similar matrices**
Let $A = \begin{pmatrix} 3 & -1 \\ 1 & 1 \end{pmatrix}$.

**a)** Show that $A$ is not diagonalizable and find its Jordan form $J$ and $P$.

**b)** Compute $A^n$.

---

### **Exercise 5.7 — Stability triangle**

**a)** Decide the stability of the origin for
$\begin{pmatrix} 0.5 & 0.2 \\ 0.1 & 0.3 \end{pmatrix}$, $\begin{pmatrix} 1.2 & 0 \\ 0 & 0.5 \end{pmatrix}$, $\begin{pmatrix} 0 & -0.5 \\ 1 & 1 \end{pmatrix}$, $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$, using the Jury conditions.

**b)** For $A(a) = \begin{pmatrix} a & 1 \\ -0.5 & 0 \end{pmatrix}$, find the values of $a$ for which the origin is asymptotically stable, the bifurcation values, which eigenvalue crosses the unit circle at each, and where the eigenvalues are complex.

---

### **Exercise 5.8 — Non-homogeneous system**
Solve $\mathbf x_{n+1} = \begin{pmatrix} 0.5 & 0 \\ 0.2 & 0.5 \end{pmatrix}\mathbf x_n + \begin{pmatrix} 1 \\ 1 \end{pmatrix}$: find the fixed point and its stability, and $\mathbf x_n$ for $\mathbf x_0 = \mathbf 0$.

---

### **Exercise 5.9 — Application: Leslie model**
A population has three age classes with Leslie matrix

$$
L = \begin{pmatrix} 0 & 1 & 2 \\ 0.5 & 0 & 0 \\ 0 & 0.5 & 0 \end{pmatrix}.
$$

**a)** Interpret the entries.

**b)** Find the eigenvalues of $L$ and the dominant one. Will the population grow, decline or stabilize?

**c)** Find the stable age distribution.

---

### **Exercise 5.10 [PY] — Logistic map**

**a)** Draw the cobweb diagrams for $r = 2.5$, $3.2$ and $3.5$ starting at $x_0 = 0.1$, and print the last 8 iterates after 1000 steps. What is the period of the attractor in each case?

**b)** Draw the bifurcation diagram for $2.5 \le r \le 4$.

**c)** Estimate numerically the values $r_1, r_2, r_3, r_4$ where the period of the attractor becomes 2, 4, 8, 16, and the ratios $\frac{r_2 - r_1}{r_3 - r_2}$, $\frac{r_3 - r_2}{r_4 - r_3}$.

### **Exercise 5.11 [PY] — Leslie model by iteration**
With the matrix $L$ of Exercise 5.9 and $\mathbf x_0 = (100, 0, 0)$:

**a)** Iterate 60 times; report the age distribution (proportions) and the total population. Compare with 5.9(c).

**b)** Implement the power method to obtain the dominant eigenvalue and its eigenvector.

---
