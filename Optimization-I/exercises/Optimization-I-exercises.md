
---

# **Optimization I — Extraordinary Exam Level Exercises**
*Units 2–5, aligned with the Optimization I compendium. Worked solutions are in the separate solutions file.*

> Use the tableau convention of the notes (Taha): the $z$-row starts with $-c_j$; for **max** the entering variable has the most negative coefficient, for **min** the most positive. Break ties by choosing the leftmost column / the topmost row.

---

# **Unit 2 — Linear Programming Models**

---

### **Exercise 2.1 — Production planning (formulation)**
A furniture maker produces desks, tables and chairs. Each piece needs lumber and two types of labor:

| Resource | Desk | Table | Chair | Available |
|---|---|---|---|---|
| Lumber (board ft) | 8 | 6 | 1 | 48 |
| Finishing (h) | 4 | 2 | 1.5 | 20 |
| Carpentry (h) | 2 | 1.5 | 0.5 | 8 |
| Profit (\$) | 60 | 30 | 20 | |

**a)** Formulate the LP that maximizes profit.

$$
\begin{align*}
max\quad z = 60x_{d} + 30x_{t} + 20x_{c} \\
s.t. \\ 
8x_{d} + 6x_{t} + x_{c} < 48  \\
4x_{d} + 2x_{t} + 1.5x_{c} < 20  \\
2x_{d} + 1.5x_{t} + 0.5x_{c} < 8  \\
x_{d},x_{t},x_{c}\geq 0
\end{align*}
$$

**b)** Write it in matrix form, identifying $\mathbf c$, $A$ and $\mathbf b$.

$$
\begin{align*}
max\quad z = \begin{pmatrix}60 && 30 && 20\end{pmatrix}\mathbf x    \\
s.t.    \\
\begin{pmatrix}
8 && 6 && 1 \\
4 && 2 && 1.5 \\
2 && 1.5 && 0.5
\end{pmatrix}\mathbf{x}=\begin{pmatrix}48 \\ 20 \\ 8\end{pmatrix}   \\
\mathbf{x}\geq 0
\end{align*}
$$

**c)** Which LP assumptions might fail in reality here?

*Divisibility:* furniture comes in whole units (the LP may give fractions). *Proportionality:* there may be setup times or volume discounts on lumber. *Certainty:* demand and prices are assumed known and the model has no demand limits (in reality the market may not absorb any quantity).

*(It is solved with the simplex in Exercise 3.3.)*

---

### **Exercise 2.2 — Diet (formulation and graphical solution)**
A farm mixes two feeds. Each kg of feed 1 costs \$50 and contains 3 units of protein and 1 of carbohydrates; each kg of feed 2 costs \$40 and contains 1 unit of protein and 2 of carbohydrates. The daily ration must contain at least 9 units of protein and 8 of carbohydrates. Formulate the problem and solve it graphically.

$$
\begin{align*}
min\quad z= 50x_{1} + 40x_{2}   \\
s.t.    \\
3x_{1} + x_{2} \le 9 \\
x_{1} + 2x_{2} \le 8    \\
x_{1},x_{2}\geq 0
\end{align*}
$$

The region is unbounded (above both lines). Its vertices:

| Vertex | How | $z$ |
|---|---|---|
| $(0, 9)$ | protein line meets $x_2$-axis | 360 |
| $(2, 3)$ | $3x_1 + x_2 = 9$ and $x_1 + 2x_2 = 8$ | **220** |
| $(8, 0)$ | carbohydrate line meets $x_1$-axis | 400 |

Moving the isocost line $50x_1 + 40x_2 = k$ toward the origin, it last touches the region at $(2, 3)$.

**Optimum:** 2 kg of feed 1 and 3 kg of feed 2, cost \$220. (Even though the region is unbounded, the minimization has an optimum.)

---

### **Exercise 2.3 — Blending (formulation)**
A refinery blends two crudes into two gasolines:

| Crude | Octane | Cost (\$/barrel) | Available (barrels) |
|---|---|---|---|
| C1 | 95 | 55 | 5 000 |
| C2 | 85 | 45 | 8 000 |

| Gasoline | Min. octane | Price (\$/barrel) | Max. demand (barrels) |
|---|---|---|---|
| Regular | 87 | 70 | 10 000 |
| Premium | 93 | 85 | 3 000 |

The octane of a blend is the weighted average of the octanes of its components. Formulate an LP that maximizes profit, writing the quality constraints in linear form.

$x_{ij}$ = barrels of crude $i$ ($i = 1, 2$) used in gasoline $j$ ($j = R$ regular, $P$ premium). Profit = revenue − crude cost:

$$
\max\ z = (70 - 55)x_{1R} + (70 - 45)x_{2R} + (85 - 55)x_{1P} + (85 - 45)x_{2P}
= 15x_{1R} + 25x_{2R} + 30x_{1P} + 40x_{2P}
$$

subject to

$$
\begin{aligned}
& x_{1R} + x_{1P} \le 5000 && \text{(C1 available)} \\
& x_{2R} + x_{2P} \le 8000 && \text{(C2 available)} \\
& x_{1R} + x_{2R} \le 10\,000 && \text{(regular demand)} \\
& x_{1P} + x_{2P} \le 3000 && \text{(premium demand)} \\
& 95x_{1R} + 85x_{2R} \ge 87(x_{1R} + x_{2R}) \iff 8x_{1R} - 2x_{2R} \ge 0 && \text{(regular octane)} \\
& 95x_{1P} + 85x_{2P} \ge 93(x_{1P} + x_{2P}) \iff 2x_{1P} - 8x_{2P} \ge 0 && \text{(premium octane)} \\
& x_{ij} \ge 0
\end{aligned}
$$

(Optimal solution, for reference: $x_{1R} = 2000$, $x_{2R} = 8000$, $x_{1P} = 3000$, $x_{2P} = 0$, profit \$320 000. Regular has octane exactly 87; premium is all C1.)


---

### **Exercise 2.4 — Multiperiod production (formulation)**
A plant must meet demands of 100, 150 and 200 units in months 1, 2, 3. Each month it can produce up to 120 units in regular time (\$10/unit) and up to 40 in overtime (\$14/unit). Units can be stored from one month to the next at \$2/unit/month. There is no initial inventory, and the inventory at the end of month 3 must be zero. Formulate the LP that minimizes total cost.

