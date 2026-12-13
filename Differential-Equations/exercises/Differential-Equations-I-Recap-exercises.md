
---

# **Differential Equations – Extraordinary Exam Level Exercises**  
*Exercises organized by chapter, aligned with the Extended Theorem Compendium.*

---

# **Table of Contents**

-  [Introduction](#introduction)
-  [Classification and Basic Concepts](#classification-and-basic-concepts)
-  [First-Order Differential Equations](#firstorder-differential-equations)
    -  [Separable](#separable-equations)
    -  [Exact Equations](#exact-equations)
    -  [Linear](#linear-firstorder-equations)
    -  [substitution](#substitution-methods)
    -  [Homogeneous](#homogeneous)
    -  [Bernoulli](#bernoulli)
    -  [Riccati](#riccati-special-case)
    -  [Clairaut](#clairaut)
-  [Higher-Order Linear Differential Equations](#higherorder-linear-differential-equations)
    - [Homogeneous with Constant Coefficients](#homogeneous-with-constant-coefficients)
    - [Non-Homogeneous Equations](#nonhomogeneous-equations)
        - [Undetermined Coefficients](#undetermined-coefficients)
        - [Annihilator Method](#annihilator-method)
        - [Variation of Parameters](#variation-of-parameters)
        - [Cauchy-Euler](#cauchyeuler)
-  [Non-Linear Differential Equations](#nonlinear-differential-equations)
-  [Systems of Differential Equations](#systems-of-differential-equations)
    - [Linear Systems](#linear-systems)
    - [Non-Linear Systems](#nonlinear-systems)
-  [Series Solutions](#series-solutions)
    - [Power Series](#power-series)
    - [Frobenius Method](#frobenius-method)
-  [Modeling with Differential Equations](#modeling-with-differential-equations)

# **Introduction**

## **Classification and Basic Concepts**

---

Classify each differential equation as linear/nonlinear, autonomous/non‑autonomous, and determine its order:  

**a)** $y'' + y' + y = \sin(x)$ → Linear, non-autonomous, order 2

**b)** $y' = y^2 - 3y + 2$ → Non-Linear, autonomous, first order 

**c)** $x^2 y'' + xy' - y = 0$ → Linear, non-autonomous, order 2

**d)** $y' + \sqrt{xy} = 0$ → Non-linear, non-autonomous, first order

---

Determine whether the following equations are exact, linear, separable, or none:

**a)** $(2xy + 3)dx + (x^2 + 4y)dy = 0$. It is an exact DE since $M(x,y)=2xy + 3$ and $N(x,y)=x^2 + 4y$ and

$$
\frac{\partial M}{\partial y} = 2x = \frac{\partial N}{\partial x}
$$

**b)** $y' = x e^{y}$. Separable since $\frac{dy}{dx}=g(x)h(y)$, where $g(x)=x$ and $h(y)=e^{y}$

**c)** $y' + y = x^2$. It is a linear DE since by definition it can be written as:

$$
a_n(x)y^{(n)} + \cdots + a_1(x)y' + a_0(x)y = g(x)
$$

where this equation is first order and $a_i(x)=1$ and $g(x)=x^2$.

---

---

For each IVP, determine whether the Existence and Uniqueness Theorem guarantees a unique solution: 

**a)** $y' = \sqrt{y},\; y(0)=0$ → If we calculate the y-partial derivative of $\sqrt{y}$, we have $\frac{1}{2\sqrt{y}}$ which is continuous to $x$ values near 0, however, $\frac{\partial}{\partial y}\sqrt{y}$ is not defined in $y=0$ therefore by theorem an unique solution is not granted.

**b)** $y' = \frac{1}{x-y},\; y(1)=1$. Calculating the y-partial derivative of $\frac{1}{x-y}$ we have $\frac{1}{(x-y)^2}$, which is not continous in $(1,1)$, therefore by theorem an unique solution is not granted.

**c)** $y' = x^{1/3} y^{2/3},\; y(0)=0$. Calculating the y-partial derivative of $x^{1/3} y^{2/3}$ we have $\frac{2x^{1/3}}{3y^{1/3}}$ which is not continuous in $(x,y)=(0,0)$, therefore by theorem an unique solution is not granted

---

# **First‑Order Differential Equations**

---

## **Separable Equations**

---

Solve the following separable equations (no need to simplify constants):

**a)** $y' = x^2 y^3$. We rewrite the equation to:

$$
\frac{dy}{dx}=x^2 y^3
$$

Then we separate the differentials to match the variables
  
$$
\frac{dy}{y^3}=x^2 dx
$$

Then we integrate the equation

$$
\int \frac{dy}{y^3}=\int x^2 dx
$$

which is equivalent

$$
-\frac{1}{2y^2} = \frac{x^3}{3} + C
$$

Then we isolate $y$

$$
\begin{align*}
-\frac{1}{2y^{2}}=\frac{x^{3}+3C}{3}    \\
-\frac{3}{x^{3}+3C}=2y^{2}   \\
\frac{3}{-2(x^3 + C)} = y^2 \\
\frac{3}{C-2x^{3}}=y^{2}    \\
y=\sqrt{\frac{3}{C-2x^{3}}}
\end{align*}
$$

where $y\in\mathcal{R}$ if $C-2x^{3}>0$. 

**b)** $y' = \frac{x}{1+y^2}$

We rewrite the equation to:

$$
\frac{dy}{dx}=\frac{x}{1+y^2}
$$

Then we separate the differentials to match the variables

$$
(1+y^2)dy=x dx
$$

Then we integrate the equation

$$
\int (1+y^2)dy=\int x dx
$$

which is equivalent

$$
y + \frac{y^3}{3} = \frac{x^2}{2} + C
$$

Then we isolate $y$

$$
y(1+\frac{y^2}{3}) = \frac{x^2}{2} + C
$$

Since $y$ cannot be calculated easily from here, the general solution will be presented in its implicit form.

**c)** $y' = (y-1)(y+2)$

We rewrite the equation to:

$$
\begin{align*}
\frac{dy}{dx}=(y-1)(y+2)    \\
\Rightarrow \frac{dy}{(y-1)(y+2)} = dx
\end{align*}
$$


Then we integrate the equation

$$
\int \frac{dy}{(y-1)(y+2)}=\int dx
$$

We use partial fractions on the first integral

$$
\begin{align*}
\int \frac{dy}{(y-1)(y+2)}=\int \left(\frac{A}{y-1} + \frac{B}{y+2}\right)dy    \\
\Rightarrow \frac{1}{(y-1)(y+2)}=\frac{A}{y-1} + \frac{B}{y+2} \\
\Rightarrow 1=A(y+2)+B(y-1)    \\
\Rightarrow 1 = Ay + 2A +By -B  \\
\Rightarrow 1 = (A+B)y + 2A -B
\end{align*}
$$

where we have the following equations system

$$
\begin{align*}
A + B =0,\quad 2A-B=1  \\
3A=1,\quad A=\frac{1}{3}  \\
B=-\frac{1}{3}
\end{align*}
$$

which is equivalent

$$
\begin{align*}
\int \frac{dy}{(y-1)(y+2)}=\int \left(\frac{1}{3}\frac{1}{y-1} - \frac{1}{3}\frac{1}{y+2}\right)dy=\int dx \\
\Rightarrow \frac{1}{3}\ln{(y-1)}-\frac{1}{3}\ln{(y+2)}=x + C   \\
\Rightarrow \frac{1}{3}\ln{\left|\frac{y-1}{y+2}\right|} = x + C \\
\Rightarrow \ln{\left|\frac{y-1}{y+2}\right|} = 3x + C \\
\Rightarrow \left|\frac{y-1}{y+2}\right| = e^{3x + C}=Ce^{3x} \\
\text{For }\frac{y-1}{y+2}>0    \\
\Rightarrow y-1 = (y+2)Ce^{3x} \\
\Rightarrow y-1=yCe^{3x} + 2Ce^{3x} \\
\Rightarrow y-yCe^{3x}=1+2Ce^{3x}   \\
\Rightarrow y(1-Ce^{3x})=1+2Ce^{3x} \\
\Rightarrow y=\frac{1+2Ce^{3x}}{1-Ce^{3x}}
\end{align*}
$$

There are also the equilibrium solutions $y=1$ and $y=-2$

---

Solve the IVPs:  

**a)** $y' = xy,\; y(0)=3$

This can be rewritten as

$$
\frac{dy}{dx} = xy
$$

Which is equivalent to

$$
\frac{dy}{y}=x dx
$$

Let's integrate

$$
\int \frac{dy}{y}=\int x dx \Rightarrow ln(y) = \frac{x^2}{2} + C
$$

If an $e^x$ is applied to the equation we have

$$
y = e^{\frac{x^2}{2}}e^{C}=Ke^{\frac{x^2}{2}}
$$

Taking the initial value we have

$$
\begin{align*}
y(0) = Ke^{\frac{0^2}{2}}    \\
= Ke^{0} \\
= K = 3 
\Rightarrow K = 3
\end{align*}
$$

Therefore $y = 3e^{\frac{x^2}{2}}$

**b)** $y' = (1+y^2)\cos x; y(0)=0$

This can be rewritten as

$$
\frac{dy}{dx} = (1+y^2)\cos x
$$

Which is equivalent to

$$
\frac{dy}{(1+y^2)}=\cos x dx
$$

Let's integrate

$$
\int \frac{dy}{(1+y^2)}=\int \cos x dx \Rightarrow \arctan(y) = \sin(x) + C
$$

If $\tan(x)$ is applied to the equation we have

$$
y = \tan(\sin(x) + C)
$$

Taking the initial value we have

$$
y(0) = \tan(\sin(0)+ C) = \tan(C) = 0 \Rightarrow C = 0
$$

Therefore $y = \tan(\sin(x))$

---

Determine all equilibrium solutions and classify their stability:  

**a)** $y' = y(3-y)$  

An equilibrium solution is a constant solution $y(t)=C$ such that $y'=0$.

So we equalize the right side to $0$:

$$
y(3-y)=0 \Rightarrow y=0 | y=3
$$

So the equilibrium solutions are $y=0$ and $y=3$.

Now, the idea is to check what happens with solutions near each equilibrium, we can use the derivative criteria of $f(y)$ where

$$
y'=f(y)=y(3-y) \Rightarrow f'(y)=3-2y
$$

If we set $y=0$, $f'(0)=3-0=3>0$. If $f'(y*)>0$, then the equilibrium $y*$ is unstable (near solutions go away).

If we set $y=3$, $f'(3)=3-6=-3<0$. If $f'(y*)<0$, then the equilibrium $y*$ is asintotically stable (near solutions get close).

**b)** $y' = y^2 - 4$

Let's equalize $y^2-4=0$, so the equilibrium solutions are $y=2$ and $y=-2$, so we use the derivative criteria of $f(y)$ where

$$
y'=f(y)=y^2-4 \Rightarrow f'(y)=2y
$$

If we set $y=-2$, $f'(-2)=2(-2)=-4<0$. If $f'(y*)<0$, then the equilibrium $y*$ is asintotically stable (near solutions get close).

If we set $y=2$, $f'(2)=2(2)=4>0$. If $f'(y*)>0$, then the equilibrium $y*$ is unstable (near solutions get away).

---

## **Exact Equations**

---

Determine whether each equation is exact. If exact, solve it:  

**a)** $(3x^2 + 2y)dx + (2x + 4y^3)dy = 0$

$$
\begin{align*}
M(x,y) = 3x^2 + 2y \Rightarrow \frac{\partial M}{\partial y} = 2    \\
N(x,y) = 2x + 4y^3 \Rightarrow \frac{\partial N}{\partial x} = 2
\end{align*}
$$

Since $\frac{\partial M}{\partial y}=\frac{\partial N}{\partial x}$, the DE is exact. Then we solve the DE, first we inegrate $M$

$$
\int M(x,y)dx = \int (3x^2+2y)dx=\int 3x^2 dx + \int 2y dx = x^3+2yx + h(y)
$$

Now we take the derivative of this result on $y$ and equalize to $N$ having

$$
\begin{align*}
\frac{d}{dy}(x^3+2yx+h(y))=N(x,y)=2x+4y^3 \\
\Rightarrow 2x + h'(y)=2x+4y^3  \\
\Rightarrow h'(y) = 2x+4y^3-2x=4y^3
\end{align*}
$$

If we integrate $h'(y)$ on y we have that $h(y)=y^4$. Therefore the solution to the DE is $x^3+2xy+y^4=C$

**b)** $(y\cos x - 2x)dx + (\sin(x) + x^2)dy = 0$

$$
\begin{align*}
M(x,y) = y\cos x -2x \Rightarrow \frac{\partial M}{\partial y} = \cos x \\
N(x,y) = \sin(x) + x^2 \Rightarrow \frac{\partial N}{\partial x} = \cos x + 2x
\end{align*}
$$

Since $\frac{\partial M}{\partial y}\neq\frac{\partial N}{\partial x}$, the DE is not exact.

---

Find an integrating factor (if it exists) depending only on $x$ or only on $y$:  

**a)** $(2xy - y)dx + (x^2 - x)dy = 0$

$$
\begin{align*}
M(x,y) = 2xy - y \Rightarrow \frac{\partial M}{\partial y} = 2x - 1  \\
N(x,y) = x^2 - x \Rightarrow \frac{\partial N}{\partial x} = 2x - 1
\end{align*}
$$

Since $\frac{\partial M}{\partial y}=\frac{\partial N}{\partial x}$, the DE is exact. Therefore the integrating factor is $\mu = 1$

**b)** $(y + x e^{xy})dx + (x + y e^{xy})dy = 0$

$$
\begin{align*}
M(x,y) = y + x e^{xy} \Rightarrow \frac{\partial M}{\partial y} = 1 + x^2 e^{xy}    \\
N(x,y) = x + y e^{xy} \Rightarrow \frac{\partial N}{\partial x} = 1 + y^2 e^{xy}
\end{align*}
$$

Since $\frac{\partial M}{\partial y}\neq\frac{\partial N}{\partial x}$, the DE is not exact. 
Now we have to prove either there exist an integrating factor dependant on $x$ or dependant on $y$. However
- If $\frac{M_y - N_x}{N}=f(x)\Rightarrow \mu = \mu(x)$
- If $\frac{N_x - M_y}{M}=g(y)\Rightarrow \mu = \mu(y)$

Then we calculate $M_y - N_x = (1 + x^2 e^{xy}) - (1 + y^2 e^{xy}) = (x^2 - y^2)e^{xy}$, and now we test first $\mu(x)$

$$
\frac{M_y - N_x}{N} = \frac{(x^2 - y^2)e^{xy}}{x + y e^{xy}}
$$

However, it still depends on both, testing on $\mu(y)$ we have a similar situation, so there is no integrating factor that depends only on either $x$ or $y$

---

## **Linear First‑Order Equations**

---

Solve using the integrating factor method:  

**a)** $y' + 3y = e^{-x}$

Since the equation matches the general form $P(x) = 3$ and $Q(x) = e^{-x}$, then the integrating factor has the form:

$$
\begin{align*}
\mu(x) = e^{\int P(x)dx} \\
\Rightarrow \mu(x) = e^{\int 3dx} \\
\Rightarrow \mu(x) = e^{3x}
\end{align*}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)y'+3(\mu(x))y = \mu(x)e^{-x}
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)y)' = \mu(x)e^{-x} \\
\Rightarrow \left(e^{3x}y\right)' = e^{3x}e^{-x} \\
\Rightarrow \left(e^{3x}y\right)' = e^{2x}
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(e^{3x}y\right)' =  \int e^{2x} \\
\Rightarrow e^{3x}y = \frac{1}{2}e^{2x} + C \\
\Rightarrow y = \frac{e^{-x}}{2} + Ce^{-3x}
\end{align*}
$$

**b)** $y' - \frac{2}{x}y = x^3$

