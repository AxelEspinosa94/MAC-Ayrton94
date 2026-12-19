
---

# **Differential Equations II — Systems and PDEs: Exercises**
*Extraordinary-exam level. Organized by syllabus topic, aligned with the Systems and PDE notes. Worked solutions are in the separate solutions file.*

---

# **Part 2 — Systems of Differential Equations**

---

## **2.1 Conversion to first-order systems**

### **Exercise 2.1**
Rewrite each equation (or system) as a first-order system in matrix form $\mathbf{X}' = A\mathbf{X} + \mathbf{F}(t)$. Include initial conditions when given.

**a)** $y'' - 3y' + 2y = e^{t}$

Let $x_{1}=y,\quad x_{2}=y'$, then $x_{1}'=x_{2}$ and $x_{2}'=y''=3y'-2y+e^{t}$. Then.

$$
\begin{align*}
\begin{pmatrix}x_{1}    \\  x_{2}\end{pmatrix}'=\begin{pmatrix}0 && 1   \\ -2 && 3\end{pmatrix}\begin{pmatrix}x_{1}    \\  x_{2}\end{pmatrix}+\begin{pmatrix}0    \\  e^{t}\end{pmatrix}
\end{align*}
$$

**b)** $y''' + 2y'' - y' + 4y = \sin{(t)}$

First $y'''=\sin{(t)} - 2y'' + y' - 4y$. Let $x_{1}=y,\quad x_{2}=y',\quad x_{3}=y''$. Then $x_{1}'=x_{2}$ and $x_{2}'=x_{3}$ and $x_{3}'=y'''=\sin{(t)} - 2y'' + y' - 4y$:

$$
\begin{align*}
\begin{pmatrix}x_{1}\\ x_{2} \\ x_{3}\end{pmatrix}'=\begin{pmatrix}0 && 1 && 0\\ 0 && 0 && 1\\ -4 && 1 && -2\end{pmatrix}\begin{pmatrix}x_{1}\\ x_{2} \\ x_{3}\end{pmatrix}+\begin{pmatrix}0\\ 0 \\ \sin{(t)}\end{pmatrix}
\end{align*}
$$

**c)** $2y'' + 4y' + 6y = 0,\quad y(0) = 1,\quad y'(0) = -1$

We divide by 2 and we have $y'' + 2y' + 3y = 0$, then $y''=- 3y - 2y'$. Then

$$
\begin{align*}
\begin{pmatrix}x_{1}\\ x_{2}\end{pmatrix}'=\begin{pmatrix}0 && 1\\ -3 && -2\end{pmatrix}\begin{pmatrix}x_{1}\\ x_{2}\end{pmatrix}
\end{align*}
$$

$$
\mathbf X(0)=\begin{pmatrix}1\\ -1\end{pmatrix}
$$

**d)** $x'' = -3x + y,\quad y'' = 2x - 2y$

Let $z_{1}=x,\quad z_{2}=x',\quad z_{3}=y,\quad z_{4}=y'$.

$$
\begin{pmatrix}
0 && 1 && 0 && 0    \\
-3 && 0 && 1 && 0   \\
0 && 0 && 0 && 1    \\
2 && 0 && -2 && 0
\end{pmatrix}
$$

---

## **2.2 Elimination method**

### **Exercise 2.2**
Solve by systematic elimination.

**a)** $x' = x + 2y,\quad y' = 4x + 3y$

We write the problem in the operator form:

$$
\begin{align*}
(D-1)x-2y=0   \\
(D-3)y-4x=0
\end{align*}
$$

From the first equation $y=\frac{1}{2}(D-1)x$, so we substitute in the second one and we have

$$
\begin{align*}
\frac{1}{2}(x''-x')=4x + \frac{3}{2}(x'-x)  \\
\text{We multiply by 2} \\
(x''-x')=8x+3x' -3x \\ 
x''=4x' + 5x \\
x'' -4x' - 5x    =0\\
\end{align*}
$$

As a higher-order DE we will use the characteristic equation

$$
\begin{align*}
r^{2}-4r - 5=0  \\
\text{By factorization} \\
r=-5\quad\text{and}\quad r=1
\end{align*}
$$

So, the general solution is $x=C_{1}e^{5t}+C_{2}e^{-t}$.

If we substitute $x$ value in the first equation, we have

$$
\begin{align*}
y =\frac{1}{2}(x' - x)=\frac{1}{2}(5C_{1}e^{5t}-C_{2}e^{-t}-C_{1}e^{5t}-C_{2}e^{-t})  \\
=\frac{1}{2}(4C_{1}e^{5t}-2C_{2}e^{-t}) \\
= 2C_{1}e^{5t}-C_{2}e^{-t}
\ed{align*}
$$

Therefore $x=C_{1}e^{5t}+C_{2}e^{-t}$ and $y= 2C_{1}e^{5t}-C_{2}e^{-t}$.

**b)** $x' = -y + t,\quad y' = x - t$

Let's derivate the first equation as

$$
x'' = -y' + 1\rightarrow y'=1-x''
$$

And let's substitute in the second one

$$
1 - x'' = x -t\rightarrow x'' + x = t + 1
$$

Since is a non-homogeneus higher-order DE, we first solve the homogeneus part

$$
\begin{align*}
x'' + x\Rightarrow\quad r^{2}+1\rightarrow\quad r=\pm i \\
\Rightarrow x_{c}=C_{1}\cos{(t)}+C_{2}\sin{(t)}
\end{align*}
$$

For the particular solution we propose $x_{p}=At + B$. Then $x_{p}'=A,\quad x_{p}''=0$, then $x'' + x= 0 + x_{p}=At+B=t+1$, where $A=1,\quad B=1$, therefore $x_{p}=t+1$.

Then $x=C_{1}\cos{(t)}+C_{2}\sin{(t)} + t + 1$. Let's differentiate $x$ and substitute in $y=t- x'$.

$$
\begin{align*}
x' = -C_{1}\sin{(t)}+C_{2}\cos{(t)} + 1 \\
\Rightarrow y=t-x'=t-(-C_{1}\sin{(t)}+C_{2}\cos{(t)} + 1)   \\
\Rightarrow y=t + C_{1}\sin{(t)}-C_{2}\cos{(t)}-1
\end{align*}
$$

**c)** $x' = 3x - y,\quad y' = x + y,\quad x(0) = 1,\quad y(0) = 0$

We have $x=y'-y$, and we substitute in the first equation

$$
y''-y' = 3y' -3y -y\Rightarrow y''-4y' +4y=0
$$

We use the characteristic equation as

$$
r^{2}-4r+4=0\Rightarrow (r-2)^{2}=0
$$

We have that $r=2$ with multiplicity $2$, so

$$
y=C_{1}e^{2t}+C_{2}te^{2t}
$$

We then substitute in $x=y'-y$, then $x=2C_{1}e^{2t}+C_{2}e^{2t}+2C_{2}te^{2t}-C_{1}e^{2t}-C_{2}te^{2t}=C_{1}e^{2t}+C_{2}e^{2t}+C_{2}te^{2t}=e^{2t}(C_{1}+C_{2}+tC_{2})$.

By the IV.

$$
\begin{align*}
x(0)=e^{2(0)}(C_{1}+C_{2}+(0)C_{2})=C_{1}+C_{2}=1   \\
y(0)=C_{1}e^{2(0)}+C_{2}(0)e^{2(0)}=C_{1}=0 \\
\Rightarrow C_{2}=1
\end{align*}
$$