$$
\begin{align*}
\min z = 10(x_{r1}+x_{r2}+x_{r3}) + 14(x_{o1}+x_{o2}+x_{o3}) + 2(x_{s1}+x_{s2}) \\
s.t.    \\
x_{r1}+x_{o1}+x_{s1} = 100   \\
x_{s1}+ x_{r2} + x_{o2} + x_{s2} = 150   \\
x_{s2}+x_{r3}+x_{o3} = 200   \\
x_{rt}\leq 120  \\
x_{ot}\leq 40   \\
x_{rt},x_{ot},x_{st}\geq 0  \\
t\in\{1,2,3\}   \\
\end{align*}
$$

---

### **Exercise 2.5 — Convexity**

**a)** Prove that the feasible region $\{\mathbf x : A\mathbf x \le \mathbf b,\ \mathbf x \ge \mathbf 0\}$ is convex.

A set is a convex set if $\forall a,b\in\mathbf{C}$ and $\forall t\in [0,1]$: $(1-t)a+tb\in\mathbf{C}$.

From the definition of a PL.

$$
A\mathbf x \le b
$$

If $A\mathbf y\le b$, then

$$
A(tx + (1-t)y)\leq tb + (1-t)b = b
$$

which preserves the inequity and therefore is a convex set.

**b)** Decide whether each set is convex:
1. $S_1 = \{(x_1, x_2) : x_1 + x_2 \le 4,\ x_1 \ge 0,\ x_2 \ge 0\}$

$tx_{1}+(1-t)x_{2}\leq 4t + (1-t)4=4$. Therefore is convex.

2. $S_2 = \{(x_1, x_2) : x_1^2 + x_2^2 \ge 1\}$

$(0,0)\notin S_2$. Therefore, not convex.

3. $S_3 = \{(x_1, x_2) : x_1x_2 \ge 1,\ x_1 > 0,\ x_2 > 0\}$

**c)** Is the point $(2, 2)$ an extreme point of $S_1$? And $(4, 0)$? Justify with the definition.

---

### **Exercise 2.6 — Graphical method**
Solve graphically and classify the result (unique optimum, multiple optima, unbounded, infeasible, degenerate).

**a)** $\max z = 3x_1 + 5x_2$ s.t. $x_1 \le 4$, $2x_2 \le 12$, $3x_1 + 2x_2 \le 18$, $x_1, x_2 \ge 0$.

**b)** $\min z = 2x_1 + 3x_2$ s.t. $x_1 + x_2 \ge 4$, $x_1 + 3x_2 \ge 6$, $x_1, x_2 \ge 0$.

**c)** $\max z = 2x_1 + 4x_2$ s.t. $x_1 + 2x_2 \le 5$, $x_1 + x_2 \le 4$, $x_1, x_2 \ge 0$.

**d)** $\max z = x_1 + x_2$ s.t. $x_1 - x_2 \le 1$, $-x_1 + x_2 \le 2$, $x_1, x_2 \ge 0$.

**e)** $\max z = x_1 + x_2$ s.t. $x_1 + x_2 \le 2$, $x_1 + x_2 \ge 5$, $x_1, x_2 \ge 0$.

**f)** $\max z = 3x_1 + 2x_2$ s.t. $x_1 + x_2 \le 4$, $x_1 + 3x_2 \le 6$, $x_1 \le 4$, $x_1, x_2 \ge 0$.

---

### **Exercise 2.7 — Basic solutions**
Consider $\max z = 3x_1 + 2x_2$ s.t. $x_1 + x_2 \le 4$, $x_1 + 3x_2 \le 6$, $x_1, x_2 \ge 0$.

**a)** Write it with slack variables.

**b)** List all the basic solutions, indicating the basic variables, whether each is feasible, and the corresponding point of the graph.

**c)** Find the optimum by evaluating $z$ at the basic feasible solutions.

---

# **Unit 3 — The Simplex Method**

---

### **Exercise 3.1 — Standard form**
Write in standard form (all variables $\ge 0$, equations, non-negative RHS):

$$
\begin{aligned}
\min\ z &= 2x_1 - 3x_2 + x_3 \\
\text{s.t. } & x_1 + x_2 - x_3 \ge -4 \\
& 2x_1 - x_2 + 3x_3 \le 10 \\
& x_1 + 2x_2 = 6 \\
& x_1 \ge 0,\ x_2 \text{ free},\ x_3 \le 0
\end{aligned}
$$

1. $x_2$ free: $x_2 = x_2^{+} - x_2^{-}$. $x_3 \le 0$: $x_3 = -x_3'$.
2. Constraint 1 becomes $x_1 + x_2^{+} - x_2^{-} + x_3' \ge -4$; its RHS is negative, so multiply by $-1$: $-x_1 - x_2^{+} + x_2^{-} - x_3' \le 4$, then add a slack.
3. Constraint 2 becomes $2x_1 - x_2^{+} + x_2^{-} - 3x_3' \le 10$: add a slack.
4. Constraint 3 is already an equation with RHS $\ge 0$.

$$
\begin{aligned}
\min\ z &= 2x_1 - 3x_2^{+} + 3x_2^{-} - x_3' \\
\text{s.t. } & -x_1 - x_2^{+} + x_2^{-} - x_3' + s_1 = 4 \\
& 2x_1 - x_2^{+} + x_2^{-} - 3x_3' + s_2 = 10 \\
& x_1 + 2x_2^{+} - 2x_2^{-} = 6 \\
& x_1, x_2^{+}, x_2^{-}, x_3', s_1, s_2 \ge 0
\end{aligned}
$$

---

### **Exercise 3.2 — Simplex**
Solve with the simplex method:

$$
\max z = 3x_1 + 2x_2 + 5x_3\quad\text{s.t.}\quad
\begin{cases}
x_1 + 2x_2 + x_3 \le 430 \\
3x_1 + 2x_3 \le 460 \\
x_1 + 4x_2 \le 420 \\
x_1, x_2, x_3 \ge 0
\end{cases}
$$

(This problem is used again in Unit 4.)

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | -3 | -2 | -5 | 0 | 0 | 0 | 0 |
| $s_1$ | 1 | 2 | 1 | 1 | 0 | 0 | 430 |
| $s_2$ | 3 | 0 | 2 | 0 | 1 | 0 | 460 |
| $s_3$ | 1 | 4 | 0 | 0 | 0 | 1 | 420 |