Since the equation matches the general form $P(x) = -\frac{2}{x}$ and $Q(x) = x^3$, then the integrating factor has the form:

$$
\begin{align*}
\mu(x) = e^{\int P(x)dx} \\
\Rightarrow \mu(x) = e^{\int -\frac{2}{x}dx} \\
\Rightarrow \mu(x) = e^{-2ln(x)} = x^{-2}
\end{align*}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)y'-\frac{2}{x}(\mu(x))y = \mu(x)x^3
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)y)' = \mu(x)x^3 \\
\Rightarrow \left(x^{-2} y\right)' = x^{-2} x^3 \\
\Rightarrow \left(x^{-2}y\right)' = x
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(x^{-2} y\right)' =  \int x \\
\Rightarrow x^{-2} y = \frac{x^{2}}{2} + C \\
\Rightarrow y = \frac{x^4}{2} + Cx^{2}
\end{align*}
$$

**c)** $y' + y\tan(x) = \sin(x)$

Since the equation matches the general form $P(x) = \tan(x)$ and $Q(x) = \sin(x)$, then the integrating factor has the form:

$$
\begin{align*}
\mu(x) = e^{\int P(x)dx} \\
\Rightarrow \mu(x) = e^{\int \tan(x) dx} \\
\Rightarrow \mu(x) = e^{-\ln(\cos x)} = \sec(x)
\end{align*}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)y'+\tan(x)(\mu(x))y = \mu(x)\sin(x)
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)y)' = \mu(x)\sin(x) \\
\Rightarrow \left(\sec(x) y\right)' = \sec(x) \sin(x) \\
\Rightarrow \left(\sec(x) y\right)' = \tan(x)
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(\sec(x) y\right)' = \int \tan(x) \\
\Rightarrow \sec(x) y = -\ln(\cos x) + C \\
\Rightarrow y = -\frac{\ln(\cos x)}{\sec(x)} + C\cos x
\end{align*}
$$

---

Solve the IVPs:  

**a)** $y' + 4y = 8; y(0)=1$

Since the equation matches the general form $P(x) = 4$ and $Q(x) = 8$, then the integrating factor has the form:

$$
\begin{align*}
\mu(x) = e^{\int P(x)dx} \\
\Rightarrow \mu(x) = e^{\int 4 dx} \\
\Rightarrow \mu(x) = e^{4x}
\end{align*}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)y'+4(\mu(x))y = \mu(x)8
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)y)' = 8\mu(x) \\
\Rightarrow \left(e^{4x} y\right)' = 8e^{4x} \\
\Rightarrow \left(e^{4x} y\right)' = 8e^{4x}
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(e^{4x} y\right)' = \int 8e^{4x} \\
\Rightarrow e^{4x} y = 2e^{4x} + C \\
\Rightarrow y = 2 + Ce^{-4x}
\end{align*}
$$

Since we have $y(0)=1$, then $y(0) = 2 + Ce^{0} = 1 \Rightarrow 2 + C = 1 \Rightarrow C=-1$. Therefore the solution of the IVP is $y = 2 - e^{-4x}$.

The equation has a stable equilibrium in $y=2$.

**b)** $y' - \frac{1}{x}y = x,\; y(1)=2$

Since the equation matches the general form $P(x) = -\frac{1}{x}$ and $Q(x) = x$, then the integrating factor has the form:

$$
\begin{align*}
\mu(x) = e^{\int P(x)dx} \\
\Rightarrow \mu(x) = e^{\int -\frac{1}{x} dx} \\
\Rightarrow \mu(x) = e^{-\ln x} = x^{-1}
\end{align*}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)y'-\frac{1}{x}(\mu(x))y = \mu(x)x
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)y)' = x\mu(x) \\
\Rightarrow \left(x^{-1} y\right)' = 1 \\
\Rightarrow \left(x^{-1} y\right)' = 1
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(x^{-1} y\right)' = \int 1 \\
\Rightarrow x^{-1} y = x + C \\
\Rightarrow y = x^{2} + Cx
\end{align*}
$$

Since we have $y(1)=2$, then $y(1) = 1^{2} + C = 2 \Rightarrow 1 + C = 2 \Rightarrow C=1$. Therefore the solution of the IVP is $y = x^{2} + x$.

---

## **Substitution Methods**

### **Homogeneous**

---

Solve:  

**a)** $y' = \frac{x+y}{x-y}$

Let's substitute $y = vx, \quad y' = v + xv'$

$$
v + xv' = \frac{x(v+1)}{x(1-v)} \Rightarrow xv' = \frac{x(v+1)-xv(1-v)}{x(1-v)}= \frac{(v+1)+(v^2 - v)}{1-v}=\frac{v^2+1}{1-v} \Rightarrow v' = \frac{1}{x}\frac{v^2 +1}{1-v}
$$

We then make $v' = \frac{dv}{dx}$ and

$$
\frac{1-v}{v^2 +1}dv =\frac{dx}{x}
$$

So, if we split the equation we have that $\int \frac{dx}{x}=\ln x$, on the other side:

$$
\int \frac{1-v}{v^2 +1}dv=\int\frac{dv}{v^2 +1}-\int\frac{vdv}{v^2 +1}
$$

From Calculus we know that $\int\frac{dv}{v^2 +1}= \arctan(v)$ and let $u=v^2 +1$, so $du=2vdv\Rightarrow vdv=\frac{du}{2}$, then

$$
\begin{align*}
\int \frac{1-v}{v^2 +1}dv = \arctan(v)- \frac{1}{2}\\
\int\frac{du}{u}=\arctan(v)-\frac{1}{2}\ln(u) \\
=\arctan(v)-\frac{1}{2}\ln(v^2 +1)
\end{align*}
$$

So in the end we have the following equation

$$
\arctan(v)-\frac{1}{2}\ln(v^2 +1) =\ln(x) + C
$$

Considering $y=vx\Rightarrow v=\frac{y}{x}$, we substitute the value of $v$

$$
\arctan(\frac{y}{x})-\frac{1}{2}\ln(\frac{y}{x}^{2} +1) =\ln(x) + C
$$

By properties of $\ln$

$$
\ln(\frac{y}{x}^{2} +1)=\ln(\frac{x^2 + y^2}{x^2})=\ln(x^2 + y^2)-\ln(x^2)
$$

Therefore

$$
\begin{align*}
\arctan(\frac{y}{x})-\frac{1}{2}\left(\ln(x^2 + y^2)-\ln(x^2)\right) \\
= \arctan(\frac{y}{x})-\frac{1}{2}\ln(x^2 + y^2)+\frac{1}{2}\ln(x^2) \\
= \arctan(\frac{y}{x})-\frac{1}{2}\ln(x^2 + y^2)+\frac{1}{2}2\ln(x) \\
= \arctan(\frac{y}{x})-\frac{1}{2}\ln(x^2 + y^2)+\ln(x) \\
=\ln(x) + C
\end{align*}
$$

Finally having

$$
\arctan(\frac{y}{x})-\frac{1}{2}\ln(x^2 + y^2)= C
$$

Which is a valid form for an implicit solution

**b)** $y' = \frac{y}{x} + \frac{x}{y}$

Let's substitute $y = vx, \quad y' = v + xv'$

$$
\begin{align*}
v + xv' = \frac{vx}{x} + \frac{x}{vx} \\
\Rightarrow xv' = v+\frac{1}{v}-v=\frac{1}{v}   \\
\Rightarrow v'=\frac{1}{vx}
\end{align*}
$$

We then make $v' = \frac{dv}{dx}$ and

$$
vdv =\frac{dx}{x}
$$

So, if we split the equation we have that $\int \frac{dx}{x}=\ln x$, on the other side:

$$
\int vdv=\frac{v^2}{2}
$$

So in the end we have the following equation

$$
\frac{v^2}{2}=\ln(x) + C
$$

Considering $y=vx\Rightarrow v=\frac{y}{x}$, we substitute the value of $v$

$$
\frac{1}{2}\left(\frac{y}{x}\right)^2=\ln(x) + C
$$

where

$$
C = \frac{1}{2}\left(\frac{y}{x}\right)^2 - \ln(x)
$$

Which is a valid form for an implicit solution

---

### **Bernoulli**

---

Solve:  

**a)** $y' + y = y^3$