Therefore $x=e^{2t}(t+1)$ and $y=te^{2t}$.

---

## **2.3 General theory**

### **Exercise 2.3**

**a)** Write in matrix form: $x' = 3x - 2y + e^{t},\quad y' = x + 4y - t$.

$$
\begin{align*}
\begin{pmatrix}x \\ y\end{pmatrix}'=\begin{pmatrix}3 && -2\\ 1 && 4\end{pmatrix}\begin{pmatrix}x\\ y\end{pmatrix}+\begin{pmatrix}e^{t}\\ -t\end{pmatrix}
\end{align*}
$$

**b)** Verify that

$$
\mathbf{X}_1 = \begin{pmatrix} 1 \\ 2 \end{pmatrix}e^{5t},\qquad \mathbf{X}_2 = \begin{pmatrix} 1 \\ -1 \end{pmatrix}e^{-t}
$$

are solutions of $\mathbf{X}' = \begin{pmatrix} 1 & 2 \\ 4 & 3 \end{pmatrix}\mathbf{X}$, compute their Wronskian, and decide whether they form a fundamental set. Write the general solution and a fundamental matrix.

$$
\begin{align*}
\mathbf{X}_1 = \begin{pmatrix} 1 \\ 2 \end{pmatrix}e^{5t}   \\
\mathbf{X}_{1}' = \begin{pmatrix} 5 \\ 10 \end{pmatrix}e^{5t}   \\
A\mathbf{X}_{1} = \begin{pmatrix} 1 & 2 \\ 4 & 3 \end{pmatrix}\begin{pmatrix} 1 \\ 2 \end{pmatrix}e^{5t}   \\
=\begin{pmatrix}5\\ 10\end{pmatrix}e^{5t}
\end{align*}
$$

Which means it is solution. On the other hand:

$$
\begin{align*}
\mathbf{X}_2 = \begin{pmatrix} 1 \\ -1 \end{pmatrix}e^{-t}   \\
\mathbf{X}_{1}' = \begin{pmatrix} -1 \\ 1 \end{pmatrix}e^{-t}   \\
A\mathbf{X}_{2} = \begin{pmatrix} 1 & 2 \\ 4 & 3 \end{pmatrix}\begin{pmatrix} 1 \\ -1 \end{pmatrix}e^{-t}   \\
=\begin{pmatrix}-1\\ 1\end{pmatrix}e^{5t}
\end{align*}
$$

Which means is solution as well.

Let's calculate the Wronskian

$$
\begin{align*}
\begin{vmatrix}e^{5t} && e^{-t}\\ 2e^{5t} && -e^{-t}\end{vmatrix}=-e^{4t}-(2e^{4t})=-3e^{4t}\neq 0
\end{align*}
$$

So, the general solution is

$$
\mathbf{X}=C_{1}\begin{pmatrix}1\\ 2\end{pmatrix}e^{5t} + C_{2}\begin{pmatrix}1\\ -1\end{pmatrix}e^{-t}
$$

Therefore, the fundamental set is 

$$
\Phi(t)=\begin{pmatrix}e^{5t} && e^{-t}\\ 2e^{5t} && -e^{-t}\end{pmatrix}
$$

**c)** Use the Wronskian to decide whether each pair is linearly independent on $(-\infty, \infty)$:

1. $\mathbf{X}_1 = \begin{pmatrix} \cos t \\ -\sin t \end{pmatrix},\quad \mathbf{X}_2 = \begin{pmatrix} \sin t \\ \cos t \end{pmatrix}$

$$
\begin{align*}
\begin{vmatrix}\cos{(t)} && \sin{(t)} \\ -\sin{(t)} && \cos{(t)} \end{vmatrix}=\cos{(t)}^{2}+\sin{(t)}^{2}=1\neq 0
\end{align*}
$$

Therefore are linearly independent.

2. $\mathbf{X}_1 = \begin{pmatrix} e^{t} \\ 2e^{t} \end{pmatrix},\quad \mathbf{X}_2 = \begin{pmatrix} 3e^{t} \\ 6e^{t} \end{pmatrix}$

$$
\begin{align*}
\begin{vmatrix}e^{t} && 3e^{t} \\ 2e^{t} && 6e^{t} \end{vmatrix}=6e^{2t}-6e^{2t}=0
\end{align*}
$$

Therefore are not linearly independent.

**d)** Using the general solution from (b), solve the IVP with $\mathbf{X}(0) = \begin{pmatrix} 3 \\ 0 \end{pmatrix}$.

Let's recall the General Solution

$$
\mathbf{X}=C_{1}\begin{pmatrix}1\\ 2\end{pmatrix}e^{5t} + C_{2}\begin{pmatrix}1\\ -1\end{pmatrix}e^{-t}
$$

Then

$$
\begin{align*}
\mathbf{X}(0)=C_{1}\begin{pmatrix}1\\ 2\end{pmatrix}e^{5(0)} + C_{2}\begin{pmatrix}1\\ -1\end{pmatrix}e^{-(0)}=\begin{pmatrix} 3 \\ 0 \end{pmatrix} \\
\Rightarrow C_{1}\begin{pmatrix}1\\ 2\end{pmatrix} + C_{2}\begin{pmatrix}1\\ -1\end{pmatrix}=\begin{pmatrix} 3 \\ 0 \end{pmatrix}   \\
\Rightarrow \begin{pmatrix}C_{1}+C_{2}\\ 2C_{1}-C_{2}\end{pmatrix}=\begin{pmatrix} 3 \\ 0 \end{pmatrix}
\end{align*}
$$

We have the following equations system

$$
\begin{align*}
C_{1}+C_{2}=3   \\
2C_{1}-C_{2}=0
\end{align*}
$$

Where $3C_{1}=3\equiv C_{1}=1$, and $C_{2}=2$. Therefore, the general solution is

$$
\mathbf{X}=\begin{pmatrix}1\\ 2\end{pmatrix}e^{5t} + 2\begin{pmatrix}1\\ -1\end{pmatrix}e^{-t}=\begin{pmatrix}1\\ 2\end{pmatrix}e^{5t} + \begin{pmatrix}2\\ -2\end{pmatrix}e^{-t}
$$

---

## **2.4 Homogeneous systems**

### **Exercise 2.4**
Find the general solution (or the solution of the IVP). For (a), (d) and (f) also classify the equilibrium at the origin.

**a)** $\mathbf{X}' = \begin{pmatrix} 2 & 3 \\ 2 & 1 \end{pmatrix}\mathbf{X}$

$$
\begin{align*}
|A-\lambda I|=\left|\begin{pmatrix}2 & 3\\ 2 & 1\end{pmatrix}-\lambda\begin{pmatrix}1 & 0\\ 0 & 1\end{pmatrix}\right|  \\
\Rightarrow |A-\lambda I|=\begin{vmatrix}2-\lambda & 3\\ 2 & 1-\lambda\end{vmatrix} \\
\Rightarrow |A-\lambda I|=(2-\lambda)(1-\lambda) -6=2-2\lambda-\lambda+\lambda^{2}-6=\lambda^{2}-3\lambda-4=0   \\
\Rightarrow \lambda^{2}-3\lambda-4=(\lambda-4)(\lambda+1)   \\  
\equiv \lambda=4\quad \lambda=-1
\end{align*}
$$

