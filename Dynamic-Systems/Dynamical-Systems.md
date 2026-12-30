
---

# **Dynamical Systems — Theorems, Methods and Phase Portraits Compendium**
*Notes for Sistemas Dinámicos (MAC, FES Acatlán), Units 1–5 of the syllabus. Main references: Strogatz, Hirsch–Smale–Devaney, Sandefur.*

> Notation. Continuous systems: $\dot{\mathbf x} = \frac{d\mathbf x}{dt} = \mathbf f(\mathbf x)$. Discrete systems: $\mathbf x_{n+1} = \mathbf f(\mathbf x_n)$. $\tau = \operatorname{tr}A$ and $\Delta = \det A$ for a $2 \times 2$ matrix $A$. The CAS topics (2.7, 3.10, 4.2, 5.7) appear as short snippets at the end of each unit and are developed in full in the [Computer Lab appendix](#appendix--computer-lab), together with numerical integration.

---

# **Table of Contents**

- [Unit 1 — Introduction](#unit-1--introduction-to-dynamical-systems)
- [Unit 2 — Scalar differential equations](#unit-2--scalar-differential-equations)
- [Unit 3 — Continuous linear systems](#unit-3--continuous-dynamical-systems-i-linear-systems)
- [Unit 4 — Continuous nonlinear systems](#unit-4--continuous-dynamical-systems-ii-nonlinear-systems)
- [Unit 5 — Discrete dynamical systems](#unit-5--discrete-dynamical-systems)
- [Appendix — Computer Lab](#appendix--computer-lab)
- [Quick reference](#quick-reference)
- [Glossary English–Spanish](#glossary-englishspanish)

---

# **Unit 1 — Introduction to Dynamical Systems**

---

> **Worked examples** are numbered by section (Example 3.3.2 is the second example of Section 3.3), so the numbers of definitions and theorems do not change. The examples that were already in the notes (2.1, 2.3, 4.3, and the loan and Fibonacci examples) keep their places. No new example repeats a problem of the exercise file.

## **1.1 The concept of a dynamical system**

A **dynamical system** consists of

1. a **state space** (phase space) $X$, whose points describe completely the state of the system at a given moment (e.g. $\mathbb R^n$);
2. a **time set** $T$: $\mathbb R$ (continuous time) or $\mathbb Z$, $\mathbb N$ (discrete time);
3. an **evolution rule** that determines the future state from the present one: a differential equation $\dot{\mathbf x} = \mathbf f(\mathbf x)$ or a map $\mathbf x_{n+1} = \mathbf f(\mathbf x_n)$.

Formally, it is a family of maps $\varphi_t\colon X \to X$ (the **flow**, or the iterates $\mathbf f^n$) with

$$
\varphi_0 = \text{identity},\qquad \varphi_{t+s} = \varphi_t \circ \varphi_s.
$$

"The state now determines the state at every later time" is the core idea: **determinism**.

## **1.2 Classic problems**

| Problem | Model | Type |
|---|---|---|
| Population growth (Malthus) | $\dot x = rx$ | continuous, linear |
| Logistic growth (Verhulst) | $\dot x = rx\left(1 - \frac{x}{K}\right)$ | continuous, nonlinear |
| Newton's cooling | $\dot T = -k(T - T_a)$ | continuous, linear (affine) |
| Pendulum | $\ddot\theta + \frac{g}{L}\sin\theta = 0$ | continuous, nonlinear, 2-D |
| Mass–spring with damping | $m\ddot x + c\dot x + kx = 0$ | continuous, linear, 2-D |
| Predator–prey (Lotka–Volterra) | $\dot x = ax - bxy$, $\dot y = -cy + dxy$ | continuous, nonlinear, 2-D |
| Loans, interest | $D_{n+1} = (1 + i)D_n - P$ | discrete, linear |
| Logistic map | $x_{n+1} = rx_n(1 - x_n)$ | discrete, nonlinear |
| Age-structured population (Leslie) | $\mathbf x_{n+1} = L\mathbf x_n$ | discrete, linear, $n$-D |

## **1.3 Characterization and classification**

| Criterion | Types |
|---|---|
| Time | **continuous** (ODEs) / **discrete** (difference equations, maps) |
| Dependence on time | **autonomous** ($\mathbf f$ does not depend on $t$ or $n$) / non-autonomous |
| Linearity | **linear** ($\mathbf f(\mathbf x) = A\mathbf x$, or affine $A\mathbf x + \mathbf b$) / nonlinear |
| Dimension | dimension of the state space (= number of first-order equations) |
| Determinism | deterministic / stochastic |
| Invertibility | invertible (flows of ODEs are always invertible) / non-invertible (many maps) |

Any ODE of order $n$ is a first-order system of dimension $n$ ($x_1 = x$, $x_2 = \dot x$, …), and a non-autonomous system in $\mathbb R^n$ becomes autonomous in $\mathbb R^{n+1}$ by adding $\dot t = 1$.

### **Example 1.3.1 (classifying)**

1. $\ddot x + 0.2\dot x + x^3 = \cos t$ (forced Duffing oscillator): continuous; **non-autonomous** ($\cos t$); nonlinear ($x^3$); order 2, so dimension 2 with $x_1 = x$, $x_2 = \dot x$:
$$\dot x_1 = x_2,\qquad \dot x_2 = -0.2x_2 - x_1^3 + \cos t.$$
   Adding $x_3 = t$ ($\dot x_3 = 1$) makes it autonomous of dimension 3.
2. $x_{n+1} = x_n + 0.1\sin x_n$: discrete, autonomous, nonlinear, dimension 1.
3. $\mathbf x_{n+1} = \begin{pmatrix} 0 & 2 \\ 0.5 & 0 \end{pmatrix}\mathbf x_n + \begin{pmatrix} 1 \\ 0 \end{pmatrix}$: discrete, autonomous, linear (affine), dimension 2.

## **1.4 State space and trajectories**

- A **solution** (solution curve) is a function $t \mapsto \mathbf x(t)$; its graph lives in $T \times X$.
- An **orbit** (trajectory) of $\mathbf x_0$ is its image in $X$: $\{\varphi_t(\mathbf x_0) : t \in T\}$, traversed in the direction of increasing $t$.
- The **phase portrait** is the state space drawn with representative orbits and arrows.
- **Equilibrium** (fixed point): $\mathbf f(\mathbf x^*) = \mathbf 0$ (continuous) or $\mathbf f(\mathbf x^*) = \mathbf x^*$ (discrete); its orbit is a single point.
- **Periodic orbit:** $\varphi_T(\mathbf x_0) = \mathbf x_0$ for some $T > 0$; a closed curve (continuous) or a finite cycle of points (discrete).
- For autonomous ODEs with $\mathbf f$ of class $C^1$, **orbits never cross**: through each point passes exactly one orbit (existence and uniqueness).

### **Example 1.4.1 (solution curve vs. orbit)**

$\ddot x + 4x = 0$ becomes $\dot x = y$, $\dot y = -4x$. With $\mathbf x_0 = (1, 0)$ the solution is $x = \cos 2t$, $y = -2\sin 2t$.

- **Solution curve:** the helix $t \mapsto (t, \cos 2t, -2\sin 2t)$ in $(t, x, y)$ space.
- **Orbit:** its projection on the $(x, y)$ plane: $x^2 + \frac{y^2}{4} = \cos^2 2t + \sin^2 2t = 1$, an **ellipse**, run clockwise (at $(1, 0)$ the velocity is $(0, -4)$, pointing down). It is a **periodic orbit** of period $\pi$.
- Every orbit is an ellipse $4x^2 + y^2 = C$ (because $\frac{d}{dt}(4x^2 + y^2) = 8x\dot x + 2y\dot y = 8xy - 8xy = 0$), and the only equilibrium is the origin. Different ellipses never cross.

## **1.5 Methods for analyzing dynamical systems**

| Method | What it gives | Example |
|---|---|---|
| **Analytic** | explicit formula for the solution | separable equations, $e^{tA}$, characteristic roots |
| **Qualitative (geometric)** | long-term behavior without solving: equilibria, stability, phase portraits | phase line, linearization, Lyapunov functions |
| **Numerical** | approximate solutions for specific initial conditions | Euler, Runge–Kutta, iterating a map |

**Which methods does the course use?** All three, with different weight:

| Method | Where it appears in this course |
|---|---|
| Analytic | **Fully in scope** for linear problems: flows of scalar equations (Unit 2), $e^{tA}$, Jordan forms and fundamental matrices (Unit 3), closed-form solutions of linear difference equations and $A^n$ (Unit 5). Exam problems routinely ask for them. |
| Qualitative | The **core** of Units 2, 4 and the phase-portrait parts of 3 and 5: most nonlinear systems cannot be solved explicitly, so their behavior is studied geometrically (equilibria, stability, linearization, Lyapunov, limit cycles). |
| Numerical | Not an exam topic by itself (that belongs to *Análisis Numérico*), but it is how phase portraits and orbits are drawn with a computer (syllabus topics 2.7, 3.10, 4.2, 5.7). It is developed in the **Computer Lab appendix**. |

So the sentence to remember is: *explicit solutions when the system is linear, geometry when it is not, and the computer to see and check both.*

---

# **Unit 2 — Scalar Differential Equations**

---

## **2.1 Analytic vs. qualitative approach**

For $\dot x = f(x)$ (autonomous, one dimension) we could solve by separation of variables, $\int\frac{dx}{f(x)} = t + C$, but the integral may be impossible and the answer hard to read. The **geometric** view reads everything from the graph of $f$: where $f > 0$ the state increases, where $f < 0$ it decreases, and where $f = 0$ it stays.

**Example 2.1.** $\dot x = \sin x$. Separating: $t = \ln\left|\frac{\csc x_0 + \cot x_0}{\csc x + \cot x}\right|$, nearly useless. Geometrically: equilibria at $x = k\pi$; $\sin x > 0$ on $(0, \pi)$ so orbits move right toward $\pi$; hence $x = \pi$ attracts, $x = 0$ repels. Any solution with $0 < x_0 < \pi$ tends to $\pi$.

## **2.2 Slope fields, isoclines, stability**

### **Slope (direction) field**

For $\dot x = f(t, x)$, draw at each point $(t, x)$ a small segment of slope $f(t, x)$. Solutions are curves tangent to the field at every point.

### **Isoclines**

The **isocline** of slope $c$ is the curve $f(t, x) = c$: along it all segments have the same slope. Drawing a few isoclines is the fast way to sketch the field. The isocline $c = 0$ (**nullcline**) separates the regions where solutions increase or decrease. For autonomous equations the isoclines are horizontal lines $x = $ const.

### **Equilibria and stability**

$x^*$ is an **equilibrium** if $f(x^*) = 0$ (constant solution $x(t) \equiv x^*$).

- **Stable** (Lyapunov): for every $\varepsilon > 0$ there is $\delta > 0$ such that $\lvert x_0 - x^*\rvert < \delta$ implies $\lvert x(t) - x^*\rvert < \varepsilon$ for all $t \ge 0$.
- **Asymptotically stable** (attractor, sink): stable and $x(t) \to x^*$ for all $x_0$ close enough.
- **Unstable:** not stable (repeller/source if all nearby solutions move away).
- **Semistable:** attracting from one side, repelling from the other.

### **Theorem 2.2 (First derivative criterion)**

Let $f \in C^1$ and $f(x^*) = 0$. The equilibrium is **hyperbolic** if $f'(x^*) \ne 0$, and then:

- $f'(x^*) < 0$ ⟹ asymptotically stable;
- $f'(x^*) > 0$ ⟹ unstable.

**Why:** linearizing, $\dot u = f'(x^*)u$ with $u = x - x^*$, so $u(t) = u_0e^{f'(x^*)t}$.

If $f'(x^*) = 0$ (**non-hyperbolic**) the test is inconclusive: study the **sign of $f$** on both sides. Examples: $\dot x = -x^3$ (stable), $\dot x = x^3$ (unstable), $\dot x = x^2$ (semistable).

### **Example 2.2.1 (criterion and a non-hyperbolic case)**

$\dot x = x(x - 1)^2$. Equilibria: $x = 0$ and $x = 1$. $f'(x) = (x - 1)^2 + 2x(x - 1)$.

- $f'(0) = 1 > 0$: $x = 0$ is **unstable** (hyperbolic).
- $f'(1) = 0$: the criterion is **inconclusive**. Sign of $f$ near 1: $(x - 1)^2 \ge 0$ and $x > 0$, so $f > 0$ on both sides of 1. Arrows point right on both sides: orbits arrive at 1 from the left and leave it to the right → **semistable**.

### **Example 2.2.2 (isoclines)**

$\dot x = t + x$. The isocline of slope $c$ is $t + x = c$, i.e. the line $x = c - t$, of slope $-1$.

- $c = 0$ (nullcline): $x = -t$. Above it ($x > -t$) solutions increase, below they decrease.
- $c = -1$: the line $x = -1 - t$ has slope $-1$, exactly the slope the field prescribes on it, so **this isocline is a solution**.
- Solving (linear): $x = Ce^{t} - t - 1$. Every other solution separates from $x = -1 - t$ exponentially ($Ce^t$): that straight-line solution is unstable.

## **2.3 Phase line and phase portrait**

**Algorithm (phase line)**

1. Find the equilibria (zeros of $f$).
2. Mark them on a line and determine the sign of $f$ in each interval (graph of $f$, or test points).
3. Draw arrows: right where $f > 0$, left where $f < 0$.
4. Classify: arrows pointing in from both sides → stable (●); out on both sides → unstable (○); in on one side and out on the other → semistable.
5. Sketch solutions $x(t)$: horizontal lines at equilibria; increasing/decreasing curves between them, with **inflection points** where $f'(x) = 0$ (since $\ddot x = f'(x)f(x)$). Solutions cannot cross equilibria and approach them asymptotically.

**Example 2.3 (logistic with harvesting).** $\dot x = x(1 - x) - h$.

- $h < \frac{1}{4}$: two equilibria $x_\pm = \frac{1 \pm \sqrt{1 - 4h}}{2}$; $x_+$ stable, $x_-$ unstable (threshold: below it the population collapses).
- $h = \frac{1}{4}$: one semistable equilibrium $x = \frac{1}{2}$.
- $h > \frac{1}{4}$: no equilibria; $\dot x < 0$ always: extinction.

The qualitative change at $h = \frac{1}{4}$ is a **bifurcation** (saddle-node: two equilibria collide and disappear).

### **Example 2.3.1 (complete phase line)**

$\dot x = x^2 - x - 2 = (x - 2)(x + 1)$.

1. Equilibria: $x = -1$, $x = 2$.
2. Signs: $f > 0$ for $x < -1$ and $x > 2$; $f < 0$ for $-1 < x < 2$ (test $x = 0$: $f = -2$).
3. Phase line: $\rightarrow\ \bullet_{-1}\ \leftarrow\ \circ_{2}\ \rightarrow$. So $-1$ is stable ($f'(-1) = -3$) and $2$ unstable ($f'(2) = 3$).
4. Solutions: for $x_0 < 2$, $x(t) \to -1$; for $x_0 > 2$, $x(t)$ grows without bound (in fact it blows up in finite time, since $f \sim x^2$). Inflection points where $f'(x) = 2x - 1 = 0$: on the line $x = \tfrac12$, so solutions starting in $(\tfrac12, 2)$ are concave down, then change concavity when they cross $x = \tfrac12$ on their way to $-1$.

### **Example 2.3.2 (pitchfork bifurcation)**

$\dot x = \mu x - x^3 = x(\mu - x^2)$, with parameter $\mu$.

- $\mu < 0$: only $x = 0$, with $f'(0) = \mu < 0$: stable.
- $\mu = 0$: $\dot x = -x^3$: only $x = 0$, non-hyperbolic but stable (sign of $f$).
- $\mu > 0$: three equilibria $0, \pm\sqrt\mu$. $f'(0) = \mu > 0$: unstable; $f'(\pm\sqrt\mu) = \mu - 3\mu = -2\mu < 0$: both stable.

At $\mu = 0$ the stable origin splits into two stable branches $x = \pm\sqrt\mu$ and becomes unstable: in the bifurcation diagram ($x$ against $\mu$) the curves look like a pitchfork.

In one dimension there are **no oscillations and no periodic orbits**: a solution is monotone, tends to an equilibrium or to $\pm\infty$.

## **2.4 Flows**

### **Definition 2.4**

The **flow** of $\dot x = f(x)$ is the map $\varphi(t, x_0) = \varphi_t(x_0)$ = value at time $t$ of the solution with $x(0) = x_0$.

### **Properties** (for $f \in C^1$)

1. $\varphi_0(x) = x$.
2. **Group property:** $\varphi_t(\varphi_s(x)) = \varphi_{t+s}(x)$ (whenever defined).
3. $\varphi_t$ is invertible with $\varphi_t^{-1} = \varphi_{-t}$; it is continuous (in fact $C^1$) in $t$ and $x$.
4. $\frac{\partial}{\partial t}\varphi_t(x) = f(\varphi_t(x))$.
5. Solutions may be defined only on a finite interval (**blow-up** in finite time) if $f$ grows faster than linearly.

| Equation | Flow $\varphi_t(x_0)$ | Defined for |
|---|---|---|
| $\dot x = ax$ | $x_0e^{at}$ | all $t$ |
| $\dot x = a(x - b)$ | $b + (x_0 - b)e^{at}$ | all $t$ |
| $\dot x = x^2$ | $\dfrac{x_0}{1 - x_0t}$ | $t < 1/x_0$ if $x_0 > 0$ (blow-up) |
| $\dot x = 1 + x^2$ | $\tan(t + \arctan x_0)$ | $\lvert t + \arctan x_0\rvert < \pi/2$ |
| $\dot x = x(1 - x)$ | $\dfrac{x_0e^t}{1 - x_0 + x_0e^t}$ | all $t \ge 0$ if $0 \le x_0 \le 1$ |

**Geometry:** the flow moves every point of the line along its orbit; the orbits of a 1-D flow are the equilibria and the open intervals between them (and the half-lines to $\pm\infty$).

### **Example 2.4.1 (flow of $\dot x = 1 - x^2$)**

1. Separate: $\int\frac{dx}{1 - x^2} = \operatorname{artanh} x = t + C$ for $\lvert x\rvert < 1$, so $x = \tanh(t + C)$ with $\tanh C = x_0$.
2. Addition formula $\tanh(a + b) = \frac{\tanh a + \tanh b}{1 + \tanh a\tanh b}$:
$$\varphi_t(x_0) = \frac{x_0 + \tanh t}{1 + x_0\tanh t}.$$
   (The same formula holds for $\lvert x_0\rvert \ge 1$: check that it satisfies $\dot x = 1 - x^2$ and $\varphi_0(x_0) = x_0$.)
3. **Domain:** the denominator vanishes when $\tanh t = -1/x_0$, which happens for some $t > 0$ only if $x_0 < -1$: those solutions blow up to $-\infty$ at $t = \operatorname{artanh}(-1/x_0)$. For $x_0 \ge -1$ the flow exists for all $t \ge 0$.
4. **Limits:** for $x_0 > -1$, $\varphi_t(x_0) \to \frac{x_0 + 1}{1 + x_0} = 1$: the equilibrium $1$ attracts, $-1$ repels (consistent with $f'(1) = -2$, $f'(-1) = 2$).

## **2.5 Qualitative (topological) equivalence**

### **Definition 2.5**

Two flows $\varphi_t$ on $X$ and $\psi_t$ on $Y$ are **topologically equivalent** if there is a homeomorphism $h\colon X \to Y$ that maps orbits of $\varphi$ onto orbits of $\psi$ **preserving the direction of time**. They are **topologically conjugate** if moreover the time is preserved exactly:

$$
h(\varphi_t(x)) = \psi_t(h(x))\quad\text{for all } t, x.
$$

Equivalent flows have "the same phase portrait up to a continuous deformation": same number of equilibria, with the same stability types and in a compatible arrangement.

### **Theorem 2.6 (1-D classification)**

Two flows $\dot x = f(x)$, $\dot y = g(y)$ on $\mathbb R$ with finitely many equilibria are topologically equivalent iff their phase lines have the same sequence of equilibrium types (attractor, repeller, semistable) read either left-to-right or right-to-left (an orientation-reversing $h$, such as $h(x) = -x$, reads it backwards).

Special cases:

- $\dot x = ax$ and $\dot y = by$ with $ab > 0$ are conjugate; with $ab < 0$ they are not equivalent (a sink is never equivalent to a source).
- Two flows with **one hyperbolic equilibrium** of the same type are equivalent regardless of the specific formula.

### **Example 2.5.1 (equivalence classes in 1-D)**

Compare (a) $\dot x = -x(x - 1)(x - 2)$, (b) $\dot x = x - x^3$, (c) $\dot x = x^3 - x$, (d) $\dot x = (x - 1)(x - 3)$.

| System | Equilibria (left to right) | Types |
|---|---|---|
| (a) | $0, 1, 2$ | S, U, S |
| (b) | $-1, 0, 1$ | S, U, S |
| (c) | $-1, 0, 1$ | U, S, U |
| (d) | $1, 3$ | S, U |

(Signs from test points, e.g. for (a): $f(-1) = 6 > 0$, $f(\tfrac12) = -\tfrac38 < 0$, $f(\tfrac32) = \tfrac38 > 0$, $f(3) = -6 < 0$.)

By Theorem 2.6: (a) and (b) are **equivalent** (same sequence S, U, S). (c) is not equivalent to them: U, S, U read backwards is still U, S, U. (d) has only two equilibria, so it is equivalent to none of the others.

**Explicit homeomorphism (a) → (b):** send $0 \mapsto -1$, $1 \mapsto 0$, $2 \mapsto 1$ with an increasing map; here $h(x) = x - 1$ works. It maps each interval between equilibria onto the corresponding interval, where both flows move in the same direction, so it maps orbits onto orbits preserving time direction.

## **2.6 Homeomorphisms**

A **homeomorphism** is a bijection $h$ that is continuous with continuous inverse. (A **diffeomorphism** is additionally differentiable with differentiable inverse.) $h(x) = x^3$ is a homeomorphism of $\mathbb R$ but not a diffeomorphism ($h^{-1}(y) = y^{1/3}$ is not differentiable at 0).

**How to build one**

1. **Match equilibria:** list the equilibria of both systems in order and require $h$ to send each to its partner (increasing $h$ if the orders agree, decreasing if reversed).
2. **Piecewise linear** maps between consecutive equilibria give a homeomorphism that sends orbits (the intervals) onto orbits: enough for **equivalence** in 1-D.
3. For a **conjugacy**, solve $h(\varphi_t(x)) = \psi_t(h(x))$. For linear flows, $h(xe^{at}) = h(x)e^{bt}$ suggests a power:
$$
h(x) = \operatorname{sign}(x)\,\lvert x\rvert^{b/a}
$$
conjugates $\dot x = ax$ with $\dot y = by$ when $ab > 0$ (check: $h(xe^{at}) = \operatorname{sign}(x)\lvert x\rvert^{b/a}e^{bt}$).
4. **Change of variables** $y = h(x)$ with $h$ a diffeomorphism transforms $\dot x = f(x)$ into $\dot y = h'(h^{-1}(y))\,f(h^{-1}(y))$: a way to check or to find conjugacies.

### **Example 2.6.1 (a conjugacy between two sinks)**

Conjugate $\dot x = -2x$ ($\varphi_t(x) = xe^{-2t}$) with $\dot y = -y$ ($\psi_t(y) = ye^{-t}$). Here $a = -2$, $b = -1$, $ab > 0$, and the recipe gives $h(x) = \operatorname{sign}(x)\lvert x\rvert^{b/a} = \operatorname{sign}(x)\sqrt{\lvert x\rvert}$.

1. **Homeomorphism:** $h$ is continuous, strictly increasing and onto $\mathbb R$; its inverse $h^{-1}(y) = \operatorname{sign}(y)\,y^2$ is continuous.
2. **Conjugacy:** $h(\varphi_t(x)) = \operatorname{sign}(xe^{-2t})\sqrt{\lvert x\rvert e^{-2t}} = \operatorname{sign}(x)\sqrt{\lvert x\rvert}\,e^{-t} = \psi_t(h(x))$ ✓.
3. **Not a diffeomorphism:** $h'(x) = \frac{1}{2\sqrt{\lvert x\rvert}} \to \infty$ at 0. (No diffeomorphism can conjugate them: it would preserve the eigenvalue, $-2$ vs $-1$.)

## **2.7 With software**

*Quick version; the full tools (and numerical integration, C.1) are in the Computer Lab appendix, section C.2.*

```python
import numpy as np
import matplotlib.pyplot as plt

# Slope field of x' = f(t, x)
f = lambda t, x: t - x
T, X = np.meshgrid(np.linspace(-2, 4, 25), np.linspace(-3, 4, 25))
S = f(T, X)
L = np.sqrt(1 + S**2)
plt.quiver(T, X, 1 / L, S / L, angles="xy")
plt.xlabel("t"); plt.ylabel("x"); plt.show()

# Phase line: plot f(x) and read signs
g = lambda x: x * (1 - x) - 0.16
xs = np.linspace(-0.5, 1.5, 400)
plt.plot(xs, g(xs)); plt.axhline(0, color="k"); plt.show()
```

WolframAlpha: `stream plot {1, t - x}`, `phase line x' = x(1-x) - 0.16`.

---

# **Unit 3 — Continuous Dynamical Systems I: Linear Systems**

---

## **3.1 Basic concepts**

A **linear system** in $\mathbb R^n$: $\dot{\mathbf x} = A(t)\mathbf x + \mathbf b(t)$; **homogeneous** if $\mathbf b \equiv \mathbf 0$; **autonomous** if $A$ and $\mathbf b$ are constant.

- If $A(t)$, $\mathbf b(t)$ are continuous, solutions exist, are unique and are defined for **all** $t$ (no blow-up).
- **Superposition:** solutions of the homogeneous system form a vector space of dimension $n$.
- A **fundamental matrix** $\Phi(t)$ has $n$ independent solutions as columns; $\dot\Phi = A\Phi$, $\det\Phi(t) \ne 0$; the general solution is $\mathbf x(t) = \Phi(t)\mathbf c$ and the solution with $\mathbf x(t_0) = \mathbf x_0$ is $\Phi(t)\Phi(t_0)^{-1}\mathbf x_0$.

## **3.2 Autonomous systems $\dot{\mathbf x} = A\mathbf x$**

- $\mathbf x^* = \mathbf 0$ is always an equilibrium; it is the only one iff $\det A \ne 0$. If $\det A = 0$, the kernel of $A$ is a line (or plane…) of equilibria.
- The flow is $\varphi_t(\mathbf x_0) = e^{tA}\mathbf x_0$ (3.3.2).
- Straight-line solutions: if $A\mathbf v = \lambda\mathbf v$, then $\mathbf x(t) = e^{\lambda t}\mathbf v$ moves along the ray of $\mathbf v$ (toward the origin if $\lambda < 0$, away if $\lambda > 0$).

## **3.3 Canonical forms**

### **3.3.1 Jordan form**

Every matrix is **similar** to a Jordan matrix: $A = PJP^{-1}$. For $2 \times 2$ real matrices there are three **real canonical forms**:

| Eigenvalues | Canonical form $J$ | Columns of $P$ |
|---|---|---|
| real, distinct $\lambda_1 \ne \lambda_2$ (or equal with 2 eigenvectors) | $\begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix}$ | eigenvectors $\mathbf v_1, \mathbf v_2$ |
| real, repeated $\lambda$, one eigenvector | $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}$ | $\mathbf v$ and $\mathbf w$ with $(A - \lambda I)\mathbf w = \mathbf v$ |
| complex $\alpha \pm i\beta$ | $\begin{pmatrix} \alpha & \beta \\ -\beta & \alpha \end{pmatrix}$ | $\operatorname{Re}\mathbf v$, $\operatorname{Im}\mathbf v$, where $A\mathbf v = (\alpha + i\beta)\mathbf v$ |

In the complex case, with $\mathbf v = \mathbf v_1 + i\mathbf v_2$ for $\lambda = \alpha + i\beta$: $P = [\mathbf v_1 \mid \mathbf v_2]$ gives $P^{-1}AP = \begin{pmatrix} \alpha & \beta \\ -\beta & \alpha \end{pmatrix}$. (Some books use the transpose, $\begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix}$, with $P = [\mathbf v_2 \mid \mathbf v_1]$; only the rotation direction convention changes.)

The change of variables $\mathbf x = P\mathbf y$ turns $\dot{\mathbf x} = A\mathbf x$ into $\dot{\mathbf y} = J\mathbf y$: the phase portrait of $A$ is that of $J$ deformed by the linear map $P$.

In dimension $n$, $J$ is block-diagonal with Jordan blocks $J_k(\lambda) = \lambda I + N$, where $N$ has ones on the superdiagonal and $N^k = 0$.

### **Example 3.3.1 (Jordan form, real distinct eigenvalues)**

$A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$: $\tau = 7$, $\Delta = 10$, $\lambda^2 - 7\lambda + 10 = 0$, so $\lambda = 5, 2$.

- $\lambda = 5$: $(A - 5I)\mathbf v = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}\mathbf v = \mathbf 0$ → $\mathbf v_1 = (1, 1)$.
- $\lambda = 2$: $\begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix}\mathbf v = \mathbf 0$ → $\mathbf v_2 = (1, -2)$.

$P = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix}$, $J = \begin{pmatrix} 5 & 0 \\ 0 & 2 \end{pmatrix}$, $P^{-1} = \frac13\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}$, and