From Bernoulli we use the substitution $v=y^{1-n}=y^{1-3}=y^{-2} \Rightarrow v' = -\frac{2}{y^3}y'  \Rightarrow y' = -\frac{y^3 v'}{2}=-\frac{(v^{-1/2})^3 v'}{2}=-\frac{v^{-3/2} v'}{2}$ then we have

$$
-\frac{v^{-3/2} v'}{2} + v^{-1/2}=v^{-3/2}
$$

Then we dvide the equation by $-v^{-3/2}$ having

$$
\frac{v'}{2} - v= -1 \Rightarrow v' - 2v = -2
$$

This last equation can be solved using the integrating factor with $P(x)=-2$ and $Q(x)=-2$. Now we calculate the integrating factor:

$$
\mu(x) = e^{\int P(x)dx}=e^{\int -2dx}=e^{-2x}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)v'-2(\mu(x))v = -2\mu(x)
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)v)' = -2\mu(x) \\
\Rightarrow \left(e^{-2x}v\right)' = -2e^{-2x} 
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(e^{-2x}v\right)' = \int -2e^{-2x} \\
\Rightarrow e^{-2x}v = e^{-2x} + C \\
\Rightarrow v = 1 + Ce^{2x}
\end{align*}
$$

Then we substitute the value of $v=y^{-2}$ having

$$
\begin{align*}
y^{-2} = 1 +Ce^{2x}    \\
\Rightarrow y = \left(1 +Ce^{2x}\right)^{-1/2}
\end{align*}
$$

**b)** $y' - 2y = 3y^{-1}$

From Bernoulli we use the substitution $v=y^{1-n}=y^{1-(-1)}=y^{2} \Rightarrow v' = 2yy'  \Rightarrow y' = \frac{v'}{2\sqrt(v)}$ then we have

$$
\frac{v'}{2\sqrt(v)} - 2\sqrt(v) = \frac{3}{\sqrt(v)}
$$

Then we multiply the equation by $\sqrt(v)$ having

$$
\frac{v'}{2} - 2v = 3,\quad v' - 4v = 6 
$$

This last equation can be solved using the integrating factor with $P(x)=-4$ and $Q(x)=6$. Now we calculate the integrating factor:

$$
\mu(x) = e^{\int P(x)dx}=e^{\int -4dx}=e^{-4x}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)v'-4(\mu(x))v = 6\mu(x)
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)v)' = 6\mu(x) \\
\Rightarrow \left(e^{-4x}v\right)' = 6e^{-4x}
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(e^{-4x}v\right)' = \int 6e^{-4x} \\
\Rightarrow e^{-4x}v = -\frac{3}{2}e^{-4x} + C \\
\Rightarrow v = -\frac{3}{2} + Ce^{4x}
\end{align*}
$$

Then we substitute the value of $v=y^{2}$ having

$$
\begin{align*}
y^{2} = -\frac{3}{2} +Ce^{4x}    \\
\Rightarrow y = \left(-\frac{3}{2} +Ce^{4x}\right)^{1/2}
\end{align*}
$$

---

### **Riccati (special case)**

---

Solve the Riccati equation given a particular solution $y_p = x$:  

$$
y' = y^2 - xy + 1
$$

The Riccati form can be identified as $a(x)=1, b(x)=-x$ and $c(x)=1$, and we have the particular solution $y_p = x$, Then we apply the substitution $y = y_p + \frac{1}{v}$, where $y'=y_{p}'-\frac{v'}{v^2}= 1- \frac{v'}{v^2}$. Substituting this result in the original equation we have:

$$
\begin{align*}
v' + (2a(x)y_{p}(x)+b(x))v =-a(x)   \\
\Rightarrow v' +(2(1)x-x)v=-1   \\
\Rightarrow v' +xv =-1
\end{align*}
$$

Which can be calculated by the integrating factor using $P(x)=x$ and $Q(x)=-1$. Now we calculate the integrating factor:

$$
\mu(x) = e^{\int P(x)dx}=e^{\int xdx}=e^{\frac{x^2}{2}}
$$

Then we multiply $\mu(x)$ to the entire equation

$$
\mu(x)v'+x(\mu(x))v = -\mu(x)
$$

We recognize the derivative as:

$$
\begin{align*}
(\mu(x)v)' = -\mu(x) \\
\Rightarrow \left(e^{\frac{x^2}{2}}v\right)' = -e^{\frac{x^2}{2}}
\end{align*}
$$

Then we integrate on x, having

$$
\begin{align*}
\int \left(e^{\frac{x^2}{2}}v\right)' = \int -e^{\frac{x^2}{2}}    \\
\Rightarrow e^{\frac{x^2}{2}}v = \int -e^{\frac{x^2}{2}} + C \\
\Rightarrow v = (E(x) + C)e^{-\frac{x^2}{2}}
\end{align*}
$$

where $E(x)=\int -e^{\frac{x^2}{2}}$. Then we substitute the value of $v=\frac{1}{y-y_p}$ having

$$
\begin{align*}
y-y_p = \frac{e^{\frac{x^2}{2}}}{(E(x) + C)} \\
\Rightarrow y = \frac{e^{\frac{x^2}{2}}}{(E(x) + C)} + y_p \\
\Rightarrow y = \frac{e^{\frac{x^2}{2}}}{(E(x) + C)} + x \\
\end{align*}
$$

---

### **Clairaut**

---

Solve the Clairaut equation:  

$$
y = xy' + (y')^2
$$

Using Clairaut, we identify $f(y')=(y')^2$, So, the solution will have the form

$$
y=Cx + C^2
$$

If we derive respect of C, we have

$$
x+2C = 0,\quad C=-\frac{x}{2}
$$

Substituting in the first equation

$$
y=-x\frac{x}{2}+\left(-\frac{x}{2}\right)^{2}=-\frac{x^{2}}{2}+\frac{x^{2}}{4}=-\frac{x^{2}}{4}
$$

---

# **Higher‑Order Linear Differential Equations**

---

## **Homogeneous with Constant Coefficients**

---

Solve:  

**a)** $y'' - 5y' + 6y = 0$

We take the characteristic equation as

$$
r^2 -5r +6=0
$$

where we factorize $r=3$ and $r=2$ as solutions.
Therefore, the solution is

$$
y = C_1 e^{3x} + C_2 e^{2x}
$$

**b)** $y'' + 4y = 0$

We take the characteristic equation as

$$
\begin{align*}
r^2 + 4 =0 \\
\Rightarrow r=\pm 2i
\end{align*}
$$

Then we have the roots $r=2i$ and $r=-2i$

$$
y = C_1 \cos{(2x)} + C_2 \sin{(2x)}
$$

**c)** $y''' - 3y'' + 3y' - y = 0$

We take the characteristic equation as

$$
\begin{align*}
r^3 -3r^2 + 3r -1 = 0 \\
\Rightarrow (r-1)^3 = 0
\end{align*}
$$

Then we have the roots $r=1$

$$
y = C_1 e^{x} + C_2 xe^{x} + C_3 x^2 e^{x}
$$

---

Solve the IVPs:  
**a)** $y'' + y = 0; y(0)=2,\; y'(0)=1$

We take the characteristic equation as

$$
\begin{align*}
r^2 + 1 = 0 \\
\Rightarrow r = \pm i
\end{align*}
$$

Then we have the roots $r=\pm i$.

$$
y = C_1\cos{(x)} + C_2\sin{(x)}
$$

Remembering the IVP $y(0)=2,\; y'(0)=1$

$$
y(0) = C_1\cos{(0)} + C_2\sin{(0)} = C_1 = 2
$$

If we calculate the derivative of the solution we have 

$$
\begin{align*}
y'(x) = -C_1\sin{(x)} + C_2\cos{(x)} \\
\Rightarrow y'(0) = -C_1\sin{(0)} + C_2\cos{(0)}=1 \\
\Rightarrow C_2 = 1
\end{align*}
$$

Therefore the solution to the equation is

$$
y = 2\cos{(x)} + \sin{(x)}
$$

**b)** $y'' - 4y' + 4y = 0,\; y(0)=0,\; y'(0)=3$

We take the characteristic equation as

$$
\begin{align*}
r^2 - 4r + 4 = 0 \\
\Rightarrow (r-2)^2 = 0
\end{align*}
$$

Then we have the roots $r=2$

$$
y = C_1 e^{2x} + C_2 xe^{2x}
$$

Remembering the IV $y(0)=0$

$$
y(0) = C_1 e^{2(0)} + C_2 (0)e^{2(0)} = C_1 = 0
$$

If we substitute the value of $C_1$ in the solution $y$ we have

$$
y(x) = C_2 xe^{2x}
$$

If we calculate the derivative of the solution we have 

$$
\begin{align*}
y'(x) = C_2\left(e^{2x} + 2xe^{2x}\right) \\
\Rightarrow y'(0) = C_2\left(e^{2(0)} + 2(0)e^{2(0)}\right) = 3    \\
\Rightarrow C_2 = 3
\end{align*}
$$

Finally we have $C_2 = 3$.
Therefore the solution to the equation is

$$
y = 3xe^{2x}
$$

---

## **Nonhomogeneous Equations**

### **Undetermined Coefficients**

Solve:  

**a)** $y'' + y = \sin(x)$

First we solve the homogeneous part

$$
y'' + y = 0
$$

Thus we take the caracteristic equation

$$
r^2 + 1 = 0
$$

Where $r = \pm i$ then, the solution takes the form

$$
y_h=C_1\cos(x)+C_2\sin(x)
$$

Since the non-homogeneous part is $\sin(x)$ we should find a solution with it, but that solution is already considered in $y_h$, then we take

$$
y_p = x(A\cos(x)+B\sin(x))
$$

Then we derivate $y_p$

$$
\begin{align*}
y_{p}' = A\cos(x) + B\sin(x)+ x(B\cos(x)-A\sin(x))  \\
y_{p}'' = B\cos(x) - A\sin(x) +B\cos(x) - A\sin(x) - x(A\cos(x) + B\sin(x)) = 2B\cos(x)-2A\sin(x)-x(A\cos(x)+B\sin(x))
\end{align*}
$$

Substituting in the original equation we have

$$
\begin{align*}
y''+ y=\sin(x)  \\
\Rightarrow 2B\cos(x)-2A\sin(x)-x(A\cos(x)+B\sin(x)) + x(A\cos(x)+B\sin(x))=\sin(x) \\
\Rightarrow 2B\cos(x)-2A\sin(x)=1*\sin(x) +0*\cos(x)    \\
\end{align*}
$$

Where we have the following equations system

$$
\begin{align*}
-2A = 1 \Rightarrow A=-\frac{1}{2}  \\
2B = 0 \Rightarrow B = 0
\end{align*}
$$

Therefore, the final particular solution is

$$
y_p = x(A\cos(x) + B\sin(x))= x(-\frac{1}{2}\cos(x))=-\frac{1}{2}x\cos(x)
$$

Finally the General Solution is 

$$
y=C_1\cos(x)+C_2\sin(x)-\frac{1}{2}x\cos(x)
$$

**b)** $y'' - 3y' + 2y = e^{2x}$

First we solve the homogeneous part

$$
y'' - 3y' + 2y = 0
$$

Thus we take the caracteristic equation

$$
r^2 - 3r + 2 = 0
$$

Where $r = 2$ and $r = 1$ then, the solution takes the form

$$
y_h=C_1e^{2x}+C_2e^{x}
$$

Since the non-homogeneous part is $e^{2x}$ we should find a solution with it, but that solution is already considered in $y_h$, then we take

$$
y_p = Ax(e^{2x})
$$

Then we derivate $y_p$

$$
\begin{align*}
y_{p}' = Ae^{2x} + 2Axe^{2x} \\
y_{p}'' = 2Ae^{2x} + 2A\left[e^{2x} + 2xe^{2x}\right] = 4Ae^{2x}+ 4Axe^{2x}
\end{align*}
$$

Substituting in the original equation we have

$$
\begin{align*}
y'' - 3y' + 2y = e^{2x} \\
\Rightarrow 4Ae^{2x} + 4Axe^{2x} - 3Ae^{2x} - 6Axe^{2x} + 2Axe^{2x} = e^{2x}  \\
\Rightarrow Ae^{2x}=e^{2x}   \\
\Rightarrow A=1
\end{align*}
$$

Meaning the $y_p$ solution is right

Finally the General Solution is 
$$
y=y_h + y_p = C_1e^{2x}+C_2e^{x} + xe^{2x}
$$

**c)** $y'' + 4y = 3x^2$

First we solve the homogeneous part

$$
y'' + 4y = 0
$$

Thus we take the caracteristic equation

$$
r^2 + 4 = 0
$$

Where $r = 0 \pm 2i$ then, the solution takes the form

$$
y_h=C_1\sin(2x)+C_2\cos(2x)
$$

Since the RHS is $3x^2$
Then a candidate for the solution is 

$$
y_p=ax^2+bx+c
$$

We take out the derivatives

$$
\begin{align*}
y_{p}' = 2ax +b \\
y_{p}'' = 2a
\end{align*}
$$

We substitute it in the equation

$$
\begin{align*}
2a +4(ax^{2}+bx+c)=3x^2 \\
\Rightarrow 2a +4ax^2 +4bx +4c = 3x^2
\end{align*}
$$

so we have the following system

$$
\begin{align*}
4a = 3 \Rightarrow a=\frac{3}{4}    \\
4b=0 \Rightarrow b=0    \\
2a + 4c = 0 \Rightarrow \frac{3}{2}+4c=0 \Rightarrow c=-\frac{3}{8}
\end{align*}
$$

Therefore, the final particular solution is

$$
y_p = \frac{3}{4}x^2 -\frac{3}{8}
$$

Finally the General Solution is 

$$
y=C_1\sin{(2x)}+C_2\cos{(2x)}+\frac{3}{4}x^2 -\frac{3}{8}
$$

---

### **Annihilator Method**

Solve:  

**a)** $y'' - y = e^{x} + x$  

First we identify the annihilator $A=D^2(D -1)$.
Then we apply it in the ODE

$$
A(D)L(D)y = 0 \Rightarrow (D-1)D^2 (D^2 - 1)y=0
$$

Having the following characteristic equation:

$$
(D^2 - 1)(D - 1)D^2 = (D -1)(D+1)(D-1)D^2 = 0
$$

The roots we can see in that equation are $r = 1$ with multiplicity 2, $r = -1$ and $r = 0$ with multiplicity 2. So the general solution has the form.

$$
y = (C_1 +C_2 x)e^{x} + C_3 e^{-x} + C_4 + C_5 x
$$

which we can identify the homogeneous solution as

$$
y_c = C_1 e^{x} + C_3 e^{-x}
$$

and the particular solution

$$
y_p = C_2 xe^{x} + C_4 + C_5 x
$$

Since we have no Initial Values $y_c$ constants remain free, however we must calculate $y_p$ constants. Let

$$
\begin{align*}
y_p=Axe^{x} + B + Ex    \\
y_p'=Ae^{x} +Axe^{x} + E = Ae^{x}(x+1) + E \\
y_p''=Ae^{x}(x+1)+Ae^{x}=Ae^{x}(x+2)
\end{align*}
$$

Substituting in the original equation we have

$$
\begin{align*}
y_p'' - y_p = Ae^{x}(x+2) - Axe^{x} - B - Ex    \\
\Rightarrow 2Ae^{x} - B - Ex = e^{x} + x    \\
\Rightarrow 2A=1\rightarrow\quad A=\frac{1}{2}  \\
\Rightarrow B=0 \\
\Rightarrow E=-1
\end{align*}
$$

Therefore the general solution is

$$
y=C_{1}e^{x}+C_{3}e^{-x}+\frac{1}{2}xe^{x}- x
$$

**b)** $y''' = \sin{(x)}$