Entering $x_3$, leaving $s_2$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 9/2 | -2 | 0 | 0 | 5/2 | 0 | 1150 |
| $s_1$ | -1/2 | 2 | 0 | 1 | -1/2 | 0 | 200 |
| $x_3$ | 3/2 | 0 | 1 | 0 | 1/2 | 0 | 230 |
| $s_3$ | 1 | 4 | 0 | 0 | 0 | 1 | 420 |

Entering $x_2$, leaving $s_1$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 4 | 0 | 0 | 1 | 2 | 0 | 1350 |
| $x_2$ | -1/4 | 1 | 0 | 1/2 | -1/4 | 0 | 100 |
| $x_3$ | 3/2 | 0 | 1 | 0 | 1/2 | 0 | 230 |
| $s_3$ | 2 | 0 | 0 | -2 | 1 | 1 | 20 |

All $z$-row coefficients are $\ge 0$: **optimal**.

$$
x_1 = 0,\quad x_2 = 100,\quad x_3 = 230,\quad s_3 = 20,\quad z = 1350.
$$

### **Exercise 3.3 — Simplex**
Solve the furniture problem of Exercise 2.1 with the simplex method. Which resource is not used completely?

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | -60 | -30 | -20 | 0 | 0 | 0 | 0 |
| $s_1$ | 8 | 6 | 1 | 1 | 0 | 0 | 48 |
| $s_2$ | 4 | 2 | 3/2 | 0 | 1 | 0 | 20 |
| $s_3$ | 2 | 3/2 | 1/2 | 0 | 0 | 1 | 8 |

Entering $x_1$, leaving $s_3$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 0 | 15 | -5 | 0 | 0 | 30 | 240 |
| $s_1$ | 0 | 0 | -1 | 1 | 0 | -4 | 16 |
| $s_2$ | 0 | -1 | 1/2 | 0 | 1 | -2 | 4 |
| $x_1$ | 1 | 3/4 | 1/4 | 0 | 0 | 1/2 | 4 |

Entering $x_3$, leaving $s_2$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 0 | 5 | 0 | 0 | 10 | 10 | 280 |
| $s_1$ | 0 | -2 | 0 | 1 | 2 | -8 | 24 |
| $x_3$ | 0 | -2 | 1 | 0 | 2 | -4 | 8 |
| $x_1$ | 1 | 5/4 | 0 | 0 | -1/2 | 3/2 | 2 |

**Optimal:** 2 desks, 0 tables, 8 chairs; profit \$280. $s_1 = 24$: **24 board feet of lumber are left over**; finishing and carpentry are used completely.


### **Exercise 3.4 — Unboundedness**
Solve with the simplex: $\max z = 2x_1 + x_2$ s.t. $x_1 - x_2 \le 10$, $2x_1 \le 40$, $x_1, x_2 \ge 0$. How does the tableau show that the problem is unbounded? Give a direction along which $z \to \infty$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | -2 | -1 | 0 | 0 | 0 |
| $s_1$ | 1 | -1 | 1 | 0 | 10 |
| $s_2$ | 2 | 0 | 0 | 1 | 40 |

Entering $x_1$, leaving $s_1$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | -3 | 2 | 0 | 20 |
| $x_1$ | 1 | -1 | 1 | 0 | 10 |
| $s_2$ | 0 | 2 | -2 | 1 | 20 |

Entering $x_2$, leaving $s_2$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | -1 | 3/2 | 50 |
| $x_1$ | 1 | 0 | 0 | 1/2 | 20 |
| $x_2$ | 0 | 1 | -1 | 1/2 | 10 |

Entering $s_1$: **no positive entry in its column** → unbounded.

In the last tableau $s_1$ should enter ($-1$), but its column has no positive entry ($0$ and $-1$): it can increase without limit while $x_1$ stays at 20 and $x_2 = 10 + s_1$ grows. **Unbounded.** Direction: from $(20, 10)$, increase $x_2$ (keep $x_1 = 20$); $z = 50 + s_1 \to \infty$.

(Note that the first iteration chose $x_1$; $x_2$ is the variable whose growth is unlimited.)


### **Exercise 3.5 — Degeneracy**
Solve with the simplex: $\max z = 3x_1 + 9x_2$ s.t. $x_1 + 4x_2 \le 8$, $x_1 + 2x_2 \le 4$, $x_1, x_2 \ge 0$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | -3 | -9 | 0 | 0 | 0 |
| $s_1$ | 1 | 4 | 1 | 0 | 8 |
| $s_2$ | 1 | 2 | 0 | 1 | 4 |

Entering $x_2$, leaving $s_1$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | -3/4 | 0 | 9/4 | 0 | 18 |
| $x_2$ | 1/4 | 1 | 1/4 | 0 | 2 |
| $s_2$ | 1/2 | 0 | -1/2 | 1 | 0 |

Entering $x_1$, leaving $s_2$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | 3/2 | 3/2 | 18 |
| $x_2$ | 0 | 1 | 1/2 | -1/2 | 2 |
| $x_1$ | 1 | 0 | -1 | 2 | 0 |

**a)** Where does degeneracy appear? Does $z$ improve in every iteration?

In the first ratio test there is a **tie**: $8/4 = 2$ and $4/2 = 2$. After pivoting, the basic variable $s_2$ equals 0: the solution is **degenerate**. In the second iteration $x_1$ enters with ratio $0/(1/2) = 0$: the basis changes but the point and $z = 18$ do **not**. The optimum is $x_1 = 0$, $x_2 = 2$, $z = 18$, reached already at the second tableau (the third only certifies it).

**b)** Explain graphically why it happens.

Graphically, the vertex $(0, 2)$ lies on three lines: $x_1 + 4x_2 = 8$, $x_1 + 2x_2 = 4$ and $x_1 = 0$. With 2 variables, a vertex is defined by 2 binding constraints; a third one is redundant there, so the same point corresponds to more than one basis.

**c)** What is cycling, and which rule prevents it?

**Cycling** means that a sequence of degenerate pivots returns to a basis already visited, so the method loops forever without improving $z$. It is prevented by **Bland's rule** (among eligible variables, choose the one with the smallest index both to enter and to leave) or by lexicographic perturbation methods.