$$
e^{tA} = Pe^{tJ}P^{-1} = \frac13\begin{pmatrix} 2e^{5t} + e^{2t} & e^{5t} - e^{2t} \\ 2e^{5t} - 2e^{2t} & e^{5t} + 2e^{2t} \end{pmatrix}.
$$

Check: at $t = 0$ it gives $I$ ✓.

### **Example 3.3.2 (complex eigenvalues)**

$B = \begin{pmatrix} 1 & -2 \\ 1 & 3 \end{pmatrix}$: $\tau = 4$, $\Delta = 5$, $\lambda = 2 \pm i$.

- Eigenvector for $\lambda = 2 + i$: $(B - (2 + i)I)\mathbf v = \begin{pmatrix} -1 - i & -2 \\ 1 & 1 - i \end{pmatrix}\mathbf v = \mathbf 0$. The second row gives $v_1 = -(1 - i)v_2$; with $v_2 = 1$: $\mathbf v = (-1 + i,\ 1) = \underbrace{(-1, 1)}_{\mathbf v_1} + i\underbrace{(1, 0)}_{\mathbf v_2}$.
- $P = [\mathbf v_1 \mid \mathbf v_2] = \begin{pmatrix} -1 & 1 \\ 1 & 0 \end{pmatrix}$ and indeed $P^{-1}BP = \begin{pmatrix} 2 & 1 \\ -1 & 2 \end{pmatrix}$.
- Then $e^{tB} = P\,e^{2t}\begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}P^{-1}$, which multiplies out to
$$e^{tB} = e^{2t}\begin{pmatrix} \cos t - \sin t & -2\sin t \\ \sin t & \cos t + \sin t \end{pmatrix}.$$