Considering $g(x)=\sin{(x)}$, we propose the anihiliator $D^2 + 1$. Then we apply it in the ODE

$$
A(D)L(D)y = 0 \Rightarrow (D^2+1)(D^3)y=0
$$

Having the following characteristic equation:

$$
(D^2+1)(D^3) = 0
$$

The root we can see in that equation is $r = 0$ with multiplicity 3, and $r = \pm i$. So the general solution has the form.

$$
y = C_1 + C_2 x + C_3 x^{2} + C_4\cos{(x)} + C_5\sin{(x)}
$$

which we can identify the homogeneous solution as

$$
y_c = C_1 + C_2 x + C_3 x^{2}
$$

and the particular solution

$$
y_p = C_4\cos{(x)} + C_5\sin{(x)}
$$

Having $y_p$, we derivate for substitution in the original problem. So, let

$$
\begin{align*}
y_p = A\cos{(x)} + B\sin{(x)}   \\
y_p' =-A\sin{(x)} + B\cos{(x)}   \\
y_p'' = -A\cos{(x)} - B\sin{(x)}    \\
y_p''' = A\sin{(x)} - B\cos{(x)} 
\end{align*}
$$

Then

$$
\begin{align*}
y_p'''= A\sin{(x)} - B\cos{(x)} = \sin{(x)} \\
\Rightarrow A = 1   \\
\Rightarrow B = 0
\end{align*}
$$

Therefore, the general solution is

$$
y = C_{1} + C_{2}x + C_{3}x^{2} + \cos{(x)}
$$

---

### **Variation of Parameters**

Solve:

**a)** $y'' + y = \sec(x)$

We start from the auxiliar equation $m^2+1=0$, where we have the roots $m = \pm i$ so $y_c = C_1 \cos(x) + C_2 \sin(x)$. Here we identify $y_1 = \cos(x)$ and $y_2 = \sin(x)$, then we calculate the Wronkskian matrix

$$
W(\cos(x), \sin(x)) =
\left|
\begin{matrix}
\cos(x) & \sin(x) \\
-\sin(x) & \cos(x)
\end{matrix}
\right|
= \cos^{2}(x)+\sin^{2}(x) = 1
$$

and since $f(x) = \sec(x)$, we have

$$
W_1 =
\left|
\begin{matrix}
0 & \sin(x) \\
\sec(x) & \cos(x)
\end{matrix}
\right|
= - \tan(x)
$$

and

$$
W_2 =
\left|
\begin{matrix}
\cos(x) & 0 \\
-\sin(x) & \sec(x)
\end{matrix}
\right|
= 1
$$

where

$$
\begin{align*}
u_1' = \frac{W_1}{W} = -\frac{\tan(x)}{1}=-\tan(x) \\
\Rightarrow u_1 = \int (-\tan(x))dx \\
= \ln(\cos(x)) + C
\end{align*}
$$

and

$$
\begin{align*}
u_2' = \frac{W_2}{W} = \frac{1}{1} = 1 \\
\Rightarrow u_2 = \int dx = x
\end{align*}
$$

Then

$$
y_p = u_1 y_1 + u_2 y_2 = \ln(cos(x))\cos(x) + x\sin(x)
$$

And finally

$$
y = C_1\cos(x) + C_2\sin(x) + \ln(cos(x))\cos(x) + x\sin(x)
$$

**b)** $y'' - y = \frac{1}{x}$

We start from the auxiliar equation $m^2-1=0$, where we have the roots $m = \pm 1$ so $y_c = C_1 e^{x} + C_2 e^{-x}$. Here we identify $y_1 = e^{x}$ and $y_2 = e^{-x}$, then we calculate the Wronkskian matrix

$$
W(e^{x}, e^{-x}) =
\left|
\begin{matrix}
e^{x} & e^{-x} \\
e^{x} & -e^{-x}
\end{matrix}
\right|
= -1 - 1 = -2
$$

and since $f(x) = \frac{1}{x}$, we have

$$
W_1 =
\left|
\begin{matrix}
0 & e^{-x} \\
\frac{1}{x} & -e^{-x}
\end{matrix}
\right|
= -\frac{1}{x}e^{-x}
$$

and

$$
W_2 =
\left|
\begin{matrix}
e^{x} & 0 \\
e^{x} & \frac{1}{x}
\end{matrix}
\right|
= \frac{1}{x}e^{x}
$$

where

$$
\begin{align*}
u_1' = \frac{W_1}{W} = \frac{\frac{1}{x}e^{-x}}{2}=\frac{1}{2x}e^{-x} \\
\Rightarrow u_1 = \int \frac{1}{2x}e^{-x}dx = F_1(x) + C
\end{align*}
$$

We recognize the exponential integral $Ei$, so we leave it as is.

$$
\begin{align*}
u_2' = \frac{W_2}{W} = \frac{\frac{1}{x}e^{x}}{-2} = -\frac{1}{2x}e^{x} \\
\Rightarrow u_2 = -\int \frac{1}{2x}e^{x}dx = F_2(x) + C
\end{align*}
$$

Then

$$
y_p = u_1 y_1 + u_2 y_2 = F_1(x) e^{x} + F_2(x) e^{-x}
$$

And finally

$$
y = C_1e^{x} + C_2e^{-x} + F_1(x) e^{x} + F_2(x) e^{-x}
$$

---

## **Cauchy–Euler**

Solve:

**a)** $x^2 y'' + xy' - y = 0$

For this exercise we try $y=x^{r}$, then we will calculate the derivatives

$$
\begin{align*}
y' = rx^{r-1}   \\
y'' = r(r-1)x^{r-2}
\end{align*}
$$

Then we substitute in the DE

$$
\begin{align*}
x^{2}r(r-1)x^{r-2} + xrx^{r-1} - x^{r} = 0 \\
\Rightarrow r(r-1)x^{r} + rx^{r} -x^{r}=0   \\
\Rightarrow x^{r}[r(r-1)+r-1] = 0   \\
\Rightarrow r^2 - r + r -1 = 0  \\
\Rightarrow r^2 -1 = 0  \\
\Rightarrow r = \pm 1
\end{align*}
$$

Therefore the general solution is $y = C_1 x^{-1} + C_2 x$

**b)** $x^2 y'' - 3xy' + 5y = x^3$

To solve this, we first look at the homogeneous part of the equation such

$$
x^2 y'' - 3xy' + 5y = 0
$$

Let $y = x^{r}, y' = rx^{r-1}, y''= r(r-1)x^{r-2}$, and then substitute in the equation

$$
\begin{align*}
x^{2}r(r-1)x^{r-2} -3xrx^{r-1} + 5x^{r} = 0 \\
\Rightarrow r(r-1) - 3r + 5 = 0 \\
\Rightarrow r^{2} - r - 3r + 5 = 0 \\
\Rightarrow r^{2} - 4r + 5 = (r - (2+i))(r - (2-i))=0
\end{align*}
$$

So we have a solution $y= C_{1}x^{2}\cos{(\ln{(x)})} + C_{2}x^{2}\sin{(\ln{(x)})}$.

Since RHS is $x^{3}$, we try $y_p = Ax^{3}$, $y' = 3Ax^{2}, y'' = 6Ax$ and substitute in the equation

$$
\begin{align*}
x^{2}(6Ax)-3x(3Ax^{2})+5(Ax^{3}) = x^{3}    \\
\Rightarrow 6Ax^{3}-9Ax^{3}+5Ax^{3}=x^{3}   \\
\Rightarrow 2Ax^{3}=x^{3}   \\
\Rightarrow (2A)=1  \\
\Rightarrow A=\frac{1}{2}   
\end{align*}
$$

Then $y_p = \frac{1}{2}x^{3}$ and $y=C_{1}x^{2}\cos{(\ln{(x)})} + C_{2}x^{2}\sin{(\ln{(x)})} + \frac{1}{2}x^{3}$

---

# **Nonlinear Differential Equations**

Solve the autonomous equations and classify equilibria:  

**a)** $y' = y^2 - y$

We have then

$$
y' = y(y - 1)
$$

This equation is separable perse, so we can re-write the equation as:

$$
\begin{align*}
\frac{dy}{dx} = y(y-1)  \\
\Rightarrow \frac{dy}{y(y-1)} = dx
\end{align*}
$$

Then, we integrate the equation

$$
\int \frac{dy}{y(y-1)} = \int dx = x
$$