### **Exercise 3.6 — Alternative optima**
Solve Exercise 2.6(c) with the simplex. How does the optimal tableau reveal the alternative optima? Find a second optimal BFS and write all optimal solutions.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | -2 | -4 | 0 | 0 | 0 |
| $s_1$ | 1 | 2 | 1 | 0 | 5 |
| $s_2$ | 1 | 1 | 0 | 1 | 4 |

Entering $x_2$, leaving $s_1$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | 2 | 0 | 10 |
| $x_2$ | 1/2 | 1 | 1/2 | 0 | 5/2 |
| $s_2$ | 1/2 | 0 | -1/2 | 1 | 3/2 |

Optimal: $x_1 = 0$, $x_2 = 5/2$, $z = 10$. But the **nonbasic** $x_1$ has coefficient **0** in the $z$-row: it can enter without changing $z$. Pivoting $x_1$ in (ratios $\frac{5/2}{1/2} = 5$, $\frac{3/2}{1/2} = 3$, so $s_2$ leaves):

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | 2 | 0 | 10 |
| $x_2$ | 0 | 1 | 1 | -1 | 1 |
| $x_1$ | 1 | 0 | -1 | 2 | 3 |

Second optimal BFS: $(3, 1)$, again $z = 10$ (and now $s_2$ is nonbasic with coefficient 0). **All optimal solutions:**

$$
(x_1, x_2) = \lambda(0, \tfrac{5}{2}) + (1 - \lambda)(3, 1),\quad 0 \le \lambda \le 1.
$$


### **Exercise 3.7 — Big M**
Solve with the Big M method:

$$
\min z = 4x_1 + x_2\quad\text{s.t.}\quad
\begin{cases}
3x_1 + x_2 = 3 \\
4x_1 + 3x_2 \ge 6 \\
x_1 + 2x_2 \le 4 \\
x_1, x_2 \ge 0
\end{cases}
$$

Augmented form: $x_3$ = surplus of constraint 2, $x_4$ = slack of constraint 3, $R_1$, $R_2$ artificials.

$$
\min\ z = 4x_1 + x_2 + MR_1 + MR_2
$$

$$
3x_1 + x_2 + R_1 = 3,\qquad 4x_1 + 3x_2 - x_3 + R_2 = 6,\qquad x_1 + 2x_2 + x_4 = 4.
$$

Initial $z$-row ($z - 4x_1 - x_2 - MR_1 - MR_2 = 0$), **not yet consistent** (the basic $R_1$, $R_2$ have nonzero coefficients):

| Basic | $x_1$ | $x_2$ | $x_3$ | $R_1$ | $R_2$ | $x_4$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | -4 | -1 | 0 | -M | -M | 0 | 0 |
| $R_1$ | 3 | 1 | 0 | 1 | 0 | 0 | 3 |
| $R_2$ | 4 | 3 | -1 | 0 | 1 | 0 | 6 |
| $x_4$ | 1 | 2 | 0 | 0 | 0 | 1 | 4 |

New $z$-row = $z$-row $+ M\cdot(\text{row } R_1) + M\cdot(\text{row } R_2)$. Then (min: enter the most positive):

| Basic | $x_1$ | $x_2$ | $x_3$ | $R_1$ | $R_2$ | $x_4$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 7M-4 | 4M-1 | -M | 0 | 0 | 0 | 9M |
| $R_1$ | 3 | 1 | 0 | 1 | 0 | 0 | 3 |
| $R_2$ | 4 | 3 | -1 | 0 | 1 | 0 | 6 |
| $x_4$ | 1 | 2 | 0 | 0 | 0 | 1 | 4 |

Entering $x_1$, leaving $R_1$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $R_1$ | $R_2$ | $x_4$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 0 | 5/3M+1/3 | -M | -7/3M+4/3 | 0 | 0 | 2M+4 |
| $x_1$ | 1 | 1/3 | 0 | 1/3 | 0 | 0 | 1 |
| $R_2$ | 0 | 5/3 | -1 | -4/3 | 1 | 0 | 2 |
| $x_4$ | 0 | 5/3 | 0 | -1/3 | 0 | 1 | 3 |

Entering $x_2$, leaving $R_2$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $R_1$ | $R_2$ | $x_4$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 0 | 0 | 1/5 | -M+8/5 | -M-1/5 | 0 | 18/5 |
| $x_1$ | 1 | 0 | 1/5 | 3/5 | -1/5 | 0 | 3/5 |
| $x_2$ | 0 | 1 | -3/5 | -4/5 | 3/5 | 0 | 6/5 |
| $x_4$ | 0 | 0 | 1 | 1 | -1 | 1 | 1 |

Entering $x_3$, leaving $x_4$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $R_1$ | $R_2$ | $x_4$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | 0 | 0 | 0 | -M+7/5 | -M | -1/5 | 17/5 |
| $x_1$ | 1 | 0 | 0 | 2/5 | 0 | -1/5 | 2/5 |
| $x_2$ | 0 | 1 | 0 | -1/5 | 0 | 3/5 | 9/5 |
| $x_3$ | 0 | 0 | 1 | 1 | -1 | 1 | 1 |

All coefficients $\le 0$: **optimal** (and both artificials are nonbasic, so the solution is feasible).

$$
x_1 = \tfrac{2}{5},\quad x_2 = \tfrac{9}{5},\quad z = \tfrac{17}{5}.
$$

---

### **Exercise 3.8 — Two phases**
Solve Exercise 2.6(b) with the two-phase method.

Augmented form: $x_1 + x_2 - s_1 + R_1 = 4$, $x_1 + 3x_2 - s_2 + R_2 = 6$.

**Phase I:** $\min r = R_1 + R_2$. Making the $r$-row consistent ($r$-row + row 1 + row 2):

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $R_1$ | $R_2$ | Solution |
|---|---|---|---|---|---|---|---|
| $r$ | 2 | 4 | -1 | -1 | 0 | 0 | 10 |
| $R_1$ | 1 | 1 | -1 | 0 | 1 | 0 | 4 |
| $R_2$ | 1 | 3 | 0 | -1 | 0 | 1 | 6 |

Entering $x_2$, leaving $R_2$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $R_1$ | $R_2$ | Solution |
|---|---|---|---|---|---|---|---|
| $r$ | 2/3 | 0 | -1 | 1/3 | 0 | -4/3 | 2 |
| $R_1$ | 2/3 | 0 | -1 | 1/3 | 1 | -1/3 | 2 |
| $x_2$ | 1/3 | 1 | 0 | -1/3 | 0 | 1/3 | 2 |