### **Example 3.3.3 (repeated eigenvalue, one eigenvector)**

$C = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$: $\tau = 4$, $\Delta = 4$, $\lambda = 2$ (double). $C - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix} \ne 0$ but $(C - 2I)^2 = 0$, so the shortcut applies:
$$e^{tC} = e^{2t}\left[I + t(C - 2I)\right] = e^{2t}\begin{pmatrix} 1 - t & t \\ -t & 1 + t \end{pmatrix}.$$
(Jordan form: $J = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ with $\mathbf v = (1, 1)$ and $\mathbf w$ solving $(C - 2I)\mathbf w = \mathbf v$, e.g. $\mathbf w = (0, 1)$.)

### **3.3.2 Matrix exponential: definition and properties**

$$
e^{A} = \sum_{k=0}^{\infty}\frac{A^k}{k!} = I + A + \frac{A^2}{2!} + \cdots\qquad(\text{converges for every square } A).
$$

**Properties**

1. $e^{0} = I$; $e^{\lambda I} = e^\lambda I$.
2. If $AB = BA$: $e^{A+B} = e^Ae^B$. (**False** in general if they do not commute.)
3. $e^{A}$ is invertible and $(e^A)^{-1} = e^{-A}$.
4. $e^{PJP^{-1}} = Pe^{J}P^{-1}$.
5. $\dfrac{d}{dt}e^{tA} = Ae^{tA} = e^{tA}A$: so $e^{tA}$ is the fundamental matrix with $\Phi(0) = I$ and $\mathbf x(t) = e^{tA}\mathbf x_0$.
6. $\det e^{A} = e^{\operatorname{tr}A}$.
7. If $A\mathbf v = \lambda\mathbf v$, then $e^{tA}\mathbf v = e^{\lambda t}\mathbf v$.
8. From any fundamental matrix: $e^{tA} = \Phi(t)\Phi(0)^{-1}$.

### **3.3.3 Exponentials of the canonical forms**

$$
e^{t\begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix}} = \begin{pmatrix} e^{\lambda_1t} & 0 \\ 0 & e^{\lambda_2t} \end{pmatrix},\qquad
e^{t\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}} = e^{\lambda t}\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix},
$$

$$
e^{t\begin{pmatrix} \alpha & \beta \\ -\beta & \alpha \end{pmatrix}} = e^{\alpha t}\begin{pmatrix} \cos\beta t & \sin\beta t \\ -\sin\beta t & \cos\beta t \end{pmatrix}.
$$

*Derivations.* Diagonal: $J^k$ is diagonal with $\lambda_i^k$. Jordan block: $\lambda I$ and $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ commute and $N^2 = 0$, so $e^{t(\lambda I + N)} = e^{\lambda t}(I + tN)$. Complex: $\alpha I$ commutes with $\beta K$, $K = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$, $K^2 = -I$, and the series of $e^{\beta tK}$ splits into the series of cosine and sine.

**$3 \times 3$ Jordan block:**

$$
e^{t\begin{pmatrix} \lambda & 1 & 0 \\ 0 & \lambda & 1 \\ 0 & 0 & \lambda \end{pmatrix}} = e^{\lambda t}\begin{pmatrix} 1 & t & \frac{t^2}{2} \\ 0 & 1 & t \\ 0 & 0 & 1 \end{pmatrix}.
$$

**Shortcut for a single repeated eigenvalue** ($n \times n$, $(A - \lambda I)^k = 0$):

$$
e^{tA} = e^{\lambda t}\left[I + t(A - \lambda I) + \frac{t^2}{2!}(A - \lambda I)^2 + \cdots + \frac{t^{k-1}}{(k-1)!}(A - \lambda I)^{k-1}\right].
$$

**General recipe:** $e^{tA} = Pe^{tJ}P^{-1}$.

## **3.4 Phase portraits of the planar canonical systems**

| Canonical system | Eigenvalues | Portrait | Solutions |
|---|---|---|---|
| $\operatorname{diag}(\lambda_1, \lambda_2)$, $\lambda_1 < 0 < \lambda_2$ | real, opposite signs | **saddle** | $x = c_1e^{\lambda_1t}$, $y = c_2e^{\lambda_2t}$; the axes are the stable/unstable lines; other orbits are hyperbola-like |
| $\operatorname{diag}(\lambda_1, \lambda_2)$, same sign, $\lambda_1 \ne \lambda_2$ | real, same sign | **node** (stable if $< 0$) | orbits $y = C\lvert x\rvert^{\lambda_2/\lambda_1}$, tangent at the origin to the **slow** eigendirection (smaller $\lvert\lambda\rvert$) |
| $\lambda I$ | real, equal, 2 eigenvectors | **star** (proper node) | straight rays through the origin |
| $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}$ | real, equal, 1 eigenvector | **degenerate (improper) node** | all orbits tangent to the single eigendirection at the origin |
| $\begin{pmatrix} \alpha & \beta \\ -\beta & \alpha \end{pmatrix}$, $\alpha \ne 0$ | $\alpha \pm i\beta$ | **spiral (focus)** | in polar coordinates $r = r_0e^{\alpha t}$, $\theta = \theta_0 - \beta t$: spirals in if $\alpha < 0$ |
| $\begin{pmatrix} 0 & \beta \\ -\beta & 0 \end{pmatrix}$ | $\pm i\beta$ | **center** | circles $r = r_0$ (ellipses for a general $A$) |
| $\operatorname{diag}(0, \lambda)$ | $0$ and $\lambda \ne 0$ | **line of equilibria** | the $x$-axis is all equilibria; orbits are vertical lines moving toward it ($\lambda < 0$) or away |

**Direction of rotation** for a general $A$ with complex eigenvalues: evaluate $\dot{\mathbf x}$ at $(1, 0)$; if its second component ($a_{21}$) is positive, the rotation is counterclockwise.

**Sketching a general $A$:** draw the eigenvector lines (straight-line solutions), mark their direction by the sign of $\lambda$, and fill in the other orbits following the canonical picture (for nodes, tangent to the slow direction near $\mathbf 0$ and parallel to the fast one far away).

### **Example 3.4.1 (sketching a saddle and a spiral)**

**Saddle:** $A = \begin{pmatrix} 1 & 3 \\ 1 & -1 \end{pmatrix}$, $\lambda = \pm 2$. Eigenvectors: $\lambda = 2$: $(3, 1)$ (unstable line, orbits move away); $\lambda = -2$: $(1, -1)$ (stable line, orbits move in). Draw both lines through the origin with arrows, then hyperbola-like orbits that come in along $(1, -1)$ and leave along $(3, 1)$.

**Spiral:** $A = \begin{pmatrix} -1 & -4 \\ 1 & -1 \end{pmatrix}$, $\lambda = -1 \pm 2i$: stable spiral ($\alpha = -1 < 0$). Rotation: at $(1, 0)$ the velocity is $(-1, 1)$, whose second component is positive → **counterclockwise**. Period of one turn $= \frac{2\pi}{\beta} = \pi$, and in that time the distance to the origin shrinks by the factor $e^{-\pi}$.

## **3.5 Stability and asymptotic stability**

For the equilibrium $\mathbf 0$ of $\dot{\mathbf x} = A\mathbf x$:

### **Theorem 3.1**

- **Asymptotically stable** (all solutions $\to \mathbf 0$) **iff** every eigenvalue has $\operatorname{Re}\lambda < 0$.
- **Stable** (not necessarily asymptotically) **iff** every eigenvalue has $\operatorname{Re}\lambda \le 0$ and those with $\operatorname{Re}\lambda = 0$ have as many independent eigenvectors as their multiplicity (no Jordan blocks of size $> 1$).
- **Unstable** otherwise (some $\operatorname{Re}\lambda > 0$, or a non-trivial Jordan block with $\operatorname{Re}\lambda = 0$).

Examples: center (stable, not asymptotic); $A = 0$ (stable); $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ($x = x_0 + y_0t$: unstable although $\lambda = 0$).

The equilibrium is **hyperbolic** if no eigenvalue has zero real part.

### **Example 3.5.1 (zero eigenvalue in a Jordan block, 3-D)**

$A = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{pmatrix}$: eigenvalues $0, 0, -2$. The eigenvalue 0 has only one eigenvector ($e_1$): a Jordan block of size 2 with $\operatorname{Re}\lambda = 0$ → **unstable** by Theorem 3.1. Indeed $x_1 = x_{10} + x_{20}t$ grows linearly while $x_3 = x_{30}e^{-2t} \to 0$.