To integrate the first element of the equation we use the method of partial fractions, thus:

$$
\frac{1}{y(y-1)} = \frac{A}{y} + \frac{B}{y-1}
$$

Solving we have

$$
1 = A(y-1) + By = Ay - A + B \Rightarrow \left(\begin{matrix}
A + B = 0 \\
-A = 1
\end{matrix}\right)
$$

$\Rightarrow A=-1$ y $B=1$. Therefore:

$$
\frac{1}{y(y-1)} = -\frac{1}{y} + \frac{1}{y-1}
$$

Thus, the integral has the following form

$$
\begin{align*}
\int \left(-\frac{1}{y} + \frac{1}{y-1}\right)dy = \int dx   \\
\Rightarrow -\ln{y}+\ln{y-1} = x + C    \\
\Rightarrow \ln{\frac{y-1}{y}} = x + C
\end{align*}
$$

If we apply exponential function to the equation, we have:

$$
\begin{align*}
\frac{y-1}{y} = e^{x + C} = Ce^{x}   \\
1-\frac{1}{y} = Ce^{x}   \\
\frac{1}{y} = 1 - Ce^{x}   \\
y = \frac{1}{1-Ce^{x}}
\end{align*}
$$

To finish this exercise let $f(y)=y^{2}-y$, then $f'(y)=2y-1$, we see that the equilibrium are $y=0$ and $y=1$ so $f'(0)=-1 < 0$ and $f'(1)=1>0$, which means that for $y=0$ is asintotically stable and for $y=1$ is unstable.

**b)** $y' = y(4 - y^2)$

This equation is separable perse, so we can re-write the equation as:

$$
\begin{align*}
\frac{dy}{dx} = y(4 - y^2)  \\
\Rightarrow \frac{dy}{y(4 - y^2)} = dx
\end{align*}
$$

Then, we integrate the equation

$$
\int \frac{dy}{y(4 - y^2)} = \int dx
$$

To integrate the first element of the equation we use the method of partial fractions, thus:

$$
\frac{1}{y(4 - y^2)} = \frac{1}{y(2+y)(2-y)} = \frac{A}{y} + \frac{B}{2 + y} + \frac{C}{2-y}
$$

Solving we have

$$
1 = A(2+y)(2-y) + By(2-y) + Cy(2+y) = 4A-Ay^2 + 2By - By^2 + 2Cy + Cy^2 \Rightarrow \left(\begin{matrix}
-A - B + C = 0 \\
2B + 2C = 0 \\
4A = 1
\end{matrix}\right)
$$

$\Rightarrow A=\frac{1}{4}$, $C=\frac{1}{8}$ y $B=-\frac{1}{8}$. Therefore:

$$
\frac{1}{y(4-y^2)} = \frac{1}{4y} - \frac{1}{8(2+y)} + \frac{1}{8(2-y)}
$$

Thus, the integral has the following form

$$
\begin{align*}
\int \left(\frac{1}{4y} - \frac{1}{8(2+y)} + \frac{1}{8(2-y)}\right)dy = \int dx   \\
\Rightarrow \frac{1}{4}\ln{(y)}-\frac{1}{8}\ln{(2+y)}-\frac{1}{8}\ln{(2-y)} = x + C    \\
\Rightarrow \frac{1}{8}\left[2\ln{y}-\ln{(2+y)}-\ln{(2-y)}\right] = x + C    \\
\Rightarrow \frac{1}{8}\ln{\left|\frac{y^{2}}{4-y^{2}}\right|} = x + C    \\
\Rightarrow \ln{\left|\frac{y^{2}}{4-y^{2}}\right|} = 8x + 8C    \\
\Rightarrow \left|\frac{y^{2}}{4-y^{2}}\right|=e^{8C}e^{8x} \\
\Rightarrow \left|\frac{y^{2}}{4-y^{2}}\right|=Ce^{8x} \\
\Rightarrow y^{2}=\frac{4Ce^{8x}}{1+Ce^{8x}}
\end{align*}
$$

Now, let's classify the equilibriums. Let $f(y)=y(4 - y^2)$, $f'(y)=(4-y^{2})+y(-2y)=4-3y^{2}$. For $y=0$ it is unstable, and for $y=\pm 2$, is asyntotically stable.

---

Solve the nonlinear ODE:  

**a)** $y'' = y^2$

Let $v=\frac{dy}{dx}=y'$, then $y'' = \frac{dv}{dx}$

However by the chain rule:

$$
\frac{dv}{dx} = \frac{dv}{dy}\frac{dy}{dx}=\frac{dv}{dy}v
$$

So, $y'' = \frac{dv}{dy}v$

Substituting in the original equation we have

$$
v\frac{dv}{dy}=y^{2}
$$

which is a separable equation, so, we separate, having

$$
vdv=y^{2}dy
$$

Then we integrate

$$
\begin{align*}
\int vdv = \int y^{2}dy \\
\Rightarrow \frac{v^{2}}{2} = \frac{y^{3}}{3} +  C  \\
\Rightarrow v^{2}=\frac{2}{3}y^{3} + C \\
\Rightarrow v = \sqrt{\frac{2}{3}y^{3} + C}    \\
\Rightarrow y' = \sqrt{\frac{2}{3}y^{3} + C}
\end{align*}
$$

Which again is separable, so we have

$$
\begin{align*}
\frac{dy}{dx} = \sqrt{\frac{2}{3}y^{3} + C} \\
\frac{dy}{\sqrt{\frac{2}{3}y^{3} + C}} = dx
\end{align*}
$$

Then, we integrate the equation

$$
\begin{align*}
\int \frac{dy}{\sqrt{\frac{2}{3}y^{3} + C}} = \int dx   \\
\Rightarrow x = G(y) + K
\end{align*}
$$

Where G(y) is a function that represents a primitive more alike to what we are trying to calculate.


**b)** $y'' + y^3 = 0$

Let $v=\frac{dy}{dx}=y'$, then $y'' = \frac{dv}{dx}$

However by the chain rule:

$$
\frac{dv}{dx} = \frac{dv}{dy}\frac{dy}{dx}=\frac{dv}{dy}v
$$

So, $y'' = \frac{dv}{dy}v$

Substituting in the original equation we have

$$
v\frac{dv}{dy}=-y^{3}
$$

which is a separable equation, so, we separate, having

$$
vdv=-y^{3}dy
$$

Then we integrate

$$
\begin{align*}
\int vdv = \int -y^{3}dy \\
\Rightarrow \frac{v^{2}}{2} = -\frac{y^{4}}{4} +  C  \\
\Rightarrow v^{2}=-\frac{1}{2}y^{4} + C \\
\Rightarrow v = \pm\sqrt{C - \frac{1}{2}y^{4}}    \\
\Rightarrow y' = \pm\sqrt{C - \frac{1}{2}y^{4}}
\end{align*}
$$

Which again is separable, so we have

$$
\begin{align*}
\frac{dy}{dx} = \pm\sqrt{C - \frac{1}{2}y^{4}} \\
\frac{dy}{\pm\sqrt{C- \frac{1}{2}y^{4}}} = dx
\end{align*}
$$

Then, we integrate the equation

$$
\begin{align*}
\int \frac{dy}{\sqrt{C-\frac{1}{2}y^{4}}} = \int dx   \\
\Rightarrow x = G(y) + K
\end{align*}
$$

Where G(y) is a function that represents a primitive more alike to what we are trying to calculate.

---

Determine whether the following nonlinear ODEs admit closed‑form solutions:

**a)** $y' = e^{y^2}$

This equation is separable so we can re-write it as 

$$
\begin{align*}
\frac{dy}{dx} = e^{y^2} \\
\Rightarrow \frac{dy}{e^{y^2}} = dx
\end{align*}
$$

However if we integrate the equation we are going to get something without a primitive. Therefore, the solution is not closed-form

**b)** $y' = \frac{1}{1+y^4}$

This equation is separable so we can re-write it as 

$$
\begin{align*}
\frac{dy}{dx} = \frac{1}{1+y^4} \\
\Rightarrow (1+y^4)dy = dx  \\
\Rightarrow  dy +y^{4}dy = dx
\end{align*}
$$

If we integrate the equation we have

$$
\begin{align*}
\int (dy +y^{4}dy) = \int dx    \\
\Rightarrow  \int dy + \int y^{4}dy = \int dx    \\
\Rightarrow  x = y +\frac{y^{5}}{5} + C   \\
\end{align*}
$$

Therefore, solution has closed-form

---

# **Systems of Differential Equations**

---

## **Linear Systems**

**a)** Solve the system:  

$$
\mathbf{x}' = 
\begin{pmatrix}
2 & 1 \\
0 & 3
\end{pmatrix}
\mathbf{x}
$$

Since $A$ is a constant we will solve the characteristic equation

$$
\begin{align*}
\det(A-\lambda I)= 0 \\
\det\left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix}-\lambda\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)=0    \\
\Rightarrow \det\left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix}-\begin{pmatrix}
\lambda & 0   \\
0 & \lambda
\end{pmatrix}\right)=0   \\
\Rightarrow \det
\begin{pmatrix}
2-\lambda & 1   \\
0 & 3-\lambda
\end{pmatrix}=0 \\
\Rightarrow \lambda^{2} -5\lambda + 6 = 0   \\
\therefore \lambda_{1} = 3 \wedge \lambda_{2} = 2
\end{align*}
$$

Once we have identified the eigenvalues we must compute the eigenvectors.

For $\lambda_{1} = 3$

$$
\begin{align*}
\left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix} -\lambda_{1}\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)v = 0   \\
\Rightarrow \left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix} - 3\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)v = 0   \\
\Rightarrow \left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix} - \begin{pmatrix}
3 & 0   \\
0 & 3
\end{pmatrix}\right)v = 0   \\
\Rightarrow \begin{pmatrix}
-1 & 1  \\
0 & 0
\end{pmatrix}\begin{pmatrix}
v_{1}   \\
v_{2}
\end{pmatrix}=\begin{pmatrix}
0   \\
0
\end{pmatrix}   \\
\Rightarrow \begin{pmatrix}
-v_{1}+v_{2}    \\
0
\end{pmatrix}=\begin{pmatrix}
0   \\
0
\end{pmatrix}   \\
\Rightarrow v_{1}=v_{2}
\end{align*}
$$

which means any vector of the form $v=\begin{pmatrix}1  \\ 1\end{pmatrix}$ with any nonzero multiple.

For $\lambda_{2} = 2$

$$
\begin{align*}
\left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix} -\lambda_{2}\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)v = 0   \\
\Rightarrow \left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix} - 2\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)v = 0   \\
\Rightarrow \left(\begin{pmatrix}
2 & 1   \\
0 & 3
\end{pmatrix} - \begin{pmatrix}
2 & 0   \\
0 & 2
\end{pmatrix}\right)v = 0   \\
\Rightarrow \begin{pmatrix}
0 & 1  \\
0 & 1
\end{pmatrix}\begin{pmatrix}
v_{1}   \\
v_{2}
\end{pmatrix}=\begin{pmatrix}
0   \\
0
\end{pmatrix}   \\
\Rightarrow \begin{pmatrix}
v_{2}    \\
v_{2}
\end{pmatrix}=\begin{pmatrix}
0   \\
0
\end{pmatrix}   \\
\Rightarrow v_{2}=0
\end{align*}
$$

which means any vector of the form $v=\begin{pmatrix}1  \\ 0\end{pmatrix}$ is a valid eigenvector.

Now, for each real eigenvalue we will build the fundamental set of solutions, this means

$$
\begin{align*}
\lambda_{1}= 3\Rightarrow x_{1}(t)=e^{\lambda t}\begin{pmatrix}1  \\ 1\end{pmatrix}=\begin{pmatrix}e^{3t}  \\ e^{3t}\end{pmatrix} \\
\lambda_{2}= 2\Rightarrow x_{2}(t)=e^{\lambda t}\begin{pmatrix}1  \\ 0\end{pmatrix}=\begin{pmatrix}e^{2t}  \\ 0\end{pmatrix} \\
\end{align*}
$$

