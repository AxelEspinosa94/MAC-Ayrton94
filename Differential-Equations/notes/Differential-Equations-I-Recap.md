
---

# **Differential Equations — Extended Theorem & Methods Compendium**  
*A complete reference for theory, classification, solution methods, and modeling.*

---

# **Table of Contents**

-  [Introduction](#introduction)
-  [Classification and Basic Concepts](#classification-and-basic-concepts)
-  [Existence and uniqueness Theorem](#existence-and-uniqueness-theorem-picardlindelöf)
-  [First-Order Differential Equations](#firstorder-differential-equations)
    -  [Separable](#separable-equations)
    -  [Exact Equations](#exact-differential-equations)
    -  [Linear](#linear-firstorder-equations)
    -  [Substitution Methods](#substitution-methods)
      -  [Homogeneous](#homogeneous-equations)
      -  [Bernoulli](#bernoulli-equation)
      -  [Riccati](#riccati-differential-equation)
      -  [Relationship between Bernoulli and Riccati](#-relationship-between-bernoulli-and-riccati)
      -  [Clairaut](#clairaut)
-  [Higher-Order Linear Differential Equations](#higherorder-linear-differential-equations)
    - [Homogeneous with Constant Coefficients](#homogeneus-with-constant-coefficients)
    - [Non-Homogeneous Linear ODEs](#nonhomogeneous-linear-odes)
        - [Undetermined Coefficients](#method-of-undetermined-coefficients)
        - [Annihilator Method](#method-of-the-annihilator)
        - [Variation of Parameters](#variation-of-parameters)
        - [Cauchy-Euler](#cauchyeuler-equation)
-  [Non-Linear Differential Equations](#nonlinear-differential-equations)
-  [Systems of Differential Equations](#systems-of-differential-equations)
    - [Linear Systems](#linear-systems)
    - [Non-Linear Systems](#nonlinear-systems)
-  [Series Solutions](#series-solutions)
    - [Power Series](#power-series)
    - [Frobenius Method](#frobenius-method)
-  [Modeling with Differential Equations](#modeling-with-differential-equations)
-  [Appendices](#appendices)

---

# **Introduction**

A **differential equation (DE)** is an equation involving an unknown function and one or more of its derivatives.

General form:

$$
F\left(x, y, y', y'', \dots, y^{(n)}\right)=0
$$

A **solution** is a function $y(x)$ that satisfies the equation on an interval.

---

# **Classification of Differential Equations**

## **By Order**
Order = highest derivative appearing.

## **By Linearity**
A DE is **linear** if it can be written as:

$$
a_n(x)y^{(n)} + \cdots + a_1(x)y' + a_0(x)y = g(x)
$$

Otherwise, it is **nonlinear**.

## **By Homogeneity**
A linear DE is **homogeneous** if:

$$
g(x)=0
$$

Otherwise, **nonhomogeneous**.

## **By Autonomy**
Autonomous if:

$$
y' = f(y)
$$

---

# **Existence and Uniqueness Theorem (Picard–Lindelöf)**

For the IVP (Initial Value Problem):

$$
y' = f(x,y), \quad y(x_0)=y_0
$$

If $f$ and $\frac{\partial f}{\partial y}$ are continuous near $(x_0,y_0)$, then a **unique** solution exists.

---

# **First‑Order Differential Equations**

---

## **Separable Equations**

### **Definition**
A DE is separable if it can be written as:

$$
\frac{dy}{dx} = g(x)h(y)
$$

### **Algorithm**
1. Rewrite:  
   $\frac{1}{h(y)}dy = g(x)dx$
2. Integrate both sides.
3. Solve for $y$ if possible.
4. Apply initial condition.

### **Example**

$$
y' = xy
$$

$$
\frac{1}{y}dy = xdx
$$

$$
\ln|y| = \frac{x^2}{2} + C
$$

$$
y = Ce^{x^2/2}
$$

---

## **Equilibrium Solutions**

### **Definition**

An equilibrium solution is a constant solution $y(x)=c$. Since a constant has a derivative equal to $0$, it must convert the right side of the DE $y'=f(x,y)$ to $0$

---

## **Exact Differential Equations**

### **Definition**

A DE of the form:

$$
M(x,y)dx + N(x,y)dy = 0
$$

is **exact** if:

$$
\frac{\partial M}{\partial y} = \frac{\partial N}{\partial x}
$$

### **Algorithm**

1. Check exactness.  
2. Integrate $M$ w.r.t. $x$.  
3. Differentiate result w.r.t. $y and match with $N$.
4. Solve for constant.

### **Example**

$$
(2xy + 3)dx + (x^2 + 4y)dy = 0
$$

Check exactness:

$$
M_y = 2x, \quad N_x = 2x
$$

Integrate:

$$
\int (2xy + 3)dx = x^2y + 3x + h(y)
$$

Differentiate w.r.t. $y$:

$$
x^2 + h'(y) = x^2 + 4y
$$

$$
h'(y)=4y \Rightarrow h(y)=2y^2
$$

Solution:

$$
x^2y + 3x + 2y^2 = C
$$

---

## **Linear First‑Order Equations**

### **General form:**

$$
y' + P(x)y = Q(x)
$$

### **Integrating Factor**

$$
\mu(x)=e^{\int P(x)dx}
$$

### **Algorithm**

1. Compute $\mu(x)$.
2. Multiply entire equation.  
3. Recognize derivative:  
   $(\mu y)' = \mu Q$
4. Integrate.  
5. Solve for $y$.

### **Example**

$$
y' + 2y = e^{-x}
$$

$$
\mu = e^{2x}
$$

$$
(e^{2x}y)' = e^{x}
$$

$$
e^{2x}y = e^{x} + C
$$

$$
y = e^{-x} + Ce^{-2x}
$$

---

## **Substitution Methods**

### **Homogeneous Equations**

A first‑order differential equation of the form  

$$
y' = F\left(\frac{y}{x}\right)
$$  

is called **homogeneous** because the right‑hand side depends only on the ratio $y/x$.  
Such equations can be solved using the substitution:

$$
y = v x, \qquad y' = v + x v'.
$$

---

#### **Algorithm**

**1. Verify homogeneity**

Check that the differential equation can be written as:

$$
y' = F\left(\frac{y}{x}\right).
$$

If the right‑hand side depends only on $y/x$, the equation is homogeneous.

---

**2. Apply the substitution**

Let:

$$
y = vx,
$$

where $v = v(x)$ is a function of $x$.  
Differentiate using the product rule:

$$
y' = v + x v'.
$$

Substitute both expressions into the original differential equation:

$$
v + x v' = F(v).
$$

---

**3. Isolate $v'$**

Rearrange the equation to solve for $v'$:

$$
x v' = F(v) - v,
$$

$$
v' = \frac{F(v) - v}{x}.
$$

This is now a **separable differential equation**.

---

**4. Separate variables and integrate**

Rewrite:

$$
\frac{dv}{F(v) - v} = \frac{dx}{x}.
$$

Integrate both sides:

$$
\int \frac{dv}{F(v) - v} = \int \frac{dx}{x}.
$$

The right-hand side integrates to $\ln|x| + C$.  
The left-hand side depends on the specific form of $F(v)$.

---

**5. Substitute back $v = y/x$**

After integrating, replace:

$$
v = \frac{y}{x}.
$$

This gives an implicit solution of the form:

$$
C = G(x, y),
$$

where $G$ comes from the integration result.

---

**6. (Optional) Solve explicitly for $y$**

If possible, isolate $y$ to obtain an explicit solution  

$$
y = y(x).
$$

If not, the implicit form $C = G(x,y)$ is the final solution.

---

**Summary**

The method transforms a homogeneous differential equation into a separable one using the substitution $y = vx$. After integrating and substituting back, the constant of integration yields the implicit solution.

---


### **Bernoulli Equation**

$$
y' + P(x)y = Q(x)y^n
$$

Substitute:

$$
v = y^{1-n}
$$

### **Algorithm**

**1. Identify the Bernoulli form**
Verify the equation matches:

$$
y' + P(x)y = Q(x)y^n.
$$

**2. Apply the substitution**
Let:

$$
v = y^{1-n}.
$$

Differentiate:

$$
v' = (1-n)y^{-n}y'.
$$

**3. Substitute into the original equation**
Replace $y$ and simplify to obtain a **linear ODE in $v$**:

$$
v' + (1-n)P(x)v = (1-n)Q(x).
$$

**4. Solve the linear ODE**
Use the integrating factor:

$$
\mu(x) = e^{\int (1-n)P(x)\,dx}.
$$

Solve for $v(x)$.

**5. Substitute back**
$$
y = v^{\frac{1}{1-n}}.
$$

This gives the explicit or implicit solution.

---

### **Riccati Differential Equation**

A Riccati equation has the form:

$$
y' = a(x)y^2 + b(x)y + c(x).
$$

It is nonlinear and **cannot be linearized directly**.  
However, if a *particular solution* $y_p(x)$ is known, the equation becomes solvable.

#### **Algorithm**

**1. Identify the Riccati form**
Check that the ODE matches:

$$
y' = a(x)y^2 + b(x)y + c(x).
$$

**2. Assume a known particular solution**
Let $y_p(x)$ satisfy the equation.

**3. Apply the substitution**
Let:

$$
y = y_p + \frac{1}{v}.
$$

Differentiate:

$$
y' = y_p' - \frac{v'}{v^2}.
$$

**4. Substitute into the Riccati equation**
After simplification, the nonlinear terms cancel and you obtain a **linear ODE in $v$**:

$$
v' + (2a(x)y_p(x) + b(x))v = -a(x).
$$

**5. Solve the linear ODE**
Use the integrating factor:

$$
\mu(x) = e^{\int (2a y_p + b)\,dx}.
$$

Solve for $v(x)$.

**6. Substitute back**
$$
y = y_p + \frac{1}{v}.
$$

This yields the general solution.

---

### **Relationship Between Bernoulli and Riccati**

| Feature | Bernoulli | Riccati |
|--------|-----------|---------|
| General form | $y' + P y = Q y^n$ | $y' = a y^2 + b y + c$ |
| Nonlinearity | Power $y^n$ | Quadratic $y^2$ |
| Substitution | $v = y^{1-n}$ | $y = y_p + 1/v$ |
| Requires particular solution? | ❌ No | ✅ Yes |
| Reduces to linear ODE? | Always | Only after knowing $y_p$ |
| Is Bernoulli a special case of Riccati? | **Yes**, when $a(x)=Q(x)$, $b(x)=P(x)$, $c(x)=0$, and $n=2$. | Riccati is the general case |

---

#### **Conclusion**

Yes, they are related — **Bernoulli is a special, simpler case of Riccati** — but the solution strategies differ enough that having **two separate Markdown sections** in your repo is absolutely worth it.

## **Clairaut**

$$
y = xy' + f(y')
$$

Solution:  
General: $y = Cx + f(C)$  
Singular: envelope. We have to derivate respect of C. The envelope is a curve that touches all the lines that belong to the line family which is the general solution of Clairaut

---

# **Higher‑Order Linear Differential Equations**

---

## **Homogeneus with Constant Coefficients**

$$
a_n y^{(n)} + \cdots + a_1 y' + a_0 y = 0
$$

Characteristic equation:

$$
ar^n + \cdots + a_0 = 0
$$

### **Cases**

- Real distinct roots  
- Repeated roots  
- Complex roots

A linear homogeneous differential equation of order $n$ with constant coefficients has the form:

$$
a_n y^{(n)} + a_{n-1} y^{(n-1)} + \cdots + a_1 y' + a_0 y = 0
$$

To solve it, we associate the **characteristic equation**:

$$
a_n r^n + a_{n-1} r^{n-1} + \cdots + a_1 r + a_0 = 0
$$

The structure of the solution depends entirely on the roots of this polynomial.

#### **Distinct Real Roots**

If the characteristic equation has distinct real roots:

$$
r_1, r_2, \dots, r_k
$$

then each root produces a solution of the form:

$$
y_i(x) = e^{r_i x}
$$

The general solution is:

$$
y(x) = C_1 e^{r_1 x} + C_2 e^{r_2 x} + \cdots + C_k e^{r_k x}
$$

---

#### **Repeated Real Roots**

If a real root $r$ has multiplicity $m$, then the linearly independent solutions are:

$$
e^{rx},\; x e^{rx},\; x^2 e^{rx},\; \dots,\; x^{m-1} e^{rx}
$$

Thus, repeated roots introduce polynomial factors.

---

#### **Complex Roots**

If the characteristic equation has a complex root:

$$
r = \alpha + i\beta,\quad \beta \neq 0
$$

its conjugate $\alpha - i\beta$ also appears.  
These produce the real solutions:

$$
y_1(x) = e^{\alpha x} \cos(\beta x), \qquad
y_2(x) = e^{\alpha x} \sin(\beta x)
$$

If the complex root has multiplicity \(m\), then each solution is multiplied by powers of \(x\):

$$
x^k e^{\alpha x} \cos(\beta x),\quad
x^k e^{\alpha x} \sin(\beta x),\quad k = 0,1,\dots,m-1
$$

---

#### **Summary of All Possible Solution Forms**

Every solution of a homogeneous linear differential equation with constant coefficients is a **linear combination** of functions of the form:

- **$x^k e^{rx}$** for real roots $r$
- **$x^k e^{\alpha x} \sin(\beta x)$** for complex roots $\alpha \pm i\beta$

where $k$ runs from $0$ to the multiplicity minus one.

As a special case:

- If $r = 0$, then $e^{0x} = 1$, so constants and polynomials appear.


#### **Example**

$$
y'' - 3y' + 2y = 0
$$

$$
r^2 - 3r + 2 = 0
$$

$$
r=1,2
$$

$$
y = C_1 e^x + C_2 e^{2x}
$$

---

# **Nonhomogeneous Linear ODEs**

## **Method of Undetermined Coefficients**

Works for RHS of form:

- Polynomials  
- Exponentials  
- Sines/cosines  
- Products of these  

### **Algorithm**

1. Solve homogeneous part.  
2. Guess particular solution.  
3. Plug in and solve coefficients.  
4. Add solutions.

**What “Plug In and Solve Coefficients” Really Means**

In the **Method of Undetermined Coefficients**, step 3 means:

> **Take your guessed particular solution $y_p$, compute its derivatives, substitute them into the differential equation, and solve for the unknown constants by matching coefficients.**

En otras palabras:  
**metes tu “guess” en la ecuación y resuelves un sistema de ecuaciones para los parámetros desconocidos.**

---

### **Full Algorithm (Clarified)**

**1. Solve the homogeneous equation**
Find the complementary solution $y_h$ using the characteristic equation.

**2. Guess the form of the particular solution**
Based on the RHS $g(x)$:

- If $g(x)$ is a polynomial → guess a polynomial  
- If $g(x)$ is $e^{ax}$ → guess $A e^{ax}$
- If $g(x)$ is $\sin{bx}$ or $\cos{bx}$ → guess $A\cos{bx} + B\sin{bx}$
- If it’s a product → multiply the guesses  
- If the guess overlaps with $y_h$ → multiply by $x^k$

**3. Plug in and solve coefficients**
This is the step you asked about.  
It means:

**Step 3.1 — Compute derivatives of your guess**

Example guess:

$$
y_p = Ax + B
$$

Compute:
$$
y_p',\; y_p'',\; \dots
$$

---

**Step 3.2 — Substitute into the differential equation**

Insert $y_p$, $y_p'$, $y_p''$, etc. into:

$$
a_n y^{(n)} + \cdots + a_1 y' + a_0 y = g(x)
$$

---

**Step 3.3 — Collect like terms**

Group terms by powers of $x$, exponentials, or trig functions.

---

**Step 3.4 — Match coefficients with the RHS**

This produces a **system of linear equations** for the unknown constants $A, B, C, \dots$.

Solve it.

That’s literally what “plug in and solve coefficients” means.

---

**4. Add the solutions**

$$
y = y_h + y_p
$$

---

### **Mini‑Example**

Solve:

$$
y'' - 3y' + 2y = 4e^{x}
$$

**Step 1 — Homogeneous**

Roots: $(1, 2)$

$$
y_h = C_1 e^x + C_2 e^{2x}
$$

**Step 2 — Guess**

RHS is $4e^x$.  
But $e^x$ **is already in** $y_h$.  
So multiply by $x$:

$$
y_p = A x e^x
$$

**Step 3 — Plug in and solve coefficients**

Compute derivatives:

$$
y_p = A x e^x
$$

$$
y_p' = A e^x + A x e^x
$$

$$
y_p'' = 2A e^x + A x e^x
$$

Substitute into the DE:

$$
(2A e^x + A x e^x) - 3(A e^x + A x e^x) + 2(A x e^x) = 4e^x
$$

Simplify:

$$
(2A - 3A)e^x + (A - 3A + 2A)x e^x = 4e^x
$$

$$
(-A)e^x + 0 = 4e^x
$$

Match coefficients:

$$
-A = 4 \Rightarrow A = -4
$$

So:

$$
y_p = -4x e^x
$$

**Step 4 — Final solution**

$$
y = C_1 e^x + C_2 e^{2x} - 4x e^x
$$

---

## **Method of the Annihilator**

### **Introduction**

The *Annihilator Method* is a systematic procedure for solving linear nonhomogeneous differential equations of the form  

$$
L[y] = f(x),
$$

where $L$ is a linear differential operator with constant coefficients.

The key idea is to apply another differential operator $A$, called an **annihilator**, such that  

$$
A[f(x)] = 0.
$$

Once the right-hand side is annihilated, the equation becomes a **higher‑order homogeneous ODE**, which can be solved using standard techniques.

---

### **What Is an Annihilator?**

An **annihilator** is a differential operator $A(D)$ such that  

$$
A(D)\, f(x) = 0.
$$

Examples:

| Function $f(x)$ | Annihilator $A(D)$ |
|-------------------|-----------------------|
| $e^{ax}$ | $(D - a)$ |
| $(x^n e^{ax})$ | $((D - a)^{n+1})$ |
| $(\sin{bx}, \cos{bx})$ | $(D^2 + b^2)$ |
| Polynomials of degree $n$ | $(D^{n+1})$ |
| $(e^{ax}\sin{bx}, e^{ax}\cos{bx})$ | $((D - a)^2 + b^2)$ |

---

### **Algorithm**

Given a linear ODE:

$$
L[y] = f(x),
$$

where $L$ has constant coefficients.

**Step 1 — Identify an annihilator for $f(x)$**  

Find an operator $A$ such that:

$$
A[f(x)] = 0.
$$

**Step 2 — Apply the annihilator to both sides**

$$
A[L[y]] = A[f(x)] = 0.
$$

This produces a **higher‑order homogeneous equation**:

$$
(AL)[y] = 0.
$$

**Step 3 — Solve the homogeneous equation**

Find the general solution of:

$$
(AL)[y] = 0.
$$

**Step 4 — Extract the complementary and particular parts**

The solution of the original ODE is:

$$
y = y_c + y_p,
$$

where:

- $y_c$ comes from the original homogeneous equation $L[y]=0$,
- $y_p$ is selected from the additional solutions introduced by the annihilator.

**Step 5 — Use initial conditions (if any)**  

Solve for constants.

---

### **Example 1 — Basic Case**

Solve:

$$
y'' - y = e^{x}.
$$

**Step 1 — Identify an annihilator**

For $(f(x) = e^{x})$, the annihilator is:

$$
A = D - 1.
$$

**Step 2 — Apply the annihilator**

$$
(D - 1)(y'' - y) = 0.
$$

**Step 3 — Solve the homogeneous equation**

Characteristic equation:
$$
(D - 1)(D^2 - 1) = 0.
$$

Roots:

$$
r = 1,\quad r = 1,\quad r = -1.
$$

General solution of annihilated equation:

$$
y = C_1 e^{x} + C_2 x e^{x} + C_3 e^{-x}.
$$

**Step 4 — Extract the particular solution**

Original homogeneous equation:

$$
y'' - y = 0 \quad\Rightarrow\quad y_c = C_1 e^{x} + C_3 e^{-x}.
$$

The new term $x e^{x}$ is the particular solution:

$$
y_p = C_2 x e^{x}.
$$

Thus:

$$
y = C_1 e^{x} + C_3 e^{-x} + C_2 x e^{x}.
$$

---

### **Example 2 — Trigonometric Forcing**

Solve:

$$
y'' + 4y = \cos{2x}.
$$

**Step 1 — Annihilator**

$$
A = D^2 + 4.
$$

**Step 2 — Apply the annihilator**

$$
(D^2 + 4)(y'' + 4y) = 0.
$$

**Step 3 — Solve homogeneous equation**
Characteristic equation:

$$
(D^2 + 4)^2 = 0.
$$

Roots:

$$
r = \pm 2i \quad \text{(multiplicity 2)}.
$$

General solution:

$$
y = C_1\cos 2x + C_2\sin 2x + C_3 x\cos 2x + C_4 x\sin 2x.
$$

**Step 4 — Extract particular solution**

Original homogeneous solution:

$$
y_c = C_1\cos 2x + C_2\sin 2x.
$$

New terms:
$$
y_p = C_3 x\cos 2x + C_4 x\sin 2x.
$$

---

### **Example 3 — Polynomial Forcing**

Solve:

$$
y'' - 3y' + 2y = x^2.
$$

**Step 1 — Annihilator**
Polynomial of degree 2 → annihilator:

$$
A = D^3.
$$

**Step 2 — Apply annihilator**

$$
D^3(y'' - 3y' + 2y) = 0.
$$

**Step 3 — Solve homogeneous equation**

Characteristic equation:

$$
D^3(D - 1)(D - 2) = 0.
$$

Roots:

$$
r = 0,0,0,1,2.
$$

General solution:

$$
y = C_1 + C_2 x + C_3 x^2 + C_4 e^{x} + C_5 e^{2x}.
$$

**Step 4 — Extract particular solution**

Original homogeneous:

$$
y_c = C_4 e^{x} + C_5 e^{2x}.
$$

Particular solution:

$$
y_p = C_1 + C_2 x + C_3 x^2.
$$

---

### **Summary Table of Common Annihilators**

| Forcing Term $f(x)$ | Annihilator $A(D)$ |
|------------------------|-----------------------|
| $e^{ax}$ | $D - a$ |
| $x^n e^{ax}$ | $(D - a)^{n+1}$ |
| $\sin bx, \cos bx$ | $D^2 + b^2$ |
| $x^n$ | $D^{n+1}$ |
| $e^{ax}\sin bx$ | $(D - a)^2 + b^2$ |

---

### **When to Use the Annihilator Method**

Use it when:

- The forcing term is a combination of exponentials, polynomials, and trigonometric functions.
- The differential equation has **constant coefficients**.
- You want a systematic alternative to undetermined coefficients.

Avoid it when:

- Coefficients are variable.
- Forcing term is not annihilable by a finite‑order operator (e.g., $e^{x^2}$, $\ln(x)$.

---

## **Variation of Parameters**

Consider the second–order linear ODE in standard form:

$$
y'' + p(x)y' + q(x)y = g(x)
$$

Let $y_1(x)$ and $y_2(x)$ be two linearly independent solutions of the homogeneous equation:


$$
y'' + p(x)y' + q(x)y = 0
$$

Then a particular solution is obtained by the following algorithm.

---

### **Algorithm**

**1. Write the equation in standard form**

Ensure the ODE is written as: 

$$
   y'' + p(x)y' + q(x)y = g(x)
$$

**2. Find the fundamental solutions**

Solve the homogeneous equation: 

$$
   y'' + p(x)y' + q(x)y = 0
$$

Obtain two independent solutions:

$$
   y_1(x),\quad y_2(x)
$$


**3. Compute the Wronskian** 

$$
   W(x) =
   \begin{vmatrix}
   y_1 & y_2 \\
   y_1' & y_2'
   \end{vmatrix}
   = y_1 y_2' - y_2 y_1'
$$

**4. Compute the auxiliary functions**

$$
   u_1'(x) = -\,\frac{y_2(x)\,g(x)}{W(x)}
$$ 

$$
   u_2'(x) = \frac{y_1(x)\,g(x)}{W(x)}
$$

**5. Integrate**   

$$
   u_1(x) = \int u_1'(x)\,dx,\qquad
   u_2(x) = \int u_2'(x)\,dx
$$

(Constants of integration are omitted because they are absorbed into the homogeneous solution.)

**6. Construct the particular solution**

$$
y_p(x) = u_1(x)\,y_1(x) + u_2(x)\,y_2(x)
$$

**7. Write the general solution** 

$$
y(x) = C_1 y_1(x) + C_2 y_2(x) + y_p(x)
$$

---

### **Notes**

- This algorithm works for *any* linear ODE with continuous coefficients.
- If $p(x)=0$, the formulas reduce to the simpler version:

$$
y_p = -y_1\int \frac{y_2 g}{W}dx + y_2\int \frac{y_1 g}{W}dx
$$

- Integrals may not always have elementary closed forms; the method is still valid.


---

## **Cauchy–Euler Equation**

$$
x^n y^{(n)} + \cdots + a_1 xy' + a_0 y = g(x)
$$

Try:

$$
y = x^r
$$

### **Problem Form**

A *Cauchy–Euler* (or *equidimensional*) differential equation of order $n$ has the structure:

$$
x^n y^{(n)} + a_{n-1} x^{n-1} y^{(n-1)} + \cdots + a_1 x y' + a_0 y = g(x)
$$

When $g(x)=0$, the equation is **homogeneous**.

---

### **Key Idea: Try a Power‑Law Solution**

Because the equation is *equidimensional*, we try:

$$
y = x^r
$$

Then:

$$
y' = r x^{r-1},\quad
y'' = r(r-1)x^{r-2},\quad
\ldots,\quad
y^{(n)} = r(r-1)\cdots(r-n+1)x^{r-n}
$$

Substituting into the differential equation will factor out $x^r$, leaving an algebraic equation in $r$.

---

### **Algorithm**

**Step 1 — Assume a trial solution**

$$
y = x^r
$$

**Step 2 — Compute derivatives**

Use:

$$
y^{(k)} = r(r-1)\cdots(r-k+1)x^{r-k}
$$

**Step 3 — Substitute into the differential equation**

Every term becomes:

$$
x^n y^{(n)} = x^n \cdot r(r-1)\cdots(r-n+1)x^{r-n}
= r(r-1)\cdots(r-n+1)x^r
$$

All terms will contain $x^r$. Factor it out.

**Step 4 — Obtain the *indicial equation***

The remaining algebraic equation in $r$ is:

$$
P(r) = 0
$$

This is the **characteristic equation** of the Cauchy–Euler problem.

**Step 5 — Solve the characteristic equation**

Depending on the roots:

- **Distinct real roots** $r_1, r_2, \ldots, r_n$
  
$$
y = C_1 x^{r_1} + \cdots + C_n x^{r_n}
$$

- **Repeated root** $r$ of multiplicity $m$
  
$$
y = x^r \left(C_1 + C_2 \ln(x) + \cdots + C_m (\ln(x))^{m-1}\right)
$$

- **Complex roots** $r = \alpha \pm i\beta$
  
$$
y = x^\alpha \left(C_1 \cos{\beta \ln(x)} + C_2 \sin{\beta\ln(x)}\right)
$$

**Step 6 — (If non‑homogeneous) Propose a particular solution**

Use:
- **Method of Undetermined Coefficients** (if $g(x)$ is a power, log, or combination)
- **Variation of Parameters** (general case)

---

### **Summary Table**

| Case | Roots | General Solution |
|------|-------|------------------|
| Distinct real | $r_1, r_2, \ldots$ | $\sum C_i x^{r_i}$ |
| Repeated root | $r$ mult. $m$ | $x^r (C_1 + C_2 \ln(x) + \cdots)$ |
| Complex | $\alpha \pm i\beta$ | $x^\alpha(\cos{\beta\ln(x)}), \sin{\beta\ln(x)})$ |

---

### **Example (Homogeneous)**

Solve:

$$
x^2 y'' - 3x y' + 4y = 0
$$

**Step 1 — Try $y = x^r$**

$$
y' = r x^{r-1},\quad y'' = r(r-1)x^{r-2}
$$

**Step 2 — Substitute**

$$
x^2 r(r-1)x^{r-2} - 3x r x^{r-1} + 4x^r = 0
$$

Factor $x^r$:

$$
x^r \left[r(r-1) - 3r + 4\right] = 0
$$

**Step 3 — Indicial equation**

$$
r(r-1) - 3r + 4 = 0
$$

$$
r^2 - r - 3r + 4 = 0
$$

$$
r^2 - 4r + 4 = 0
$$

$$
(r-2)^2 = 0
$$

Repeated root $r = 2$.

**Step 4 — General solution**

$$
y = C_1 x^2 + C_2 x^2 \ln(x)
$$

---

### **Example (Complex Roots)**

Solve:

$$
x^2 y'' + xy' + y = 0
$$

Indicial equation:

$$
r(r-1) + r + 1 = 0
$$

$$
r^2 + 1 = 0
$$

$$
r = \pm i
$$

Solution:

$$
y = C_1 \cos{\ln(x)} + C_2 \sin{\ln(x)}
$$

---

### **Final Notes**

- Cauchy–Euler equations are solved **exactly like constant‑coefficient equations**, but with the substitution $y = x^r$ instead of $y = e^{rx}$.
- The presence of **$\ln(x)$** in repeated roots is the analogue of multiplying by **$x$** in constant‑coefficient equations.
- Complex roots produce oscillations in **$\ln(x)$**, not in $x$.

---

# **Nonlinear Differential Equations**

Autonomous:

$$
y' = f(y)
$$

Phase line analysis.

Example:

$$
y' = y(1-y)
$$

## Algorithm for Solving Nonlinear Differential Equations

**Step 1. Identify the type of differential equation**

- Determine whether the equation is:
  - First-order or higher-order.
  - Linear or nonlinear.
  - Separable, exact, homogeneous, Bernoulli, Riccati, or autonomous.
- Rewrite the equation in a standard form if needed.

---

**Step 2. Check if the equation is separable**

- Try to express it as:

  dy/dx = f(x)·g(y)

- If separable:
  - Rearrange to isolate variables:
    
    dy / g(y) = f(x) dx

  - Proceed to integrate both sides.

---

**Step 3. Check if the equation is exact**

- Write the equation in differential form:

  M(x, y) dx + N(x, y) dy = 0

- Compute:

  ∂M/∂y  and  ∂N/∂x

- If they are equal, the equation is exact.
- Integrate:
  - Integrate M with respect to x.
  - Integrate N with respect to y.
  - Combine terms to obtain the implicit solution.

---

**Step 4. Check for integrating factor (if not exact)**

- If the equation is not exact, test if an integrating factor μ(x) or μ(y) exists.
- Multiply the entire equation by μ(x) or μ(y) to make it exact.
- Return to **Step 3**.

---

**Step 5. Check if the equation is Bernoulli**

- If the equation has the form:

  y' + P(x)y = Q(x)yⁿ

- Apply substitution:

  v = y^(1-n)

- Convert to a linear ODE in v.
- Solve using integrating factor.

---

**Step 6. Check if the equation is homogeneous**
- If the equation can be written as:

  y' = F(y/x)

- Apply substitution:

  y = vx  →  y' = v + x dv/dx

- Solve the resulting separable equation.

---

**Step 7. Check if the equation is autonomous**
- If the equation has the form:

  y' = f(y)

- Separate variables:

  dy / f(y) = dx

- Integrate both sides.

---

**Step 8. For higher-order equations**

- Try reduction of order:
  - If the equation does not explicitly contain x, use substitution y' = p.
  - If the equation is linear, apply standard linear ODE methods.
  - If the equation is nonlinear, check for:
    - Symmetries
    - Substitutions (e.g., y'' = v(y))
    - Energy-like integrals

---

**Step 9. Integrate**

- Perform the required integrals.
- Use partial fractions if needed.
- Apply substitutions carefully.
- Combine constants of integration.

---

**Step 10. Solve for y(x)**

- If the solution is implicit, attempt to isolate y.
- If isolation is not possible, leave the solution in implicit form.
- For nonlinear equations, expect:
  - Quadratic forms
  - Rational expressions
  - Logarithmic combinations
  - Exponential terms

---

**Step 11. Apply initial conditions (if provided)**

- Substitute x₀ and y₀ into the general solution.
- Solve for the constant C.
- Write the final particular solution.

---

**Step 12. Verify the solution**

- Differentiate y(x) and substitute back into the original equation.
- Confirm that the equation is satisfied.
- Check domain restrictions (e.g., denominators, logs, square roots).

---

**Step 13. (Optional) Analyze the solution**

- Determine equilibrium points.
- Study stability.
- Plot the solution or direction field.
- Identify asymptotic behavior.



---

# **Systems of Differential Equations**

---

## **Linear Systems**

$$
\mathbf{x}' = A\mathbf{x}
$$

Solution via eigenvalues/eigenvectors.

**Step 1: Write the system in matrix form**

Express the system as:
  
$$
\mathbf{x}' = A\mathbf{x}
$$

Ensure $A$ is a constant matrix (method applies only to constant-coefficient linear systems).

---

**Step 2: Compute the eigenvalues of $A$**

Solve the characteristic equation:

$$
det(A − \lambda I) = 0
$$

List all eigenvalues $\lambda_{1}, \lambda_{2},...,\lambda_{n}$

Identify whether they are:
  - real and distinct,
  - real and repeated,
  - complex conjugate pairs.

---

**Step 3: Compute eigenvectors (and generalized eigenvectors if needed)**

For each eigenvalue $\lambda_{i}$ solve $(A − \lambda_{i} I)v_{i} = 0$

If an eigenvalue has multiplicity > 1:
- Check if geometric multiplicity equals algebraic multiplicity.
- If not, compute generalized eigenvectors by solving:

$$
\begin{align}
(A − \lambda I)w = v
\end{align}
$$
---

**Step 4: Build the fundamental set of solutions**

For each **real eigenvalue $\lambda$** with eigenvector $v$:

$$
x_{i}(t) = e^{\lambda t}v
$$

For **complex eigenvalues** $\lambda = \alpha ± \beta i$ with eigenvector $v = p + iq$:

Solutions become real-valued:

$$
\begin{align}
x_{1}(t) = e^{\alpha t}(p \cos{(\beta t)} − q \sin{(\beta t)})  \\ 
x_{2}(t) = e^{\alpha t}(p \sin{(\beta t)} + q \cos{(\beta t)})
\end{align}
$$

For **generalized eigenvectors**:

If v is eigenvector and w is generalized eigenvector:

$$
x_{1}(t) = e^{\lambda t}v  
x_{2}(t) = e^{\lambda t}(t v + w)
$$

---

**Step 5: Form the general solution**

Combine all fundamental solutions:

$$
x(t) = C_{1} x_{1}(t) + C_{2} x_{2}(t) + … + C_{n} x_{n}(t)
$$

Ensure the number of independent solutions equals the dimension of $A$.

---

**Step 6: Apply initial conditions (if provided)**

Substitute t = 0:

$$
x(0) = C_{1} x_{1}(0) + C_{2} x_{2}(0) + ...
$$

Solve the resulting linear system for the constants Cᵢ.

---

**Step 7: Verify the solution**

Differentiate $x(t)$ and check that:

$$
x'(t) = A x(t)
$$

Confirm linear independence of the solution set.

Optionally compute the fundamental matrix Φ(t).

---

**Step 8: (Optional) Analyze qualitative behavior**

Use eigenvalues to determine:

  - stability ($Re(λ) < 0 \rightarrow stable$),
  - type of equilibrium (node, saddle, spiral, center),
  - long-term behavior ($t \rightarrow \inf$).

Plot trajectories or phase portraits if needed.

---

## **Classification of Equilibrium Points in Linear Systems**  
### For systems of the form  x' = A x

---

#### 1. What is an Equilibrium Point?

An equilibrium point of a dynamical system  

$$
\mathbf{x}' = A\mathbf{x}
$$

is any vector $\mathbf{x}^*$ satisfying:

$$
A\mathbf{x}^* = 0.
$$

For **invertible** matrices $A$, the only equilibrium is:

$$
\mathbf{x}^* = \mathbf{0}.
$$

For **non‑invertible** matrices, there may be infinitely many equilibria (a line, plane, etc.).

---

#### 2. Classification Based on Eigenvalues of A

The nature of the equilibrium point (usually the origin) is determined entirely by the eigenvalues of \(A\).

Below is the full classification.

---

#### 3. Real Eigenvalues

##### **3.1 Stable Node (Sink)**  
- **Eigenvalues:** real, **negative**, distinct or repeated.  
- **Behavior:** trajectories move directly toward the equilibrium without oscillations.  
- **Phase portrait:** all arrows point inward.

$$
\lambda_1 < 0,\quad \lambda_2 < 0
$$

---

##### **3.2 Unstable Node (Source)**  
- **Eigenvalues:** real, **positive**, distinct or repeated.  
- **Behavior:** trajectories move directly away from the equilibrium.  
- **Phase portrait:** all arrows point outward.

$$
\lambda_1 > 0,\quad \lambda_2 > 0
$$

---

##### **3.3 Saddle Point**  
- **Eigenvalues:** real, **opposite signs**.  
- **Behavior:** some trajectories approach the equilibrium, others diverge.  
- **Phase portrait:** stable and unstable directions.

$$
\lambda_1 < 0 < \lambda_2
$$

This is **always unstable**.

---

#### 4. Complex Eigenvalues

Let eigenvalues be:

$$
\lambda = \alpha \pm i\beta,\quad \beta \neq 0.
$$

##### **4.1 Stable Spiral (Spiral Sink)**  
- **Condition:** $\alpha < 0$.  
- **Behavior:** trajectories spiral inward.  
- **Phase portrait:** inward spirals.

---

##### **4.2 Unstable Spiral (Spiral Source)**  
- **Condition:** $\alpha > 0$.  
- **Behavior:** trajectories spiral outward.  
- **Phase portrait:** outward spirals.

---

##### **4.3 Center**  
- **Condition:** $\alpha = 0$.  
- **Behavior:** closed orbits; trajectories neither approach nor diverge.  
- **Phase portrait:** perfect circles or ellipses.  
- **Stability:** **stable but not asymptotically stable**.

---

#### 5. Summary Table

| Eigenvalues of A                     | Classification        | Stability                     |
|-------------------------------------|------------------------|-------------------------------|
| Both real, negative                 | Stable node (sink)    | Asymptotically stable         |
| Both real, positive                 | Unstable node (source)| Unstable                      |
| Real, opposite signs                | Saddle                | Always unstable               |
| Complex: α < 0                      | Spiral sink           | Asymptotically stable         |
| Complex: α > 0                      | Spiral source         | Unstable                      |
| Complex: α = 0                      | Center                | Stable (not asymptotically)  |

---

#### 6. How to Classify in Practice

1. Compute eigenvalues of $A$.  
2. Check whether they are real or complex.  
3. Inspect their signs (real case) or real part (complex case).  
4. Match with the table above.

---

#### 7. Example

For  

$$
A = \begin{pmatrix}
-2 & 0 \\
0 & -3
\end{pmatrix},
$$

eigenvalues are $-2$ and $-3$.  
Both real and negative → **stable node (sink)**.

---

# **Series Solutions**

---

# **Power Series Method**

Assume:

$$
y = \sum_{n=0}^\infty a_n x^n
$$

Find recurrence.

## Power Series Method for Solving Differential Equations

**Step 1. Make the series substitution**

Assume the solution can be written as a power series around $x = 0$:

$$
y(x) = \sum_{n=0}^{\infty} a_n x^n
$$

Substitute this expression into the differential equation.
Keep the summation index consistent (usually starting at $n = 0$).

---

**Step 2. Calculate derivatives**

Differentiate term-by-term:

$$
y'(x) = \sum_{n=1}^{\infty} n a_n x^{n-1}
$$

$$
y''(x) = \sum_{n=2}^{\infty} n(n-1) a_n x^{n-2}
$$

Rewrite each derivative so that powers of $x$ match across all series.

Typically, reindex using substitutions like $k = n-1$ or $k = n-2$.

The goal is to express every series in the form:

$$
\sum_{k=0}^{\infty} (\text{coefficient})\, x^k
$$

---

**Step 3. Align powers of \(x\)**

After reindexing, rewrite the differential equation as a single sum:

$$
\sum_{k=0}^{\infty} C_k x^k = 0
$$

Because the series equals zero for all \(x\), each coefficient must vanish:

$$
C_k = 0 \quad \text{for all } k \ge 0
$$

---

**Step 4. Extract the recurrence relation**

Solve the coefficient equation $C_k = 0$ for $a_{k+m}$ in terms of earlier coefficients.

This produces a recurrence relation of the form:

$$
a_{k+r} = F(k, a_k, a_{k-1}, \ldots)
$$

Identify the free constants (usually $a_0$ and $a_1$).

---

**Step 5. Compute initial coefficients**

Use the recurrence relation to compute:

$$
a_2,\; a_3,\; a_4,\; \ldots
$$

Separate even and odd terms if the recurrence naturally splits.

---

**Step 6. Build the power series solution**

Assemble the solution:

$$
y(x) = a_0\left(1 + A_2 x^2 + A_4 x^4 + \cdots\right) + a_1\left(x + B_3 x^3 + B_5 x^5 + \cdots\right)
$$

If possible, recognize known functions (e.g., sine, cosine, Bessel functions).

---

**Step 7. (Optional) Identify the closed-form solution**

Compare the resulting series with standard Taylor expansions:

  - $\sin{(x)}$, $\cos{(x)}$
  - $e^x$
  - Bessel functions
  - Airy functions

Conclude the closed-form expression when applicable.

---

# **Frobenius Method**

$$
y = \sum_{n\geq 0} a_n x^{n+r}
$$

And apply the same algorithm as Power Series

---

# **Modeling with Differential Equations**

## **How to Identify the Type of ODE from the Wording**

| Keyword | Type of ODE |
|--------|--------------|
| proportional to | separable / linear |
| mixing, inflow/outflow | linear first‑order |
| cooling, heating | Newton cooling (linear) |
| population, growth | logistic / separable |
| spring, mass, damping | 2nd order linear |
| circuits (RLC) | 2nd order linear |
| predator–prey | nonlinear system |
| chemical reaction | separable / system |

---

## **Full Modeling Example**

A tank contains 100 L of brine with 2 kg of salt. Brine with 0.1 kg/L enters at 5 L/min; mixture leaves at 5 L/min.

Let $y(t)$ = salt (kg).

$$
y' = \text{rate in} - \text{rate out}
$$

$$
y' = 0.1(5) - \frac{y}{100}(5)
$$

$$
y' + \frac{1}{20}y = \frac{1}{2}
$$

Solve using integrating factor.

---

# **Appendices**

- Common integrating factors  
- Common annihilators  
- Substitution table  
- Quick algorithms  
- Glossary  

---