## **3.6 Eigenvalue–eigenvector method and fundamental matrix**

(Review of ED II.) For distinct real eigenvalues:

$$
\mathbf x(t) = c_1e^{\lambda_1t}\mathbf v_1 + \cdots + c_ne^{\lambda_nt}\mathbf v_n,\qquad \Phi(t) = \left[e^{\lambda_1t}\mathbf v_1 \mid \cdots \mid e^{\lambda_nt}\mathbf v_n\right].
$$

- Complex $\alpha \pm i\beta$, $\mathbf v = \mathbf v_1 + i\mathbf v_2$: real solutions $e^{\alpha t}(\mathbf v_1\cos\beta t - \mathbf v_2\sin\beta t)$ and $e^{\alpha t}(\mathbf v_1\sin\beta t + \mathbf v_2\cos\beta t)$.
- Repeated $\lambda$ with one eigenvector: $e^{\lambda t}\mathbf v$ and $e^{\lambda t}(t\mathbf v + \mathbf w)$, $(A - \lambda I)\mathbf w = \mathbf v$.

Then $e^{tA} = \Phi(t)\Phi(0)^{-1}$, and $\mathbf x(t) = e^{tA}\mathbf x_0$.

### **Example 3.6.1 (fundamental matrix and IVP)**

$\ddot x + 3\dot x + 2x = 0$ as a system: $A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix}$, $\mathbf x(0) = (1, 0)$.

1. $\lambda^2 + 3\lambda + 2 = 0$: $\lambda = -1, -2$; eigenvectors $\mathbf v_1 = (1, -1)$, $\mathbf v_2 = (1, -2)$.
2. $\Phi(t) = \begin{pmatrix} e^{-t} & e^{-2t} \\ -e^{-t} & -2e^{-2t} \end{pmatrix}$, $\Phi(0)^{-1} = \begin{pmatrix} 1 & 1 \\ -1 & -2 \end{pmatrix}^{-1} = \begin{pmatrix} 2 & 1 \\ -1 & -1 \end{pmatrix}$.
3. $\mathbf x(t) = \Phi(t)\Phi(0)^{-1}\mathbf x_0 = \Phi(t)\begin{pmatrix} 2 \\ -1 \end{pmatrix} = \begin{pmatrix} 2e^{-t} - e^{-2t} \\ -2e^{-t} + 2e^{-2t} \end{pmatrix}$.

Check: $\mathbf x(0) = (1, 0)$ ✓ and the second component is the derivative of the first ✓. Both eigenvalues are negative: stable node; the orbit approaches the origin tangent to the slow direction $\mathbf v_1$.

## **3.7 Trace–determinant diagram (bifurcation diagram)**

For $2 \times 2$ $A$: the characteristic polynomial is $\lambda^2 - \tau\lambda + \Delta = 0$, so

$$
\lambda_{1,2} = \frac{\tau \pm \sqrt{\tau^2 - 4\Delta}}{2},\qquad \lambda_1 + \lambda_2 = \tau,\quad \lambda_1\lambda_2 = \Delta.
$$

| Region of the $(\tau, \Delta)$ plane | Type |
|---|---|
| $\Delta < 0$ | **saddle** |
| $\Delta > 0$, $\tau^2 - 4\Delta > 0$, $\tau < 0$ / $\tau > 0$ | **stable / unstable node** |
| $\Delta > 0$, $\tau^2 - 4\Delta < 0$, $\tau < 0$ / $\tau > 0$ | **stable / unstable spiral** |
| $\Delta > 0$, $\tau = 0$ | **center** |
| $\tau^2 = 4\Delta$ (parabola), $\Delta > 0$ | **star or degenerate node** (stable if $\tau < 0$) |
| $\Delta = 0$ | **non-isolated equilibria** (line or plane of equilibria) |

**Stability at a glance:** asymptotically stable iff $\tau < 0$ and $\Delta > 0$ (the open second quadrant).

**Bifurcation diagram.** For a family $A(\mu)$, the point $(\tau(\mu), \Delta(\mu))$ traces a curve; the type of the origin changes when the curve crosses:

- the $\tau$-axis ($\Delta = 0$): node ↔ saddle (an eigenvalue crosses 0);
- the positive $\Delta$-axis ($\tau = 0$, $\Delta > 0$): stable spiral ↔ center ↔ unstable spiral (a pair $\pm i\beta$ crosses the imaginary axis; in nonlinear systems this is where **Hopf** bifurcations happen);
- the parabola $\tau^2 = 4\Delta$: node ↔ spiral (no change of stability).

### **Example 3.7.1 (classifying with $\tau$ and $\Delta$)**

| $A$ | $\tau$ | $\Delta$ | $\tau^2 - 4\Delta$ | Type |
|---|---|---|---|---|
| $\begin{pmatrix} 2 & -1 \\ 3 & -2 \end{pmatrix}$ | 0 | $-1$ | — | saddle ($\Delta < 0$) |
| $\begin{pmatrix} -3 & 1 \\ -1 & -1 \end{pmatrix}$ | $-4$ | 4 | 0 | stable degenerate node ($A \ne -2I$) |
| $\begin{pmatrix} 1 & -2 \\ 1 & 3 \end{pmatrix}$ | 4 | 5 | $-4$ | unstable spiral |
| $\begin{pmatrix} 1 & 2 \\ -1 & -1 \end{pmatrix}$ | 0 | 1 | $-4$ | center ($\lambda = \pm i$) |

### **Example 3.7.2 (a family crossing the $\Delta$-axis)**

$A(\mu) = \begin{pmatrix} \mu & -1 \\ 1 & \mu \end{pmatrix}$: $\tau = 2\mu$, $\Delta = \mu^2 + 1 > 0$, $\tau^2 - 4\Delta = -4 < 0$. The point $(\tau, \Delta)$ moves along the parabola $\Delta = \frac{\tau^2}{4} + 1$, always above $\tau^2 = 4\Delta$: stable spiral for $\mu < 0$, center at $\mu = 0$, unstable spiral for $\mu > 0$. The eigenvalues $\mu \pm i$ cross the imaginary axis at $\mu = 0$.

## **3.8 Topologically equivalent flows**

### **Theorem 3.2 (Classification of hyperbolic linear flows)**

Two hyperbolic linear flows $e^{tA}$ and $e^{tB}$ on $\mathbb R^n$ are topologically equivalent (in fact conjugate) **iff** $A$ and $B$ have the same number of eigenvalues with negative real part (counted with multiplicity).

In the plane this gives only **three** classes of hyperbolic systems:

| Class | Includes |
|---|---|
| sink (2 eigenvalues with $\operatorname{Re} < 0$) | stable nodes, stars, degenerate nodes **and** stable spirals |
| source (0 with $\operatorname{Re} < 0$) | unstable nodes and spirals |
| saddle (1 with $\operatorname{Re} < 0$) | all saddles |

Topological equivalence cannot distinguish a node from a spiral (a homeomorphism can "unwind" the spiral), but it does distinguish sinks, sources and saddles. Non-hyperbolic systems (centers, lines of equilibria) need finer classification: e.g. centers are equivalent to each other but not to any hyperbolic system.

### **Example 3.8.1**

Group by topological equivalence: $A_1 = \operatorname{diag}(-1, -2)$, $A_2 = \begin{pmatrix} -1 & -4 \\ 1 & -1 \end{pmatrix}$, $A_3 = \begin{pmatrix} 1 & 3 \\ 1 & -1 \end{pmatrix}$, $A_4 = \operatorname{diag}(1, 2)$.

Count eigenvalues with negative real part: $A_1$: 2 (stable node); $A_2$: 2 ($-1 \pm 2i$, stable spiral); $A_3$: 1 ($\pm 2$, saddle); $A_4$: 0 (source). All four are hyperbolic, so by Theorem 3.2: **$A_1 \sim A_2$** (both sinks, although one is a node and the other a spiral); $A_3$ and $A_4$ are each in their own class.

## **3.9 Gradient systems**

### **Definition 3.3**

A system is a **gradient system** if there is a function $V\colon \mathbb R^n \to \mathbb R$ (potential) with

$$
\dot{\mathbf x} = -\nabla V(\mathbf x).
$$

**Test (in the plane):** $\dot x = f(x, y)$, $\dot y = g(x, y)$ is gradient iff $\dfrac{\partial f}{\partial y} = \dfrac{\partial g}{\partial x}$ (on a simply connected domain); then find $V$ by integrating $-f$ in $x$ and matching $-g$, as with exact equations.

### **Properties**

1. $\dfrac{d}{dt}V(\mathbf x(t)) = \nabla V\cdot\dot{\mathbf x} = -\lVert\nabla V\rVert^2 \le 0$: $V$ decreases along orbits, strictly except at equilibria.
2. Equilibria are the **critical points** of $V$; orbits cross the level curves $V = c$ **orthogonally**.
3. **No periodic orbits** (V would have to return to its value while strictly decreasing).
4. The Jacobian is $-\text{Hessian}(V)$, **symmetric**, so the eigenvalues at equilibria are **real**: only nodes, saddles (and degenerate cases); never spirals or centers.
5. Isolated minima of $V$ are asymptotically stable; maxima are sources; saddle points of $V$ are saddles.
6. A linear system $\dot{\mathbf x} = A\mathbf x$ is gradient iff $A$ is symmetric, with $V = -\frac{1}{2}\mathbf x^{T}A\mathbf x$.

### **Example 3.9.1 (finding the potential)**

$\dot x = y^2 - 2x$, $\dot y = 2xy - 4y$.

1. **Test:** $\frac{\partial f}{\partial y} = 2y = \frac{\partial g}{\partial x}$ ✓ → gradient.
2. **Potential:** $-\frac{\partial V}{\partial x} = y^2 - 2x$ gives $V = x^2 - xy^2 + h(y)$. Then $-\frac{\partial V}{\partial y} = 2xy - h'(y)$ must equal $2xy - 4y$, so $h'(y) = 4y$, $h = 2y^2$:
$$V(x, y) = x^2 - xy^2 + 2y^2.$$
3. **Equilibria:** $y^2 = 2x$ and $2y(x - 2) = 0$. If $y = 0$: $x = 0$. If $x = 2$: $y^2 = 4$, $y = \pm2$. So $(0,0)$, $(2, 2)$, $(2, -2)$.
4. **Types** from the Hessian of $V$, $\begin{pmatrix} 2 & -2y \\ -2y & 4 - 2x \end{pmatrix}$ (the Jacobian is minus it):
   - $(0,0)$: $\begin{pmatrix} 2 & 0 \\ 0 & 4 \end{pmatrix}$, positive definite → minimum of $V$ → **stable node** (eigenvalues of $J$: $-2, -4$).
   - $(2, \pm 2)$: $\begin{pmatrix} 2 & \mp4 \\ \mp4 & 0 \end{pmatrix}$, determinant $-16 < 0$ → saddle point of $V$ → **saddles**.

*Not gradient:* $\dot x = x + 2y$, $\dot y = -y$ has $\frac{\partial f}{\partial y} = 2 \ne 0 = \frac{\partial g}{\partial x}$. Its eigenvalues ($1, -1$) are real, but its matrix is not symmetric: real eigenvalues do not imply gradient.

### **3.9.1 Non-autonomous linear systems**

$$
\dot{\mathbf x} = A\mathbf x + \mathbf b(t)\quad\Rightarrow\quad \mathbf x(t) = e^{tA}\mathbf x_0 + \int_0^t e^{(t-s)A}\mathbf b(s)\,ds\quad\text{(variation of parameters)}.
$$

- If $\mathbf b$ is constant and $A$ invertible: equilibrium $\mathbf x^* = -A^{-1}\mathbf b$ and $\mathbf x(t) = \mathbf x^* + e^{tA}(\mathbf x_0 - \mathbf x^*)$: the portrait is that of $A$, shifted to $\mathbf x^*$.
- For $\dot{\mathbf x} = A(t)\mathbf x$ with variable $A(t)$: in general there is no formula; $e^{\int A}$ works only when the matrices $A(t)$ commute among themselves. Warning: eigenvalues of $A(t)$ with negative real part for every $t$ do **not** guarantee stability.

### **Example 3.9.2 (constant forcing)**

$\dot{\mathbf x} = \begin{pmatrix} -1 & 0 \\ 0 & -2 \end{pmatrix}\mathbf x + \begin{pmatrix} 2 \\ 4 \end{pmatrix}$. Equilibrium $\mathbf x^* = -A^{-1}\mathbf b = (2, 2)$. Solution:
$$\mathbf x(t) = \begin{pmatrix} 2 \\ 2 \end{pmatrix} + \begin{pmatrix} e^{-t} & 0 \\ 0 & e^{-2t} \end{pmatrix}(\mathbf x_0 - \mathbf x^*).$$
The phase portrait is a stable node centered at $(2, 2)$: every solution tends to it.

### **3.9.2 Systems of dimension 3 and higher**

Same ideas: $e^{tA} = Pe^{tJ}P^{-1}$ with Jordan blocks; stability by the real parts of the eigenvalues (Theorem 3.1). Typical 3-D portraits combine planar behaviors with a third direction: e.g. eigenvalues $-1 \pm 2i$ and $-3$ (spiral sink in a plane plus attraction along a line), or $\pm 2i$ and $-1$ (orbits approach a plane where they rotate on circles). The **stable**, **unstable** and **center subspaces** are spanned by the (generalized) eigenvectors with $\operatorname{Re}\lambda < 0$, $> 0$, $= 0$.