Finally, the general solution is:

$$
\begin{align*}
x(t) = C_{1}x_{1}(t) + C_{2}x_{2}(t)    \\
=C_{1}\begin{pmatrix}e^{3t}  \\ e^{3t}\end{pmatrix} + C_{2}\begin{pmatrix}e^{2t}  \\ 0\end{pmatrix} \\
=\begin{pmatrix}C_{1}e^{3t} + C_{2}e^{2t}  \\ C_{1}e^{3t}\end{pmatrix}
\end{align*}
$$

---

**b)** Solve the system:  

$$
\mathbf{x}' = 
\begin{pmatrix}
0 & -1 \\
1 & 0
\end{pmatrix}
\mathbf{x}
$$

Since $A$ is a constant we will solve the characteristic equation

$$
\begin{align*}
\det(A-\lambda I)= 0 \\
\det\left(\begin{pmatrix}
0 & -1   \\
1 & 0
\end{pmatrix}-\lambda\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)=0    \\
\Rightarrow \det\left(\begin{pmatrix}
0 & -1   \\
1 & 0
\end{pmatrix}-\begin{pmatrix}
\lambda & 0   \\
0 & \lambda
\end{pmatrix}\right)=0   \\
\Rightarrow \det
\begin{pmatrix}
-\lambda & -1   \\
1 & -\lambda
\end{pmatrix}=0 \\
\Rightarrow \lambda^{2} + 1 = 0   \\
\therefore \lambda_{1} = i \wedge \lambda_{2} = -i
\end{align*}
$$

Once we have identified the eigenvalues we must compute the eigenvectors.

For $\lambda_{1} = i$

$$
\begin{align*}
\left(\begin{pmatrix}
0 & -1   \\
1 & 0
\end{pmatrix} -\lambda_{1}\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)v = 0   \\
\Rightarrow \left(\begin{pmatrix}
0 & -1   \\
1 & 0
\end{pmatrix} - i\begin{pmatrix}
1 & 0   \\
0 & 1
\end{pmatrix}\right)v = 0   \\
\Rightarrow \left(\begin{pmatrix}
0 & -1   \\
1 & 0
\end{pmatrix} - \begin{pmatrix}
i & 0   \\
0 & i
\end{pmatrix}\right)v = 0   \\
\Rightarrow \begin{pmatrix}
-i & -1  \\
1 & -i
\end{pmatrix}\begin{pmatrix}
v_{1}   \\
v_{2}
\end{pmatrix}=\begin{pmatrix}
0   \\
0
\end{pmatrix}   \\
\Rightarrow \begin{pmatrix}
-iv_{1}-v_{2}    \\
v_{1}-iv_{2}
\end{pmatrix}=\begin{pmatrix}
0   \\
0
\end{pmatrix}
\end{align*}
$$

when comparing the equations we have

$$
\begin{align*}
-iv_{1}-v_{2} = 0\Rightarrow v_{2}=-iv_{1}   \\
v_{1}=1\Rightarrow v=\begin{pmatrix}1   \\ -i\end{pmatrix}
\end{align*}
$$

Then, the associated complex solution is

$$
\begin{align*}
x(t)=e^{\lambda t}\begin{pmatrix}1  \\ -i\end{pmatrix}=\begin{pmatrix}e^{it}  \\ -ie^{it}\end{pmatrix} 
\end{align*}
$$

Where $e^{it}=\cos{(t)}+i\sin{(t)}$ and the components are:

- First Component: $x_{1}(t)=e^{it}=\cos{(t)}+i\sin{(t)}$
- Second Component: $x_{2}(t)=-ie^{it}=-i\cos{(t)}+i^{2}\sin{(t)}=\sin{(t)}-i\cos{(t)}$

Splitting the solutions into the real and complex parts we have

$$
\begin{align*}
\mathbb{R}(x_{t})=\begin{pmatrix}\cos{(t)} \\ \sin{(t)}\end{pmatrix}    \\
\mathbb{C}(x_{t})=\begin{pmatrix}\sin{(t)} \\ -\cos{(t)}\end{pmatrix}
\end{align*}
$$

Finally, the general solution is:

$$
\begin{align*}
x(t) = C_{1}\mathbb{R}(x_(t)) + C_{2}\mathbb{C}(x_(t))    \\
=C_{1}\begin{pmatrix}\cos{(t)} \\ \sin{(t)}\end{pmatrix} + C_{2}\begin{pmatrix}\sin{(t)} \\ -\cos{(t)}\end{pmatrix} 
\end{align*}
$$

---

Classify the equilibrium point for each system:  

**a)**  

$$
\begin{pmatrix}
x' \\ 
y'
\end{pmatrix}
=
\begin{pmatrix}
-2 & 0 \\
0 & -3
\end{pmatrix}
\begin{pmatrix}
x \\ 
y
\end{pmatrix}
$$

First we calculate the eigenvalues

$$
\begin{align*}
\det\left(A-\lambda I\right)=0    \\
\Rightarrow \det\left(\begin{pmatrix}-2 & 0 \\ 0 & -3\end{pmatrix}-\lambda\begin{pmatrix}1 & 0 \\ 0 & 1\end{pmatrix}\right) \\
\Rightarrow \det\left(\begin{pmatrix}-2 & 0 \\ 0 & -3\end{pmatrix}-\begin{pmatrix}\lambda & 0 \\ 0 & \lambda\end{pmatrix}\right) \\
\Rightarrow \det\left(\begin{pmatrix}-2-\lambda & 0 \\ 0 & -3 - \lambda\end{pmatrix}\right) \\
\Rightarrow (-2-\lambda)(-3-\lambda)=0  \\
\Rightarrow \lambda_{1}=-2,\quad \lambda_{2}=-3
\end{align*}
$$

Since they are real and negative, equilibrium points are a stable node.

---

**b)**  

$$
\begin{pmatrix}
x' \\ 
y'
\end{pmatrix}
=
\begin{pmatrix}
1 & 4 \\
-1 & 1
\end{pmatrix}
\begin{pmatrix}
x \\ 
y
\end{pmatrix}
$$

First we calculate the eigenvalues

$$
\begin{align*}
\det\left(A-\lambda I\right)=0    \\
\Rightarrow \det\left(\begin{pmatrix}1 & 4 \\ -1 & 1\end{pmatrix}-\lambda\begin{pmatrix}1 & 0 \\ 0 & 1\end{pmatrix}\right) \\
\Rightarrow \det\left(\begin{pmatrix}1 & 4 \\ -1 & 1\end{pmatrix}-\begin{pmatrix}\lambda & 0 \\ 0 & \lambda\end{pmatrix}\right) \\
\Rightarrow \det\left(\begin{pmatrix}1-\lambda & 4 \\ -1 & 1 - \lambda\end{pmatrix}\right) \\
\Rightarrow 1-2\lambda+\lambda^{2}+4=0  \\
\Rightarrow \lambda^{2}-2\lambda+5=0  \\
\Rightarrow \lambda_{1}=\frac{2+\sqrt{4-20}}{2},\quad \lambda_{2}=\frac{2-\sqrt{4-20}}{2}   \\
\Rightarrow \lambda_{1}=\frac{2+4i}{2},\quad \lambda_{2}=\frac{2-4i}{2}   \\
\Rightarrow \lambda_{1}=1+2i,\quad \lambda_{2}=1-2i
\end{align*}
$$

They are complex. since $\alpha = 1 > 0$, then we can say the equilibrium points behave as an unstable spiral.

---

# **Series Solutions**

---

## **Power Series**

Find a power series solution about $x=0$:  

**a)** $y'' - xy = 0$  

Let $y=\sum_{n\geq 0} a_{n}x^{n}$, then 

$$
\begin{align*}
y'=\frac{d}{dx}y=\frac{d}{dx}\sum_{n\geq 0} a_{n}x^{n} \\
=\sum_{n\geq 0}\frac{d}{dx}a_{n}x^{n}   \\
=\sum_{n\geq 1}na_{n}x^{n-1}
\end{align*}
$$

and

$$
\begin{align*}
y''=\frac{d}{dx}y'=\frac{d}{dx}\sum_{n\geq 0}na_{n}x^{n-1}  \\
=\sum_{n\geq 0}\frac{d}{dx}na_{n}x^{n-1}    \\
=\sum_{n\geq 2}n(n-1)a_{n}x^{n-2}
\end{align*}
$$

If we substitute we have

$$
\begin{align*}
y'' - xy=0  \\
\Rightarrow \sum_{n\geq 2}n(n-1)a_{n}x^{n-2} -x\left(\sum_{n\geq 0} a_{n}x^{n}\right)=0   \\
\Rightarrow \sum_{n\geq 2}n(n-1)a_{n}x^{n-2} -\sum_{n\geq 0} a_{n}x^{n+1}=0 
\end{align*}
$$

Let $k=n-2\Rightarrow n=k+2$, then

$$
\begin{align*}
\sum_{n\geq 2}n(n-1)a_{n}x^{n-2}=\sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k}
\end{align*}
$$

On the other hand, let $k=n+1\Rightarrow n=k-1$ in the second series

$$
\begin{align*}
\sum_{n\geq 0} a_{n}x^{n+1}=\sum_{k\geq 1}a_{k-1}x^{k}
\end{align*}
$$

Then we have

$$
\begin{align*}
y'' - xy=0  \\
\Rightarrow \sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k} - \sum_{k\geq 1}a_{k-1}x^{k}=0   \\
\Rightarrow (2)(1)a_{2}x^{0}+\sum_{k\geq 1}(k+2)(k+1)a_{k+2}x^{k} - \sum_{k\geq 1}a_{k-1}x^{k}=0   \\
\Rightarrow 2a_{2}+\sum_{k\geq 1}(k+2)(k+1)a_{k+2}x^{k} - \sum_{k\geq 1}a_{k-1}x^{k}=0   \\
\Rightarrow 2a_{2}+\sum_{k\geq 1}\left[(k+2)(k+1)a_{k+2}-a_{k-1}\right]x^{k}=0
\end{align*}
$$

For $k=0$, we have $a_{2}x^{0}=0$, for $k\geq 1$

$$
\begin{align*}
(k+2)(k+1)a_{k+2}-a_{k-1}=0 \\
\Rightarrow a_{k+2}=\frac{a_{k-1}}{(k+2)(k+1)}  \\
\Rightarrow a_{k+3}=\frac{a_{k}}{(k+3)(k+2)},\quad k\geq 0  \\
\end{align*}
$$

Now we have to build the solution in a series form, we know $a_{0}, a_{1}$ are constant, $a_{2}=0$. The next ones are calculated with recurrence.

For $k=0$, $a_{3}=\frac{a_{0}}{3*2}=\frac{a_{0}}{6}$.

For $k=1$, $a_{4}=\frac{a_{1}}{4*3}=\frac{a_{1}}{12}$.

For $k=2$, $a_{5}=\frac{a_{2}}{5*4}=\frac{a_{2}}{20}=\frac{0}{20}=0$.

For $k=3$, $a_{6}=\frac{a_{3}}{6*5}=\frac{a_{0}}{6*30}=\frac{a_{0}}{180}$.

Then $y(x)=a_{0}\left(1+\frac{x^{3}}{6}+\frac{x^{6}}{180}+\cdots\right) + a_{1}\left(x+\frac{x^{4}}{12}+\cdots\right)$


**b)** $y'' + y = 0$

Let $y=\sum_{n\geq 0} a_{n}x^{n}$, then 

$$
\begin{align*}
y'=\frac{d}{dx}y=\frac{d}{dx}\sum_{n\geq 0} a_{n}x^{n} \\
=\sum_{n\geq 0}\frac{d}{dx}a_{n}x^{n}   \\
=\sum_{n\geq 1}na_{n}x^{n-1}
\end{align*}
$$

and

$$
\begin{align*}
y''=\frac{d}{dx}y'=\frac{d}{dx}\sum_{n\geq 0}na_{n}x^{n-1}  \\
=\sum_{n\geq 0}\frac{d}{dx}na_{n}x^{n-1}    \\
=\sum_{n\geq 2}n(n-1)a_{n}x^{n-2}
\end{align*}
$$