Entering $x_1$, leaving $R_1$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $R_1$ | $R_2$ | Solution |
|---|---|---|---|---|---|---|---|
| $r$ | 0 | 0 | 0 | 0 | -1 | -1 | 0 |
| $x_1$ | 1 | 0 | -3/2 | 1/2 | 3/2 | -1/2 | 3 |
| $x_2$ | 0 | 1 | 1/2 | -1/2 | -1/2 | 1/2 | 1 |

$r = 0$ and both artificials are nonbasic: the original problem is feasible and $(x_1, x_2) = (3, 1)$ is a BFS.

**Phase II:** delete the $R$ columns and write the original objective $z - 2x_1 - 3x_2 = 0$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | -2 | -3 | 0 | 0 | 0 |
| $x_1$ | 1 | 0 | -3/2 | 1/2 | 3 |
| $x_2$ | 0 | 1 | 1/2 | -1/2 | 1 |

Make it consistent (add $2\times$ row $x_1$ and $3\times$ row $x_2$):

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | -3/2 | -1/2 | 9 |
| $x_1$ | 1 | 0 | -3/2 | 1/2 | 3 |
| $x_2$ | 0 | 1 | 1/2 | -1/2 | 1 |

All coefficients $\le 0$: **optimal** at once. $x_1 = 3$, $x_2 = 1$, $z = 9$ (as in 2.6(b)).

---

### **Exercise 3.9 — Infeasibility**
Apply the Big M method to $\max z = 3x_1 + 2x_2$ s.t. $2x_1 + x_2 \le 2$, $3x_1 + 4x_2 \ge 12$, $x_1, x_2 \ge 0$. What does the final tableau tell you? Confirm graphically.

Augmented form: $2x_1 + x_2 + s_1 = 2$, $3x_1 + 4x_2 - s_2 + R = 12$; $\max z = 3x_1 + 2x_2 - MR$. Consistent $z$-row: $z$-row $- M\cdot(\text{row } R)$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $R$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | -3M-3 | -4M-2 | 0 | M | 0 | -12M |
| $s_1$ | 2 | 1 | 1 | 0 | 0 | 2 |
| $R$ | 3 | 4 | 0 | -1 | 1 | 12 |

Entering $x_2$, leaving $s_1$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $R$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | 5M+1 | 0 | 4M+2 | M | 0 | -4M+4 |
| $x_2$ | 2 | 1 | 1 | 0 | 0 | 2 |
| $R$ | -5 | 0 | -4 | -1 | 1 | 4 |

The last tableau satisfies the optimality condition (all coefficients $\ge 0$) but the artificial $R = 4 > 0$ is still basic: the original problem is **infeasible**.

Graphically: $2x_1 + x_2 \le 2$ keeps the points below the line through $(1, 0)$ and $(0, 2)$, while $3x_1 + 4x_2 \ge 12$ requires points above the line through $(4, 0)$ and $(0, 3)$. The first triangle lies entirely below the second line: no common point.

---

### **Exercise 3.10 — Revised simplex**
Solve Exercise 2.6(a) with the revised simplex method, showing in each iteration $B$, $B^{-1}$, $\mathbf x_B$, the simplex multipliers $\boldsymbol\pi$ and the reduced costs.

$$
\begin{align*}
\max z = 3x_1 + 5x_2    \\
\text{s.t.}     \\
x_1 \le 4   \\
2x_2 \le 12 \\
3x_1 + 2x_2 \le 18  \\
x_1, x_2 \ge 0
\end{align*}
$$

Data: $\mathbf c = (3, 5, 0, 0, 0)$, columns $\mathbf a_1 = (1, 0, 3)^{T}$, $\mathbf a_2 = (0, 2, 2)^{T}$, slacks $\mathbf e_1, \mathbf e_2, \mathbf e_3$; $\mathbf b = (4, 12, 18)^{T}$.

**Iteration 1.** Basis $(s_1, s_2, s_3)$, $B = B^{-1} = I$, $\mathbf x_B = (4, 12, 18)$, $\mathbf c_B = (0,0,0)$, $\boldsymbol\pi = (0, 0, 0)$.

Reduced costs: $z_1 - c_1 = 0 - 3 = -3$, $z_2 - c_2 = 0 - 5 = -5$. **$x_2$ enters.**

$\boldsymbol\alpha_2 = B^{-1}\mathbf a_2 = (0, 2, 2)$. Ratios: $-$, $12/2 = 6$, $18/2 = 9$: **$s_2$ leaves** (row 2).

Eta vector: $(0, \tfrac{1}{2}, -1)$, so

$$
B^{-1} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \frac{1}{2} & 0 \\ 0 & -1 & 1 \end{pmatrix}.
$$

**Iteration 2.** Basis $(s_1, x_2, s_3)$, $\mathbf c_B = (0, 5, 0)$.

$\mathbf x_B = B^{-1}\mathbf b = (4, 6, 6)$, $z = 30$.

$\boldsymbol\pi = \mathbf c_B^{T}B^{-1} = (0, \tfrac{5}{2}, 0)$.

Reduced costs: $x_1$: $\boldsymbol\pi\mathbf a_1 - 3 = 0 - 3 = -3$; $s_2$: $\frac{5}{2} \ge 0$. **$x_1$ enters.**

$\boldsymbol\alpha_1 = B^{-1}\mathbf a_1 = (1, 0, 3)$. Ratios: $4/1 = 4$, $-$, $6/3 = 2$: **$s_3$ leaves** (row 3).

Eta vector: $(-\tfrac{1}{3}, 0, \tfrac{1}{3})$:

$$
B^{-1} = \begin{pmatrix} 1 & 0 & -\frac{1}{3} \\ 0 & 1 & 0 \\ 0 & 0 & \frac{1}{3} \end{pmatrix}
\begin{pmatrix} 1 & 0 & 0 \\ 0 & \frac{1}{2} & 0 \\ 0 & -1 & 1 \end{pmatrix}
= \begin{pmatrix} 1 & \frac{1}{3} & -\frac{1}{3} \\ 0 & \frac{1}{2} & 0 \\ 0 & -\frac{1}{3} & \frac{1}{3} \end{pmatrix}.
$$