- $\lambda_{1}=4\rightarrow (A-4I)\mathbf{K}=\begin{pmatrix}2-4 & 3\\ 2 & 1-4\end{pmatrix}\mathbf{K}=\begin{pmatrix}-2 & 3\\ 2 & -3\end{pmatrix}\mathbf{K}=\begin{pmatrix}-2k_{1}+3k_{2}\\ 2k_{1}-k_{2}\end{pmatrix}=0$, which means $\mathbf{K}=\begin{pmatrix}3\\ 2\end{pmatrix}$

- $\lambda_{1}=-1\rightarrow (A+I)\mathbf{K}=\begin{pmatrix}2+1 & 3\\ 2 & 1+1\end{pmatrix}\mathbf{K}=\begin{pmatrix}3 & 3\\ 2 & 2\end{pmatrix}\mathbf{K}=\begin{pmatrix}3k_{1}+3k_{2}\\ 2k_{1}+2k_{2}\end{pmatrix}=0$, which means $k_{1}=-k_{2}$ $\mathbf{K}=\begin{pmatrix}1\\ -1\end{pmatrix}$

$$
\mathbf{X}=C_{1}\begin{pmatrix}3\\ 2\end{pmatrix}e^{4t} + C_{2}\begin{pmatrix}1\\ -1\end{pmatrix}e^{-t}
$$

**b)** $\mathbf{X}' = \begin{pmatrix} 1 & 1 \\ 4 & -2 \end{pmatrix}\mathbf{X},\quad \mathbf{X}(0) = \begin{pmatrix} 0 \\ 5 \end{pmatrix}$

$$
\begin{align*}
|A-\lambda I|=\left|\begin{pmatrix}1 & 1\\ 4 & -2\end{pmatrix}-\lambda\begin{pmatrix}1 & 0\\ 0 & 1\end{pmatrix}\right|  \\
\Rightarrow |A-\lambda I|=\begin{vmatrix}1-\lambda & 1\\ 4 & -2-\lambda\end{vmatrix} \\
\Rightarrow |A-\lambda I|=(1-\lambda)(-2-\lambda) -4 = -2-\lambda+2\lambda+\lambda^{2}-4=\lambda^{2}+\lambda-6=0   \\
\Rightarrow \lambda^{2}+\lambda-6=(\lambda+3)(\lambda-2)   \\  
\equiv \lambda=-3\quad \lambda=2
\end{align*}
$$

- $\lambda_{1}=-3\rightarrow (A+3I)\mathbf{K}=\begin{pmatrix}1+3 & 1\\ 4 & -2+3\end{pmatrix}\mathbf{K}=\begin{pmatrix}4 & 1\\ 4 & 1\end{pmatrix}\mathbf{K}=\begin{pmatrix}4k_{1}+k_{2}\\ 4k_{1}-k_{2}\end{pmatrix}=0$, which means $\mathbf{K}=\begin{pmatrix}1\\ 1\end{pmatrix}$

- $\lambda_{1}=2\rightarrow (A-2I)\mathbf{K}=\begin{pmatrix}1-2 & 1\\ 4 & -2-2\end{pmatrix}\mathbf{K}=\begin{pmatrix}-1 & 1\\ 4 & -4\end{pmatrix}\mathbf{K}=\begin{pmatrix}-k_{1}+k_{2}\\ 4k_{1}-4k_{2}\end{pmatrix}=0$, which means $\mathbf{K}=\begin{pmatrix}1\\ -4\end{pmatrix}$

$$
\mathbf{X}=C_{1}\begin{pmatrix}1\\ 1\end{pmatrix}e^{-3t} + C_{2}\begin{pmatrix}1\\ -4\end{pmatrix}e^{2t}
$$

**c)** $\mathbf{X}' = \begin{pmatrix} 3 & -18 \\ 2 & -9 \end{pmatrix}\mathbf{X}$

$$
\begin{align*}
|A-\lambda I|=\left|\begin{pmatrix} 3 & -18 \\ 2 & -9 \end{pmatrix}-\lambda\begin{pmatrix}1 & 0\\ 0 & 1\end{pmatrix}\right|  \\
\Rightarrow |A-\lambda I|=\begin{vmatrix}3-\lambda & -18\\ 2 & -9-\lambda\end{vmatrix} \\
\Rightarrow |A-\lambda I|=(3-\lambda)(-9-\lambda) + 36 = -27 - 3\lambda + 9\lambda + \lambda^{2} + 36 = \lambda^{2} + 6\lambda + 9 = 0   \\
\Rightarrow \lambda^{2} + 6\lambda +9 = (\lambda+3)^{2} = 0   \\  
\equiv \lambda=-3\quad\text{double}
\end{align*}
$$

- $\lambda =-3\rightarrow (A+3I)\mathbf{K}=\begin{pmatrix}3+3 & -18\\ 2 & -9+3\end{pmatrix}\mathbf{K}=\begin{pmatrix}6 & -18\\ 2 & -6\end{pmatrix}\mathbf{K}=0$, which means $\mathbf{K}=\begin{pmatrix}3\\ 1\end{pmatrix}$

The generalized eigenvector is $(A+3I)\mathbf{P}=K$, which means $6p_1 - 18p_2 = 3$ and $2p_1 -6p_2=1$, if $p_2 = 0$, then $p_1=\frac{1}{2}$, therefore

$$
\mathbf{X}=C_{1}\begin{pmatrix}3\\ 1\end{pmatrix}e^{-3t} + C_{2}\left[\begin{pmatrix}3\\ 1\end{pmatrix}te^{-3t} + \begin{pmatrix}\frac{1}{2}\\ 0\end{pmatrix}e^{-3t}\right]
$$

**d)** $\mathbf{X}' = \begin{pmatrix} 6 & -1 \\ 5 & 4 \end{pmatrix}\mathbf{X}$

$\lambda^2 - 10\lambda + 29 = 0 \Rightarrow \lambda = 5 \pm 2i$.

For $\lambda = 5 + 2i$: first row of $(A - \lambda I)\mathbf{K} = \mathbf{0}$ is $(1 - 2i)k_1 - k_2 = 0$, so $\mathbf{K} = \begin{pmatrix} 1 \\ 1 - 2i \end{pmatrix}$, with $\mathbf{B}_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$, $\mathbf{B}_2 = \begin{pmatrix} 0 \\ -2 \end{pmatrix}$.

$$
\mathbf{X} = c_1e^{5t}\begin{pmatrix} \cos 2t \\ \cos 2t + 2\sin 2t \end{pmatrix} + c_2e^{5t}\begin{pmatrix} \sin 2t \\ \sin 2t - 2\cos 2t \end{pmatrix}
$$

Complex eigenvalues with $\alpha = 5 > 0$ → **unstable spiral (spiral source)**.

**e)** $\mathbf{X}' = \begin{pmatrix} 1 & -2 & 2 \\ -2 & 1 & -2 \\ 2 & -2 & 1 \end{pmatrix}\mathbf{X}$ (hint: $\lambda = -1$ is a double eigenvalue)

$\det(A - \lambda I) = -(\lambda + 1)^2(\lambda - 5)$.

- $\lambda = -1$: $A + I = \begin{pmatrix} 2 & -2 & 2 \\ -2 & 2 & -2 \\ 2 & -2 & 2 \end{pmatrix}$, a single equation $k_1 - k_2 + k_3 = 0$ → two independent eigenvectors: $\begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}$, $\begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix}$.
- $\lambda = 5$: $A - 5I = \begin{pmatrix} -4 & -2 & 2 \\ -2 & -4 & -2 \\ 2 & -2 & -4 \end{pmatrix} \Rightarrow \mathbf{K} = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}$.

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}e^{-t} + c_2\begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix}e^{-t} + c_3\begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}e^{5t}
$$