## **3.10 With software**

*Quick version; the full tools are in the Computer Lab appendix, sections C.3 (linear systems) and C.4 (gradient systems).*

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

t = sp.symbols("t")
A = sp.Matrix([[3, 1], [-1, 1]])
P, J = A.jordan_form()          # A = P J P^{-1}
sp.simplify((A * t).exp())      # e^{tA}

# Phase portrait of x' = Ax (and of a gradient system x' = -grad V)
x, y = np.meshgrid(np.linspace(-3, 3, 30), np.linspace(-3, 3, 30))
u, v = 3 * x + y, -x + y
plt.streamplot(x, y, u, v, density=1.2)
V = x**4 / 4 - x**2 / 2 + y**2 / 2          # potential
plt.contour(x, y, V, levels=15, alpha=0.4)   # level curves (orthogonal to the gradient flow)
plt.show()
```

## **3.11 Applications**

- **Mass–spring–damper** $m\ddot x + c\dot x + kx = 0$: with $y = \dot x$, $A = \begin{pmatrix} 0 & 1 \\ -k/m & -c/m \end{pmatrix}$, $\tau = -c/m$, $\Delta = k/m > 0$. Undamped ($c = 0$): center. Underdamped ($c^2 < 4mk$): stable spiral. Critically damped ($c^2 = 4mk$): degenerate node. Overdamped ($c^2 > 4mk$): stable node.
- **RLC circuits**: the same equation with $L\ddot q + R\dot q + q/C = E(t)$.
- **Compartment models** (drugs, pollutants in tanks): $\dot{\mathbf x} = A\mathbf x + \mathbf b$ with $A$ having negative diagonal and non-negative off-diagonal entries.
- **Linear economic models**, coupled oscillators (normal modes = eigenvectors).

### **Example 3.11.1 (underdamped spring)**

$\ddot x + 2\dot x + 5x = 0$ ($m = 1$, $c = 2$, $k = 5$): $\tau = -2$, $\Delta = 5$, $\tau^2 - 4\Delta = -16 < 0$ → **stable spiral** ($\lambda = -1 \pm 2i$): the mass oscillates with angular frequency 2 while the amplitude decays like $e^{-t}$. Critical damping would need $c^2 = 4mk$, i.e. $c = 2\sqrt5 \approx 4.47$.

---

# **Unit 4 — Continuous Dynamical Systems II: Nonlinear Systems**

---

## **4.1 Basic concepts**

$\dot{\mathbf x} = \mathbf f(\mathbf x)$ with $\mathbf f$ nonlinear and $C^1$. New phenomena compared with linear systems: several isolated equilibria, **limit cycles**, solutions that blow up, dependence of stability on the region (local vs. global), and (in dimension $\ge 3$) chaos.

**Nullclines** (in the plane): the $x$-nullcline is $f(x, y) = 0$ (where the flow is vertical) and the $y$-nullcline is $g(x, y) = 0$ (flow horizontal). Equilibria are their intersections; the nullclines divide the plane into regions where the direction of the flow (NE, NW, SE, SW) is constant.

## **4.2 Finding equilibria**

Solve $\mathbf f(\mathbf x) = \mathbf 0$. Strategy by hand: factor each equation and combine the cases (e.g. $x(3 - x - 2y) = 0$ gives $x = 0$ **or** $3 - x - 2y = 0$, and combine with each factor of the other equation). With software: `sympy.solve`, or numerically `scipy.optimize.fsolve` from several initial guesses.

## **4.3 Linearization. Jacobian matrix**

Near an equilibrium $\mathbf x^*$, with $\mathbf u = \mathbf x - \mathbf x^*$:

$$
\dot{\mathbf u} = D\mathbf f(\mathbf x^*)\,\mathbf u + O(\lVert\mathbf u\rVert^2),\qquad
D\mathbf f = \begin{pmatrix} \dfrac{\partial f}{\partial x} & \dfrac{\partial f}{\partial y} \\[6pt] \dfrac{\partial g}{\partial x} & \dfrac{\partial g}{\partial y} \end{pmatrix}.
$$

The **linearized system** is $\dot{\mathbf u} = J\mathbf u$ with $J = D\mathbf f(\mathbf x^*)$, classified with the trace–determinant diagram.

## **4.4 Hartman–Grobman theorem**

### **Theorem 4.1 (Hartman–Grobman)**

If $\mathbf x^*$ is a **hyperbolic** equilibrium (no eigenvalue of $J$ with zero real part), then in a neighborhood of $\mathbf x^*$ the nonlinear flow is **topologically equivalent** to the flow of its linearization.

**Consequences**

- Hyperbolic sinks, sources and saddles of the linearization are the same in the nonlinear system (locally). Stability is decided by the eigenvalues of $J$.
- **Stable manifold theorem:** at a saddle, the stable and unstable lines of the linearization become curves (the stable and unstable manifolds) tangent to them.
- **Non-hyperbolic cases** (center, zero eigenvalue) are **inconclusive**: a linear center may be a nonlinear center, a stable spiral or an unstable spiral. Decide with other tools: symmetry (reversibility), a conserved quantity, a Lyapunov function, or polar coordinates.
- Borderline cases that **are** robust in type but not in fine geometry: stars and degenerate nodes may become spirals or nodes, but stability is preserved.

**Conservative systems:** if $H(x, y)$ is constant along orbits (first integral), orbits lie on the level curves of $H$; an isolated minimum or maximum of $H$ is a **nonlinear center**.

## **4.5 Phase portraits; local and global stability**

**Algorithm for a planar nonlinear system**

1. Find the equilibria.
2. Compute the Jacobian at each and classify (trace–determinant). For saddles, find the eigenvectors (directions of the separatrices).
3. Draw the nullclines and the direction of the flow in each region.
4. Sketch orbits near each equilibrium using its linearization, then connect them consistently (orbits do not cross; separatrices of saddles split the plane into **basins of attraction**).
5. Look for conserved quantities, Lyapunov functions, periodic orbits.

- **Local (asymptotic) stability:** nearby solutions converge.
- **Global asymptotic stability:** **every** solution converges to $\mathbf x^*$. Requires a global argument (e.g. a Lyapunov function with $\dot V < 0$ everywhere and $V \to \infty$ as $\lVert\mathbf x\rVert \to \infty$).
- **Basin of attraction:** the set of initial conditions whose solutions converge to a given attractor.

### **Example 4.5.1 (complete analysis: damped double well)**

$\dot x = y$, $\dot y = x - x^3 - y$.

1. **Equilibria:** $y = 0$ and $x - x^3 = x(1 - x^2) = 0$: $(0, 0)$, $(1, 0)$, $(-1, 0)$.
2. **Jacobian:** $J = \begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & -1 \end{pmatrix}$.
   - $(0,0)$: $J = \begin{pmatrix} 0 & 1 \\ 1 & -1 \end{pmatrix}$, $\Delta = -1 < 0$ → **saddle**. Eigenvalues $\frac{-1 \pm \sqrt5}{2}$; separatrices along $(1, \lambda)$: unstable direction $(1, 0.618)$, stable direction $(1, -1.618)$.
   - $(\pm1, 0)$: $J = \begin{pmatrix} 0 & 1 \\ -2 & -1 \end{pmatrix}$, $\tau = -1$, $\Delta = 2$, $\tau^2 - 4\Delta = -7 < 0$ → **stable spirals**.
3. **Hartman–Grobman:** all three are hyperbolic, so the nonlinear system has a saddle at the origin and stable spirals at $(\pm1, 0)$ (locally).
4. **Nullclines:** $\dot x = 0$ on $y = 0$ (flow vertical); $\dot y = 0$ on the cubic $y = x - x^3$ (flow horizontal). Above the $x$-axis $x$ increases, below it decreases.
5. **Energy:** $E = \frac{y^2}{2} - \frac{x^2}{2} + \frac{x^4}{4}$ satisfies $\dot E = y\dot y + (x^3 - x)\dot x = y(x - x^3 - y) + (x^3 - x)y = -y^2 \le 0$. Energy decreases, so there are no closed orbits, and (LaSalle) every orbit tends to an equilibrium.
6. **Global picture:** the two branches of the stable manifold of the saddle separate the **basins of attraction** of $(1, 0)$ and $(-1, 0)$; almost every orbit spirals into one of the two wells.

## **4.6 Limit cycles. Lyapunov functions**

### **Lyapunov functions**

Let $\mathbf x^*$ be an equilibrium and $V$ a $C^1$ function on a neighborhood $U$ with $V(\mathbf x^*) = 0$ and $V(\mathbf x) > 0$ for $\mathbf x \ne \mathbf x^*$ (**positive definite**). Its derivative along orbits is

$$
\dot V = \nabla V\cdot\mathbf f = \frac{\partial V}{\partial x}f + \frac{\partial V}{\partial y}g.
$$

### **Theorem 4.2 (Lyapunov)**

- If $\dot V \le 0$ in $U$: $\mathbf x^*$ is **stable**.
- If $\dot V < 0$ in $U \setminus \{\mathbf x^*\}$: $\mathbf x^*$ is **asymptotically stable**.
- If moreover $U = \mathbb R^n$ and $V(\mathbf x) \to \infty$ as $\lVert\mathbf x\rVert \to \infty$: **globally** asymptotically stable.

**LaSalle's invariance principle:** if $\dot V \le 0$, solutions approach the largest invariant set contained in $\{\dot V = 0\}$; useful when $\dot V$ vanishes on a line.

**How to find $V$:** try $V = ax^2 + by^2$ (or $ax^2 + bxy + cy^2$, or $ax^4 + by^2$) and choose the coefficients so that the cross terms cancel in $\dot V$. For mechanical systems, the energy is a natural candidate. There is no general method: Lyapunov functions are guessed.

Lyapunov functions decide **non-hyperbolic** cases where linearization fails.

### **Example 4.6.1 (Lyapunov where linearization fails)**

$\dot x = -x - 2y^2$, $\dot y = xy - y^3$.

- **Linearization** at the origin: $J = \begin{pmatrix} -1 & 0 \\ 0 & 0 \end{pmatrix}$, eigenvalues $-1, 0$: non-hyperbolic, **inconclusive**.
- **Try** $V = ax^2 + by^2$: $\dot V = 2ax(-x - 2y^2) + 2by(xy - y^3) = -2ax^2 + (2b - 4a)xy^2 - 2by^4$. Choose $b = 2a$ to cancel the cross term; with $a = 1$: $V = x^2 + 2y^2$ and
$$\dot V = -2x^2 - 4y^4 < 0\quad\text{for } (x, y) \ne (0, 0).$$
- $V$ is positive definite and radially unbounded, and $\dot V < 0$ everywhere except the origin: **globally asymptotically stable** (Theorem 4.2).

### **Limit cycles**

A **limit cycle** is an **isolated** closed orbit: nearby orbits are not closed and spiral toward it (**stable** cycle) or away from it (**unstable**), or toward it on one side only (semistable). They are typically nonlinear (a linear center has a continuum of closed orbits, none isolated).

**Example 4.3.** In polar coordinates $\dot r = r(1 - r^2)$, $\dot\theta = 1$ (in Cartesian form $\dot x = x - y - x(x^2 + y^2)$, $\dot y = x + y - y(x^2 + y^2)$): the circle $r = 1$ is a **stable limit cycle**; the origin is an unstable spiral.

**Polar coordinates trick:** $r\dot r = x\dot x + y\dot y$ and $r^2\dot\theta = x\dot y - y\dot x$.

### **Example 4.6.2 (two limit cycles)**

$\dot r = r(r - 1)(r - 2)$, $\dot\theta = 1$. Closed orbits are the circles where $\dot r = 0$ with $r > 0$: $r = 1$ and $r = 2$. Sign of $\dot r$:

| $r$ | $(0, 1)$ | $(1, 2)$ | $(2, \infty)$ |
|---|---|---|---|
| $\dot r$ | $+$ | $-$ | $+$ |

- $r = 1$: orbits on both sides move toward it → **stable limit cycle**.
- $r = 2$: orbits on both sides move away → **unstable limit cycle**.
- Origin: $\dot r > 0$ near it → unstable spiral (counterclockwise, $\dot\theta = 1$).

Basin of the stable cycle: the disk $r < 2$ minus the origin. Orbits starting at $r > 2$ go to infinity.

## **4.7 Periodic orbits: the Poincaré–Bendixson theorem**

### **Theorem 4.4 (Poincaré–Bendixson)**

Let $R$ be a **closed, bounded** region of the plane that contains **no equilibria**, and suppose an orbit starts in $R$ and stays in $R$ for all future time (e.g. $R$ is a **trapping region**: the flow points inward on its boundary). Then $R$ contains a **closed orbit** (and the orbit converges to it).

**Typical use:** $R$ is an **annulus** $r_1 \le r \le r_2$ around an unstable equilibrium, with $\dot r > 0$ on $r = r_1$ and $\dot r < 0$ on $r = r_2$.

Consequence: in the plane, bounded orbits tend to an equilibrium, a closed orbit, or a cycle of equilibria joined by orbits; **there is no chaos in 2-D**.

### **Ruling out closed orbits**

- **Gradient systems** have none.
- **Index theory:** a closed orbit must enclose at least one equilibrium (the sum of indices inside is $+1$; saddles have index $-1$, nodes/spirals/centers $+1$).
- **Bendixson–Dulac criterion:** if on a simply connected region $D$ there is a $C^1$ function $g(x, y)$ such that $\nabla\cdot(g\mathbf f) = \frac{\partial(gf_1)}{\partial x} + \frac{\partial(gf_2)}{\partial y}$ has **constant sign** (and is not identically 0), then $D$ contains no closed orbit. With $g = 1$: divergence of a constant sign ⟹ no periodic orbits.
- **Lyapunov function** with $\dot V < 0$ everywhere except at an equilibrium.

### **Example 4.7.1 (Poincaré–Bendixson with an angle-dependent radius)**

In polar coordinates: $\dot r = r(1 - r^2) + \tfrac12 r\cos\theta$, $\dot\theta = 1$.

- **No equilibria** (except possibly the origin; we stay away from it), since $\dot\theta = 1 \ne 0$.
- Since $-\tfrac12 \le \tfrac12\cos\theta \le \tfrac12$: $\ r\left(\tfrac12 - r^2\right) \le \dot r \le r\left(\tfrac32 - r^2\right)$.
  - On $r = r_1 = 0.6$: $\dot r \ge 0.6(0.5 - 0.36) > 0$ (flow points outward).
  - On $r = r_2 = 1.3$: $\dot r \le 1.3(1.5 - 1.69) < 0$ (flow points inward).
- The annulus $0.6 \le r \le 1.3$ is a trapping region with no equilibria → by Poincaré–Bendixson it contains a **closed orbit** (not a circle, since $\dot r$ depends on $\theta$).

### **Example 4.7.2 (Bendixson: no closed orbits)**

$\dot x = 2x + y^3$, $\dot y = x^2 + 3y$: $\nabla\cdot\mathbf f = \frac{\partial}{\partial x}(2x + y^3) + \frac{\partial}{\partial y}(x^2 + 3y) = 2 + 3 = 5 > 0$ on the whole plane (simply connected, $g = 1$): **no closed orbits**.

## **4.8 Applications**

- **Lotka–Volterra predator–prey:** $\dot x = x(a - by)$, $\dot y = y(-c + dx)$. Equilibria $(0,0)$ (saddle) and $(c/d, a/b)$ (linear center). The first integral $H = dx - c\ln x + by - a\ln y$ shows the orbits are closed: populations oscillate periodically.
- **Competing species:** $\dot x = x(r_1 - a_{11}x - a_{12}y)$, $\dot y = y(r_2 - a_{21}x - a_{22}y)$. Depending on the coefficients: coexistence (stable interior equilibrium) or competitive exclusion (interior saddle, the winner depends on the initial condition).
- **Pendulum:** $\dot\theta = \omega$, $\dot\omega = -\sin\theta - c\omega$. Equilibria $(k\pi, 0)$: $k$ even (hanging down) centers if $c = 0$ (energy $E = \frac{\omega^2}{2} - \cos\theta$) and stable spirals if $c > 0$; $k$ odd (inverted) saddles.
- **Van der Pol oscillator** $\ddot x - \mu(1 - x^2)\dot x + x = 0$: a unique stable limit cycle for $\mu > 0$ (self-sustained oscillations in circuits, heartbeat).
- **Epidemics (SIR)**, chemical oscillators (Brusselator), neuron models (FitzHugh–Nagumo).

Quick check of equilibria with a CAS (topic 4.2); simulations, nullclines and limit cycles are in the Computer Lab appendix, section C.5.

```python
import sympy as sp
x, y = sp.symbols("x y")
f = sp.Matrix([x * (3 - x - 2 * y), y * (2 - x - y)])
J = f.jacobian([x, y])
for eq in sp.solve(f, [x, y], dict=True):
    print(eq, J.subs(eq).eigenvals())