**Iteration 3.** Basis $(s_1, x_2, x_1)$, $\mathbf c_B = (0, 5, 3)$, $B = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 0 & 2 & 3 \end{pmatrix}$.

$\mathbf x_B = B^{-1}\mathbf b = (4 + 4 - 6,\; 6,\; -4 + 6) = (2, 6, 2)$, $z = 5(6) + 3(2) = 36$.

$\boldsymbol\pi = (0, 5, 3)B^{-1} = (0,\; \tfrac{5}{2} - 1,\; 1) = (0, \tfrac{3}{2}, 1)$.

Reduced costs of the nonbasic $s_2$, $s_3$: $\frac{3}{2}$ and $1$, both $\ge 0$: **optimal**. $x_1 = 2$, $x_2 = 6$, $z = 36$; $\boldsymbol\pi = (0, \frac{3}{2}, 1)$ are the dual prices.

### **Exercise 3.11 — Reading a tableau**
In the optimal tableau of Exercise 3.2, identify the basis matrix $B$, its inverse $B^{-1}$, and verify that $\mathbf x_B = B^{-1}\mathbf b$ and $z = \mathbf c_B^{T}B^{-1}\mathbf b$.

Optimal basis $(x_2, x_3, s_3)$ (rows 1, 2, 3 of the final tableau). $B$ has the **original** columns of these variables:

$$
B = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 4 & 0 & 1 \end{pmatrix},\qquad
B^{-1} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{4} & 0 \\ 0 & \frac{1}{2} & 0 \\ -2 & 1 & 1 \end{pmatrix}
$$

($B^{-1}$ is read under $s_1, s_2, s_3$ in the final tableau). Check: the first row of $B^{-1}$ times the columns of $B$ gives $(1, 0, 0)$, the third gives $(-4 + 4,\; -2 + 2,\; 1) = (0, 0, 1)$, etc.

$$
\mathbf x_B = B^{-1}\begin{pmatrix} 430 \\ 460 \\ 420 \end{pmatrix} = \begin{pmatrix} 215 - 115 \\ 230 \\ -860 + 460 + 420 \end{pmatrix} = \begin{pmatrix} 100 \\ 230 \\ 20 \end{pmatrix},\qquad
z = (2, 5, 0)\cdot(100, 230, 20) = 1350.\ ✓
$$

---

# **Unit 4 — Duality Theory and Sensitivity Analysis**

---

### **Exercise 4.1 — Writing the dual**

**a)** The dual of Exercise 3.2.

$$
\max z = 3x_1 + 2x_2 + 5x_3\quad\text{s.t.}\quad
\begin{cases}
x_1 + 2x_2 + x_3 \le 430 \\
3x_1 + 2x_3 \le 460 \\
x_1 + 4x_2 \le 420 \\
x_1, x_2, x_3 \ge 0
\end{cases}
$$

The dual would be

$$
\min w = 430y_1 + 460y_2 + 420y_3\quad\text{s.t.}\quad
\begin{cases}
y_1 + 3y_2 + y_3 \ge 3 \\
2y_1 + 4y_3  \ge 2 \\
y_1 + 2y_2 \ge 5 \\
y_1, y_2, y_3 \ge 0
\end{cases}
$$

**b)** 

$$
\max z = 5x_1 + 12x_2 + 4x_3\quad\text{s.t.}\quad
\begin{cases}
x_1 + 2x_2 + x_3 \le 10 \\
2x_1 - x_2 + 3x_3 = 8   \\
x_1, x_2, x_3 \ge 0
\end{cases}
$$

$$
\max z = 10y_1 + 8y_2\quad\text{s.t.}\quad
\begin{cases}
y_1 + 2y_2 \ge 5 \\
2y_1 - y_2 \ge 8   \\
y_1 + 3y_2 \ge 4
y_1\ge 0,\quad y_2\quad\text{free}
\end{cases}
$$

**c)** $\min z = 3x_1 + 2x_2$ s.t. $3x_1 + x_2 \ge 3$, $4x_1 + 3x_2 \ge 6$, $x_1 + x_2 \le 3$, $x_1, x_2 \ge 0$.

The primal is a min: read the table from right to left. In a min, "$\ge$" is natural ($y \ge 0$) and "$\le$" is unnatural ($y \le 0$):

$$
\max\ w = 3y_1 + 6y_2 + 3y_3\quad\text{s.t.}\quad
\begin{cases}
3y_1 + 4y_2 + y_3 \le 3 \\
y_1 + 3y_2 + y_3 \le 2 \\
y_1, y_2 \ge 0,\ y_3 \le 0
\end{cases}
$$

**d)** $\max z = x_1 - 2x_2 + 3x_3$ s.t. $x_1 + x_2 + x_3 \le 6$, $2x_1 - x_2 \ge 1$, $x_1 \ge 0$, $x_2 \le 0$, $x_3$ free.

Constraint 1 ($\le$): $y_1 \ge 0$; constraint 2 ($\ge$, unnatural in a max): $y_2 \le 0$. $x_1 \ge 0$: dual constraint $\ge$; $x_2 \le 0$: dual constraint $\le$; $x_3$ free: dual constraint $=$:

$$
\min\ w = 6y_1 + y_2\quad\text{s.t.}\quad
\begin{cases}
y_1 + 2y_2 \ge 1 \\
y_1 - y_2 \le -2 \\
y_1 = 3 \\
y_1 \ge 0,\ y_2 \le 0
\end{cases}
$$

(Bonus: $y_1 = 3$ and $y_1 - y_2 \le -2$ give $y_2 \ge 5$, impossible with $y_2 \le 0$. The dual is infeasible, and indeed the primal is unbounded: $x = (0, -t, 6 + t)$ is feasible for $t \ge 1$ with $z = 18 + 5t$.)

---

### **Exercise 4.2 — Dual solution from the optimal tableau**

**a)** From the optimal tableau of Exercise 3.2, read the optimal dual solution, check that it is dual feasible and that $w^* = z^*$.

The $z$-row under $s_1, s_2, s_3$ in the optimal tableau of 3.2 is $(1, 2, 0)$, so $\mathbf y^* = (1, 2, 0)$.

Dual constraints: $1 + 6 + 0 = 7 \ge 3$ ✓; $2 + 0 = 2 \ge 2$ ✓; $1 + 4 = 5 \ge 5$ ✓; $\mathbf y \ge \mathbf 0$ ✓.