If we substitute we have

$$
\begin{align*}
y'' + y=0  \\
\Rightarrow \sum_{n\geq 2}n(n-1)a_{n}x^{n-2} +\left(\sum_{n\geq 0} a_{n}x^{n}\right)=0 
\end{align*}
$$

Let $k=n-2\Rightarrow n=k+2$, then

$$
\begin{align*}
\sum_{n\geq 2}n(n-1)a_{n}x^{n-2}=\sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k}
\end{align*}
$$

On the other hand, let $k=n$ in the second series

$$
\begin{align*}
\sum_{n\geq 0} a_{n}x^{n}=\sum_{k\geq 0}a_{k}x^{k}
\end{align*}
$$

Then we have

$$
\begin{align*}
y'' + y=0  \\
\Rightarrow \sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k} + \sum_{k\geq 0}a_{k}x^{k}=0   \\
\Rightarrow \sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k} + \sum_{k\geq 0}a_{k}x^{k}=0   \\
\Rightarrow \sum_{k\geq 0}\left[(k+2)(k+1)a_{k+2}+a_{k}\right]x^{k}=0
\end{align*}
$$

Now we have to build the solution in a series form.$a_{0}$ and $a_{1}$ are constants. For $k\geq 0,\quad (k+2)(k+1)a_{k+2}+a_{k}=0\Rightarrow a_{k+2}=-\frac{a_{k}}{(k+2)(k+1)}$

For $k=0$, $a_{2}=-\frac{a_{0}}{2*1}=-\frac{a_{0}}{2}$.

For $k=1$, $a_{3}=-\frac{a_{1}}{3*2}=-\frac{a_{1}}{6}$.

For $k=2$, $a_{4}=-\frac{a_{2}}{4*3}=-\frac{-\frac{a_{0}}{2}}{12}=\frac{a_{0}}{24}$.

For $k=3$, $a_{5}=-\frac{a_{3}}{5*4}=\frac{a_{1}}{6*20}=\frac{a_{1}}{120}$.

For $k=4$, $a_{6}=-\frac{a_{4}}{6*5}=-\frac{\frac{a_{0}}{24}}{30}=-\frac{a_{0}}{720}$.

Then $y(x)=a_{0}\left(1-\frac{x^{2}}{2}+\frac{x^{4}}{24}-\frac{x^{6}}{720}+\cdots\right) + a_{1}\left(x-\frac{x^{3}}{6}+\frac{x^{5}}{120}-\cdots\right)$. Which is $y(x)=a_{0}\cos{(x)}+a_{1}\sin{(x)}$


Determine the recurrence relation for the ODE:  

$$
y'' + x y' + y = 0
$$

Let $y=\sum_{n\geq 0} a_{n}x^{n}$, then 

$$
\begin{align*}
y'=\frac{d}{dx}y=\frac{d}{dx}\sum_{n\geq 0} a_{n}x^{n} \\
=\sum_{n\geq 0}\frac{d}{dx}a_{n}x^{n}   \\
=\sum_{n\geq 1}na_{n}x^{n-1}
\end{align*}
$$

and

$$
\begin{align*}
y''=\frac{d}{dx}y'=\frac{d}{dx}\sum_{n\geq 0}na_{n}x^{n-1}  \\
=\sum_{n\geq 0}\frac{d}{dx}na_{n}x^{n-1}    \\
=\sum_{n\geq 2}n(n-1)a_{n}x^{n-2}
\end{align*}
$$

If we substitute we have

$$
\begin{align*}
y'' + xy' + y=0  \\
\Rightarrow \sum_{n\geq 2}n(n-1)a_{n}x^{n-2} + x\sum_{n\geq 1}na_{n}x^{n-1} +\sum_{n\geq 0} a_{n}x^{n}=0 \\
\Rightarrow \sum_{n\geq 2}n(n-1)a_{n}x^{n-2} + \sum_{n\geq 1}na_{n}x^{n} +\sum_{n\geq 0} a_{n}x^{n}=0
\end{align*}
$$

Let $k=n-2\Rightarrow n=k+2$, then

$$
\begin{align*}
\sum_{n\geq 2}n(n-1)a_{n}x^{n-2}=\sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k}
\end{align*}
$$

And finally let $k=n$ in the second and third series

$$
\begin{align*}
\sum_{n\geq 1}na_{n}x^{n} +\sum_{n\geq 0} a_{n}x^{n} \\
=\sum_{k\geq 1}ka_{n}x^{n} + \sum_{k\geq 0}a_{k}x^{k}
\end{align*}
$$

Then we have

$$
\begin{align*}
y'' + xy' + y=0  \\
\Rightarrow \sum_{k\geq 0}(k+2)(k+1)a_{k+2}x^{k} + \sum_{k\geq 1}ka_{n}x^{n}\sum_{k\geq 0}a_{k}x^{k}=0
\end{align*}
$$

Now we have to build the solution in a series form. For $k=0$, $(2)(1)a_{2} + a_{k}=0\Rightarrow a_{2}=-\frac{a_{0}}{2}$.

For $k\geq 1,\quad (k+2)(k+1)a_{k+2}+(k+1)a_{k}=0\Rightarrow a_{k+2}=-\frac{a_{k}}{(k+2)}$. Which means $a_{0}$ and $a_{1}$ are constant.


---

## **Frobenius Method**

Solve using Frobenius near $x=0$:  

**a)** $x^2 y'' + xy' + y = 0$  

Frobenius Method is a special case of Power Series, instead we perform the substitution

$$
y = \sum_{n\geq 0} a_n x^{n+r}
$$

then 

$$
\begin{align*}
y'=\frac{d}{dx}y=\frac{d}{dx}\sum_{n\geq 0} a_{n}x^{n+r} \\
=\sum_{n\geq 0}\frac{d}{dx}a_{n}x^{n+r}   \\
=\sum_{n\geq 0}(n+r)a_{n}x^{n+r-1}
\end{align*}
$$

and

$$
\begin{align*}
y''=\frac{d}{dx}y'=\frac{d}{dx}\sum_{n\geq 0}(n+r)a_{n}x^{n+r-1}  \\
=\sum_{n\geq 0}\frac{d}{dx}(n+r)a_{n}x^{n+r-1}    \\
=\sum_{n\geq 0}(n+r)(n+r-1)a_{n}x^{n+r-2}
\end{align*}
$$

If we substitute we have

$$
\begin{align*}
x^2 y'' + xy' + y = 0  \\
\Rightarrow x^{2}\sum_{n\geq 0}(n+r)(n+r-1)a_{n}x^{n+r-2} +x\sum_{n\geq 0} (n+r)a_{n}x^{n+r-1} + \sum_{n\geq 0} a_n x^{n+r}=0   \\
\Rightarrow \sum_{n\geq 0}(n+r)(n+r-1)a_{n}x^{n+r} +\sum_{n\geq 0} (n+r)a_{n}x^{n+r} + \sum_{n\geq 0} a_n x^{n+r}=0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left((n+r)(n+r-1)+(n+r)+1\right) =0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left(n^{2}+nr-n+nr+r^{2}-r +n+r+1\right) =0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left(n^{2}+2nr+r^{2}+1\right) =0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left((n+r)^{2}+1\right) =0   
\end{align*}
$$

For the series to be identically 0

$$
\left[(n+r)^{2}+1\right]a_{n}=0,\quad \forall n\geq 0
$$

For $n=0$ and considering a non-trivial solution $a_{0}\neq 0$

$$
\begin{align*}
(r^{2}+1)a_{0}=0    \\
\Rightarrow r^{2}+1=0   \\
\Rightarrow r=\pm i
\end{align*}
$$

For $n\geq 1$

$$
\left[(n+r)^{2}+1\right]a_{n}=0
$$

which makes $(n+r)=\pm i$. For a fixed $r=\pm i$, $(n+r)^{2}+1\neq 0$ when $n\geq 1$, so $a_{n}=0,\quad \forall n\geq 1$.

The only non-zero coefficient is $a_{0}$ which means

$$
y(x)=a_{0}x^{r}=C_{1}x^{i}+C_{2}x^{-i}
$$

if we use $x^{i}=e^{i\ln{(x)}}$

$$
y=A\cos{(\ln{(x)})}+B\sin{(\ln{(x)})}
$$


**b)** $x^2 y'' - xy' + y = 0$

Frobenius Method is a special case of Power Series, instead we perform the substitution

$$
y = \sum_{n\geq 0} a_n x^{n+r}
$$

then 

$$
\begin{align*}
y'=\frac{d}{dx}y=\frac{d}{dx}\sum_{n\geq 0} a_{n}x^{n+r} \\
=\sum_{n\geq 0}\frac{d}{dx}a_{n}x^{n+r}   \\
=\sum_{n\geq 0}(n+r)a_{n}x^{n+r-1}
\end{align*}
$$

and

$$
\begin{align*}
y''=\frac{d}{dx}y'=\frac{d}{dx}\sum_{n\geq 0}(n+r)a_{n}x^{n+r-1}  \\
=\sum_{n\geq 0}\frac{d}{dx}(n+r)a_{n}x^{n+r-1}    \\
=\sum_{n\geq 0}(n+r)(n+r-1)a_{n}x^{n+r-2}
\end{align*}
$$

If we substitute we have

$$
\begin{align*}
x^2 y'' - xy' + y = 0  \\
\Rightarrow x^{2}\sum_{n\geq 2}(n+r)(n+r-1)a_{n}x^{n+r-2} -x\sum_{n\geq 0} (n+r)a_{n}x^{n+r-1} + \sum_{n\geq 0} a_n x^{n+r}=0   \\
\Rightarrow \sum_{n\geq 0}(n+r)(n+r-1)a_{n}x^{n+r} -\sum_{n\geq 0} (n+r)a_{n}x^{n+r} + \sum_{n\geq 0} a_n x^{n+r}=0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left((n+r)(n+r-1)-(n+r)+1\right) =0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left((n+r)(n+r)-(n+r)-(n+r)+1\right) =0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left((n+r)^{2}-2(n+r)+1\right) =0   \\
\Rightarrow \sum_{n\geq 0}a_{n}x^{n+r}\left(n+r-1\right)^{2} =0
\end{align*}
$$

For the series to be identically 0

$$
\left(n+r-1\right)^{2}a_{n}=0,\quad \forall n\geq 0
$$

For $n=0$ and considering a non-trivial solution $a_{0}\neq 0$

$$
\begin{align*}
(r-1)^{2}a_{0}=0    \\
\Rightarrow r-1=0   \\
\Rightarrow r=1
\end{align*}
$$

For $n\geq 1$

$$
\left(n+r-1\right)^{2}a_{n}=0
$$

For a fixed $r=1$, $n\neq 0$, so $a_{n}=0,\quad \forall n\geq 1$.

The only non-zero coefficient is $a_{0}$ which means, and considering $r=1$ is a double root

$$
y(x)=C_{1}x + C_{2}x\ln{(x)}
$$


---

# **Modeling with Differential Equations**

A tank initially contains 50 L of pure water. Brine with 0.2 kg/L enters at 3 L/min; mixture leaves at 2 L/min.  

**a)** Set up the differential equation.

First Volume is not constant, so we define $V(t)=50+(3-2)t$.

Let $y(t)=$ salt (kg).

$$
y' = \text{rate in} - \text{rate out} =0.2(3)-\frac{y(t)}{V(t)}(2)
$$

$$
y' = 0.2(3) -\frac{y}{50+t}(2)
$$

$$
y' +\frac{2y}{50+t}=\frac{3}{5}
$$

**b)** Solve for the amount of salt.

We use the integrating factor $\mu(x)=e^{\int \frac{2dx}{50+t}}=e^{\ln{(50+t)^{2}}}=(50+t)^{2}$. Then we multiply the integrant factor to the equation.

$$
(50+t)^{2}y' +(50+t)^{2}\frac{2y}{50+t}=(50+t)^{2}\frac{3}{5}
$$

Then we recognize the derivative $(\mu y)'=((50+t)^{2} y)' =(50+t)^{2}\frac{3}{5}$. Then, let's integrate the equation.