(The repeated eigenvalue is not defective because $A$ is symmetric, so no $te^{-t}$ term appears.)

**f)** $\mathbf{X}' = \begin{pmatrix} -1 & 2 \\ -2 & -1 \end{pmatrix}\mathbf{X},\quad \mathbf{X}(0) = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$

For $\lambda = -1 + 2i$: $-2ik_1 + 2k_2 = 0 \Rightarrow \mathbf{K} = \begin{pmatrix} 1 \\ i \end{pmatrix}$, $\mathbf{B}_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$, $\mathbf{B}_2 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$.

$$
\mathbf{X} = c_1e^{-t}\begin{pmatrix} \cos 2t \\ -\sin 2t \end{pmatrix} + c_2e^{-t}\begin{pmatrix} \sin 2t \\ \cos 2t \end{pmatrix}
$$

$\mathbf{X}(0) = \begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$:

$$
\mathbf{X} = e^{-t}\begin{pmatrix} \cos 2t \\ -\sin 2t \end{pmatrix}
$$

$\alpha = -1 < 0$ → **stable spiral (spiral sink)**, asymptotically stable.

---

## **2.5 Eigenvalues and eigenvectors with a CAS**

### **Exercise 2.5**
Use SymPy (or any CAS) to obtain the eigenvalues and eigenvectors, then write the general solution by hand from the output.

**a)** $\mathbf{X}' = \begin{pmatrix} -4 & 1 & 1 \\ 1 & 5 & -1 \\ 0 & 1 & -3 \end{pmatrix}\mathbf{X}$