```

---

# **Unit 5 — Discrete Dynamical Systems**

---

## **5.1 Introduction**

A **discrete dynamical system** is $x_{n+1} = f(x_n)$ (a map iterated): $x_n = f^n(x_0)$. The orbit of $x_0$ is the sequence $x_0, x_1, x_2, \dots$

- **Fixed point:** $f(x^*) = x^*$. **Periodic point of period $k$:** $f^k(p) = p$ (and $f^j(p) \ne p$ for $0 < j < k$).
- **Cobweb diagram:** draw $y = f(x)$ and $y = x$; from $(x_0, x_0)$ go vertically to the graph, horizontally to the diagonal, repeat. Fixed points are the intersections with the diagonal.

### **Theorem 5.1 (Stability of a fixed point)**

Let $f \in C^1$ and $f(x^*) = x^*$.

- $\lvert f'(x^*)\rvert < 1$ ⟹ asymptotically stable (attracting);
- $\lvert f'(x^*)\rvert > 1$ ⟹ unstable (repelling);
- $\lvert f'(x^*)\rvert = 1$: inconclusive (non-hyperbolic).

If $f'(x^*) > 0$ the orbit approaches (or leaves) monotonically (a staircase in the cobweb); if $f'(x^*) < 0$ it alternates sides (a spiral cobweb).

A **$k$-cycle** $\{p_1, \dots, p_k\}$ is attracting if $\lvert(f^k)'(p_1)\rvert = \lvert f'(p_1)\cdots f'(p_k)\rvert < 1$.

**Difference from the continuous case:** stability is about $\lvert\lambda\rvert$ compared with **1** (multipliers), not the sign of $\operatorname{Re}\lambda$. Even 1-D maps can oscillate and be chaotic.

### **Example 5.1.1 (fixed points of a nonlinear map)**

$f(x) = \dfrac{x^2 + 3}{4}$. Fixed points: $x = \frac{x^2 + 3}{4} \iff x^2 - 4x + 3 = 0 \iff x = 1, 3$. $f'(x) = \frac{x}{2}$:

- $x^* = 1$: $f'(1) = \tfrac12$, $\lvert f'\rvert < 1$ → **attracting**, monotone approach ($f' > 0$, a staircase cobweb).
- $x^* = 3$: $f'(3) = \tfrac32 > 1$ → **repelling**.

Orbits with $\lvert x_0\rvert < 3$ converge to 1 (e.g. $x_0 = 0$: $0.75, 0.89, 0.95, \dots$); orbits with $\lvert x_0\rvert > 3$ go to infinity.

## **5.2 First-order linear difference equations**

### **Homogeneous** $x_{n+1} = ax_n$

$$
x_n = a^nx_0.\qquad
\begin{cases}
\lvert a\rvert < 1: & x_n \to 0\ \text{(monotone if } a > 0\text{, alternating if } a < 0) \\
\lvert a\rvert > 1: & \lvert x_n\rvert \to \infty \\
a = 1: & \text{constant};\quad a = -1:\ \text{2-cycle}
\end{cases}
$$

### **Non-homogeneous, constant coefficients** $x_{n+1} = ax_n + b$, $a \ne 1$

Fixed point $x^* = \dfrac{b}{1 - a}$, and

$$
x_n = a^n(x_0 - x^*) + x^*.
$$

Stable iff $\lvert a\rvert < 1$. If $a = 1$: $x_n = x_0 + nb$.

### **Variable forcing** $x_{n+1} = ax_n + b_n$

$$
x_n = a^nx_0 + \sum_{k=0}^{n-1}a^{n-1-k}b_k,
$$

or **undetermined coefficients**: general solution = $ca^n$ + particular solution with the form of $b_n$ ($b_n = \beta^n$ → try $A\beta^n$, multiplied by $n$ if $\beta = a$; polynomial → polynomial).

### **Example 5.2.1 (three first-order equations)**

1. $x_{n+1} = 1.5x_n - 2$: $x^* = \frac{-2}{1 - 1.5} = 4$, $x_n = 4 + (x_0 - 4)(1.5)^n$. $\lvert a\rvert > 1$: **unstable**; any $x_0 \ne 4$ moves away monotonically.
2. $x_{n+1} = -0.5x_n + 6$: $x^* = \frac{6}{1.5} = 4$, $x_n = 4 + (x_0 - 4)(-0.5)^n$: **stable**, alternating around 4 (a spiral cobweb). With $x_0 = 0$: $6, 3, 4.5, 3.75, \dots \to 4$.
3. $x_{n+1} = 0.5x_n + n$ (polynomial forcing): try $x_n^{(p)} = An + B$. Then $A(n + 1) + B = 0.5(An + B) + n$; comparing coefficients, $A = 0.5A + 1 \Rightarrow A = 2$, and $A + B = 0.5B \Rightarrow B = -4$. General solution:
$$x_n = C(0.5)^n + 2n - 4.$$

**Example (loan amortization).** Debt $D_{n+1} = (1 + i)D_n - P$: fixed point $D^* = P/i$, $D_n = (1 + i)^n(D_0 - P/i) + P/i$. Paying it off in $N$ periods ($D_N = 0$):

$$
P = \frac{iD_0}{1 - (1 + i)^{-N}}.
$$

## **5.3 Higher-order linear difference equations**

$$
x_{n+k} + a_{k-1}x_{n+k-1} + \cdots + a_0x_n = b_n.
$$

**Homogeneous:** try $x_n = r^n$; the **characteristic equation** is $r^k + a_{k-1}r^{k-1} + \cdots + a_0 = 0$.

| Roots | Solutions |
|---|---|
| real, distinct $r_1, \dots, r_k$ | $c_1r_1^n + \cdots + c_kr_k^n$ |
| real $r$ with multiplicity $m$ | $(c_1 + c_2n + \cdots + c_mn^{m-1})r^n$ |
| complex $\rho e^{\pm i\theta}$ | $\rho^n(c_1\cos n\theta + c_2\sin n\theta)$ |

**Non-homogeneous:** $x_n = x_n^{(h)} + x_n^{(p)}$, with $x^{(p)}$ by undetermined coefficients (constant $b$ → try a constant $A$, unless $r = 1$ is a root; $b_n = \beta^n$ → $A\beta^n$; etc.).

**Stability** of the equilibrium: all roots with $\lvert r\rvert < 1$. The dominant root (largest modulus) determines the long-term behavior.

**Example (Fibonacci).** $F_{n+2} = F_{n+1} + F_n$, $r^2 = r + 1$, $r = \frac{1 \pm \sqrt5}{2}$: $F_n = \frac{1}{\sqrt5}\left(\varphi^n - \psi^n\right)$, with $\varphi = \frac{1 + \sqrt 5}{2}$, $\psi = \frac{1 - \sqrt5}{2}$; $F_{n+1}/F_n \to \varphi$.

### **Example 5.3.1 (distinct real and complex roots)**

1. $x_{n+2} - x_{n+1} - 6x_n = 0$, $x_0 = 0$, $x_1 = 5$: $r^2 - r - 6 = 0$, $r = 3, -2$. $x_n = A3^n + B(-2)^n$; $A + B = 0$, $3A - 2B = 5$ give $A = 1$, $B = -1$:
$$x_n = 3^n - (-2)^n.$$
   The dominant root is 3: $x_n \approx 3^n$ for large $n$.
2. $x_{n+2} - 2x_{n+1} + 2x_n = 0$: $r^2 - 2r + 2 = 0$, $r = 1 \pm i = \sqrt2\,e^{\pm i\pi/4}$:
$$x_n = (\sqrt2)^n\left(c_1\cos\frac{n\pi}{4} + c_2\sin\frac{n\pi}{4}\right).$$
   Oscillation with period 8 in the angle and amplitude growing like $(\sqrt2)^n$: unstable.

## **5.4 Reduction to first-order systems**

$x_{n+2} = a_1x_{n+1} + a_0x_n$ with $\mathbf u_n = (x_{n+1}, x_n)^{T}$:

$$
\mathbf u_{n+1} = \begin{pmatrix} a_1 & a_0 \\ 1 & 0 \end{pmatrix}\mathbf u_n,
$$

whose characteristic polynomial is the characteristic equation of the scalar equation.

### **5.4.1 Homogeneous first-order systems** $\mathbf x_{n+1} = A\mathbf x_n$

Solution: $\mathbf x_n = A^n\mathbf x_0$. The problem is computing $A^n$.

### **5.4.2 Eigenvalue–eigenvector method**

If $A$ has independent eigenvectors $\mathbf v_1, \dots, \mathbf v_k$ with eigenvalues $\lambda_1, \dots, \lambda_k$:

$$
\mathbf x_n = c_1\lambda_1^n\mathbf v_1 + \cdots + c_k\lambda_k^n\mathbf v_k,\qquad \mathbf x_0 = \sum c_i\mathbf v_i.
$$

For large $n$, $\mathbf x_n \approx c_1\lambda_1^n\mathbf v_1$ where $\lambda_1$ is the **dominant** eigenvalue (largest $\lvert\lambda\rvert$): the state aligns with $\mathbf v_1$ and grows by the factor $\lambda_1$ each step.

### **Example 5.4.1 (discrete saddle)**

$A = \begin{pmatrix} 2 & 1 \\ 0 & 0.5 \end{pmatrix}$: eigenvalues $2$ and $0.5$ (triangular). Eigenvectors: $\lambda = 2$: $\mathbf v_1 = (1, 0)$; $\lambda = 0.5$: $\begin{pmatrix} 1.5 & 1 \\ 0 & 0 \end{pmatrix}\mathbf v = \mathbf 0$ → $\mathbf v_2 = (2, -3)$.
$$\mathbf x_n = c_1 2^n\begin{pmatrix} 1 \\ 0 \end{pmatrix} + c_2(0.5)^n\begin{pmatrix} 2 \\ -3 \end{pmatrix}.$$
Points on the line of $\mathbf v_2$ jump toward the origin (halving each step); all others end up moving away along the line of $\mathbf v_1$ (doubling): a **discrete saddle**.

### **5.4.3 Similar matrices**

$A$ and $B$ are **similar** if $B = P^{-1}AP$. Similar matrices have the same eigenvalues, trace, determinant and characteristic polynomial, and

$$
A^n = PB^nP^{-1}.
$$

With $B = J$ the Jordan form:

$$
\begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix}^n = \begin{pmatrix} \lambda_1^n & 0 \\ 0 & \lambda_2^n \end{pmatrix},\qquad
\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}^n = \begin{pmatrix} \lambda^n & n\lambda^{n-1} \\ 0 & \lambda^n \end{pmatrix},
$$

$$
\begin{pmatrix} \alpha & \beta \\ -\beta & \alpha \end{pmatrix}^n = \rho^n\begin{pmatrix} \cos n\theta & \sin n\theta \\ -\sin n\theta & \cos n\theta \end{pmatrix},\quad \rho = \sqrt{\alpha^2 + \beta^2},\ \theta = \arctan\frac{\beta}{\alpha}.
$$

**Shortcut** for a repeated eigenvalue with one eigenvector ($2 \times 2$): $A^n = \lambda^nI + n\lambda^{n-1}(A - \lambda I)$.

### **Example 5.4.2 ($A^n$ by diagonalization)**

$A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix} = PJP^{-1}$ with $J = \operatorname{diag}(5, 2)$ and $P$ from Example 3.3.1:
$$A^n = P\begin{pmatrix} 5^n & 0 \\ 0 & 2^n \end{pmatrix}P^{-1} = \frac13\begin{pmatrix} 2\cdot5^n + 2^n & 5^n - 2^n \\ 2\cdot5^n - 2\cdot2^n & 5^n + 2\cdot2^n \end{pmatrix}.$$
Compare with $e^{tA}$ of Example 3.3.1: the same structure with $e^{\lambda t}$ replaced by $\lambda^n$. Check $n = 1$: $\frac13\begin{pmatrix} 12 & 3 \\ 6 & 9 \end{pmatrix} = A$ ✓.

### **5.4.4 Phase portraits of the planar canonical systems**

Orbits are sequences of points (draw them joined by thin lines or as dots).

| Eigenvalues | Behavior of $\mathbf x_n$ |
|---|---|
| $0 < \lambda_1, \lambda_2 < 1$ | sink: points approach $\mathbf 0$ along curves (discrete node) |
| $\lambda_1, \lambda_2 > 1$ | source |
| $0 < \lambda_1 < 1 < \lambda_2$ | saddle |
| negative eigenvalue | the corresponding component **flips sign** each step (points jump between opposite sides) |
| complex, $\rho < 1$ / $\rho > 1$ / $\rho = 1$ | points rotate by angle $\theta$ and spiral in / out / stay on an ellipse (an invariant circle, possibly periodic if $\theta/2\pi$ is rational) |
| $\lambda = 1$ | the eigenvector line is made of fixed points |
| $\lambda = -1$ | points on that line form 2-cycles |

### **5.4.5 Stability analysis**

### **Theorem 5.2**

The origin of $\mathbf x_{n+1} = A\mathbf x_n$ is **asymptotically stable iff** every eigenvalue satisfies $\lvert\lambda\rvert < 1$ (spectral radius $\rho(A) < 1$). It is stable iff all $\lvert\lambda\rvert \le 1$ and those with $\lvert\lambda\rvert = 1$ are semisimple; unstable if some $\lvert\lambda\rvert > 1$.

### **5.4.6 Trace–determinant diagram (discrete)**

For $2 \times 2$ $A$ with $\tau = \operatorname{tr}A$, $\Delta = \det A$, both eigenvalues lie inside the unit circle **iff**

$$
\lvert\tau\rvert < 1 + \Delta < 2\qquad\text{(Jury conditions)}
$$

i.e. the open **stability triangle** with vertices $(-2, 1)$, $(2, 1)$, $(0, -1)$ in the $(\tau, \Delta)$ plane.

Its sides are bifurcation lines:

| Side | Eigenvalue crossing the unit circle | Name |
|---|---|---|
| $\Delta = \tau - 1$ | $\lambda = 1$ | saddle-node / transcritical type |
| $\Delta = -\tau - 1$ | $\lambda = -1$ | **flip** (period doubling) |
| $\Delta = 1$, $\lvert\tau\rvert < 2$ | $\lambda = e^{\pm i\theta}$ | Neimark–Sacker (discrete Hopf) |

Inside the triangle, below the parabola $\tau^2 = 4\Delta$ the eigenvalues are real (nodes, possibly with flipping), above it complex (spirals).

### **Example 5.4.3 (Jury conditions)**

| $A$ | $\tau$ | $\Delta$ | $\lvert\tau\rvert < 1 + \Delta < 2$? | Origin |
|---|---|---|---|---|
| $\begin{pmatrix} 0.5 & 0.4 \\ -0.3 & 0.2 \end{pmatrix}$ | 0.7 | 0.22 | $0.7 < 1.22 < 2$ ✓ | asymptotically stable |
| $\begin{pmatrix} 1 & 0.5 \\ 0.5 & 1 \end{pmatrix}$ | 2 | 0.75 | $2 < 1.75$? ✗ | unstable (eigenvalues 1.5, 0.5) |

In the first case $\tau^2 - 4\Delta = 0.49 - 0.88 < 0$: complex eigenvalues of modulus $\sqrt{0.22} \approx 0.47$, so the orbits spiral into the origin.

## **5.5 Non-homogeneous first-order systems**

$$
\mathbf x_{n+1} = A\mathbf x_n + \mathbf b.
$$

If $1$ is not an eigenvalue of $A$ ($I - A$ invertible), the fixed point is

$$
\mathbf x^* = (I - A)^{-1}\mathbf b,\qquad \mathbf x_n = \mathbf x^* + A^n(\mathbf x_0 - \mathbf x^*),
$$

stable iff $\rho(A) < 1$. With variable forcing: $\mathbf x_n = A^n\mathbf x_0 + \sum_{k=0}^{n-1}A^{n-1-k}\mathbf b_k$.

### **Example 5.5.1**

$\mathbf x_{n+1} = \begin{pmatrix} 0.5 & 0.1 \\ 0 & 0.4 \end{pmatrix}\mathbf x_n + \begin{pmatrix} 2 \\ 3 \end{pmatrix}$.

1. **Fixed point:** $(I - A)\mathbf x^* = \mathbf b$: $\begin{pmatrix} 0.5 & -0.1 \\ 0 & 0.6 \end{pmatrix}\mathbf x^* = \begin{pmatrix} 2 \\ 3 \end{pmatrix}$ → $x_2^* = 5$, then $0.5x_1^* - 0.5 = 2$ → $x_1^* = 5$. So $\mathbf x^* = (5, 5)$.
2. **Stability:** eigenvalues $0.5$ and $0.4$ (triangular), both of modulus $< 1$: **asymptotically stable**.
3. **Solution:** $\mathbf x_n = \mathbf x^* + A^n(\mathbf x_0 - \mathbf x^*)$; every orbit converges to $(5, 5)$, eventually along the slow eigenvector (that of $0.5$, $\mathbf v = (1, 0)$).

## **5.6 Applications**

- **Leslie model** (age classes): $L = \begin{pmatrix} f_1 & f_2 & \cdots & f_k \\ s_1 & 0 & \cdots & 0 \\ & \ddots & & \vdots \\ 0 & \cdots & s_{k-1} & 0 \end{pmatrix}$ ($f_i$ fertility, $s_i$ survival). The dominant eigenvalue $\lambda_1 > 0$ is the long-term growth rate per period (grows if $\lambda_1 > 1$) and its eigenvector is the **stable age distribution**.
- **Markov chains:** $\mathbf p_{n+1} = P\mathbf p_n$ with a column-stochastic matrix; $\lambda = 1$ is always an eigenvalue, and its eigenvector (normalized) is the steady-state distribution.
- **Cobweb (market) model:** $p_{n+1} = a - bp_n$ type equations; the price converges iff $\lvert$slope ratio$\rvert < 1$.
- **Logistic map** $x_{n+1} = rx_n(1 - x_n)$: fixed point $1 - \frac{1}{r}$ stable for $1 < r < 3$; at $r = 3$ a **period-doubling** bifurcation creates a stable 2-cycle, followed by a cascade (4, 8, …) leading to **chaos** near $r \approx 3.57$.
- **Finance** (savings, loans), **Fibonacci-type** growth, discretized ODEs (Euler's method is a map).

## **5.7 With software**

*Quick version; the full tools are in the Computer Lab appendix, section C.6.*

```python
import numpy as np
import matplotlib.pyplot as plt

