
---

# **Differential Equations II — Systems of ODEs and Introduction to PDEs**
*Notes for Units 2 and 3. Prerequisites: the ED I Recap (eigenvalue method, classification of equilibria) and the Laplace Transform notes.*

> Notation: $t$ is the independent variable for systems, $D = \frac{d}{dt}$, vectors are written in bold or as columns, and subscripts denote partial derivatives ($u_x = \partial u/\partial x$, $u_{xx} = \partial^2 u/\partial x^2$).

---

# **Table of Contents**

- [Part 2 — Systems of Differential Equations](#part-2--systems-of-differential-equations)
    - [2.1 Higher-order equations as first-order systems](#21-conversion-of-higher-order-equations-to-first-order-systems)
    - [2.2 Elimination method](#22-elimination-method)
    - [2.3 General theory](#23-general-theory-of-linear-systems)
    - [2.4 Homogeneous systems](#24-homogeneous-systems-with-constant-coefficients)
    - [2.5 Eigenvalues and eigenvectors with a CAS](#25-eigenvalues-and-eigenvectors-with-a-cas)
    - [2.6 Nonhomogeneous systems](#26-nonhomogeneous-systems)
    - [2.7 Laplace transform for systems](#27-solving-linear-systems-with-the-laplace-transform)
    - [2.8 Applications](#28-applications-of-linear-systems)
- [Part 3 — Introduction to Partial Differential Equations](#part-3--introduction-to-partial-differential-equations)
    - [3.1 Classical problems](#31-classical-problems-modeled-by-pdes)
    - [3.2 Classification](#32-classification-of-pdes)
    - [3.3 Concept of solution and integral surfaces](#33-concept-of-solution-integral-surfaces)
    - [3.4 Easily integrable equations](#34-easily-integrable-equations)
    - [3.5 Linear second-order equations](#35-linear-second-order-equations)
    - [3.6 Separation of variables](#36-method-of-separation-of-variables)
    - [3.7 Laplace transform for boundary value problems](#37-boundary-value-problems-with-the-laplace-transform)
    - [3.8 Applications](#38-applications-vibrations-heat-flow-potential)
- [Quick reference](#quick-reference)

---

# **Part 2 — Systems of Differential Equations**

---

## **2.1 Conversion of higher-order equations to first-order systems**

### **Definition 2.1 (Linear first-order system)**

A first-order linear system in normal form is

$$
\begin{aligned}
x_1' &= a_{11}(t)x_1 + \cdots + a_{1n}(t)x_n + f_1(t) \\
&\;\;\vdots \\
x_n' &= a_{n1}(t)x_1 + \cdots + a_{nn}(t)x_n + f_n(t)
\end{aligned}
$$

or, in matrix form, $\mathbf{X}' = A(t)\mathbf{X} + \mathbf{F}(t)$.

### **Algorithm (order $n$ → system of $n$ equations)**

Given $y^{(n)} = G(t, y, y', \dots, y^{(n-1)})$:

1. Solve for the highest derivative $y^{(n)}$ (divide by its coefficient).
2. Define one new variable per derivative below the highest:

$$
x_1 = y,\quad x_2 = y',\quad x_3 = y'',\quad \dots,\quad x_n = y^{(n-1)}.
$$

3. The first $n-1$ equations are free: $x_1' = x_2,\; x_2' = x_3,\; \dots,\; x_{n-1}' = x_n$.
4. The last equation is the ODE itself: $x_n' = G(t, x_1, \dots, x_n)$.
5. Initial conditions translate directly: $x_k(t_0) = y^{(k-1)}(t_0)$.

### **Example 2.2**

Convert $y'' + 4y' + 3y = \cos t$.

Let $x_1 = y$, $x_2 = y'$. Then $x_1' = x_2$ and $x_2' = y'' = -3y - 4y' + \cos t$:

$$
\begin{pmatrix} x_1 \\ x_2 \end{pmatrix}' =
\begin{pmatrix} 0 & 1 \\ -3 & -4 \end{pmatrix}
\begin{pmatrix} x_1 \\ x_2 \end{pmatrix} +
\begin{pmatrix} 0 \\ \cos t \end{pmatrix}.
$$

### **Remark 2.3 (Companion matrix)**

For $y^{(n)} + a_{n-1}y^{(n-1)} + \cdots + a_0 y = g(t)$ the matrix always has the same shape: ones above the diagonal and the coefficients, with opposite sign, in the last row:

$$
A = \begin{pmatrix}
0 & 1 & 0 & \cdots & 0 \\
0 & 0 & 1 & \cdots & 0 \\
\vdots & & & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1 \\
-a_0 & -a_1 & -a_2 & \cdots & -a_{n-1}
\end{pmatrix}.
$$

Its characteristic polynomial $\det(A - \lambda I) = 0$ is exactly the characteristic equation of the ODE. That is why everything from ED I reappears here.

A system of several higher-order equations is converted the same way: one new variable for each unknown and each of its derivatives below the highest.

---

## **2.2 Elimination method**

The idea is the same as in linear algebra: treat $D$ as an algebraic symbol and eliminate unknowns until a single ODE in one unknown remains.

### **Algorithm**

1. Write the system with operators: e.g. $x' = ax + by$ becomes $(D - a)x - by = 0$.
2. "Multiply" each equation by the operator needed so that one unknown cancels when adding/subtracting. (Operators with constant coefficients commute.)
3. Solve the resulting higher-order ODE for the surviving unknown.
4. Obtain the other unknown **by substitution into an original equation** (preferably one that gives it without integrating). This avoids extra constants.
5. Apply initial conditions.

> **Number of constants.** The general solution must contain as many arbitrary constants as the degree in $D$ of the determinant of the operator system. For two first-order equations that is 2. If you solve separately for $x$ and $y$ you get 4 constants and must substitute back to relate them. Step 4 does that automatically.

### **Example 2.4**

Solve $x' = 4y,\; y' = x$.

Operator form: $Dx - 4y = 0,\; -x + Dy = 0$. Apply $D$ to the first equation and use the second ($Dy = x$):

$$
D^2x - 4Dy = 0 \Rightarrow x'' - 4x = 0 \Rightarrow x = c_1e^{2t} + c_2e^{-2t}.
$$

From the first equation, $y = \tfrac{1}{4}x'$:

$$
y = \tfrac{1}{2}c_1e^{2t} - \tfrac{1}{2}c_2e^{-2t}.
$$

---

## **2.3 General theory of linear systems**

### **Matrix form**

$$
\mathbf{X}' = A(t)\mathbf{X} + \mathbf{F}(t),\qquad
\mathbf{X} = \begin{pmatrix} x_1(t) \\ \vdots \\ x_n(t) \end{pmatrix}.
$$

Homogeneous if $\mathbf{F} \equiv \mathbf{0}$. An IVP adds $\mathbf{X}(t_0) = \mathbf{X}_0$.

### **Theorem 2.5 (Existence and uniqueness)**

If the entries of $A(t)$ and $\mathbf{F}(t)$ are continuous on an interval $I$ containing $t_0$, the IVP has a unique solution on all of $I$.

### **Theorem 2.6 (Superposition principle)**

If $\mathbf{X}_1, \dots, \mathbf{X}_k$ are solutions of the homogeneous system $\mathbf{X}' = A\mathbf{X}$, then so is

$$
\mathbf{X} = c_1\mathbf{X}_1 + \cdots + c_k\mathbf{X}_k.
$$

**Proof.** $\mathbf{X}' = \sum c_i\mathbf{X}_i' = \sum c_iA\mathbf{X}_i = A\sum c_i\mathbf{X}_i = A\mathbf{X}$. ∎

### **Definition 2.7 (Linear dependence / independence)**

Solution vectors $\mathbf{X}_1, \dots, \mathbf{X}_n$ are **linearly dependent** on $I$ if there are constants, not all zero, with $c_1\mathbf{X}_1 + \cdots + c_n\mathbf{X}_n = \mathbf{0}$ for every $t \in I$. Otherwise they are **linearly independent**.

### **Definition 2.8 (Wronskian)**

$$
W(\mathbf{X}_1, \dots, \mathbf{X}_n) = \det\begin{pmatrix} \mathbf{X}_1 & \mathbf{X}_2 & \cdots & \mathbf{X}_n \end{pmatrix}
$$

(the solution vectors are the **columns**; no derivatives are taken, unlike the scalar Wronskian).

### **Theorem 2.9 (Independence criterion)**

Let $\mathbf{X}_1, \dots, \mathbf{X}_n$ be solutions of $\mathbf{X}' = A\mathbf{X}$ on $I$. They are linearly independent **iff** $W \neq 0$ for every $t \in I$. Moreover, for solutions of the same system, $W$ is either never zero or identically zero on $I$, so checking one point (e.g. $t = 0$) is enough.

### **Definition 2.10 (Fundamental set, general solution, fundamental matrix)**

- A **fundamental set** is any set of $n$ linearly independent solutions of the $n \times n$ homogeneous system.
- The **general solution** of the homogeneous system is $\mathbf{X}_c = c_1\mathbf{X}_1 + \cdots + c_n\mathbf{X}_n$.
- The **fundamental matrix** is $\Phi(t) = (\mathbf{X}_1 \;\cdots\; \mathbf{X}_n)$, so that $\mathbf{X}_c = \Phi(t)\mathbf{C}$, $\Phi' = A\Phi$ and $\det\Phi = W \ne 0$.

### **Theorem 2.11 (Nonhomogeneous systems)**

If $\mathbf{X}_p$ is any particular solution of $\mathbf{X}' = A\mathbf{X} + \mathbf{F}$, its general solution is

$$
\mathbf{X} = \mathbf{X}_c + \mathbf{X}_p.
$$

### **Example 2.12**

For $\mathbf{X}' = \begin{pmatrix} 1 & 3 \\ 5 & 3 \end{pmatrix}\mathbf{X}$, check that $\mathbf{X}_1 = \begin{pmatrix} 1 \\ -1 \end{pmatrix}e^{-2t}$ and $\mathbf{X}_2 = \begin{pmatrix} 3 \\ 5 \end{pmatrix}e^{6t}$ form a fundamental set.

*Solutions:* $\mathbf{X}_1' = \begin{pmatrix} -2 \\ 2 \end{pmatrix}e^{-2t}$ and $A\mathbf{X}_1 = \begin{pmatrix} 1 - 3 \\ 5 - 3 \end{pmatrix}e^{-2t}$ ✓. Likewise $\mathbf{X}_2' = \begin{pmatrix} 18 \\ 30 \end{pmatrix}e^{6t} = A\mathbf{X}_2$ ✓.

*Independent:*

$$
W = \begin{vmatrix} e^{-2t} & 3e^{6t} \\ -e^{-2t} & 5e^{6t} \end{vmatrix} = 5e^{4t} + 3e^{4t} = 8e^{4t} \neq 0.
$$

General solution: $\mathbf{X} = c_1\begin{pmatrix} 1 \\ -1 \end{pmatrix}e^{-2t} + c_2\begin{pmatrix} 3 \\ 5 \end{pmatrix}e^{6t}$.

---

## **2.4 Homogeneous systems with constant coefficients**

Try $\mathbf{X} = \mathbf{K}e^{\lambda t}$ in $\mathbf{X}' = A\mathbf{X}$:

$$
\lambda\mathbf{K}e^{\lambda t} = A\mathbf{K}e^{\lambda t} \iff (A - \lambda I)\mathbf{K} = \mathbf{0}.
$$

So $\lambda$ must be an **eigenvalue** (valor característico) of $A$ and $\mathbf{K}$ an associated **eigenvector** (vector característico). Eigenvalues are the roots of

$$
\det(A - \lambda I) = 0.
$$

For a $2 \times 2$ matrix this is $\lambda^2 - (\operatorname{tr}A)\lambda + \det A = 0$.

### **Case I — Distinct real eigenvalues**

If $\lambda_1, \dots, \lambda_n$ are real and distinct with eigenvectors $\mathbf{K}_1, \dots, \mathbf{K}_n$:

$$
\mathbf{X} = c_1\mathbf{K}_1e^{\lambda_1t} + \cdots + c_n\mathbf{K}_ne^{\lambda_nt}.
$$

**Example 2.13.** $\mathbf{X}' = \begin{pmatrix} 1 & 3 \\ 5 & 3 \end{pmatrix}\mathbf{X}$.

$\lambda^2 - 4\lambda - 12 = (\lambda - 6)(\lambda + 2) = 0$.

- $\lambda = -2$: $(A + 2I)\mathbf{K} = \begin{pmatrix} 3 & 3 \\ 5 & 5 \end{pmatrix}\mathbf{K} = \mathbf{0} \Rightarrow k_1 = -k_2 \Rightarrow \mathbf{K}_1 = \begin{pmatrix} 1 \\ -1 \end{pmatrix}$.
- $\lambda = 6$: $(A - 6I)\mathbf{K} = \begin{pmatrix} -5 & 3 \\ 5 & -3 \end{pmatrix}\mathbf{K} = \mathbf{0} \Rightarrow 5k_1 = 3k_2 \Rightarrow \mathbf{K}_2 = \begin{pmatrix} 3 \\ 5 \end{pmatrix}$.

This reproduces Example 2.12.

### **Case II — Repeated real eigenvalues**

Let $\lambda$ have algebraic multiplicity $m$.

**(a) Enough eigenvectors** (geometric multiplicity $= m$): use them directly, $\mathbf{K}_1e^{\lambda t}, \dots, \mathbf{K}_me^{\lambda t}$. This always happens for symmetric matrices.

**(b) Defective eigenvalue** (multiplicity 2, only one eigenvector $\mathbf{K}$): the second solution is

$$
\mathbf{X}_2 = \mathbf{K}te^{\lambda t} + \mathbf{P}e^{\lambda t},\qquad\text{where}\quad (A - \lambda I)\mathbf{P} = \mathbf{K}.
$$

$\mathbf{P}$ is a **generalized eigenvector**. Any solution of that singular system works; the choice only changes $\mathbf{X}_2$ by a multiple of $\mathbf{X}_1$.

*Why:* substitute $\mathbf{X}_2$ in $\mathbf{X}' = A\mathbf{X}$. The $te^{\lambda t}$ terms give $(A - \lambda I)\mathbf{K} = \mathbf{0}$ and the $e^{\lambda t}$ terms give $(A - \lambda I)\mathbf{P} = \mathbf{K}$.

For multiplicity 3 with one eigenvector there is a third solution $\mathbf{X}_3 = \mathbf{K}\frac{t^2}{2}e^{\lambda t} + \mathbf{P}te^{\lambda t} + \mathbf{Q}e^{\lambda t}$ with $(A - \lambda I)\mathbf{Q} = \mathbf{P}$.

**Example 2.14.** $\mathbf{X}' = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}\mathbf{X}$.

$\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2 = 0$, so $\lambda = 2$ (double).

$(A - 2I)\mathbf{K} = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix}\mathbf{K} = \mathbf{0} \Rightarrow \mathbf{K} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$ (only one direction).

$(A - 2I)\mathbf{P} = \mathbf{K}$: $-p_1 + p_2 = 1$; take $p_1 = 0$, $\mathbf{P} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$.

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ 1 \end{pmatrix}e^{2t} + c_2\left[\begin{pmatrix} 1 \\ 1 \end{pmatrix}te^{2t} + \begin{pmatrix} 0 \\ 1 \end{pmatrix}e^{2t}\right].
$$

### **Case III — Complex eigenvalues**

For real $A$, complex eigenvalues come in conjugate pairs $\lambda = \alpha \pm i\beta$, and the eigenvectors are conjugate too. Compute the eigenvector for $\lambda = \alpha + i\beta$ and split it:

$$
\mathbf{K} = \mathbf{B}_1 + i\mathbf{B}_2,\qquad \mathbf{B}_1 = \operatorname{Re}\mathbf{K},\quad \mathbf{B}_2 = \operatorname{Im}\mathbf{K}.
$$

Two real independent solutions are the real and imaginary parts of $\mathbf{K}e^{\lambda t}$:

$$
\begin{aligned}
\mathbf{X}_1 &= e^{\alpha t}\left(\mathbf{B}_1\cos\beta t - \mathbf{B}_2\sin\beta t\right) \\
\mathbf{X}_2 &= e^{\alpha t}\left(\mathbf{B}_2\cos\beta t + \mathbf{B}_1\sin\beta t\right)
\end{aligned}
$$

**Example 2.15.** $\mathbf{X}' = \begin{pmatrix} 2 & 8 \\ -1 & -2 \end{pmatrix}\mathbf{X}$.

$\lambda^2 + 4 = 0 \Rightarrow \lambda = \pm 2i$ ($\alpha = 0$, $\beta = 2$).

For $\lambda = 2i$, the second row of $(A - 2iI)\mathbf{K} = \mathbf{0}$ gives $-k_1 - (2 + 2i)k_2 = 0$. Take $k_2 = -1$: $\mathbf{K} = \begin{pmatrix} 2 + 2i \\ -1 \end{pmatrix}$, so $\mathbf{B}_1 = \begin{pmatrix} 2 \\ -1 \end{pmatrix}$, $\mathbf{B}_2 = \begin{pmatrix} 2 \\ 0 \end{pmatrix}$.

$$
\mathbf{X} = c_1\begin{pmatrix} 2\cos 2t - 2\sin 2t \\ -\cos 2t \end{pmatrix} + c_2\begin{pmatrix} 2\cos 2t + 2\sin 2t \\ -\sin 2t \end{pmatrix}.
$$

The origin is a **center** (purely imaginary eigenvalues).

### **Summary**

| Eigenvalues | Solutions contributed |
|---|---|
| Real, simple $\lambda$, eigenvector $\mathbf{K}$ | $\mathbf{K}e^{\lambda t}$ |
| Real, double, two eigenvectors | $\mathbf{K}_1e^{\lambda t},\; \mathbf{K}_2e^{\lambda t}$ |
| Real, double, one eigenvector | $\mathbf{K}e^{\lambda t},\; (\mathbf{K}t + \mathbf{P})e^{\lambda t}$ with $(A - \lambda I)\mathbf{P} = \mathbf{K}$ |
| $\alpha \pm i\beta$, $\mathbf{K} = \mathbf{B}_1 + i\mathbf{B}_2$ | $e^{\alpha t}(\mathbf{B}_1\cos\beta t - \mathbf{B}_2\sin\beta t),\; e^{\alpha t}(\mathbf{B}_2\cos\beta t + \mathbf{B}_1\sin\beta t)$ |

The phase-portrait classification (node, saddle, spiral, center) is in the ED I Recap.

---

## **2.5 Eigenvalues and eigenvectors with a CAS**

For $3 \times 3$ systems and beyond, finding roots of the characteristic polynomial by hand is slow. A CAS does the linear algebra; **you** still assemble the solution using the cases of 2.4.

### **SymPy (exact arithmetic)**

```python
from sympy import Matrix, symbols, exp

A = Matrix([[1, 3],
            [5, 3]])

lam = symbols('lambda')
print(A.charpoly(lam).as_expr())   # lambda**2 - 4*lambda - 12
print(A.eigenvals())               # {6: 1, -2: 1}  -> {eigenvalue: algebraic multiplicity}

for val, mult, vecs in A.eigenvects():
    print(val, mult, [v.T for v in vecs])
# -2  1  [Matrix([[-1, 1]])]
#  6  1  [Matrix([[3/5, 1]])]
```

How to read `eigenvects()`:

- Each item is `(eigenvalue, algebraic multiplicity, [basis of eigenvectors])`.
- If the list of eigenvectors is **shorter** than the multiplicity, the eigenvalue is defective and you need generalized eigenvectors. Solve $(A - \lambda I)\mathbf{P} = \mathbf{K}$ with `(A - val*eye(n)).gauss_jordan_solve(K)`.
- Eigenvectors are defined up to a scalar: $(3/5, 1)$ and $(3, 5)$ are the same direction. Rescale to clear fractions.
- Complex eigenvalues appear in conjugate pairs; take one and split real/imaginary parts with `re()` and `im()`.

Useful extras:

```python
t = symbols('t')
(A*t).exp()          # matrix exponential e^{At}: a fundamental matrix with Phi(0) = I
P, J = A.jordan_form()  # J shows Jordan blocks (defective eigenvalues)
```

### **NumPy (numerical)**

```python
import numpy as np
vals, vecs = np.linalg.eig(np.array([[1, 3], [5, 3]]))
# vals -> [-2., 6.] ; the COLUMNS of vecs are unit eigenvectors
```

NumPy normalizes eigenvectors to length 1 (so you see $0.7071$ instead of $1$) and uses floating point: fine for applications, awkward for exam-style exact answers.

### **Other tools**

| Tool | Command |
|---|---|
| Wolfram Alpha / Mathematica | `Eigensystem[{{1,3},{5,3}}]` |
| MATLAB / Octave | `[V, D] = eig([1 3; 5 3])` |
| GeoGebra CAS | `Eigenvalues({{1,3},{5,3}})`, `Eigenvectors(...)` |

---

## **2.6 Nonhomogeneous systems**

$$
\mathbf{X}' = A\mathbf{X} + \mathbf{F}(t),\qquad \mathbf{X} = \mathbf{X}_c + \mathbf{X}_p.
$$

### **2.6.1 Undetermined coefficients**

Works when $A$ is constant and the entries of $\mathbf{F}$ are polynomials, exponentials, sines/cosines, or sums/products of these. The guess is the same as in the scalar case, but with **vector** coefficients.

| $\mathbf{F}(t)$ | Guess for $\mathbf{X}_p$ |
|---|---|
| constant vector | $\mathbf{a}$ |
| polynomial of degree $m$ (in any entry) | $\mathbf{a}_mt^m + \cdots + \mathbf{a}_1t + \mathbf{a}_0$ |
| $\mathbf{v}e^{rt}$ | $\mathbf{a}e^{rt}$ |
| $\mathbf{v}\cos\omega t$ or $\mathbf{v}\sin\omega t$ | $\mathbf{a}\cos\omega t + \mathbf{b}\sin\omega t$ |

**Algorithm**

1. Solve the homogeneous system for $\mathbf{X}_c$.
2. Choose the form of $\mathbf{X}_p$ from the table. Use the full form in **both** components even if one entry of $\mathbf{F}$ is zero.
3. Substitute in $\mathbf{X}_p' = A\mathbf{X}_p + \mathbf{F}$ and match coefficients of like functions (one linear system per function).
4. $\mathbf{X} = \mathbf{X}_c + \mathbf{X}_p$.

> **Warning (resonance).** If $\mathbf{F}$ contains $e^{rt}$ and $r$ is an eigenvalue of $A$, the guess is **not** simply $\mathbf{a}te^{rt}$ as in the scalar case; it is $\mathbf{X}_p = \mathbf{a}te^{rt} + \mathbf{b}e^{rt}$. The same applies to a constant $\mathbf{F}$ when $\lambda = 0$ is an eigenvalue (guess $\mathbf{a}t + \mathbf{b}$). In those cases variation of parameters is usually cleaner.

**Example 2.16.** $\mathbf{X}' = \begin{pmatrix} 1 & 1 \\ 4 & 1 \end{pmatrix}\mathbf{X} + \begin{pmatrix} 2 \\ -4 \end{pmatrix}$.

*Homogeneous:* $\lambda^2 - 2\lambda - 3 = 0 \Rightarrow \lambda = 3, -1$ with $\mathbf{K}_1 = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$, $\mathbf{K}_2 = \begin{pmatrix} 1 \\ -2 \end{pmatrix}$.

*Particular:* $\mathbf{X}_p = \begin{pmatrix} a \\ b \end{pmatrix}$, so $\mathbf{X}_p' = \mathbf{0}$:

$$
\begin{aligned}
0 &= a + b + 2 \\
0 &= 4a + b - 4
\end{aligned}
\Rightarrow a = 2,\; b = -4.
$$

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ 2 \end{pmatrix}e^{3t} + c_2\begin{pmatrix} 1 \\ -2 \end{pmatrix}e^{-t} + \begin{pmatrix} 2 \\ -4 \end{pmatrix}.
$$

### **2.6.2 Variation of parameters**

Works for any continuous $\mathbf{F}$ (and even variable $A(t)$, if a fundamental matrix is known).

Look for $\mathbf{X}_p = \Phi(t)\mathbf{U}(t)$. Then

$$
\mathbf{X}_p' = \Phi'\mathbf{U} + \Phi\mathbf{U}' = A\Phi\mathbf{U} + \Phi\mathbf{U}',
$$

and comparing with $A\mathbf{X}_p + \mathbf{F} = A\Phi\mathbf{U} + \mathbf{F}$ gives $\Phi\mathbf{U}' = \mathbf{F}$.

### **Theorem 2.17 (Variation of parameters)**

$$
\mathbf{X}_p = \Phi(t)\int\Phi^{-1}(t)\mathbf{F}(t)\,dt,\qquad
\mathbf{X} = \Phi(t)\mathbf{C} + \Phi(t)\int\Phi^{-1}(t)\mathbf{F}(t)\,dt.
$$

For an IVP $\mathbf{X}(t_0) = \mathbf{X}_0$:

$$
\mathbf{X} = \Phi(t)\Phi^{-1}(t_0)\mathbf{X}_0 + \Phi(t)\int_{t_0}^{t}\Phi^{-1}(s)\mathbf{F}(s)\,ds.
$$

**Algorithm**

1. Solve the homogeneous system and build $\Phi(t)$ (solutions as columns).
2. Compute $\Phi^{-1}$. For $2 \times 2$: $\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \dfrac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$.
3. Compute $\Phi^{-1}\mathbf{F}$ and integrate entry by entry (no constants).
4. Multiply by $\Phi$ to get $\mathbf{X}_p$.

**Example 2.18.** $\mathbf{X}' = \begin{pmatrix} 2 & -1 \\ 3 & -2 \end{pmatrix}\mathbf{X} + \begin{pmatrix} 0 \\ 4t \end{pmatrix}$.

*Homogeneous:* $\lambda^2 - 1 = 0$. For $\lambda = 1$: $\mathbf{K} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$; for $\lambda = -1$: $\mathbf{K} = \begin{pmatrix} 1 \\ 3 \end{pmatrix}$.

$$
\Phi = \begin{pmatrix} e^{t} & e^{-t} \\ e^{t} & 3e^{-t} \end{pmatrix},\quad \det\Phi = 2,\quad
\Phi^{-1} = \frac{1}{2}\begin{pmatrix} 3e^{-t} & -e^{-t} \\ -e^{t} & e^{t} \end{pmatrix}.
$$

$$
\Phi^{-1}\mathbf{F} = \begin{pmatrix} -2te^{-t} \\ 2te^{t} \end{pmatrix}
\Rightarrow
\int\Phi^{-1}\mathbf{F}\,dt = \begin{pmatrix} 2(t + 1)e^{-t} \\ 2(t - 1)e^{t} \end{pmatrix}.
$$

$$
\mathbf{X}_p = \Phi\begin{pmatrix} 2(t + 1)e^{-t} \\ 2(t - 1)e^{t} \end{pmatrix}
= \begin{pmatrix} 2(t + 1) + 2(t - 1) \\ 2(t + 1) + 6(t - 1) \end{pmatrix}
= \begin{pmatrix} 4t \\ 8t - 4 \end{pmatrix}.
$$

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ 1 \end{pmatrix}e^{t} + c_2\begin{pmatrix} 1 \\ 3 \end{pmatrix}e^{-t} + \begin{pmatrix} 4t \\ 8t - 4 \end{pmatrix}.
$$

---

## **2.7 Solving linear systems with the Laplace transform**

Transforming turns a system of ODEs with initial conditions into a system of **algebraic** equations for $X(s) = \mathcal{L}\{x\}$, $Y(s) = \mathcal{L}\{y\}$.

### **Algorithm**

1. Apply $\mathcal{L}$ to every equation, using $\mathcal{L}\{x'\} = sX - x(0)$ and $\mathcal{L}\{x''\} = s^2X - sx(0) - x'(0)$.
2. Solve the linear algebraic system for $X(s)$, $Y(s)$ (substitution or Cramer's rule).
3. Partial fractions.
4. Invert each transform.

In matrix form, for $\mathbf{X}' = A\mathbf{X} + \mathbf{F}$, $\mathbf{X}(0) = \mathbf{X}_0$:

$$
(sI - A)\,\mathbf{X}(s) = \mathbf{X}_0 + \mathbf{F}(s)
\quad\Rightarrow\quad
\mathbf{X}(s) = (sI - A)^{-1}\left[\mathbf{X}_0 + \mathbf{F}(s)\right].
$$

Notice $\det(sI - A)$ is the characteristic polynomial: the eigenvalues show up as the poles of $X(s)$.

**Advantages:** initial conditions are built in, no eigenvectors needed, and discontinuous or impulsive forcing ($u(t - a)$, $\delta(t - a)$) is handled naturally. It also works directly on second-order systems without converting them.

### **Example 2.19**

Solve $x' = x + 2y,\; y' = 2x + y,\; x(0) = 1,\; y(0) = 0$.

$$
\begin{aligned}
sX - 1 &= X + 2Y \\
sY &= 2X + Y
\end{aligned}
\quad\Rightarrow\quad
\begin{aligned}
(s - 1)X - 2Y &= 1 \\
-2X + (s - 1)Y &= 0
\end{aligned}
$$

From the second, $X = \tfrac{1}{2}(s - 1)Y$. Substituting: $\left[\tfrac{1}{2}(s - 1)^2 - 2\right]Y = 1$, so

$$
Y = \frac{2}{(s - 1)^2 - 4},\qquad X = \frac{s - 1}{(s - 1)^2 - 4}.
$$

By the first shifting theorem with $\mathcal{L}\{\cosh 2t\} = \frac{s}{s^2 - 4}$ and $\mathcal{L}\{\sinh 2t\} = \frac{2}{s^2 - 4}$:

$$
x = e^{t}\cosh 2t = \tfrac{1}{2}\left(e^{3t} + e^{-t}\right),\qquad
y = e^{t}\sinh 2t = \tfrac{1}{2}\left(e^{3t} - e^{-t}\right).
$$

(Partial fractions on $(s - 3)(s + 1)$ gives the same result.)

---

## **2.8 Applications of linear systems**

### **2.8.1 Mixing problems (interconnected tanks)**

For each tank, with $x_i(t)$ = amount of solute:

$$
x_i' = (\text{rate in}) - (\text{rate out}),\qquad \text{rate} = (\text{flow}) \times (\text{concentration}) = r\cdot\frac{x}{V}.
$$

Check first that each tank's volume is constant (flow in = flow out); otherwise $V = V(t)$ and the coefficients are variable.

**Example 2.20.** Tanks A and B hold 100 L each. Liquid is pumped from A to B and from B to A at 10 L/min; nothing enters or leaves the pair. Initially A has 20 kg of salt and B has pure water.

$$
x_1' = -\frac{10}{100}x_1 + \frac{10}{100}x_2,\qquad x_2' = \frac{10}{100}x_1 - \frac{10}{100}x_2.
$$

$A = \frac{1}{10}\begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$ has $\lambda = 0$ with $\mathbf{K} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$ and $\lambda = -\frac{1}{5}$ with $\mathbf{K} = \begin{pmatrix} 1 \\ -1 \end{pmatrix}$:

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ 1 \end{pmatrix} + c_2\begin{pmatrix} 1 \\ -1 \end{pmatrix}e^{-t/5}.
$$

$\mathbf{X}(0) = \begin{pmatrix} 20 \\ 0 \end{pmatrix} \Rightarrow c_1 = c_2 = 10$:

$$
x_1 = 10 + 10e^{-t/5},\qquad x_2 = 10 - 10e^{-t/5}.
$$

The eigenvalue $0$ reflects conservation of salt ($x_1 + x_2 = 20$); as $t \to \infty$ both tanks tend to 10 kg.

### **2.8.2 Coupled spring–mass systems**

Two masses $m_1, m_2$ on a line, joined by springs $k_1$ (wall–$m_1$) and $k_2$ ($m_1$–$m_2$), with displacements $x_1, x_2$ from equilibrium. Newton's second law and Hooke's law:

$$
\begin{aligned}
m_1x_1'' &= -k_1x_1 + k_2(x_2 - x_1) \\
m_2x_2'' &= -k_2(x_2 - x_1)
\end{aligned}
$$

With a third spring $k_3$ joining $m_2$ to a second wall, add $-k_3x_2$ to the second equation.

This is $\mathbf{X}'' = A\mathbf{X}$. Trying $\mathbf{X} = \mathbf{K}\cos\omega t$ (or $\sin\omega t$) gives $A\mathbf{K} = -\omega^2\mathbf{K}$: the **natural frequencies** are $\omega = \sqrt{-\lambda}$ for the (negative) eigenvalues of $A$ and the eigenvectors are the **normal modes**. Alternatives: Laplace transform (2.7) or converting to a $4 \times 4$ first-order system (2.1).

### **2.8.3 Electrical networks**

Kirchhoff's laws give one equation per loop/node:

- Voltage drops: resistor $Ri$, inductor $L\dfrac{di}{dt}$, capacitor $\dfrac{q}{C}$ with $i = \dfrac{dq}{dt}$.
- Loop law: the sum of voltage drops around a loop equals the applied voltage $E(t)$.
- Node law: current in = current out ($i_1 = i_2 + i_3$).

Networks with several loops lead to first-order linear systems in the currents (or charges), typically nonhomogeneous with forcing $E(t)$, where the steady state is the particular solution and the transient is $\mathbf{X}_c$.

---

# **Part 3 — Introduction to Partial Differential Equations**

---

## **3.1 Classical problems modeled by PDEs**

A **partial differential equation** (PDE) involves an unknown function of two or more independent variables and its partial derivatives. Three equations model most of classical physics:

| Equation | Form (1 space dim. / plane) | Models |
|---|---|---|
| **Heat (diffusion)** | $u_t = k\,u_{xx}$ | temperature $u(x,t)$ in a rod; diffusion of a substance |
| **Wave** | $u_{tt} = c^2u_{xx}$ | displacement $u(x,t)$ of a vibrating string; sound; signals |
| **Laplace** | $u_{xx} + u_{yy} = 0$ | steady-state temperature; electrostatic/gravitational potential; ideal fluid flow |

**Where they come from (sketch).**

- *Heat:* conservation of energy in a thin slice of rod plus Fourier's law (heat flux $= -Ku_x$) gives $u_t = ku_{xx}$, with $k = K/(\gamma\rho) > 0$ the thermal diffusivity.
- *Wave:* Newton's second law on a small piece of a taut string (tension $T$, linear density $\rho$, small slopes) gives $u_{tt} = c^2u_{xx}$ with $c^2 = T/\rho$; $c$ is the propagation speed.
- *Laplace:* a temperature that no longer changes satisfies $u_t = 0$ in the 2-D heat equation $u_t = k(u_{xx} + u_{yy})$.

### **Boundary and initial conditions**

A PDE alone has infinitely many solutions; the physical problem adds:

- **Initial conditions (IC)** at $t = 0$: one for heat ($u(x,0) = f(x)$), two for wave ($u(x,0) = f(x)$ initial shape and $u_t(x,0) = g(x)$ initial velocity).
- **Boundary conditions (BC)** at the edges of the region:

| Type | Condition | Physical meaning |
|---|---|---|
| Dirichlet | $u = $ given | end held at fixed temperature / string end fixed |
| Neumann | $u_x = $ given | insulated end when $u_x = 0$ / free end of a string |
| Robin | $u_x + hu = $ given | heat lost to the surroundings (convection) |

PDE + BC + IC is called a **boundary value problem** (BVP).

**Typical BVPs**

Heat in a rod of length $L$, ends at $0°$:

$$
ku_{xx} = u_t,\quad 0 < x < L,\; t > 0;\qquad u(0,t) = u(L,t) = 0;\qquad u(x,0) = f(x).
$$

Vibrating string with fixed ends:

$$
c^2u_{xx} = u_{tt},\quad 0 < x < L,\; t > 0;\qquad u(0,t) = u(L,t) = 0;\qquad u(x,0) = f(x),\; u_t(x,0) = g(x).
$$

Steady temperature in a rectangular plate (Dirichlet problem):

$$
u_{xx} + u_{yy} = 0,\quad 0 < x < a,\; 0 < y < b;\qquad u \text{ prescribed on the four edges.}
$$

---

## **3.2 Classification of PDEs**

- **Order:** order of the highest partial derivative.
- **Linear:** $u$ and its derivatives appear to the first power, not multiplied together, with coefficients depending only on the independent variables.
- **Homogeneous** (linear case): every term contains $u$ or one of its derivatives.

| PDE | Order | Linear? | Homogeneous? |
|---|---|---|---|
| $u_t = ku_{xx}$ | 2 | yes | yes |
| $u_{xx} + u_{yy} = x^2$ (Poisson) | 2 | yes | no |
| $u_t + uu_x = 0$ (Burgers) | 1 | no | — |
| $u_{tt} = c^2u_{xx} - \sin u$ | 2 | no | — |

### **Definition 3.1 (Type of a linear second-order PDE)**

For

$$
Au_{xx} + Bu_{xy} + Cu_{yy} + Du_x + Eu_y + Fu = G
$$

with real coefficients, the type is decided by the **discriminant** $B^2 - 4AC$:

| $B^2 - 4AC$ | Type | Prototype |
|---|---|---|
| $> 0$ | **Hyperbolic** | wave equation $u_{tt} - c^2u_{xx} = 0$ |
| $= 0$ | **Parabolic** | heat equation $ku_{xx} - u_t = 0$ |
| $< 0$ | **Elliptic** | Laplace equation $u_{xx} + u_{yy} = 0$ |

(Same rule as the conic $Ax^2 + Bxy + Cy^2 = 1$.) Only the second-order terms matter. Watch out: $B$ is the **whole** coefficient of $u_{xy}$. If the coefficients are functions, the type may change from region to region.

**Check with the prototypes** (writing $y = t$):

- Wave: $A = c^2$, $B = 0$, $C = -1 \Rightarrow B^2 - 4AC = 4c^2 > 0$.
- Heat: $A = k$, $B = C = 0 \Rightarrow 0$.
- Laplace: $A = C = 1$, $B = 0 \Rightarrow -4 < 0$.

---

## **3.3 Concept of solution. Integral surfaces**

### **Definition 3.2 (Solution)**

A **solution** of a PDE in a region $R$ is a function $u$ with all the partial derivatives appearing in the equation, that satisfies the equation at every point of $R$.

### **Definition 3.3 (Integral surface)**

If $u = u(x,y)$ is a solution of a PDE in two independent variables, its graph $z = u(x,y)$ is a surface in $xyz$-space called an **integral surface** of the PDE (the analogue of the integral curves of an ODE).

### **General vs. particular solutions**

- The general solution of an ODE of order $n$ contains $n$ arbitrary **constants**.
- The general solution of a PDE of order $n$ typically contains $n$ arbitrary **functions**.

So a PDE has a huge family of integral surfaces; BCs/ICs select one.

**Example 3.4.** $u_x = 0$ for $u(x,y)$: $u$ does not depend on $x$, hence $u = f(y)$ with $f$ **arbitrary**. Integral surfaces: all cylinders $z = f(y)$ with generators parallel to the $x$-axis.

**Example 3.5.** Show that $u = f(x - ct) + g(x + ct)$ solves $u_{tt} = c^2u_{xx}$ for any twice-differentiable $f, g$ (d'Alembert's solution).

By the chain rule, $u_{xx} = f'' + g''$ and $u_{tt} = c^2f'' + c^2g''$. ✓ Physically: a wave moving right plus a wave moving left, both with speed $c$.

**Example 3.6.** $u = e^{-kt}\sin x$ solves $u_t = ku_{xx}$: $u_t = -ke^{-kt}\sin x$ and $ku_{xx} = -ke^{-kt}\sin x$. ✓

---

## **3.4 Easily integrable equations**

Some PDEs can be solved by direct integration or by treating them as ODEs in one variable. **Key rule:** when integrating with respect to one variable, the "constant" of integration is an arbitrary function of the **other** variables.

| Equation | How | Solution |
|---|---|---|
| $u_x = h(x,y)$ | integrate in $x$ | $u = \int h\,dx + f(y)$ |
| $u_{xx} = 0$ | integrate twice in $x$ | $u = xf(y) + g(y)$ |
| $u_{xy} = 0$ | integrate in $y$, then $x$ | $u = F(x) + G(y)$ |
| $u_{xy} = h(x,y)$ | integrate in $y$, then $x$ | $u = \iint h\,dy\,dx + F(x) + G(y)$ |
| only $x$-derivatives appear | ODE in $x$, with $y$ as a parameter | constants become functions of $y$ |
| only $u_{xy}$ and $u_x$ appear | substitute $v = u_x$ | first-order ODE in $y$ for $v$ |

**Example 3.7.** $u_{xy} = 6xy^2$.

Integrate in $y$: $u_x = 2xy^3 + f(x)$. Integrate in $x$:

$$
u = x^2y^3 + F(x) + G(y),\qquad F = \textstyle\int f.
$$

Since $f$ is arbitrary, so is its antiderivative $F$.

**Example 3.8.** $u_{xx} + 4u = 0$ for $u(x,y)$.

For each fixed $y$ this is the ODE $u'' + 4u = 0$ in $x$:

$$
u = f(y)\cos 2x + g(y)\sin 2x.
$$

**Example 3.9.** $u_{xy} - 2u_x = 0$.

Let $v = u_x$: $v_y - 2v = 0 \Rightarrow v = f(x)e^{2y}$. Integrate in $x$: $u = F(x)e^{2y} + G(y)$.

---

## **3.5 Linear second-order equations**

General form in two variables:

$$
Au_{xx} + Bu_{xy} + Cu_{yy} + Du_x + Eu_y + Fu = G(x,y).
$$

### **Theorem 3.10 (Superposition principle)**

If $u_1, \dots, u_k$ are solutions of a **homogeneous linear** PDE, then $u = c_1u_1 + \cdots + c_ku_k$ is also a solution. Under suitable convergence, so is the infinite series

$$
u = \sum_{n=1}^{\infty}c_nu_n.
$$

This is the engine of separation of variables: find infinitely many simple solutions, add them, and choose the $c_n$ to fit the initial data. As in ODEs, the general solution of a nonhomogeneous linear PDE is $u = u_h + u_p$.

Homogeneous **boundary conditions** (like $u(0,t) = 0$) are also preserved by superposition; nonhomogeneous ones (like $u(0,t) = 100$) are not. That distinction matters in 3.6.

### **Constant coefficients, second-order terms only**

For $Au_{xx} + Bu_{xy} + Cu_{yy} = 0$ try $u = f(y + mx)$. Since $u_{xx} = m^2f''$, $u_{xy} = mf''$, $u_{yy} = f''$:

$$
Am^2 + Bm + C = 0.
$$

Its discriminant is exactly $B^2 - 4AC$:

| Type | Roots | General solution |
|---|---|---|
| Hyperbolic | $m_1 \neq m_2$ real | $u = f(y + m_1x) + g(y + m_2x)$ |
| Parabolic | $m$ double | $u = f(y + mx) + x\,g(y + mx)$ |
| Elliptic | $m = a \pm ib$ | $u = f(y + (a + ib)x) + g(y + (a - ib)x)$ (complex characteristics) |

The lines $y + mx = \text{const}$ are the **characteristics**. For the wave equation ($y = t$) they are $x \pm ct = \text{const}$, which recovers d'Alembert's solution.

---

## **3.6 Method of separation of variables**

### **The idea**

Look for **product solutions** $u(x,y) = X(x)Y(y)$. After substituting, if the PDE can be rearranged so each side depends on a single variable, both sides must equal the same constant (the **separation constant**), and the PDE splits into two ODEs.

**Example 3.11.** $u_x = 4u_y$.

$u = XY \Rightarrow X'Y = 4XY' \Rightarrow \dfrac{X'}{4X} = \dfrac{Y'}{Y} = \lambda$. Then $X = c_1e^{4\lambda x}$, $Y = c_2e^{\lambda y}$ and

$$
u = Ce^{\lambda(4x + y)}.
$$

### **Full algorithm for a BVP**

1. Substitute $u = X(x)T(t)$ and separate: $(\text{function of } x) = (\text{function of } t) = -\lambda$.
2. Translate the **homogeneous** BCs to conditions on $X$: e.g. $u(0,t) = 0 \Rightarrow X(0) = 0$.
3. Solve the **eigenvalue problem** for $X$ (three cases $\lambda < 0$, $= 0$, $> 0$; keep only nontrivial solutions) → eigenvalues $\lambda_n$, eigenfunctions $X_n$.
4. Solve the other ODE for each $\lambda_n$ → $T_n$.
5. Superpose: $u = \sum c_nX_n(x)T_n(t)$.
6. Impose the remaining (nonhomogeneous) condition: it becomes a **Fourier series** for the data, which gives the coefficients.

### **The basic eigenvalue problems**

$X'' + \lambda X = 0$ on $0 < x < L$:

| Boundary conditions | Eigenvalues | Eigenfunctions |
|---|---|---|
| $X(0) = 0,\; X(L) = 0$ | $\lambda_n = \left(\dfrac{n\pi}{L}\right)^2,\; n = 1, 2, \dots$ | $\sin\dfrac{n\pi x}{L}$ |
| $X'(0) = 0,\; X'(L) = 0$ | $\lambda_n = \left(\dfrac{n\pi}{L}\right)^2,\; n = 0, 1, 2, \dots$ | $\cos\dfrac{n\pi x}{L}$ (includes the constant $1$) |

*Derivation of the first row.*

- $\lambda = -\alpha^2 < 0$: $X = c_1\cosh\alpha x + c_2\sinh\alpha x$; $X(0) = 0 \Rightarrow c_1 = 0$; $X(L) = c_2\sinh\alpha L = 0 \Rightarrow c_2 = 0$. Trivial.
- $\lambda = 0$: $X = c_1 + c_2x$; both conditions give $c_1 = c_2 = 0$. Trivial.
- $\lambda = \alpha^2 > 0$: $X = c_1\cos\alpha x + c_2\sin\alpha x$; $X(0) = 0 \Rightarrow c_1 = 0$; $X(L) = c_2\sin\alpha L = 0$ with $c_2 \neq 0$ requires $\alpha L = n\pi$. ∎

### **Fourier coefficients**

On $0 < x < L$:

$$
f(x) = \sum_{n=1}^{\infty}b_n\sin\frac{n\pi x}{L},\qquad b_n = \frac{2}{L}\int_0^Lf(x)\sin\frac{n\pi x}{L}\,dx
$$

$$
f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty}a_n\cos\frac{n\pi x}{L},\qquad a_n = \frac{2}{L}\int_0^Lf(x)\cos\frac{n\pi x}{L}\,dx
$$

These follow from orthogonality: $\int_0^L\sin\frac{m\pi x}{L}\sin\frac{n\pi x}{L}\,dx = 0$ for $m \neq n$ and $= \frac{L}{2}$ for $m = n$.

> **Shortcut.** If $f$ is already a finite combination of the eigenfunctions (e.g. $f(x) = 3\sin\frac{2\pi x}{L}$), read the coefficients by inspection. No integrals needed.

Handy values: $\cos n\pi = (-1)^n$, $\sin n\pi = 0$, and $1 - (-1)^n = 0$ for even $n$, $2$ for odd $n$.

---

### **3.6.1 Parabolic: the heat equation**

$$
ku_{xx} = u_t,\quad 0 < x < L;\qquad u(0,t) = u(L,t) = 0;\qquad u(x,0) = f(x).
$$

**Separate.** $u = XT$: $kX''T = XT' \Rightarrow \dfrac{X''}{X} = \dfrac{T'}{kT} = -\lambda$:

$$
X'' + \lambda X = 0,\qquad T' + k\lambda T = 0.
$$

**Eigenvalue problem.** $X(0) = X(L) = 0 \Rightarrow \lambda_n = (n\pi/L)^2$, $X_n = \sin\frac{n\pi x}{L}$.

**Time factor.** $T_n = e^{-k(n\pi/L)^2t}$.

**Superpose and fit the IC.**

$$
u(x,t) = \sum_{n=1}^{\infty}b_n\,e^{-k(n\pi/L)^2t}\sin\frac{n\pi x}{L},\qquad b_n = \frac{2}{L}\int_0^Lf(x)\sin\frac{n\pi x}{L}\,dx.
$$

**Example 3.12.** $u_t = u_{xx}$, $0 < x < \pi$, $u(0,t) = u(\pi,t) = 0$, $u(x,0) = x$.

Here $k = 1$, $L = \pi$:

$$
b_n = \frac{2}{\pi}\int_0^{\pi}x\sin nx\,dx = \frac{2}{\pi}\left[-\frac{x\cos nx}{n} + \frac{\sin nx}{n^2}\right]_0^{\pi} = \frac{2(-1)^{n+1}}{n}.
$$

$$
u(x,t) = 2\sum_{n=1}^{\infty}\frac{(-1)^{n+1}}{n}e^{-n^2t}\sin nx.
$$

**Insulated ends.** With $u_x(0,t) = u_x(L,t) = 0$ the eigenfunctions are cosines:

$$
u(x,t) = \frac{a_0}{2} + \sum_{n=1}^{\infty}a_n\,e^{-k(n\pi/L)^2t}\cos\frac{n\pi x}{L},
$$

and $u \to \frac{a_0}{2} = \frac{1}{L}\int_0^Lf$, the average initial temperature (no heat escapes).

**Nonhomogeneous BCs.** For $u(0,t) = u_0$, $u(L,t) = u_1$ (constants), write $u = \psi(x) + v(x,t)$ where $\psi$ is the **steady state**: $\psi'' = 0$, $\psi(0) = u_0$, $\psi(L) = u_1$, i.e. $\psi = u_0 + (u_1 - u_0)\frac{x}{L}$. Then $v$ solves the homogeneous problem with $v(x,0) = f(x) - \psi(x)$.

---

### **3.6.2 Hyperbolic: the wave equation**

$$
c^2u_{xx} = u_{tt},\quad 0 < x < L;\qquad u(0,t) = u(L,t) = 0;\qquad u(x,0) = f(x),\; u_t(x,0) = g(x).
$$

**Separate.** $\dfrac{X''}{X} = \dfrac{T''}{c^2T} = -\lambda$:

$$
X'' + \lambda X = 0,\qquad T'' + c^2\lambda T = 0.
$$

Same eigenvalue problem; now $T_n = A_n\cos\frac{n\pi ct}{L} + B_n\sin\frac{n\pi ct}{L}$.

$$
u(x,t) = \sum_{n=1}^{\infty}\left(A_n\cos\frac{n\pi ct}{L} + B_n\sin\frac{n\pi ct}{L}\right)\sin\frac{n\pi x}{L}
$$

$$
A_n = \frac{2}{L}\int_0^Lf(x)\sin\frac{n\pi x}{L}\,dx,\qquad
B_n = \frac{2}{n\pi c}\int_0^Lg(x)\sin\frac{n\pi x}{L}\,dx.
$$

($A_n$ from $u(x,0) = f$; for $B_n$ differentiate in $t$, set $t = 0$: $\sum B_n\frac{n\pi c}{L}\sin\frac{n\pi x}{L} = g$.)

**Example 3.13.** $u_{tt} = u_{xx}$, $0 < x < \pi$, fixed ends, $u(x,0) = 2\sin 3x$, $u_t(x,0) = 0$.

$c = 1$, $L = \pi$. By inspection $A_3 = 2$, all other coefficients vanish:

$$
u(x,t) = 2\cos 3t\,\sin 3x.
$$

---

### **3.6.3 Elliptic: Laplace's equation**

$$
u_{xx} + u_{yy} = 0,\quad 0 < x < a,\; 0 < y < b;\qquad u(0,y) = u(a,y) = 0;\quad u(x,0) = 0;\quad u(x,b) = f(x).
$$

**Separate.** $\dfrac{X''}{X} = -\dfrac{Y''}{Y} = -\lambda$:

$$
X'' + \lambda X = 0,\qquad Y'' - \lambda Y = 0.
$$

$X(0) = X(a) = 0 \Rightarrow \lambda_n = (n\pi/a)^2$, $X_n = \sin\frac{n\pi x}{a}$. Then $Y_n = c_1\cosh\frac{n\pi y}{a} + c_2\sinh\frac{n\pi y}{a}$, and $Y(0) = 0 \Rightarrow c_1 = 0$.

$$
u(x,y) = \sum_{n=1}^{\infty}A_n\sinh\frac{n\pi y}{a}\sin\frac{n\pi x}{a},\qquad
A_n = \frac{2}{a\sinh\frac{n\pi b}{a}}\int_0^af(x)\sin\frac{n\pi x}{a}\,dx.
$$

**Notes**

- The variable with **two homogeneous BCs** gets the eigenvalue problem (sines/cosines); the other gets hyperbolic functions or exponentials.
- If more than one edge is nonhomogeneous, split into sub-problems with one nonhomogeneous edge each and add (superposition).
- On a semi-infinite strip ($y > 0$) with $u$ bounded, use $Y_n = e^{-n\pi y/a}$ instead of $\sinh$.

---

## **3.7 Boundary value problems with the Laplace transform**

Apply $\mathcal{L}$ **in $t$**, treating $x$ as a parameter: $U(x,s) = \mathcal{L}\{u(x,t)\} = \int_0^{\infty}e^{-st}u(x,t)\,dt$.

### **Transform rules**

$$
\mathcal{L}\{u_t\} = sU(x,s) - u(x,0),\qquad
\mathcal{L}\{u_{tt}\} = s^2U(x,s) - s\,u(x,0) - u_t(x,0)
$$

$$
\mathcal{L}\{u_x\} = \frac{dU}{dx},\qquad \mathcal{L}\{u_{xx}\} = \frac{d^2U}{dx^2}.
$$

The PDE becomes an **ODE in $x$** for $U$, with the ICs already built in.

### **Algorithm**

1. Transform the PDE (use the ICs).
2. Transform the BCs: $u(0,t) = h(t) \Rightarrow U(0,s) = H(s)$.
3. Solve the ODE in $x$; the "constants" depend on $s$.
4. Use the transformed BCs. On unbounded domains require $U$ bounded as $x \to \infty$ (discard the growing exponential).
5. Invert in $s$ (tables, shifting theorems).

### **Extra table entries**

| $F(s)$ | $f(t)$ |
|---|---|
| $e^{-a\sqrt{s}}$ | $\dfrac{a}{2\sqrt{\pi t^3}}e^{-a^2/4t}$ |
| $\dfrac{e^{-a\sqrt{s}}}{s}$ | $\operatorname{erfc}\left(\dfrac{a}{2\sqrt{t}}\right)$ |
| $e^{-as}F(s)$ | $u(t - a)f(t - a)$ (second shifting theorem; here $u$ is the unit step) |

where $\operatorname{erfc}(z) = 1 - \operatorname{erf}(z) = \dfrac{2}{\sqrt{\pi}}\displaystyle\int_z^{\infty}e^{-w^2}\,dw$, with $\operatorname{erfc}(0) = 1$, $\operatorname{erfc}(\infty) = 0$. To avoid confusion with the unknown $u(x,t)$, the unit step is written $\mathcal{U}(t - a)$ below.

### **Example 3.14 (Finite string)**

$$
u_{xx} = u_{tt},\quad 0 < x < 1;\qquad u(0,t) = u(1,t) = 0;\qquad u(x,0) = 0,\; u_t(x,0) = \sin\pi x.
$$

Transform: $U'' = s^2U - s\cdot 0 - \sin\pi x$, i.e.

$$
U'' - s^2U = -\sin\pi x,\qquad U(0,s) = U(1,s) = 0.
$$

$U_c = c_1\cosh sx + c_2\sinh sx$. For $U_p = A\sin\pi x$: $(-\pi^2 - s^2)A = -1 \Rightarrow A = \dfrac{1}{s^2 + \pi^2}$.

BCs: $U(0,s) = c_1 = 0$; $U(1,s) = c_2\sinh s = 0 \Rightarrow c_2 = 0$. Hence

$$
U(x,s) = \frac{\sin\pi x}{s^2 + \pi^2}
\quad\Rightarrow\quad
u(x,t) = \frac{1}{\pi}\sin\pi x\,\sin\pi t.
$$

### **Example 3.15 (Semi-infinite rod)**

$$
u_{xx} = u_t,\quad x > 0,\; t > 0;\qquad u(0,t) = u_0;\qquad u(x,0) = 0;\qquad u \text{ bounded}.
$$

Transform: $U'' = sU - 0$, with $U(0,s) = \dfrac{u_0}{s}$.

$U = c_1e^{-\sqrt{s}x} + c_2e^{\sqrt{s}x}$; boundedness as $x \to \infty$ forces $c_2 = 0$; then $c_1 = u_0/s$:

$$
U(x,s) = u_0\frac{e^{-x\sqrt{s}}}{s}
\quad\Rightarrow\quad
u(x,t) = u_0\operatorname{erfc}\left(\frac{x}{2\sqrt{t}}\right).
$$

**When to use which method.** Separation of variables needs a bounded interval with homogeneous BCs and gives a series. The Laplace transform shines on semi-infinite domains and time-dependent boundary data, and gives closed forms (erfc, shifted functions).

---

## **3.8 Applications: vibrations, heat flow, potential**

### **Vibrations (wave equation)**

Each term of the series solution

$$
u_n(x,t) = \left(A_n\cos\frac{n\pi ct}{L} + B_n\sin\frac{n\pi ct}{L}\right)\sin\frac{n\pi x}{L}
$$

is a **standing wave** or **normal mode**: every point oscillates with the same angular frequency

$$
\omega_n = \frac{n\pi c}{L},\qquad f_n = \frac{\omega_n}{2\pi} = \frac{nc}{2L} = \frac{n}{2L}\sqrt{\frac{T}{\rho}}.
$$

- $f_1$ is the **fundamental frequency**; $f_n = nf_1$ are the harmonics (overtones).
- Mode $n$ has $n - 1$ interior **nodes** (points that never move), at $x = \frac{jL}{n}$.
- Higher tension → higher pitch; longer or heavier string → lower pitch.
- There is no damping in the model: the motion is periodic in time with period $2L/c$.

### **Heat flow (heat equation)**

- Each mode decays like $e^{-k(n\pi/L)^2t}$: high-$n$ (rapidly varying) components die out first, so for large $t$ the first term dominates. Solutions smooth out instantly.
- As $t \to \infty$, $u$ tends to the **steady state** $\psi(x)$ with $\psi'' = 0$: a straight line between the end temperatures (Dirichlet), or the average initial temperature (insulated ends).
- Time scale: the slowest mode has decayed by a factor $e$ at $t = \dfrac{L^2}{k\pi^2}$.

### **Potential (Laplace's equation)**

Solutions of $\nabla^2u = 0$ are called **harmonic functions**. They describe steady-state temperature, electrostatic potential in a charge-free region, gravitational potential in empty space, and the velocity potential of an ideal fluid.

- **Maximum principle:** a non-constant harmonic function attains its maximum and minimum on the **boundary** of the region, never inside (no interior hot spots).
- **Mean value property:** the value at the center of any disk equals the average over its circumference.
- There are no initial conditions: only boundary data (Dirichlet: $u$ given; Neumann: normal derivative given).

---

# **Quick reference**

### Systems

| Task | Tool |
|---|---|
| Order $n$ → system | $x_1 = y, \dots, x_n = y^{(n-1)}$; companion matrix |
| Small system, no matrices | elimination with $D$ |
| $\mathbf{X}' = A\mathbf{X}$ | eigenvalues/eigenvectors, three cases |
| Independence | $W = \det\Phi \neq 0$ |
| Polynomial/exponential/trig forcing | undetermined coefficients (vector coefficients) |
| Any forcing | $\mathbf{X}_p = \Phi\int\Phi^{-1}\mathbf{F}\,dt$ |
| IVP, steps, impulses | Laplace: $(sI - A)\mathbf{X}(s) = \mathbf{X}_0 + \mathbf{F}(s)$ |

### PDEs

| Problem | Solution |
|---|---|
| Heat, ends at 0 | $\sum b_ne^{-k(n\pi/L)^2t}\sin\frac{n\pi x}{L}$ |
| Heat, insulated ends | $\frac{a_0}{2} + \sum a_ne^{-k(n\pi/L)^2t}\cos\frac{n\pi x}{L}$ |
| Wave, fixed ends | $\sum\left(A_n\cos\frac{n\pi ct}{L} + B_n\sin\frac{n\pi ct}{L}\right)\sin\frac{n\pi x}{L}$ |
| Laplace, rectangle, top edge $f(x)$ | $\sum A_n\sinh\frac{n\pi y}{a}\sin\frac{n\pi x}{a}$ |
| Type | sign of $B^2 - 4AC$: $+$ hyperbolic, $0$ parabolic, $-$ elliptic |

---