$w^* = 430(1) + 460(2) + 420(0) = 1350 = z^*$ ✓. (The surplus of dual constraint 1, $7 - 3 = 4$, is the $z$-row coefficient of $x_1$.)

**b)** From the optimal Big M tableau of Exercise 3.7, find the optimal dual solution (careful with the artificial and surplus columns) and verify strong duality.

The dual of 3.7 is $\max w = 3y_1 + 6y_2 + 4y_3$ s.t. $3y_1 + 4y_2 + y_3 \le 4$, $y_1 + 3y_2 + 2y_3 \le 1$, $y_1$ free, $y_2 \ge 0$, $y_3 \le 0$.

In the final tableau, $z_j - c_j = \mathbf y^{T}\mathbf a_j - c_j$:

- $R_1$ (column $\mathbf e_1$, cost $M$): $y_1 - M = -M + \frac{7}{5} \Rightarrow y_1 = \frac{7}{5}$.
- $x_3$ (surplus, column $-\mathbf e_2$, cost 0): $-y_2 = 0 \Rightarrow y_2 = 0$ (also from $R_2$: $y_2 - M = -M$).
- $x_4$ (slack, column $\mathbf e_3$, cost 0): $y_3 = -\frac{1}{5}$.

$\mathbf y^* = \left(\frac{7}{5}, 0, -\frac{1}{5}\right)$. Check: $3\cdot\frac{7}{5} - \frac{1}{5} = 4 \le 4$ ✓; $\frac{7}{5} - \frac{2}{5} = 1 \le 1$ ✓; signs ✓.

$$
w^* = 3\cdot\tfrac{7}{5} + 0 + 4\cdot\left(-\tfrac{1}{5}\right) = \tfrac{21 - 4}{5} = \tfrac{17}{5} = z^*.\ ✓
$$

---

### **Exercise 4.3 — Complementary slackness**
Consider

$$
\min z = 2x_1 + 3x_2 + 5x_3 + 2x_4 + 3x_5\quad\text{s.t.}\quad
\begin{cases}
x_1 + x_2 + 2x_3 + x_4 + 3x_5 \ge 4 \\
2x_1 - 2x_2 + 3x_3 + x_4 + x_5 \ge 3 \\
x_j \ge 0
\end{cases}
$$

**a)** Write the dual and solve it graphically.

Dual:

$$
\max\ w = 4y_1 + 3y_2\quad\text{s.t.}\quad
\begin{cases}
y_1 + 2y_2 \le 2 & (x_1) \\
y_1 - 2y_2 \le 3 & (x_2) \\
2y_1 + 3y_2 \le 5 & (x_3) \\
y_1 + y_2 \le 2 & (x_4) \\
3y_1 + y_2 \le 3 & (x_5) \\
y_1, y_2 \ge 0
\end{cases}
$$

Vertices of the dual region: $(0,0)$: 0; $(1, 0)$: 4 (on $3y_1 + y_2 = 3$); $(0, 1)$: 3 (on $y_1 + 2y_2 = 2$); and the intersection of $y_1 + 2y_2 = 2$ with $3y_1 + y_2 = 3$: $y_1 = \frac{4}{5}$, $y_2 = \frac{3}{5}$, $w = \frac{16 + 9}{5} = 5$. The other constraints are not binding there. **Dual optimum:** $\mathbf y^* = \left(\frac{4}{5}, \frac{3}{5}\right)$, $w^* = 5$.

**b)** Use complementary slackness to find the optimal primal solution.

Check each dual constraint at $\mathbf y^*$:

| Dual constraint | Value | Binding? | Consequence |
|---|---|---|---|
| ($x_1$) $y_1 + 2y_2$ | $2 = 2$ | yes | $x_1$ may be $> 0$ |
| ($x_2$) $y_1 - 2y_2$ | $-\frac{2}{5} < 3$ | no | $x_2 = 0$ |
| ($x_3$) $2y_1 + 3y_2$ | $\frac{17}{5} < 5$ | no | $x_3 = 0$ |
| ($x_4$) $y_1 + y_2$ | $\frac{7}{5} < 2$ | no | $x_4 = 0$ |
| ($x_5$) $3y_1 + y_2$ | $3 = 3$ | yes | $x_5$ may be $> 0$ |

Since $y_1, y_2 > 0$, both primal constraints are **binding**:

$$
x_1 + 3x_5 = 4,\qquad 2x_1 + x_5 = 3 \Rightarrow x_1 = 1,\ x_5 = 1.
$$

**Primal optimum:** $\mathbf x^* = (1, 0, 0, 0, 1)$, $z^* = 2 + 3 = 5 = w^*$ ✓.

---

### **Exercise 4.4 — Economic interpretation**
For the furniture problem (Exercises 2.1 and 3.3):

**a)** Find the shadow price of each resource and interpret it.

From the optimal tableau of 3.3, under $s_1, s_2, s_3$: $\mathbf y^* = (0, 10, 10)$.

- Lumber: \$0 per board foot (24 board feet are left over; more lumber adds nothing).
- Finishing: \$10 per hour.
- Carpentry: \$10 per hour.

**b)** Should the company buy extra finishing hours at \$8 per hour? And extra lumber at \$1 per board foot?

Finishing: yes, $8 < 10$: each extra hour bought gives a net gain of \$2 (within the range of (c)). Lumber: no, its shadow price is 0.

**c)** Within what range of finishing hours does its shadow price remain valid?

$B^{-1}$ is read under $s_1, s_2, s_3$ (rows $s_1, x_3, x_1$):

$$
B^{-1} = \begin{pmatrix} 1 & 2 & -8 \\ 0 & 2 & -4 \\ 0 & -\frac{1}{2} & \frac{3}{2} \end{pmatrix}.
$$

With $b_2 = 20 + \Delta$: $\mathbf x_B = (24 + 2\Delta,\; 8 + 2\Delta,\; 2 - \tfrac{1}{2}\Delta) \ge \mathbf 0 \Rightarrow -4 \le \Delta \le 4$. So the shadow price \$10 is valid for **16 ≤ finishing hours ≤ 24** (at most 4 extra hours are worth buying at that price).

**d)** Tables are not produced. Explain why using the dual prices, and find the minimum price of a table that would make it worth producing.