$$
(50+t)^{2}y=\int \frac{3}{5}(50+t)^{2}dt=\frac{3}{5}\int (50+t)^{2} dt
$$

Let $u=50+t,\quad du=dt$

$$
(50+t)^{2}y=\frac{3}{5}\int u^{2}du=\frac{3}{5}\left(\frac{u^{3}}{3}\right)=\frac{1}{5}(50+t)^{3} + C
$$

$$
y = \frac{1}{5}(50+t) + \frac{C}{(50+t)^{2}}
$$

If we suppose the initial condition $y(0)=0$, then

$$
y(0)=\frac{1}{5}(50+0) + \frac{C}{(50+0)^{2}}= 10 +\frac{C}{2500}=0
$$

Then we have $C=-25000$ and finally

$$
y = \frac{1}{5}(50+t) - \frac{25000}{(50+t)^{2}}
$$

---

A population grows according to the logistic model with carrying capacity 5000 and intrinsic rate 0.3.  

**a)** Write the differential equation.

For a population $y(t)$ the standard logistic equation with carrying capacity $K$ and intrinsic rate $r$ is:

$$
\frac{dy}{dt}=ry\left(1-\frac{y}{K}\right)
$$

So, the ED can be written as 

$$
\frac{dy}{dt}=0.3y\left(1-\frac{y}{5000}\right)
$$

**b)** Solve for $P(t)$.

$$
\frac{dy}{dt}=\left(0.3y-\frac{0.3y^{2}}{5000}\right)=\frac{1500y-0.3y^{2}}{5000}
$$

$$
\frac{dy}{1500y-0.3y^{2}}=\frac{dt}{5000}
$$

$$
\frac{dy}{0.3y(5000-y)}=\frac{dt}{5000}
$$

Then we integrate both sides

$$
\int\frac{dy}{0.3y(5000-y)}=\int\frac{dt}{5000}
$$

The result of the second integral is $\frac{t}{5000}+C$ since is a constant integration, however, the first integral will be solved by partial fractions.

$$
\begin{align*}
\frac{1}{0.3}\int\frac{dy}{y(5000-y)}   \\
\Rightarrow \frac{1}{y(5000-y)}=\frac{A}{y}+\frac{B}{5000-y}    \\
\Rightarrow A(5000-y)+By=1  \\
\Rightarrow 5000A - Ay + By = 1\\
\Rightarrow 5000A + (B-A)y =1   \\
\Rightarrow 5000A=1\rightarrow A=\frac{1}{5000} \\
\Rightarrow (B-A)y = 0\rightarrow B-A=0\rightarrow B=A  \\
\therefore A=B=\frac{1}{5000}
\Rightarrow
\end{align*}
$$

Then

$$
\frac{1}{0.3}\int\frac{dy}{y(5000-y)}=\frac{1}{0.3}\int\frac{1}{5000}\left(\frac{1}{y}+\frac{1}{5000-y}dy\right)=\frac{1}{1500}\left(\int\frac{dy}{y}+\int\frac{dy}{5000-y}\right)
$$

If we perform the substitution $u=5000-y,\quad du=-dy$

$$
\frac{1}{1500}\left(\ln{(y)}-\ln{(u)}\right)=\frac{1}{1500}\left(\ln{\left(\frac{y}{u}\right)}\right)=\frac{1}{1500}\left(\ln{\left(\frac{y}{5000-y}\right)}\right)
$$

In the original equation we have

$$
\frac{1}{1500}\left(\ln{\left(\frac{y}{5000-y}\right)}\right)=\frac{t}{5000}+C
$$

which is equivalent to

$$
\ln{\left(\frac{5000}{5000-y}-1\right)}=\frac{3t}{10}+C
$$

Applying exponential

$$
\frac{5000}{5000-y}-1=e^{0.3t+C}
$$

And finally by algebra we have

$$
\begin{align*}
y=5000-\frac{5000}{1+e^{0.3t+C}}=5000\left(1-\frac{1}{1+e^{0.3t+C}}\right)
\end{align*}
$$



---

A mass‑spring system satisfies:  

$$
m y'' + c y' + ky = 0
$$  

For $m=1$, $c=4$, $k=5$:  

**a)** Classify the damping.  

For a mass-srping system, damping is classified by $c^{2}$ vs $4mk$. With the following rules

- Overdamped: $c^{2}>4mk$
- Critically Damped: $c^{2}=4mk$
- Underdamped: $c^{2}<4mk$

Since $c^{2}=4^{2}=16$ and $4mk=4(1)(5)=20$, we set the damping as underdamped

Subsituing the values we have

$$
y''+4y'+5y=0
$$

It is a Higher-Order Homogeneus Linear Differential Equation with constant coefs.

**b)** Solve the ODE.

We take the characteristic equation

$$
a_n r^n + a_{n-1} r^{n-1} + \cdots + a_1 r + a_0 = 0
$$

In this case

$$
r^{2}+4r+5=0
$$

Using the general formula we have that the roots for $r$ are

$$
r=\frac{-4\pm\sqrt{4^{2}-4(1)(5)}}{2(1)}
$$

which means the roots are complex and equal to $r=\frac{-4\pm\sqrt{16-20}}{2}=\frac{-4\pm\sqrt{-4}}{2}=-2\pm i$

By definition this leads to the real solutions

$$
y_1(x) = e^{-2x} \cos{(x)}, \qquad
y_2(x) = e^{-2x} \sin{(x)}
$$

with the general solution being

$$
y(x) = e^{-2x}(C_{1}\cos{(x)}+C_{2}\sin{(x)})
$$

---

An RLC circuit satisfies:  

$$
L I' + RI + \frac{1}{C}\int Idt = E(t)
$$  

Convert to a second‑order ODE and solve for $I(t)$ when $E(t)=E_0\sin{(\omega t)}$.

To accomplish this we must derivate the expression respect to t, this means

$$
LI''+RI'+\frac{I}{C}=E'(t)
$$

We can remove the integral by calculus fundamental theorem. Also, we know that $E(t)=E_{0}\sin{(\omega t)}$ which means $E'(t)=E_{0}\omega\cos{(\omega t)}$, thus

$$
LI''+RI'+\frac{I}{C}=E_{0}\omega\cos{(\omega t)}
$$

Therefore we have a non homogeneous higher order DE.

First we must solve the homogeneous part.

$$
LI''+RI'+\frac{I}{C}=0
$$

If we use the characteristic equation we have

$$
Lr^{2}+Rr+\frac{1}{C}=r^{2}+\frac{R}{L}r+\frac{1}{CL}=0
$$

By general formula, the roots are in the form

$$
r=\frac{-\frac{R}{L}\pm\sqrt{\left(\frac{R}{L}\right)^{2}-\frac{4}{CL}}}{2}
$$

As we don't know the magnitude of the values $R$, $C$ or $L$ we can't know whether the result of this equation has real or complex roots, however depending on the discriminant, one of the following cases can happen.

- ${\left(\frac{R}{L}\right)^{2}-\frac{4}{CL}}>0$ means real distinct roots, for the RLC this means the model is overdamped.
- ${\left(\frac{R}{L}\right)^{2}-\frac{4}{CL}}=0$ means double real roots, for the RLC this means the model is critically damped.
- ${\left(\frac{R}{L}\right)^{2}-\frac{4}{CL}}<0$ means complex roots, for the RLC this means the model is underdamped.

In a typical RLC, we would be looking for the underdamped case (oscilatory), that is the reason why there are a lot of solutions based in sines and cosines. However it is not granted matematically, it does depend in the concrete values of $R,\quad L$ and $C$.

Let's suppose that the result was underdamped which means we would have roots in the form $\alpha\pm\beta i$. So the complementary solution $I_h$ would be

$$
I_h=e^{\alpha x}(C_{1}\cos{(\beta x)}+C_{2}\sin{(\beta x)})
$$

Now to get the particular solution, we have the RHS is $E'(t)=E_{0}\omega\cos{(\omega t)}$. The guess would be $I_p = A\cos{(\omega t)}+B\sin{(\omega t)}$.

First derivative would be

$$
I_{p}'=B\omega\cos{(\omega t)}-A\omega\sin{(\omega t)}
$$

Second derivative would be

$$
I_{p}''=-B\omega^{2}\sin{(\omega t)}-A\omega^{2}\cos{(\omega t)}
$$

We substitute in the DE

$$
L(-B\omega^{2}\sin{(\omega t)}-A\omega^{2}\cos{(\omega t)})+R(B\omega\cos{(\omega t)}-A\omega\sin{(\omega t)})+\frac{A\cos{(\omega t)}+B\sin{(\omega t)}}{C}=E_{0}\omega\cos{(\omega t)}
$$

Here we can see the system of linear equations:

$$
\begin{align*}
RB\omega-LA\omega^{2} + \frac{A}{C}= E_{0}\omega    \\
-RA\omega-LB\omega^{2} + \frac{B}{C}=0
\end{align*}
$$

regrouping we have

$$
\begin{align*}
RB\omega+A\left(-L\omega^{2} + \frac{1}{C}\right)= E_{0}\omega    \\
-RA\omega+B\left(-L\omega^{2} + \frac{1}{C}\right)=0
\end{align*}
$$

Let $K=\left(-L\omega^{2} + \frac{1}{C}\right)$, then the system becomes

$$
\begin{align*}
RB\omega+AK= E_{0}\omega    \\
-RA\omega+BK=0
\end{align*}
$$

We are going to solve this system by substitution solving

$$
B=\frac{RA\omega}{K}
$$

Then we substitute in the first equation

$$
R\omega\frac{RA\omega}{K}+AK=E_{0}\omega
$$

which can be written as

$$
A\left(\frac{R^{2}\omega^{2}+K^{2}}{K}\right)=E_{0}\omega
$$

having

$$
A = \frac{E_{0}\omega K}{R^{2}\omega^{2}+ K^{2}}
$$

and

$$
B=\frac{R\omega^{2}E_{0}}{R^{2}\omega^{2}+K^{2}}
$$

Then the particular solution is

$$
I_p = \frac{E_{0}\omega K}{R^{2}\omega^{2}+ K^{2}}\cos{(\omega t)}+\frac{R\omega^{2}E_{0}}{R^{2}\omega^{2}+K^{2}}\sin{(\omega t)}
$$

Finally the solution is

$$
I = I_h + I_p=e^{\alpha t}(C_{1}\cos{(\beta t)}+C_{2}\sin{(\beta t)})+\frac{E_{0}\omega K}{R^{2}\omega^{2}+ K^{2}}\cos{(\omega t)}+\frac{R\omega^{2}E_{0}}{R^{2}\omega^{2}+K^{2}}\sin{(\omega t)}
$$

---

A chemical reaction satisfies:  

$$
\frac{dA}{dt} = -kA^2
$$  

Solve for $A(t)$ and determine the half‑life.

Since it is separable we have

$$
-\frac{dA}{kA^{2}}=dt
$$

Then we integrate the equation, 

$$
\begin{align*}
-\int\frac{dA}{kA^{2}}=\int dt  \\
\Rightarrow \frac{1}{kA}=t+C    \\
\Rightarrow \frac{1}{t+C}=kA    \\
\therefore A=\frac{1}{kt+C*}
\end{align*}
$$

If we suppose an IV $A(0)=A_{0}$, $C*=\frac{1}{A_{0}}$, then the general solution would be

$$
A=\frac{1}{kt+\frac{1}{A_{0}}}=\frac{A_{0}}{1+kA_{0}t}
$$

To measure the half life we must find the $t_{1/2}$ that satisfies $A(t_{1/2})=\frac{A_{0}}{2}$.

Using the general solution we have

$$
\begin{align*}
A(t_{1/2})=\frac{A_{0}}{1+kA_{0}t_{1/2}}=\frac{A_{0}}{2}    \\
\Rightarrow 1+kA_{0}t_{1/2}=2   \\
\Rightarrow kA_{0}t_{1/2}=1 \\
\therefore t_{1/2}=\frac{1}{kA_{0}} 
\end{align*}
$$



---