**b)** Convert $y''' + 6y'' + 11y' + 6y = 0$ to a first-order system, find the eigenvalues and eigenvectors of its matrix with a CAS, write the general solution of the system, and read off $y(t)$.

---

## **2.6 Nonhomogeneous systems**

### **Exercise 2.6 — Undetermined coefficients**

**a)** $\mathbf{X}' = \begin{pmatrix} -1 & 2 \\ -1 & 1 \end{pmatrix}\mathbf{X} + \begin{pmatrix} -8 \\ 3 \end{pmatrix}$

Homogeneus part

$$
\begin{vmatrix} -1 -\lambda & 2 \\ -1 & 1-\lambda \end{vmatrix} = -1+\lambda-\lambda +\lambda^{2} + 2 = \lambda^{2} + 1\RIghtarrow \lambda=\pm i
$$

For $\lambda = i$, $(-1-i)k_{1} + 2k_{2}=0$, let $k_{1}=2,\quad k_{2}=1+i$, then $\mathbf{B}_{1}=\begin{pmatrix}2\\ 1\end{pmatrix}$ and $\mathbf{B}_{2}=\begin{pmatrix}0\\ 1\end{pmatrix}$

Let the particular solution be $\mathbf{X}_{p}=\mathbf{B}_{1}=\begin{pmatrix}a\\ b\end{pmatrix}$

$$
\begin{align*}
-a+2b= 8    \\
-a+b=-3
\end{align*}
$$

We have $b=11$ and $a=14$. Therefore

$$
\mathbf{X}=C_{1}\begin{pmatrix}2\cos{(t)}\\ \cos{(t)}-\sin{(t)}\end{pmatrix}+C_{2}\begin{pmatrix}2\sin{(t)}\\ \cos{(t)}+\sin{(t)}\end{pmatrix}+\begin{pmatrix}14\\ 11\end{pmatrix}
$$

**b)** $\mathbf{X}' = \begin{pmatrix} 6 & 1 \\ 4 & 3 \end{pmatrix}\mathbf{X} + \begin{pmatrix} 6t \\ -10t + 4 \end{pmatrix}$

Homogeneus part

$$
\begin{vmatrix} 6 -\lambda & 1 \\ 4 & 3-\lambda \end{vmatrix} = 18 - 6\lambda - 3\lambda +\lambda^{2} - 4 = \lambda^{2} -9\lambda + 14\Rightarrow (\lambda-7)(\lambda-2)
$$

- $\lambda_{1}=7\rightarrow (A+3I)\mathbf{K}=\begin{pmatrix}6-7 & 1\\ 4 & 3-7\end{pmatrix}\mathbf{K}=\begin{pmatrix}-1 & 1\\ 4 & -4\end{pmatrix}\mathbf{K}=\begin{pmatrix}-k_{1}+k_{2}\\ 4k_{1}-4k_{2}\end{pmatrix}=0$, which means $\mathbf{K}=\begin{pmatrix}1\\ 1\end{pmatrix}$

- $\lambda_{1}=2\rightarrow (A-2I)\mathbf{K}=\begin{pmatrix}6-2 & 1\\ 4 & 3-2\end{pmatrix}\mathbf{K}=\begin{pmatrix}4 & 1\\ 4 & 1\end{pmatrix}\mathbf{K}=\begin{pmatrix}4k_{1}+k_{2}\\ 4k_{1}+k_{2}\end{pmatrix}=0$, which means $\mathbf{K}=\begin{pmatrix}1\\ -4\end{pmatrix}$

$$
\mathbf{X}_h =C_{1}\begin{pmatrix}1\\ 1\end{pmatrix}e^{7t} + C_{2}\begin{pmatrix}1\\ -4\end{pmatrix}e^{2t}
$$

*Particular:* $\mathbf{X}_p = \begin{pmatrix} a_2 \\ b_2 \end{pmatrix}t + \begin{pmatrix} a_1 \\ b_1 \end{pmatrix}$. Substituting, $\begin{pmatrix} a_2 \\ b_2 \end{pmatrix} = A\mathbf{X}_p + \mathbf{F}$:

Coefficients of $t$:

$$
\begin{aligned}
6a_2 + b_2 + 6 &= 0 \\
4a_2 + 3b_2 - 10 &= 0
\end{aligned}
\Rightarrow a_2 = -2,\; b_2 = 6.
$$

Constant terms:

$$
\begin{aligned}
6a_1 + b_1 &= a_2 = -2 \\
4a_1 + 3b_1 + 4 &= b_2 = 6
\end{aligned}
\Rightarrow a_1 = -\tfrac{4}{7},\; b_1 = \tfrac{10}{7}.
$$

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ -4 \end{pmatrix}e^{2t} + c_2\begin{pmatrix} 1 \\ 1 \end{pmatrix}e^{7t} + \begin{pmatrix} -2 \\ 6 \end{pmatrix}t + \begin{pmatrix} -\frac{4}{7} \\ \frac{10}{7} \end{pmatrix}
$$


**c)** $\mathbf{X}' = \begin{pmatrix} 4 & \frac{1}{3} \\ 9 & 6 \end{pmatrix}\mathbf{X} + \begin{pmatrix} -3 \\ 10 \end{pmatrix}e^{t}$

*Homogeneous:* $\lambda^2 - 10\lambda + 21 = (\lambda - 3)(\lambda - 7) = 0$.

- $\lambda = 3$: $\begin{pmatrix} 1 & \frac{1}{3} \\ 9 & 3 \end{pmatrix}\mathbf{K} = \mathbf{0} \Rightarrow \mathbf{K}_1 = \begin{pmatrix} 1 \\ -3 \end{pmatrix}$
- $\lambda = 7$: $\begin{pmatrix} -3 & \frac{1}{3} \\ 9 & -1 \end{pmatrix}\mathbf{K} = \mathbf{0} \Rightarrow \mathbf{K}_2 = \begin{pmatrix} 1 \\ 9 \end{pmatrix}$

*Particular:* $1$ is not an eigenvalue, so $\mathbf{X}_p = \begin{pmatrix} a \\ b \end{pmatrix}e^{t}$:

$$
\begin{aligned}
a &= 4a + \tfrac{1}{3}b - 3 \\
b &= 9a + 6b + 10
\end{aligned}
\Rightarrow
\begin{aligned}
9a + b &= 9 \\
9a + 5b &= -10
\end{aligned}
\Rightarrow b = -\tfrac{19}{4},\; a = \tfrac{55}{36}.
$$

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ -3 \end{pmatrix}e^{3t} + c_2\begin{pmatrix} 1 \\ 9 \end{pmatrix}e^{7t} + \begin{pmatrix} \frac{55}{36} \\ -\frac{19}{4} \end{pmatrix}e^{t}
$$

---

### **Exercise 2.7 — Variation of parameters**

**a)** $\mathbf{X}' = \begin{pmatrix} 3 & -3 \\ 2 & -2 \end{pmatrix}\mathbf{X} + \begin{pmatrix} 4 \\ -1 \end{pmatrix}$

*Homogeneous:* $\lambda^2 - \lambda = 0 \Rightarrow \lambda = 0, 1$.

- $\lambda = 0$: $3k_1 - 3k_2 = 0 \Rightarrow \mathbf{K}_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$
- $\lambda = 1$: $2k_1 - 3k_2 = 0 \Rightarrow \mathbf{K}_2 = \begin{pmatrix} 3 \\ 2 \end{pmatrix}$

$$
\Phi = \begin{pmatrix} 1 & 3e^{t} \\ 1 & 2e^{t} \end{pmatrix},\quad \det\Phi = -e^{t},\quad
\Phi^{-1} = \begin{pmatrix} -2 & 3 \\ e^{-t} & -e^{-t} \end{pmatrix}.
$$

$$
\Phi^{-1}\mathbf{F} = \begin{pmatrix} -8 - 3 \\ 4e^{-t} + e^{-t} \end{pmatrix} = \begin{pmatrix} -11 \\ 5e^{-t} \end{pmatrix}
\Rightarrow
\int\Phi^{-1}\mathbf{F}\,dt = \begin{pmatrix} -11t \\ -5e^{-t} \end{pmatrix}.
$$

$$
\mathbf{X}_p = \Phi\begin{pmatrix} -11t \\ -5e^{-t} \end{pmatrix} = \begin{pmatrix} -11t - 15 \\ -11t - 10 \end{pmatrix}.
$$

$$
\mathbf{X} = c_1\begin{pmatrix} 1 \\ 1 \end{pmatrix} + c_2\begin{pmatrix} 3 \\ 2 \end{pmatrix}e^{t} - \begin{pmatrix} 11 \\ 11 \end{pmatrix}t - \begin{pmatrix} 15 \\ 10 \end{pmatrix}
$$

(Here $\mathbf{F}$ is constant but $\lambda = 0$ is an eigenvalue, which is why a $t$ term appears: the resonance case from the notes.)

**b)** $\mathbf{X}' = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}\mathbf{X} + \begin{pmatrix} \sec t \\ 0 \end{pmatrix},\quad -\frac{\pi}{2} < t < \frac{\pi}{2}$

*Homogeneous:* $\lambda = \pm i$; for $\lambda = i$, $\mathbf{K} = \begin{pmatrix} 1 \\ i \end{pmatrix}$:

$$
\Phi = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix},\quad \det\Phi = 1,\quad
\Phi^{-1} = \begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}.
$$

$$
\Phi^{-1}\mathbf{F} = \begin{pmatrix} \cos t\sec t \\ \sin t\sec t \end{pmatrix} = \begin{pmatrix} 1 \\ \tan t \end{pmatrix}
\Rightarrow
\int\Phi^{-1}\mathbf{F}\,dt = \begin{pmatrix} t \\ -\ln(\cos t) \end{pmatrix}.
$$

$$
\mathbf{X}_p = \Phi\begin{pmatrix} t \\ -\ln(\cos t) \end{pmatrix}
= \begin{pmatrix} t\cos t - \sin t\ln(\cos t) \\ -t\sin t - \cos t\ln(\cos t) \end{pmatrix}.
$$

$$
\mathbf{X} = c_1\begin{pmatrix} \cos t \\ -\sin t \end{pmatrix} + c_2\begin{pmatrix} \sin t \\ \cos t \end{pmatrix} + \begin{pmatrix} \cos t \\ -\sin t \end{pmatrix}t - \begin{pmatrix} \sin t \\ \cos t \end{pmatrix}\ln(\cos t)
$$

---

## **2.7 Laplace transform for systems**

### **Exercise 2.8**
Solve using the Laplace transform.

**a)** $x' = -x + y,\quad y' = 2x,\quad x(0) = 0,\quad y(0) = 1$

Let's apply the Laplace Transform

$$
\begin{align*}
\mathbf{L}\{x' \} = -\mathbf{L}\{x\} +\mathbf{L}\{y\}   \\
\text{by shifting}  \\
sX - x(0) = -X + Y  \\
sX = Y - X
\end{align*}
$$

On the other hand

$$
\begin{align*}
\mathbf{L}\{y' \} = 2\mathbf{L}\{x\} \\
\text{by shifting}  \\
sY - y(0) = 2X  \\
sY - 1 = 2X
\end{align*}
$$

We have the system

$$
\begin{align*}
sX = Y - X  \\
sY - 1 = 2X
\end{align*}
$$

which is equivalent to

$$
\begin{align*}
(s+1)X -Y = 0  \\
sY - 2X = 1
\end{align*}
$$

From the first equation we have $Y=X(s+1)$. Substituting in the second equation we have $s(s+1)X - 2X=1$, so

$$
\begin{align*}
X(s(s+1)-2)=1    \\
X=\frac{1}{s^{2} + s -2}  \\
X=\frac{1}{(s-1)(s+2)}
\end{align*}
$$

We can decompose using partial fractions as

$$
\begin{align*}
\frac{1}{(s-1)(s+2)}=\frac{A}{s-1} + \frac{B}{s+2}    \\
\Rightarrow 1 = A(s+2) + B(s-1)   \\
\Rightarrow 1=As+2A + Bs -B   \\
\Rightarrow A+B=0,\quad 2A-B=1  \\
\Rightarrow A=\frac{1}{3},\quad B=-\frac{1}{3}
\end{align*}
$$

Which means

$$
X=\frac{1}{(s-1)(s+2)}=\frac{1}{3}\frac{1}{s-1} - \frac{1}{3}\frac{1}{s+2}=\frac{1}{3}\left(\frac{1}{s-1}-\frac{1}{s+2}\right)
$$

we have

$$
Y = (s+1)X=\frac{s+1}{(s-1)(s+2)}
$$

By partial fractions 

$$
\begin{align*}
s+1=A(s+2) + B(s-1)    \\
s+1=As + 2A + Bs -B    \\
A+B=1,\quad 2A-B=1  \\
A=\frac{2}{3},\quad B=\frac{1}{3}   \\
\therefore Y=\frac{2}{3}\frac{1}{s-1}+\frac{1}{3}\frac{1}{s+2}
\end{align*}
$$

$$
x = \tfrac{1}{3}\left(e^{t} - e^{-2t}\right),\qquad y = \tfrac{1}{3}\left(2e^{t} + e^{-2t}\right)
$$

**b)** $x' = x - 2y,\quad y' = 5x - y,\quad x(0) = -1,\quad y(0) = 2$

Transform:

$$
\begin{aligned}
sX + 1 &= X - 2Y \\
sY - 2 &= 5X - Y
\end{aligned}
\quad\Rightarrow\quad
\begin{aligned}
(s - 1)X + 2Y &= -1 \\
-5X + (s + 1)Y &= 2
\end{aligned}
$$

Determinant: $(s - 1)(s + 1) + 10 = s^2 + 9$. By Cramer's rule:

$$
X = \frac{-(s + 1) - 4}{s^2 + 9} = \frac{-s - 5}{s^2 + 9},\qquad
Y = \frac{2(s - 1) - 5}{s^2 + 9} = \frac{2s - 7}{s^2 + 9}.
$$

$$
X = -\frac{s}{s^2 + 9} - \frac{5}{3}\frac{3}{s^2 + 9},\qquad Y = 2\frac{s}{s^2 + 9} - \frac{7}{3}\frac{3}{s^2 + 9}.
$$

$$
x = -\cos 3t - \tfrac{5}{3}\sin 3t,\qquad y = 2\cos 3t - \tfrac{7}{3}\sin 3t
$$

**c)** $x' = -y,\quad y' = x + \mathcal{U}(t - \pi),\quad x(0) = 0,\quad y(0) = 0$ (here $\mathcal{U}$ is the unit step)

Transform:

$$
sX = -Y,\qquad sY = X + \frac{e^{-\pi s}}{s}.
$$

Substituting $X = -Y/s$: $\left(s + \frac{1}{s}\right)Y = \frac{e^{-\pi s}}{s} \Rightarrow$

$$
Y = \frac{e^{-\pi s}}{s^2 + 1},\qquad X = -\frac{e^{-\pi s}}{s(s^2 + 1)} = -e^{-\pi s}\left(\frac{1}{s} - \frac{s}{s^2 + 1}\right).
$$

By the second shifting theorem:

$$
x = -\left[1 - \cos(t - \pi)\right]\mathcal{U}(t - \pi),\qquad y = \sin(t - \pi)\,\mathcal{U}(t - \pi)
$$

Equivalently, since $\cos(t - \pi) = -\cos t$ and $\sin(t - \pi) = -\sin t$: $x = -(1 + \cos t)\,\mathcal{U}(t - \pi)$, $y = -\sin t\,\mathcal{U}(t - \pi)$.

**d)** $x'' + x - y = 0,\quad y'' + y - x = 0,\quad x(0) = 0,\; x'(0) = -2,\; y(0) = 0,\; y'(0) = 1$

Transform (note $\mathcal{L}\{x''\} = s^2X - s\cdot 0 - (-2) = s^2X + 2$ and $\mathcal{L}\{y''\} = s^2Y - 1$):

$$
\begin{aligned}
(s^2 + 1)X - Y &= -2 \\
-X + (s^2 + 1)Y &= 1
\end{aligned}
$$

Determinant: $(s^2 + 1)^2 - 1 = s^2(s^2 + 2)$.

$$
X = \frac{-2(s^2 + 1) + 1}{s^2(s^2 + 2)} = \frac{-2s^2 - 1}{s^2(s^2 + 2)} = -\frac{1}{2}\frac{1}{s^2} - \frac{3}{2}\frac{1}{s^2 + 2},
$$

$$
Y = \frac{(s^2 + 1) - 2}{s^2(s^2 + 2)} = \frac{s^2 - 1}{s^2(s^2 + 2)} = -\frac{1}{2}\frac{1}{s^2} + \frac{3}{2}\frac{1}{s^2 + 2}.
$$

Using $\mathcal{L}^{-1}\left\{\frac{1}{s^2 + 2}\right\} = \frac{1}{\sqrt{2}}\sin\sqrt{2}t$:

$$
x = -\frac{t}{2} - \frac{3}{2\sqrt{2}}\sin\sqrt{2}\,t,\qquad y = -\frac{t}{2} + \frac{3}{2\sqrt{2}}\sin\sqrt{2}\,t
$$

---

## **2.8 Applications**

### **Exercise 2.9 — Mixing**
Tank A and tank B each contain 50 L of liquid. Pure water enters tank A at 3 L/min. Mixture flows from A to B at 4 L/min and from B back to A at 1 L/min; mixture is drained from B at 3 L/min. Initially tank A contains 25 kg of dissolved salt and tank B contains pure water.

**a)** Set up the IVP for the amounts of salt $x_1(t)$, $x_2(t)$.

Volumes stay at 50 L (A: $3 + 1$ in, $4$ out; B: $4$ in, $1 + 3$ out).

$$
x_1' = -\frac{4}{50}x_1 + \frac{1}{50}x_2,\qquad x_2' = \frac{4}{50}x_1 - \frac{4}{50}x_2,\qquad x_1(0) = 25,\; x_2(0) = 0.
$$

**b)** Solve it.

$A = \dfrac{1}{50}\begin{pmatrix} -4 & 1 \\ 4 & -4 \end{pmatrix}$. For $M = \begin{pmatrix} -4 & 1 \\ 4 & -4 \end{pmatrix}$: $(\mu + 4)^2 = 4 \Rightarrow \mu = -2, -6$, so $\lambda = -\frac{1}{25},\; -\frac{3}{25}$.

- $\mu = -2$: $-2k_1 + k_2 = 0 \Rightarrow \mathbf{K}_1 = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$
- $\mu = -6$: $2k_1 + k_2 = 0 \Rightarrow \mathbf{K}_2 = \begin{pmatrix} 1 \\ -2 \end{pmatrix}$

Initial conditions: $c_1 + c_2 = 25$, $2c_1 - 2c_2 = 0 \Rightarrow c_1 = c_2 = \frac{25}{2}$.

$$
x_1 = \tfrac{25}{2}\left(e^{-t/25} + e^{-3t/25}\right),\qquad x_2 = 25\left(e^{-t/25} - e^{-3t/25}\right)
$$

**c)** When is the amount of salt in tank B at its maximum, and how much is it?

$x_2' = -e^{-t/25} + 3e^{-3t/25} = 0 \Rightarrow e^{2t/25} = 3$:

$$
t = \tfrac{25}{2}\ln 3 \approx 13.7\ \text{min},\qquad x_2 = 25\left(\tfrac{1}{\sqrt{3}} - \tfrac{1}{3\sqrt{3}}\right) = \tfrac{50}{3\sqrt{3}} \approx 9.62\ \text{kg}.
$$

Both amounts tend to 0 as $t \to \infty$ (the salt is flushed out).

### **Exercise 2.10 — Coupled springs**
Two unit masses are connected in a line by three springs with constant $k = 1$ (wall–mass–mass–wall), so that

$$
x_1'' = -2x_1 + x_2,\qquad x_2'' = x_1 - 2x_2.
$$

The first mass is displaced one unit and both are released from rest: $x_1(0) = 1$, $x_2(0) = 0$, $x_1'(0) = x_2'(0) = 0$. Find $x_1(t)$, $x_2(t)$ and the natural frequencies of the system.

Add and subtract the equations. With $p = x_1 + x_2$ and $q = x_1 - x_2$:

$$
p'' = -p,\qquad q'' = -3q,
$$

with $p(0) = 1$, $p'(0) = 0$, $q(0) = 1$, $q'(0) = 0$. Hence $p = \cos t$, $q = \cos\sqrt{3}t$, and

$$
x_1 = \tfrac{1}{2}\left(\cos t + \cos\sqrt{3}\,t\right),\qquad x_2 = \tfrac{1}{2}\left(\cos t - \cos\sqrt{3}\,t\right)
$$

Natural frequencies: $\omega_1 = 1$ (masses moving together, mode $\begin{pmatrix} 1 \\ 1 \end{pmatrix}$) and $\omega_2 = \sqrt{3}$ (masses moving in opposition, mode $\begin{pmatrix} 1 \\ -1 \end{pmatrix}$).

*Same result from the matrix:* $A = \begin{pmatrix} -2 & 1 \\ 1 & -2 \end{pmatrix}$ has eigenvalues $-1, -3$, so $\omega = \sqrt{-\lambda} = 1, \sqrt{3}$.

*With Laplace:* $(s^2 + 2)X_1 - X_2 = s$, $-X_1 + (s^2 + 2)X_2 = 0$, determinant $(s^2 + 1)(s^2 + 3)$, giving $X_1 = \frac{1}{2}\left(\frac{s}{s^2 + 1} + \frac{s}{s^2 + 3}\right)$, $X_2 = \frac{1}{2}\left(\frac{s}{s^2 + 1} - \frac{s}{s^2 + 3}\right)$.

---

### **Exercise 2.11 — Electrical network**
The currents in a two-loop network satisfy

$$
i_1' = -3i_1 + i_2 + 6,\qquad i_2' = i_1 - 3i_2 + 2,\qquad i_1(0) = i_2(0) = 0.
$$

Find $i_1(t)$, $i_2(t)$ and the steady-state currents.

$\mathbf{I}' = \begin{pmatrix} -3 & 1 \\ 1 & -3 \end{pmatrix}\mathbf{I} + \begin{pmatrix} 6 \\ 2 \end{pmatrix}$.

*Homogeneous:* $(\lambda + 3)^2 = 1 \Rightarrow \lambda = -2, -4$ with $\mathbf{K}_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$, $\mathbf{K}_2 = \begin{pmatrix} 1 \\ -1 \end{pmatrix}$.

*Particular (constant):* $-3a + b + 6 = 0$, $a - 3b + 2 = 0 \Rightarrow a = \frac{5}{2},\; b = \frac{3}{2}$.

*Initial conditions:* $c_1 + c_2 = -\frac{5}{2}$, $c_1 - c_2 = -\frac{3}{2} \Rightarrow c_1 = -2,\; c_2 = -\frac{1}{2}$.

$$
i_1 = \tfrac{5}{2} - 2e^{-2t} - \tfrac{1}{2}e^{-4t},\qquad i_2 = \tfrac{3}{2} - 2e^{-2t} + \tfrac{1}{2}e^{-4t}
$$

Steady state ($t \to \infty$): $i_1 \to \frac{5}{2}$, $i_2 \to \frac{3}{2}$.

---

# **Part 3 — Introduction to Partial Differential Equations**

---

## **3.1 Classical problems**

### **Exercise 3.1**
Write the boundary value problem (PDE, boundary conditions, initial conditions) that models each situation. Do not solve.

**a)** A thin rod of length $L$ with diffusivity $k$, initial temperature $f(x)$, whose two ends are kept at $0°$.

$ku_{xx} = u_t,\; 0 < x < L,\; t > 0;\quad u(0,t) = 0,\; u(L,t) = 0;\quad u(x,0) = f(x)$.

**b)** The same rod, but with both ends insulated.

$ku_{xx} = u_t,\; 0 < x < L,\; t > 0;\quad u_x(0,t) = 0,\; u_x(L,t) = 0;\quad u(x,0) = f(x)$.

**c)** A string of length $L$ fixed at both ends, released from rest from the initial shape $f(x)$.

$c^2u_{xx} = u_{tt},\; 0 < x < L,\; t > 0;\quad u(0,t) = 0,\; u(L,t) = 0;\quad u(x,0) = f(x),\; u_t(x,0) = 0$.

**d)** The steady-state temperature in a rectangular plate $0 < x < a$, $0 < y < b$ whose left, right and bottom edges are kept at $0°$ and whose top edge is kept at temperature $f(x)$.

$u_{xx}+u_{yy}=0,\quad 0< x < a,\quad 0< y < b,\quad u(0,y) = 0,\; u(a,y) = 0;\quad u(x,0) = 0,\; u(x,b) = f(x)$. (No initial condition: steady state.)

---

## **3.2 Classification**

### **Exercise 3.2**
State the order, and whether the equation is linear or nonlinear; if linear, whether it is homogeneous.

**a)** $u_t = ku_{xx}$

Order: 2
Linear and Homogeneous

**b)** $u_{xx} + u_{yy} = \sin x$

Order: 2
Linear and Non-Homogeneous

**c)** $uu_x + u_y = 0$

Order: 1
Non Linear

**d)** $u_{tt} = c^2u_{xx} - u_t$

Order: 2
Linear and Homogeneous

### **Exercise 3.3**
Classify as hyperbolic, parabolic or elliptic.

**a)** $u_{xx} + 3u_{xy} + u_{yy} = 0$

We have $9-4(1)(1)=5 > 0$, then is hyperbolic

**b)** $u_{xx} - 2u_{xy} + u_{yy} = 0$

We have $4-4(1)(1)=0$, then is parabolic

**c)** $u_{xx} + 2u_{xy} + 5u_{yy} = 0$

We have $4-4(1)(5)=4-20=-16 < 0$, then is eliptic

**d)** $u_{xx} = 9u_{xy}$

We have $81-4(1)(0)=81 > 0$, then is hyperbolic

**e)** $u_t = ku_{xx}$

We have $0-4(0)(k)=0$, then is parabolic

**f)** $yu_{xx} + u_{yy} = 0$ (depends on the region)

We have $0-4(y)(1)=-4y$, if $y>0\rightarrow -4y<0$, then is eliptic, if $y<0\rightarrow -4y > 0$, then is hyperbolic, otherwise, is eliptic

---

## **3.3 Concept of solution. Integral surfaces**

### **Exercise 3.4**
Verify that the given function is a solution of the PDE.

**a)** $u = e^{-4t}\sin 2x$;  $u_t = u_{xx}$

$$
u_{t}=-4u
$$

On the other hand

$$
u_{xx}=(2e^{-4t}\cos{(2x)})_{x}=-4e^{-4t}\sin{(2x)}=-4u
$$

Therefore is solution

**b)** $u = \sin(x - ct) + (x + ct)^2$;  $u_{tt} = c^2u_{xx}$

$$
u_{tt}=\frac{\partial}{\partial t}(-c\cos{(x-ct)}+2c(x+ct))=-c^{2}\sin{(x-ct)}+2c^{2}=c^{2}\left(2-\sin{(x-ct)}\right)
$$

$$
u_{xx}=\frac{\partial}{\partial x}(\cos{(x-ct)}+2(x+ct))=-\sin{(x-ct)}+2= 2-\sin{(x-ct)}
$$

Which means $c^{2}u_{xx}=c^{2}\left(2-\sin{(x-ct)}\right)=u_{tt}$

**c)** $u = \ln(x^2 + y^2)$;  $u_{xx} + u_{yy} = 0$ for $(x,y) \neq (0,0)$

$$
u_{xx}=\frac{\partial}{\partial x}\left(\frac{2x}{x^{2}+y^{2}}\right)=\frac{2(x^{2}+y^{2})-2x(2x)}{(x^{2}+y^{2})^{2}}=\frac{2y^{2}-2x^{2}}{(x^{2}+y^{2})^{2}}
$$

$$
u_{yy}=\frac{\partial}{\partial y}\left(\frac{2y}{x^{2}+y^{2}}\right)=\frac{2(x^{2}+y^{2})-2y(2y)}{(x^{2}+y^{2})^{2}}=\frac{2x^{2}-2y^{2}}{(x^{2}+y^{2})^{2}}
$$

Where $u_{xx}+u_{yy}=0$

**d)** $u = x^2 - y^2$;  $u_{xx} + u_{yy} = 0$

$$
u_{xx}=2,\quad u_{yy}=-2,\quad u_{xx}+u_{yy}=0
$$

Therefore is solution.

---

### **Exercise 3.5**
**a)** Show that $z = f(x^2 + y^2)$ is an integral surface of $yz_x - xz_y = 0$ for every differentiable $f$. What kind of surfaces are these?

With $w = x^2 + y^2$: $z_x = 2xf'(w)$, $z_y = 2yf'(w)$, so

$$
yz_x - xz_y = 2xyf'(w) - 2xyf'(w) = 0\ ✓
$$

$z$ depends only on the distance to the $z$-axis: the integral surfaces are the **surfaces of revolution** about the $z$-axis (e.g. the paraboloid $z = x^2 + y^2$, the cone $z = \sqrt{x^2 + y^2}$).

**b)** Show that $u = f\left(\dfrac{y}{x}\right)$ satisfies $xu_x + yu_y = 0$ for every differentiable $f$.

With $w = y/x$: $u_x = -\dfrac{y}{x^2}f'(w)$, $u_y = \dfrac{1}{x}f'(w)$, so

$$
xu_x + yu_y = -\frac{y}{x}f'(w) + \frac{y}{x}f'(w) = 0\ ✓
$$

---

## **3.4 Easily integrable equations**

### **Exercise 3.6**
Find the general solution $u(x,y)$ by integration.

**a)** $u_x = 2xy$

**b)** $u_{xy} = 0$

**c)** $u_{yy} = 6y$

**d)** $u_{xy} = x + y$

**e)** $u_{xx} - u = 0$

**f)** $u_{xy} + u_x = 0$

**g)** $u_x = 3x^2 + y,\quad u(0,y) = \sin y$

---

## **3.5 Linear second-order equations**

### **Exercise 3.7**
**a)** Verify that $u_1 = e^{-t}\sin x$ and $u_2 = e^{-4t}\sin 2x$ solve $u_t = u_{xx}$, and check directly that $u = 3u_1 - 5u_2$ is also a solution. Which principle does this illustrate?

**b)** Find the general solution of $u_{xx} - 3u_{xy} + 2u_{yy} = 0$ by trying $u = f(y + mx)$.

**c)** Find the general solution of $u_{xx} - 2u_{xy} + u_{yy} = 0$.

---

## **3.6 Separation of variables**

### **Exercise 3.8 — Product solutions**
Find product solutions $u = X(x)Y(y)$.

**a)** $u_x = u_y$

**b)** $xu_x = yu_y$

### **Exercise 3.9 — Heat equation (parabolic)**

**a)** $u_t = u_{xx},\; 0 < x < \pi;\quad u(0,t) = u(\pi,t) = 0;\quad u(x,0) = 3\sin 2x - \sin 5x$

**b)** $u_t = u_{xx},\; 0 < x < \pi;\quad u(0,t) = u(\pi,t) = 0;\quad u(x,0) = 100$

**c)** $u_t = u_{xx},\; 0 < x < \pi;\quad u_x(0,t) = u_x(\pi,t) = 0;\quad u(x,0) = x$. What is the limit of $u$ as $t \to \infty$?

### **Exercise 3.10 — Wave equation (hyperbolic)**

**a)** $u_{tt} = 4u_{xx},\; 0 < x < \pi;\quad u(0,t) = u(\pi,t) = 0;\quad u(x,0) = \sin 3x,\; u_t(x,0) = 2\sin x$

**b)** $u_{tt} = u_{xx},\; 0 < x < \pi;\quad u(0,t) = u(\pi,t) = 0;\quad u(x,0) = x(\pi - x),\; u_t(x,0) = 0$

### **Exercise 3.11 — Laplace's equation (elliptic)**
On the square $0 < x < \pi$, $0 < y < \pi$ with $u(0,y) = u(\pi,y) = 0$ and $u(x,0) = 0$:

**a)** $u(x,\pi) = \sin x$

**b)** $u(x,\pi) = 100$

---

## **3.7 Boundary value problems with the Laplace transform**

### **Exercise 3.12**
Solve using the Laplace transform in $t$.

**a)** $u_t = u_{xx},\; 0 < x < 1;\quad u(0,t) = u(1,t) = 0;\quad u(x,0) = 3\sin 2\pi x$

**b)** $u_{tt} = 4u_{xx},\; 0 < x < 1;\quad u(0,t) = u(1,t) = 0;\quad u(x,0) = 0,\; u_t(x,0) = 2\sin 3\pi x$

**c)** Semi-infinite string: $u_{tt} = 4u_{xx},\; x > 0,\; t > 0;\quad u(0,t) = \sin t;\quad u(x,0) = 0,\; u_t(x,0) = 0;\quad u$ bounded as $x \to \infty$.

**d)** Semi-infinite rod: $u_t = u_{xx},\; x > 0,\; t > 0;\quad u(0,t) = u_0;\quad u(x,0) = u_1;\quad u$ bounded as $x \to \infty$ ($u_0, u_1$ constants). Use $\mathcal{L}^{-1}\left\{\dfrac{e^{-a\sqrt{s}}}{s}\right\} = \operatorname{erfc}\left(\dfrac{a}{2\sqrt{t}}\right)$.

---

## **3.8 Applications**

### **Exercise 3.13 — Vibrations**
A string of length 2 m is fixed at both ends; waves travel along it with speed $c = 3$ m/s. It is released from rest from the shape

$$
u(x,0) = 0.1\sin\frac{\pi x}{2} + 0.02\sin\frac{3\pi x}{2}.
$$

**a)** Find $u(x,t)$.

**b)** Find the fundamental frequency (in Hz) and the frequency of the other mode present.

**c)** Where are the nodes of the higher mode?

### **Exercise 3.14 — Heat flow**
A rod of length 1 with $k = 1$ is initially at $0°$. From $t = 0$ on, the end $x = 0$ is kept at $0°$ and the end $x = 1$ at $100°$.

**a)** Find the steady-state temperature.

**b)** Find $u(x,t)$.

### **Exercise 3.15 — Potential**
Find the bounded electrostatic potential $u(x,y)$ in the semi-infinite strip $0 < x < \pi$, $y > 0$, if the two vertical sides are grounded, $u(0,y) = u(\pi,y) = 0$, and the base is held at constant potential $u(x,0) = V_0$.

---