The reduced cost of $x_2$ (tables) is 5: the resources a table uses are worth $6(0) + 2(10) + 1.5(10) = 35$, but a table earns only 30. Producing one would reduce profit by \$5. Tables become worth producing if their profit is **at least \$35**.

**e)** Verify that the total profit equals the total value of the resources.

$\sum b_iy_i = 48(0) + 20(10) + 8(10) = 280 = z^*$ ✓

---

### **Exercise 4.5 — Theory**

**a)** Prove the weak duality theorem for the symmetric pair.

See Theorem 4.2 of the notes: for feasible $\mathbf x$, $\mathbf y$,
$\mathbf c^{T}\mathbf x \le (A^{T}\mathbf y)^{T}\mathbf x = \mathbf y^{T}(A\mathbf x) \le \mathbf y^{T}\mathbf b$. The first inequality uses $\mathbf c \le A^{T}\mathbf y$ and $\mathbf x \ge \mathbf 0$; the second uses $A\mathbf x \le \mathbf b$ and $\mathbf y \ge \mathbf 0$. ∎

**b)** Prove that the dual of the dual is the primal (symmetric pair).

The dual $\min\ \mathbf b^{T}\mathbf y$ s.t. $A^{T}\mathbf y \ge \mathbf c$, $\mathbf y \ge \mathbf 0$ can be written as $\max\ (-\mathbf b)^{T}\mathbf y$ s.t. $(-A^{T})\mathbf y \le -\mathbf c$, $\mathbf y \ge \mathbf 0$ (canonical max form). Its dual by the symmetric rule is $\min\ (-\mathbf c)^{T}\mathbf x$ s.t. $(-A^{T})^{T}\mathbf x \ge -\mathbf b$, $\mathbf x \ge \mathbf 0$, i.e. $\max\ \mathbf c^{T}\mathbf x$ s.t. $A\mathbf x \le \mathbf b$, $\mathbf x \ge \mathbf 0$: the primal. ∎

**c)** Write the dual of Exercise 3.4 and show that it is infeasible. Which theorem does this illustrate?

$$
\min\ w = 10y_1 + 40y_2\quad\text{s.t.}\quad y_1 + 2y_2 \ge 2,\quad -y_1 \ge 1,\quad y_1, y_2 \ge 0.
$$

The second constraint requires $y_1 \le -1$, incompatible with $y_1 \ge 0$: the dual is **infeasible**. This illustrates the corollary of weak duality (and the table of Theorem 4.3): if the primal is unbounded, the dual is infeasible.

---

### **Exercise 4.6 — Dual simplex**
Solve Exercise 4.1(c) with the dual simplex method.

---

### **Exercise 4.7 — Sensitivity analysis**
Use the optimal tableau of Exercise 3.2 (the three constraints are hours available in three operations; $x_j$ are units of three toys).

**a)** Find the feasibility ranges of $b_1$, $b_2$ and $b_3$.

**b)** If the time of operation 2 increases to 480, find the new optimal solution and $z$.

**c)** If the time of operation 1 increases to 450, find the new optimal solution.

**d)** Find the optimality ranges of $c_1$, $c_2$ and $c_3$.

**e)** If the profit of toy 1 rises to 8, find the new optimal solution. What do you observe in the final tableau?

**f)** The design of toy 1 changes so that it needs $(1, 2, 1)$ minutes in the three operations. Is the current solution still optimal?

**g)** A new toy needs $(2, 1, 1)$ minutes and gives a profit of 5. Is it worth producing? If so, find the new optimum.

**h)** A new constraint $x_2 + x_3 \le 300$ is added (packing capacity). Find the new optimum. And if the constraint is $3x_1 + x_2 + x_3 \le 500$?

---

# **Unit 5 — Goal Programming**

---

### **Exercise 5.1 — Goal constraints**
With decision variables $x_1$, $x_2$, write each goal constraint and say which deviation must be minimized:

**a)** Profit $40x_1 + 30x_2$ of at least \$12 000.

**b)** Overtime $x_1 + 2x_2 - 160$ hours of at most 20 hours (i.e. at most 180 total hours).

**c)** Exactly 50 units of product 1.

**d)** Production of product 2 at least twice that of product 1.

**e)** What is the difference between a goal and a hard constraint? Why is it never necessary to impose $d_i^{-}d_i^{+} = 0$?

---

### **Exercise 5.2 — Single goal**
A company makes $x_1$ and $x_2$ (hundreds of units). Hard constraints: labor $2x_1 + x_2 \le 10$ (hundreds of hours) and market $x_2 \le 8$. Management's only goal is a profit $3x_1 + 2x_2$ of at least 24 (thousand pesos). Formulate the goal model and solve it graphically. Is the goal attained?

---

### **Exercise 5.3 — Multiple goals (data)**
Now labor is **not** a hard constraint but a goal. The model has the hard constraint $x_2 \le 8$, $x_1, x_2 \ge 0$, and three goals:

- $G_1$: profit $3x_1 + 2x_2 \ge 24$;
- $G_2$: labor $2x_1 + x_2 \le 10$ (no overtime);
- $G_3$: contract $x_1 \ge 3$.

**a)** Write the goal constraints.

**b)** *(Weighting.)* Solve with weights $w_1 = w_2 = w_3 = 1$ on the undesired deviations.

**c)** *(Preemptive, graphical.)* Solve with priorities $P_1 = G_2$, $P_2 = G_1$, $P_3 = G_3$.

**d)** Solve with priorities $P_1 = G_2$, $P_2 = G_3$, $P_3 = G_1$.

**e)** Solve with priorities $P_1 = G_1$, $P_2 = G_2$, $P_3 = G_3$.

**f)** Compare the four solutions. What does this show about the role of priorities?

---

### **Exercise 5.4 — Formulation and preemptive solution**
An agency plans an advertising campaign with $x_1$ minutes of TV and $x_2$ minutes of radio. At most 4 minutes of TV and 10 of radio are available (hard constraints). In order of priority:

1. Reach at least 3.6 million people: each TV minute reaches 500 000 people and each radio minute 300 000.
2. Do not exceed a budget of \$12 000: a TV minute costs \$3 000 and a radio minute \$1 000.
3. Use at least 6 minutes of radio (contract with a station).

**a)** Formulate the goal programming model (work in hundreds of thousands of people and thousands of pesos).

**b)** Solve it graphically.

**c)** Which goals are met? By how much is the budget exceeded, if at all?

---