# Cobweb diagram of the logistic map
r, x = 3.2, 0.1
f = lambda x: r * x * (1 - x)
xs = np.linspace(0, 1, 200)
plt.plot(xs, f(xs)); plt.plot(xs, xs, "k")
for _ in range(40):
    y = f(x); plt.plot([x, x, y], [x, y, y], "r", lw=0.7); x = y
plt.show()

# Orbits of a linear system x_{n+1} = A x_n
A = np.array([[0.8, 0.3], [0.2, 0.7]])
v = np.array([1.0, 0.0])
orbit = [v := A @ v for _ in range(20)]
np.linalg.eig(A)
```

---

# **Appendix — Computer Lab**

*Hands-on companion to the five units (syllabus topics 2.7, 3.10, 4.2 and 5.7, plus the numerical methods of 1.5). Everything uses Python with NumPy, SciPy, SymPy and Matplotlib; run the blocks in order in a Jupyter notebook (each block reuses the imports and helper functions of the previous ones).*

```bash
pip install numpy scipy sympy matplotlib jupyter
```

| Task | Python | Mathematica / WolframAlpha |
|---|---|---|
| Solve symbolically | `sympy.dsolve`, `sympy.solve` | `DSolve`, `Solve` |
| Integrate numerically | `scipy.integrate.solve_ivp` | `NDSolve` |
| Jordan form, $e^{tA}$ | `Matrix.jordan_form()`, `(A*t).exp()`, `scipy.linalg.expm` | `JordanDecomposition`, `MatrixExp` |
| Phase portrait | `plt.streamplot` | `StreamPlot` |
| Equilibria | `sympy.solve`, `scipy.optimize.fsolve` | `Solve`, `FindRoot` |

```python
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from scipy.linalg import expm
```

---

## **C.1 Numerical integration (the "numerical" method of 1.5)**

A numerical method replaces $\dot{\mathbf x} = \mathbf f(t, \mathbf x)$ by a map that advances the solution in steps of size $h$, so **every numerical method turns a continuous system into a discrete one** (Unit 5).

| Method | Step | Global error |
|---|---|---|
| Euler | $\mathbf x_{k+1} = \mathbf x_k + h\,\mathbf f(t_k, \mathbf x_k)$ | $O(h)$: halving $h$ halves the error |
| Runge–Kutta 4 (RK4) | weighted average of 4 slopes (below) | $O(h^4)$: halving $h$ divides the error by 16 |
| Adaptive (RK45, `solve_ivp`) | chooses $h$ to meet a tolerance | controlled by `rtol`, `atol` |

```python
def euler(f, x0, t0, T, h):
    t, x = t0, np.asarray(x0, float)
    for _ in range(round((T - t0) / h)):
        x = x + h * np.asarray(f(t, x)); t += h
    return x

def rk4(f, x0, t0, T, h):
    t, x = t0, np.asarray(x0, float)
    for _ in range(round((T - t0) / h)):
        k1 = np.asarray(f(t, x))
        k2 = np.asarray(f(t + h/2, x + h/2 * k1))
        k3 = np.asarray(f(t + h/2, x + h/2 * k2))
        k4 = np.asarray(f(t + h, x + h * k3))
        x = x + h/6 * (k1 + 2*k2 + 2*k3 + k4); t += h
    return x

# Adaptive solver (what you will use in practice)
sol = solve_ivp(lambda t, x: x * (1 - x), [0, 10], [0.1],
                dense_output=True, rtol=1e-8, atol=1e-10)
sol.sol(5.0)          # value at t = 5
```

**Two warnings**

1. A numerical solution is only valid on the interval where the true solution exists (blow-up: the solver stops or returns huge numbers).
2. Low-order methods destroy qualitative features: Euler applied to a **center** (Lotka–Volterra, the undamped pendulum) produces outward spirals and the conserved quantity drifts. Always check conserved quantities, and prefer adaptive or high-order methods (Exercise 4.11).

---

## **C.2 Scalar equations: slope fields, phase lines, bifurcations**

```python
def slope_field(f, trange, xrange, n=21, ax=None, solutions=()):
    """Slope field of x' = f(t, x), with optional solutions from initial values x0 at t = trange[0]."""
    ax = ax or plt.gca()
    T, X = np.meshgrid(np.linspace(*trange, n), np.linspace(*xrange, n))
    S = f(T, X)
    L = np.sqrt(1 + S**2)
    ax.quiver(T, X, 1/L, S/L, angles="xy", color="gray", width=0.002)
    for x0 in solutions:
        s = solve_ivp(f, trange, [x0], max_step=0.05)
        ax.plot(s.t, s.y[0])
    ax.set_xlim(trange); ax.set_ylim(xrange); ax.set_xlabel("t"); ax.set_ylabel("x")

def phase_line(f, x):
    """Equilibria of x' = f(x) (f a SymPy expression in x) and their stability by f'(x*)."""
    out = []
    for e in sp.solve(sp.Eq(f, 0), x):
        if not e.is_real:
            continue
        d = sp.diff(f, x).subs(x, e)
        kind = "stable" if d < 0 else "unstable" if d > 0 else "non-hyperbolic (check signs)"
        out.append((e, d, kind))
    return sorted(out, key=lambda r: float(r[0]))

slope_field(lambda t, x: t - x, (-2, 4), (-3, 4), solutions=[-3, -1, 0, 2, 4])
plt.show()

x = sp.symbols("x")
phase_line(x * (1 - x) * (x - 2), x)      # [(0, -2, 'stable'), (1, 1, 'unstable'), (2, -2, 'stable')]

# Bifurcation diagram of x' = x(1 - x) - h: equilibria as functions of h
xs = np.linspace(0, 1, 400)
hs = xs * (1 - xs)                         # h such that x is an equilibrium
stable = xs > 0.5                          # f'(x) = 1 - 2x < 0
plt.plot(hs[stable], xs[stable], "b-", label="stable")
plt.plot(hs[~stable], xs[~stable], "r--", label="unstable")
plt.xlabel("h"); plt.ylabel("equilibria x*"); plt.legend(); plt.show()
```

---

## **C.3 Linear systems: Jordan form, $e^{tA}$, phase portraits, trace–determinant**

```python
t = sp.symbols("t")
A = sp.Matrix([[3, 1], [-1, 1]])
P, J = A.jordan_form()                  # A = P J P^{-1}
E = sp.simplify((A * t).exp())          # symbolic e^{tA}
expm(0.7 * np.array([[3, 1], [-1, 1]], float))   # numeric e^{0.7 A}, to cross-check E.subs(t, 0.7)

def linear_portrait(A, lim=3, ax=None):
    """Streamplot of x' = Ax with the real eigenvector lines and the classification in the title."""
    ax = ax or plt.gca()
    A = np.array(A, float)
    X, Y = np.meshgrid(np.linspace(-lim, lim, 40), np.linspace(-lim, lim, 40))
    U = A[0, 0]*X + A[0, 1]*Y
    V = A[1, 0]*X + A[1, 1]*Y
    ax.streamplot(X, Y, U, V, density=1.1, color="steelblue", linewidth=0.8)
    vals, vecs = np.linalg.eig(A)
    for lam, v in zip(vals, vecs.T):
        if abs(lam.imag) < 1e-12:
            ax.plot([-lim*v[0].real*3, lim*v[0].real*3], [-lim*v[1].real*3, lim*v[1].real*3],
                    "r", lw=1.5)
    tr, det = np.trace(A), np.linalg.det(A)
    ax.set_title(f"tr={tr:.2f}, det={det:.2f}: {classify(A)}")
    ax.set_xlim(-lim, lim); ax.set_ylim(-lim, lim); ax.set_aspect("equal")

def classify(J):
    """Type of the equilibrium of x' = Jx (2x2) from trace and determinant."""
    J = np.array(J, float)
    tr, det = np.trace(J), np.linalg.det(J)
    disc = tr**2 - 4*det
    if abs(det) < 1e-12:
        return "non-isolated equilibria"
    if det < 0:
        return "saddle"
    if abs(tr) < 1e-12:
        return "center (linear)"
    kind = "degenerate node/star" if abs(disc) < 1e-12 else "node" if disc > 0 else "spiral"
    return ("stable " if tr < 0 else "unstable ") + kind

fig, axes = plt.subplots(2, 3, figsize=(13, 8))
for ax, M in zip(axes.flat, [[[1, 2], [2, 1]], [[-2, 1], [1, -2]], [[1, -5], [1, -1]],
                             [[-1, 2], [-2, -1]], [[2, 1], [0, 2]], [[1, 1], [1, 1]]]):
    linear_portrait(M, ax=ax)
plt.tight_layout(); plt.show()

def trace_det_diagram(ax=None):
    ax = ax or plt.gca()
    tau = np.linspace(-4, 4, 400)
    ax.plot(tau, tau**2 / 4, "k--", lw=1)          # parabola tau^2 = 4 det
    ax.axhline(0, color="k", lw=1); ax.axvline(0, color="k", lw=1)
    ax.set_xlabel("trace"); ax.set_ylabel("determinant")
    ax.text(-3, 3.2, "stable\nnode"); ax.text(-1.2, 3.2, "stable\nspiral")
    ax.text(0.3, 3.2, "unstable\nspiral"); ax.text(2.4, 3.2, "unstable\nnode")
    ax.text(-0.5, -2, "saddle")

# Path of a family A(a) in the trace-determinant plane (Exercise 3.7)
a = np.linspace(-10, 4, 300)
trace_det_diagram()
plt.plot(a - 2, 4 - 2*a, "r", label="A(a)"); plt.ylim(-4, 8); plt.legend(); plt.show()
```

---

## **C.4 Gradient systems**

```python
xs, ys = sp.symbols("x y")
Vsym = xs**4/4 - xs**2/2 + ys**2/2
fx, fy = [sp.lambdify((xs, ys), -sp.diff(Vsym, v)) for v in (xs, ys)]
Vnum = sp.lambdify((xs, ys), Vsym)

X, Y = np.meshgrid(np.linspace(-2, 2, 200), np.linspace(-1.5, 1.5, 200))
plt.contour(X, Y, Vnum(X, Y), levels=20, cmap="Greys")            # level curves of V
plt.streamplot(X, Y, fx(X, Y), fy(X, Y), color="steelblue")      # orbits cross them at right angles
plt.gca().set_aspect("equal"); plt.show()

# V decreases along any orbit
s = solve_ivp(lambda t, z: [fx(*z), fy(*z)], [0, 10], [0.1, 1.2], max_step=0.01)
v_along = Vnum(s.y[0], s.y[1])
bool(np.all(np.diff(v_along) <= 1e-12))          # True
```

---

## **C.5 Nonlinear systems: equilibria, linearization, simulation**

```python
x, y = sp.symbols("x y")

def analyze(F, vars=(x, y)):
    """Equilibria of a planar system F (SymPy Matrix) and their classification by linearization."""
    J = F.jacobian(vars)
    for eq in sp.solve(F, vars, dict=True):
        Je = J.subs(eq)
        print(eq, list(Je.eigenvals()), classify(np.array(Je, dtype=float)))

analyze(sp.Matrix([x*(3 - x - 2*y), y*(2 - x - y)]))     # competing species (Exercise 4.1)

def portrait(f, xlim, ylim, inits=(), T=30, ax=None):
    """Streamplot + nullclines (zero contours of each component) + simulated orbits."""
    ax = ax or plt.gca()
    X, Y = np.meshgrid(np.linspace(*xlim, 60), np.linspace(*ylim, 60))
    U, V = f(0, [X, Y])
    ax.streamplot(X, Y, U, V, color="lightsteelblue", density=1.2)
    ax.contour(X, Y, U, levels=[0], colors="green")        # x-nullcline
    ax.contour(X, Y, V, levels=[0], colors="orange")       # y-nullcline
    for z0 in inits:
        s = solve_ivp(f, [0, T], z0, max_step=0.02)
        ax.plot(s.y[0], s.y[1], "k", lw=1)
    ax.set_xlim(xlim); ax.set_ylim(ylim)

comp = lambda t, z: [z[0]*(3 - z[0] - 2*z[1]), z[1]*(2 - z[0] - z[1])]
portrait(comp, (0, 3.5), (0, 2.5), inits=[(0.5, 0.4), (0.4, 0.5), (3, 2), (2, 2.4)])
plt.show()

# Limit cycle of the Van der Pol oscillator: period from upward zero crossings
mu = 1.0
vdp = lambda t, z: [z[1], mu*(1 - z[0]**2)*z[1] - z[0]]
cross = lambda t, z: z[0]
cross.direction = 1                       # only upward crossings of x = 0
s = solve_ivp(vdp, [0, 100], [0.1, 0], events=cross, rtol=1e-9, atol=1e-12)
t_up = s.t_events[0]
np.diff(t_up[-5:]).mean()                 # about 6.663 (the period of the limit cycle)

# Checking a Lyapunov function symbolically
V = x**2 + y**2
F = sp.Matrix([-x**3 + y, -x - y**3])
sp.factor(sp.diff(V, x)*F[0] + sp.diff(V, y)*F[1])      # -2(x^4 + y^4)
```

---

## **C.6 Discrete systems: cobwebs, orbits, bifurcation diagram**

```python
def cobweb(f, x0, n=40, xlim=(0, 1), ax=None):
    ax = ax or plt.gca()
    xs = np.linspace(*xlim, 400)
    ax.plot(xs, f(xs), "b"); ax.plot(xs, xs, "k", lw=0.8)
    x = x0
    for _ in range(n):
        y = f(x)
        ax.plot([x, x, y], [x, y, y], "r", lw=0.7)
        x = y
    ax.set_xlim(xlim); ax.set_ylim(xlim); ax.set_aspect("equal")

fig, axes = plt.subplots(1, 3, figsize=(13, 4))
for ax, r in zip(axes, [2.5, 3.2, 3.5]):
    cobweb(lambda x, r=r: r*x*(1 - x), 0.1, ax=ax); ax.set_title(f"r = {r}")
plt.show()

# Orbits of x_{n+1} = A x_n
A = np.array([[0.8, 0.3], [0.2, 0.7]])
pts = [np.array([1.0, 0.0])]
for _ in range(15):
    pts.append(A @ pts[-1])
pts = np.array(pts)
plt.plot(pts[:, 0], pts[:, 1], "o-", ms=3); plt.show()

# Bifurcation diagram of the logistic map
rs = np.linspace(2.5, 4.0, 2000)
x = 0.5 * np.ones_like(rs)
for _ in range(1000):                     # discard transients
    x = rs * x * (1 - x)
for _ in range(200):                      # plot the attractor
    x = rs * x * (1 - x)
    plt.plot(rs, x, ",k", alpha=0.25)
plt.xlabel("r"); plt.ylabel("x"); plt.show()
```

---

---

# **Quick reference**

| Question | Continuous $\dot x = f(x)$ | Discrete $x_{n+1} = f(x_n)$ |
|---|---|---|
| Equilibrium | $f(x^*) = 0$ | $f(x^*) = x^*$ |
| Stable (1-D) | $f'(x^*) < 0$ | $\lvert f'(x^*)\rvert < 1$ |
| Linear system solution | $e^{tA}\mathbf x_0$ | $A^n\mathbf x_0$ |
| Asymptotic stability | all $\operatorname{Re}\lambda < 0$ | all $\lvert\lambda\rvert < 1$ |
| $2 \times 2$ stability region | $\tau < 0$, $\Delta > 0$ | $\lvert\tau\rvert < 1 + \Delta < 2$ |
| Hyperbolic means | no $\operatorname{Re}\lambda = 0$ | no $\lvert\lambda\rvert = 1$ |

| Tool | Use |
|---|---|
| $\tau^2 - 4\Delta$ | real ($> 0$) vs complex ($< 0$) eigenvalues |
| Hartman–Grobman | hyperbolic equilibria: linearization decides |
| Lyapunov function | non-hyperbolic or global stability |
| Poincaré–Bendixson | existence of closed orbits (trapping region, no equilibria) |
| Bendixson–Dulac, gradient | non-existence of closed orbits |
| $\partial f/\partial y = \partial g/\partial x$ | gradient system test |

---

# **Glossary English–Spanish**

| English | Spanish |
|---|---|
| state (phase) space, orbit, trajectory | espacio de estados (fase), órbita, trayectoria |
| phase line / phase portrait | línea fase / retrato fase |
| slope field, isocline, nullcline | campo de pendientes, isóclina, nulclina (isóclina cero) |
| equilibrium (fixed point) | punto de equilibrio (punto fijo) |
| sink / source / saddle | sumidero (atractor) / fuente (repulsor) / silla |
| node, spiral (focus), center | nodo, espiral (foco), centro |
| flow, topological equivalence, conjugacy | flujo, equivalencia topológica, conjugación |
| homeomorphism / diffeomorphism | homeomorfismo / difeomorfismo |
| matrix exponential, Jordan form | matriz exponencial, forma (canónica) de Jordan |
| trace–determinant plane | plano traza–determinante |
| gradient system, potential | sistema gradiente, potencial |
| linearization, Jacobian | linealización, matriz jacobiana |
| limit cycle, trapping region | ciclo límite, región atrapante (de confinamiento) |
| Lyapunov function | función de Lyapunov |
| difference equation, cobweb diagram | ecuación en diferencias, diagrama de telaraña |
| period doubling (flip) | duplicación de periodo |

---