
---

# **Optimization I — Linear Programming, Simplex, Duality and Goal Programming**
*Notes for Optimización I (MAC, FES Acatlán), Units 2–5 of the syllabus. Unit 1 (systems theory) and the software topics (2.7, 3.8, 4.7, 5.7) are omitted.*

> **Tableau convention (Taha).** The objective row is written as $z - \sum c_jx_j = 0$, so the initial $z$-row holds $-c_j$. For **maximization**, the entering variable has the **most negative** $z$-row coefficient and the tableau is optimal when all are $\ge 0$. For **minimization**, the entering variable has the **most positive** coefficient and the tableau is optimal when all are $\le 0$. Other books (Hillier–Lieberman uses the same convention; some use $c_j - z_j$) flip the signs: check which one your professor uses.

---

# **Table of Contents**

- [Unit 2 — Linear programming models](#unit-2--linear-programming-models)
- [Unit 3 — The simplex method](#unit-3--the-simplex-method)
- [Unit 4 — Duality theory and sensitivity analysis](#unit-4--duality-theory-and-sensitivity-analysis)
- [Unit 5 — Goal programming](#unit-5--goal-programming)
- [Quick reference](#quick-reference)
- [Glossary English–Spanish](#glossary-englishspanish)

---

# **Unit 2 — Linear Programming Models**

---

## **2.1 Models**

A **model** is a simplified representation of a real system that keeps the features relevant to a decision.

**Classification**

| Criterion | Types |
|---|---|
| Nature | iconic (scale model), analog (graph, circuit), **mathematical** (symbolic) |
| Uncertainty | **deterministic** (all data known) vs. stochastic (random data) |
| Time | static vs. dynamic (multiperiod) |
| Functions | **linear** vs. nonlinear |
| Variables | continuous vs. integer / mixed |
| Purpose | descriptive (simulation) vs. **normative / optimization** |

Linear programming models are mathematical, deterministic, linear, continuous and normative.

**Structure of an optimization model**

1. **Decision variables:** the quantities we control ($x_1, \dots, x_n$).
2. **Objective function:** what we maximize or minimize ($z = c_1x_1 + \cdots + c_nx_n$).
3. **Constraints:** limits on resources, requirements, balances.
4. **Sign (non-negativity) conditions:** usually $x_j \ge 0$.

---

## **2.2 Linear programming: assumptions and matrix form**

### **Assumptions**

| Assumption | Meaning |
|---|---|
| **Proportionality** | the contribution of $x_j$ to the objective and to each constraint is proportional to $x_j$ (no setup costs, no economies of scale) |
| **Additivity** | total = sum of individual contributions (no interaction terms like $x_1x_2$) |
| **Divisibility** | variables can take fractional values |
| **Certainty** | all coefficients $c_j$, $a_{ij}$, $b_i$ are known constants |

### **General form**

$$
\begin{aligned}
\max\ (\text{or }\min)\quad & z = \sum_{j=1}^n c_jx_j \\
\text{s.t.}\quad & \sum_{j=1}^n a_{ij}x_j \;(\le,\ =,\ \ge)\; b_i,\quad i = 1, \dots, m \\
& x_j \ge 0
\end{aligned}
$$

- $c_j$: **cost / profit coefficients** (vector $\mathbf c$).
- $a_{ij}$: **technological coefficients** (matrix $A$, $m \times n$): amount of resource $i$ used per unit of activity $j$.
- $b_i$: **resources / requirements** (vector $\mathbf b$, the right-hand side).

### **Matrix form**

$$
\max\ z = \mathbf c^{T}\mathbf x\quad\text{s.t.}\quad A\mathbf x \le \mathbf b,\quad \mathbf x \ge \mathbf 0
\qquad\text{(canonical form of a maximization)}
$$

$$
\max\ z = \mathbf c^{T}\mathbf x\quad\text{s.t.}\quad A\mathbf x = \mathbf b,\quad \mathbf x \ge \mathbf 0,\quad \mathbf b \ge \mathbf 0
\qquad\text{(standard form, Unit 3)}
$$

### **How to formulate**

1. Read the problem and identify **what must be decided**; define each variable with its **units** ("$x_1$ = tons of product A produced per week").
2. Write the objective, checking units (pesos, hours).
3. Write one constraint per resource, requirement or balance, again checking units on both sides.
4. Add sign conditions.
5. Check the assumptions (are there ratios, fixed costs, products of variables?).

---

## **2.3 Classic models**

### **Production planning (product mix)**

$x_j$ = units of product $j$; $c_j$ = profit per unit; $a_{ij}$ = hours (or kg) of resource $i$ per unit; $b_i$ = availability.

$$
\max\ \sum_j c_jx_j\quad\text{s.t.}\quad \sum_j a_{ij}x_j \le b_i\ \forall i,\quad x_j \ge 0.
$$

Add demand limits ($x_j \le d_j$) or minimum contracts ($x_j \ge \ell_j$) as needed.

**Multiperiod (dynamic) production.** Periods $t = 1, \dots, T$, demand $d_t$, production $P_t$, end-of-period inventory $I_t$:

$$
I_{t-1} + P_t - I_t = d_t\qquad\text{(inventory balance)},
$$

with production capacities, and holding cost $h\sum I_t$ in the objective. Regular time and overtime are separate variables with different costs.

### **Diet**

$x_j$ = amount of food $j$; $c_j$ = cost per unit; $a_{ij}$ = amount of nutrient $i$ in a unit of food $j$; $b_i$ = minimum requirement:

$$
\min\ \sum_j c_jx_j\quad\text{s.t.}\quad \sum_j a_{ij}x_j \ge b_i\ \forall i,\quad x_j \ge 0.
$$

(Maximum limits of some nutrients give $\le$ constraints.)

### **Blending (mixtures)**

$x_{ij}$ = amount of **input $i$** used in **product $j$**. Typical constraints:

- Availability of input $i$: $\sum_j x_{ij} \le s_i$.
- Demand of product $j$: $\sum_i x_{ij} \le d_j$ (or $\ge$, $=$).
- **Quality** of product $j$: the property of the blend is the weighted average $\dfrac{\sum_i q_ix_{ij}}{\sum_i x_{ij}} \ge Q_j$.

The quality constraint is a ratio, **not linear**, but it is linearized by multiplying by the (positive) denominator:

$$
\sum_i q_ix_{ij} \ge Q_j\sum_i x_{ij} \iff \sum_i (q_i - Q_j)\,x_{ij} \ge 0.
$$

Same trick for percentage requirements ("at least 30% of the blend is A": $x_A \ge 0.3(x_A + x_B + x_C)$).

---

## **2.4 Convex sets, feasible region, extreme points**

### **Definitions**

- **Feasible solution:** a point satisfying all constraints. **Feasible region:** the set $S$ of all of them.
- $S$ is **convex** if for any $\mathbf x, \mathbf y \in S$ and $0 \le \lambda \le 1$, the point $\lambda\mathbf x + (1 - \lambda)\mathbf y \in S$ (the whole segment stays inside).
- A **convex combination** of $\mathbf x_1, \dots, \mathbf x_k$ is $\sum\lambda_i\mathbf x_i$ with $\lambda_i \ge 0$, $\sum\lambda_i = 1$.
- An **extreme point** (vertex) of a convex set is a point that is **not** a convex combination of two other distinct points of the set.

### **Theorem 2.1**

The feasible region of a linear program is a **convex** set (a convex polyhedron).

**Proof.** Each constraint $\mathbf a_i^{T}\mathbf x \le b_i$ defines a half-space, which is convex: if $\mathbf a^{T}\mathbf x \le b$ and $\mathbf a^{T}\mathbf y \le b$, then $\mathbf a^{T}(\lambda\mathbf x + (1-\lambda)\mathbf y) \le \lambda b + (1 - \lambda)b = b$. Equalities are intersections of two half-spaces. The intersection of convex sets is convex. ∎

### **Theorem 2.2 (Fundamental theorem of LP)**

If a linear program has an optimal solution, then **at least one extreme point** of the feasible region is optimal. If two extreme points are optimal, every point of the segment between them is optimal too.

*Idea:* a linear function on a segment is maximized at one of its ends; a bounded polyhedron is the convex hull of its extreme points.

**Consequence:** to solve an LP it is enough to search among the (finitely many) extreme points: this is what the simplex method does, moving from vertex to adjacent vertex while improving $z$.

---

## **2.5 Graphical method (two variables)**

**Algorithm**

1. Draw each constraint as a line (use its intercepts), and shade the side that satisfies the inequality (test a point, e.g. the origin).
2. The feasible region is the intersection of all shaded half-planes and the first quadrant.
3. **Isoprofit/isocost line:** draw $c_1x_1 + c_2x_2 = k$ for some $k$; its normal vector $(c_1, c_2)$ points in the direction of increase.
4. Move the line parallel to itself in the improving direction (max: along $(c_1, c_2)$; min: opposite) until it last touches the region.
5. Find the coordinates of that vertex by solving the two binding equations simultaneously.

**Alternative (vertex enumeration):** list all vertices of the region, evaluate $z$ at each, and pick the best (valid when the region is bounded, or when an optimum is known to exist).

**Example 2.3.** $\max z = 3x_1 + 5x_2$ s.t. $x_1 \le 4$, $2x_2 \le 12$, $3x_1 + 2x_2 \le 18$, $x_1, x_2 \ge 0$.

Vertices: $(0,0)$: 0; $(4,0)$: 12; $(4,3)$: 27; $(2,6)$: 36; $(0,6)$: 30. Optimum $x^* = (2, 6)$, $z^* = 36$ (binding constraints: $2x_2 = 12$ and $3x_1 + 2x_2 = 18$).

---

## **2.6 Types of solutions**

Write the constraints in equality form $A\mathbf x = \mathbf b$ ($m$ equations, $n$ variables, $n > m$, rank $m$; see 3.2).

| Term | Definition |
|---|---|
| **Basic solution** | set $n - m$ variables (**nonbasic**) to 0 and solve the $m \times m$ system for the other $m$ (**basic**), which must have a nonsingular matrix |
| **Basic feasible solution (BFS)** | a basic solution with all variables $\ge 0$ |
| **Infeasible basic solution** | a basic solution with some variable $< 0$ |
| **Degenerate solution** | a BFS in which some **basic** variable equals 0 |
| **Optimal solution** | a feasible solution with the best value of $z$ |
| **Multiple (alternative) optima** | infinitely many optimal solutions (the objective is parallel to a binding constraint) |
| **Unbounded problem** | $z$ can be improved indefinitely (the region is unbounded in an improving direction) |
| **Infeasible problem** | the feasible region is empty |

### **Theorem 2.4**

The basic feasible solutions are exactly the **extreme points** of the feasible region. There are at most $\dbinom{n}{m}$ basic solutions.

**Graphical recognition**

| Situation | What you see |
|---|---|
| Unique optimum | the isoprofit line touches a single vertex |
| Multiple optima | the isoprofit line coincides with an edge of the region |
| Unbounded | the region extends to infinity in the improving direction |
| Infeasible | the half-planes have no common point |
| Degenerate vertex | more than two constraint lines pass through the vertex (in 2D) |

An unbounded **region** does not imply an unbounded **problem**: a minimization over an unbounded region often has an optimum.

---

# **Unit 3 — The Simplex Method**

---

## **3.1 Slack and surplus variables**

- A $\le$ constraint becomes an equation by **adding** a **slack** variable $s_i \ge 0$ (unused resource):
$$
\sum_j a_{ij}x_j \le b_i \;\Rightarrow\; \sum_j a_{ij}x_j + s_i = b_i.
$$
- A $\ge$ constraint becomes an equation by **subtracting** a **surplus** variable $e_i \ge 0$ (excess over the requirement):
$$
\sum_j a_{ij}x_j \ge b_i \;\Rightarrow\; \sum_j a_{ij}x_j - e_i = b_i.
$$

Slack and surplus variables have coefficient 0 in the objective.

---

## **3.2 Standard form**

**Standard form:** all constraints are **equations** with **non-negative right-hand sides**, and all variables are **non-negative**. (The objective may be max or min.)

| Situation | Conversion |
|---|---|
| $\le$ constraint | add slack |
| $\ge$ constraint | subtract surplus |
| $b_i < 0$ | multiply the constraint by $-1$ **first** (this reverses $\le$ / $\ge$) |
| $x_j \le 0$ | substitute $x_j = -x_j'$, $x_j' \ge 0$ |
| $x_j$ free (unrestricted) | $x_j = x_j^{+} - x_j^{-}$, both $\ge 0$ |
| $x_j \ge \ell_j$ | $x_j = x_j' + \ell_j$, $x_j' \ge 0$ (and update the RHS) |
| $\min z$ | equivalently $\max(-z)$, with $\min z = -\max(-z)$ |

---

## **3.3 Basis matrix; basic and nonbasic variables**

With $A\mathbf x = \mathbf b$ ($A$ is $m \times n$, rank $m$), choose $m$ linearly independent columns: the **basis matrix** $B$. Partition $\mathbf x = (\mathbf x_B, \mathbf x_N)$ and $A = [B \mid N]$, $\mathbf c = (\mathbf c_B, \mathbf c_N)$:

$$
B\mathbf x_B + N\mathbf x_N = \mathbf b \;\Rightarrow\; \mathbf x_B = B^{-1}\mathbf b - B^{-1}N\mathbf x_N.
$$

Setting the nonbasic variables $\mathbf x_N = \mathbf 0$ gives the basic solution

$$
\mathbf x_B = B^{-1}\mathbf b,\qquad z = \mathbf c_B^{T}B^{-1}\mathbf b.
$$

It is feasible iff $B^{-1}\mathbf b \ge \mathbf 0$.

Substituting $\mathbf x_B$ in the objective:

$$
z = \mathbf c_B^{T}B^{-1}\mathbf b - \sum_{j \in N}\left(\mathbf c_B^{T}B^{-1}\mathbf a_j - c_j\right)x_j = z_0 - \sum_{j \in N}(z_j - c_j)\,x_j,
$$

where $z_j = \mathbf c_B^{T}B^{-1}\mathbf a_j$. The number $z_j - c_j$ is exactly the $z$-row entry of column $j$ in the tableau (**reduced cost**). For a maximization, increasing a nonbasic $x_j$ with $z_j - c_j < 0$ increases $z$.

---

## **3.4 The simplex method**

### **The tableau**

| Basic | $x_1 \cdots x_n$ | Solution |
|---|---|---|
| $z$ | $z_j - c_j$ | $z$ value |
| $\mathbf x_B$ | $B^{-1}A$ | $B^{-1}\mathbf b$ |

### **3.4.1 Initial basic feasible solution**

If every constraint is $\le$ with $b_i \ge 0$, the slacks form an identity matrix: $B = I$, the slacks are basic with values $b_i$, and the decision variables are nonbasic (the origin). Otherwise artificial variables are needed (3.4.5).

### **3.4.2 Improving a basic feasible solution (one iteration)**

1. **Optimality test:** if no $z$-row coefficient is negative (max) / positive (min), **stop**: the current BFS is optimal.
2. **Entering variable:** the nonbasic variable with the most negative (max) / most positive (min) $z$-row coefficient. Its column is the **pivot column**.
3. **Ratio test (feasibility condition):** for each row with a **positive** entry $a_{ij}$ in the pivot column, compute $b_i/a_{ij}$. The row with the **minimum ratio** is the pivot row; its basic variable **leaves**. (Negative or zero entries are skipped.)
4. **Pivot** (Gauss–Jordan) on the element $a_{rj}$:
    - new pivot row = old pivot row $/\,a_{rj}$;
    - every other row (including $z$) = old row $-$ (its pivot-column coefficient) $\times$ new pivot row.
5. Go to step 1.

The ratio test guarantees the new solution stays feasible: it is the largest increase of the entering variable before some basic variable becomes negative.

### **3.4.3 Special cases: unboundedness, degeneracy, cycling**

| Case | Signal in the tableau | Interpretation |
|---|---|---|
| **Unbounded** | the entering column has **no positive** entries (no ratio) | the entering variable can grow forever; $z \to \infty$ (max) |
| **Degeneracy** | a **tie** in the ratio test; next tableau has a basic variable $= 0$ | the BFS is degenerate; an iteration may not improve $z$ |
| **Cycling** | the same sequence of bases repeats (only possible with degeneracy) | prevented by **Bland's rule**: among candidates, choose the variable with the smallest index both to enter and to leave |
| **Multiple optima** | optimal tableau with a **nonbasic** variable whose $z$-row coefficient is **0** | pivoting it in gives another optimal vertex; all convex combinations are optimal |
| **Infeasible** | optimal tableau (Big M / phase I) with an **artificial variable still positive** | the constraints are inconsistent |

Cycling is rare in practice, but degeneracy is common: the simplex may perform pivots that change the basis without moving the point.

### **3.4.4 Optimality conditions**

A BFS is optimal for a maximization if $z_j - c_j \ge 0$ for all nonbasic $j$ (for a minimization, $\le 0$). In matrix form:

$$
\mathbf c_B^{T}B^{-1}A - \mathbf c^{T} \ge \mathbf 0\quad(\max).
$$

It is the **unique** optimum if the inequality is strict for all nonbasic variables.

### **3.4.5 Artificial variables**

For $=$ and $\ge$ constraints there is no obvious starting basic variable. Add an **artificial** variable $R_i \ge 0$ to each such constraint:

$$
\sum_j a_{ij}x_j - e_i + R_i = b_i\qquad\text{or}\qquad \sum_j a_{ij}x_j + R_i = b_i.
$$

Artificial variables have no physical meaning: a solution is valid for the original problem only when **all artificials are 0**. Two ways to drive them to 0: Big M and two-phase. The system with slacks, surpluses and artificials is the **augmented form**.

---

## **3.5 Big M method (Charnes)**

Penalize the artificial variables in the objective with a very large constant $M$:

$$
\max\ z = \sum c_jx_j - M\sum R_i\qquad\text{or}\qquad \min\ z = \sum c_jx_j + M\sum R_i.
$$

**Algorithm**

1. Write the augmented form with slack, surplus and artificial variables.
2. Write the $z$-row: $z - \sum c_jx_j + M\sum R_i = 0$ (max) or $z - \sum c_jx_j - M\sum R_i = 0$ (min).
3. **Make the $z$-row consistent:** the artificials are basic, so their $z$-row coefficients must be 0. Eliminate them: (max) new $z$-row = $z$-row $- M\times$(each row with an artificial); (min) new $z$-row = $z$-row $+ M\times$(each such row).
4. Apply the simplex, comparing coefficients $aM + b$ first by $a$ and then by $b$.
5. At the optimum: if some $R_i > 0$, the original problem is **infeasible**.

Once an artificial leaves the basis its column can be deleted.

---

## **3.6 Two-phase method**

Avoids working with $M$ (and the rounding problems it causes in computers).

**Phase I.** Minimize the sum of the artificial variables:

$$
\min\ r = \sum R_i\quad\text{s.t. the augmented constraints}.
$$

Make the $r$-row consistent (add the rows containing artificials: $r$-row $+ \sum$ rows) and run the simplex (min).

- If $\min r > 0$: the original problem is **infeasible**. Stop.
- If $\min r = 0$: the final basis is a BFS of the original problem. Go to phase II.

**Phase II.** Delete the artificial columns (if an artificial is still basic at value 0, pivot it out or keep its row with a 0 value), write the **original** objective, make its row consistent with the current basis (eliminate the basic variables' coefficients) and continue with the simplex.

---

## **3.7 Revised simplex (matrix form)**

The tableau method updates the whole table; the revised method keeps only $B^{-1}$ and computes what it needs from the original data.

**Algorithm (max)** — at each iteration, with the current basis $B$ and $B^{-1}$:

1. $\mathbf x_B = B^{-1}\mathbf b$.
2. **Simplex multipliers** (dual prices): $\boldsymbol\pi^{T} = \mathbf c_B^{T}B^{-1}$.
3. **Reduced costs** of nonbasic $j$: $z_j - c_j = \boldsymbol\pi^{T}\mathbf a_j - c_j$. If all $\ge 0$, stop (optimal). Otherwise choose the entering $x_k$ (most negative).
4. **Entering column:** $\boldsymbol\alpha_k = B^{-1}\mathbf a_k$. If $\boldsymbol\alpha_k \le \mathbf 0$: unbounded.
5. **Ratio test:** $\min\{(\mathbf x_B)_i/\alpha_{ik} : \alpha_{ik} > 0\}$ gives the leaving variable (row $r$).
6. **Update the inverse** (product form of the inverse): $B^{-1}_{\text{new}} = E\,B^{-1}$, where $E$ is the identity matrix with column $r$ replaced by the **eta vector**
$$
\boldsymbol\eta = \left(-\frac{\alpha_{1k}}{\alpha_{rk}}, \dots, \frac{1}{\alpha_{rk}}, \dots, -\frac{\alpha_{mk}}{\alpha_{rk}}\right)^{T}\quad(\text{entry } r \text{ is } 1/\alpha_{rk}).
$$
Equivalently, apply to $B^{-1}$ the same row operations as a tableau pivot.

**Why it matters:** fewer computations when $n \gg m$ (only the columns needed are computed), less storage, and $B^{-1}$ gives the dual prices and sensitivity analysis directly (Unit 4). Note that in the optimal tableau, the columns of the initial identity (slacks/artificials) contain $B^{-1}$.

**Reading $B^{-1}$ from any tableau:** it sits under the columns that formed the initial identity basis, in the order of those columns.

---

# **Unit 4 — Duality Theory and Sensitivity Analysis**

---

## **4.1 The dual problem**

### **Symmetric (canonical) pair**

$$
\textbf{Primal:}\quad \max\ z = \mathbf c^{T}\mathbf x\quad\text{s.t.}\quad A\mathbf x \le \mathbf b,\ \mathbf x \ge \mathbf 0
$$

$$
\textbf{Dual:}\quad \min\ w = \mathbf b^{T}\mathbf y\quad\text{s.t.}\quad A^{T}\mathbf y \ge \mathbf c,\ \mathbf y \ge \mathbf 0
$$

One dual variable per primal constraint, one dual constraint per primal variable; the RHS and cost vectors swap; $A$ is transposed.

### **General rules**

| Primal (max) | Dual (min) |
|---|---|
| constraint $i$: $\le$ | $y_i \ge 0$ |
| constraint $i$: $\ge$ | $y_i \le 0$ |
| constraint $i$: $=$ | $y_i$ free |
| $x_j \ge 0$ | constraint $j$: $\ge$ |
| $x_j \le 0$ | constraint $j$: $\le$ |
| $x_j$ free | constraint $j$: $=$ |

Read the table right to left for a min primal (its dual is a max). Mnemonic: in a max, "$\le$" constraints are the natural ones and give "natural" variables $y_i \ge 0$; unnatural constraints give unnatural signs; equalities give free variables.

**Alternative method:** convert the max primal to canonical form first ($\ge$ → multiply by $-1$; $=$ → two inequalities; free variable → difference) and then apply the symmetric rule.

### **Theorem 4.1**

The dual of the dual is the primal.

---

## **4.2 Fundamental theorems of duality**

### **Theorem 4.2 (Weak duality)**

If $\mathbf x$ is feasible for the primal (max) and $\mathbf y$ feasible for the dual (min), then

$$
\mathbf c^{T}\mathbf x \le \mathbf b^{T}\mathbf y.
$$

**Proof.** $\mathbf c^{T}\mathbf x \le (A^{T}\mathbf y)^{T}\mathbf x = \mathbf y^{T}A\mathbf x \le \mathbf y^{T}\mathbf b$, using $\mathbf x \ge \mathbf 0$, $A^{T}\mathbf y \ge \mathbf c$ and $\mathbf y \ge \mathbf 0$, $A\mathbf x \le \mathbf b$. ∎

**Corollaries**

- If $\mathbf c^{T}\mathbf x = \mathbf b^{T}\mathbf y$ for feasible $\mathbf x, \mathbf y$, both are optimal.
- If the primal is unbounded, the dual is infeasible (and vice versa).

### **Theorem 4.3 (Strong duality — fundamental theorem)**

If either problem has an optimal solution, so does the other, and

$$
\max z = \min w.
$$

The four possibilities for a primal–dual pair:

| Primal \ Dual | optimal | unbounded | infeasible |
|---|---|---|---|
| optimal | ✅ equal values | — | — |
| unbounded | — | — | ✅ |
| infeasible | — | ✅ | ✅ (possible) |

### **Reading the dual solution from the optimal primal tableau**

$$
\mathbf y^{T} = \mathbf c_B^{T}B^{-1}.
$$

In practice (max primal with $\le$ constraints and slacks): **$y_i$ = $z$-row coefficient under slack $s_i$** in the optimal tableau. More generally, $y_i$ = ($z$-row coefficient of the column that was the initial basic variable of constraint $i$) + (its original objective coefficient). For a surplus column, $y_i = -(\text{coefficient under } e_i)$; for an artificial column in Big M, remove the $M$ part.

Also, the $z$-row coefficient of a decision variable $x_j$ equals the **surplus of dual constraint $j$**: $z_j - c_j = \mathbf y^{T}\mathbf a_j - c_j$.

---

## **4.3 Complementary slackness**

### **Theorem 4.4**

Feasible $\mathbf x$ (primal) and $\mathbf y$ (dual) are both optimal **iff**

$$
y_i\left(b_i - \mathbf a_i^{T}\mathbf x\right) = 0\quad\forall i\qquad\text{and}\qquad x_j\left(\mathbf y^{T}\mathbf a_j - c_j\right) = 0\quad\forall j.
$$

In words:

- If a primal constraint has **slack** (is not binding), its dual price is **0**.
- If a dual price is **positive**, its primal constraint is **binding**.
- If $x_j > 0$, the $j$-th dual constraint is binding (and vice versa).

**Use:** knowing the optimal solution of one problem, find the other by solving the equations given by the binding conditions. Classic exercise: a primal with 2 constraints and many variables → solve its dual (2 variables) graphically → recover the primal with complementary slackness.

---

## **4.4 Economic interpretation**

For a production problem (max profit, $\le$ resource constraints):

- $y_i$ is the **shadow price** (dual price, *precio sombra*) of resource $i$: the increase in optimal profit per additional unit of $b_i$, **while the basis stays optimal** (within the range of 4.6.1):
$$
\frac{\partial z^*}{\partial b_i} = y_i.
$$
- $z^* = \sum b_iy_i$: total profit = total value of the resources.
- A resource that is not used up (positive slack) has shadow price 0: one more unit is worthless.
- **Buy** extra units of resource $i$ only if its market price is below $y_i$.
- **Dual constraint $j$:** $\sum_i a_{ij}y_i \ge c_j$ — the **imputed cost** of the resources used by one unit of activity $j$ must be at least its profit. The reduced cost $z_j - c_j = \sum_i a_{ij}y_i - c_j$ is the **opportunity cost**: an activity is produced only if its profit covers the value of the resources it uses ($z_j - c_j = 0$).

---

## **4.5 Dual simplex algorithm**

Use it when the tableau is **optimal** (dual feasible: all $z$-row coefficients have the optimal sign) but **infeasible** (some RHS $< 0$). Typical cases: a min problem with $\ge$ constraints and non-negative costs (multiply the $\ge$ rows by $-1$ and use the surpluses as starting basis, no artificials needed); after changing $\mathbf b$ or adding a constraint (sensitivity).

**Algorithm**

1. **Feasibility test:** if all RHS $\ge 0$, stop: optimal and feasible.
2. **Leaving variable:** the basic variable with the **most negative** RHS (row $r$).
3. **Entering variable:** among nonbasic columns with **negative** entry $a_{rj} < 0$, choose the one minimizing
$$
\left|\frac{z_j - c_j}{a_{rj}}\right|.
$$
If no entry in row $r$ is negative, the problem is **infeasible**.
4. Pivot as usual and go to 1.

The dual simplex keeps optimality and works toward feasibility (the primal simplex does the opposite). It is equivalent to applying the primal simplex to the dual problem.

---

## **4.6 Sensitivity (post-optimality) analysis**

Question: how does the optimal solution change when the data change, **without re-solving from scratch**? Everything follows from the formulas

$$
\mathbf x_B = B^{-1}\mathbf b,\qquad \mathbf y^{T} = \mathbf c_B^{T}B^{-1},\qquad z_j - c_j = \mathbf y^{T}\mathbf a_j - c_j,\qquad \text{column } j = B^{-1}\mathbf a_j.
$$

A change can affect **feasibility** ($\mathbf x_B \ge 0$) or **optimality** (signs of $z_j - c_j$).

| Change | Affects | What to do |
|---|---|---|
| $\mathbf b$ | feasibility | recompute $B^{-1}\mathbf b$; if negative → dual simplex |
| $c_j$ | optimality | recompute the $z$-row; if wrong sign → primal simplex |
| $\mathbf a_j$ (nonbasic $j$) | optimality | recompute $z_j - c_j$ and the column |
| $\mathbf a_j$ (basic $j$) | both | usually re-solve |
| new variable | optimality | compute its $z_j - c_j$; if attractive, add the column and pivot |
| new constraint | feasibility | if the current optimum satisfies it, nothing changes; otherwise add the row and use the dual simplex |

### **4.6.1 Change in $\mathbf b$ (resources)**

New basic values: $\mathbf x_B' = B^{-1}(\mathbf b + \Delta\mathbf b)$. If $\mathbf x_B' \ge \mathbf 0$, the basis remains optimal; the new solution is $\mathbf x_B'$ and $z' = z^* + \mathbf y^{T}\Delta\mathbf b$.

**Feasibility range of $b_i$:** with $\Delta\mathbf b = \Delta_i\mathbf e_i$, require $B^{-1}\mathbf b + \Delta_i\,(\text{column } i \text{ of } B^{-1}) \ge \mathbf 0$ and solve for $\Delta_i$. Within this range the shadow price $y_i$ is valid.

If the new solution is infeasible, use the **dual simplex** from the modified tableau.

### **4.6.2 Change in $\mathbf c$ (costs/profits)**

- **Nonbasic** $x_j$: only its own reduced cost changes: $z_j - (c_j + \delta)$. The basis stays optimal (max) while $\delta \le z_j - c_j$.
- **Basic** $x_k$ (in row $r$ of the tableau): if $c_k$ changes by $\delta$, each nonbasic reduced cost becomes
$$
(z_j - c_j) + \delta\,\alpha_{rj},
$$
where $\alpha_{rj}$ is the entry of row $r$ (the row of $x_k$) in column $j$. Requiring all of them $\ge 0$ (max) gives the **optimality range** of $c_k$. The optimal **point** does not change inside the range; the optimal **value** does ($z^* + \delta x_k^*$).

If optimality is lost, continue with the primal simplex.

### **4.6.3 Change in $A$ (technological coefficients)**

- Column of a **nonbasic** variable: compute the new reduced cost $\mathbf y^{T}\mathbf a_j' - c_j$ and the new column $B^{-1}\mathbf a_j'$; if the sign is wrong, pivot.
- Column of a **basic** variable: $B$ itself changes; the current solution may become infeasible and non-optimal. In general, re-solve (or treat it as a new variable replacing the old one).

### **4.6.4 New activity (variable)**

A new variable $x_{n+1}$ with column $\mathbf a_{n+1}$ and coefficient $c_{n+1}$:

$$
z_{n+1} - c_{n+1} = \mathbf y^{T}\mathbf a_{n+1} - c_{n+1}.
$$

If $\ge 0$ (max), the new product is **not** profitable at the current shadow prices: the solution does not change. If $< 0$, add the column $B^{-1}\mathbf a_{n+1}$ to the tableau and continue with the primal simplex.

Economic reading: produce the new item only if its profit exceeds the value of the resources it would take, $c_{n+1} > \mathbf y^{T}\mathbf a_{n+1}$.

### **4.6.5 New constraint**

1. Check whether the current optimum satisfies it. If yes, it is redundant at the optimum: nothing changes.
2. If not: add the constraint with its slack (or surplus) as a new row and new basic variable.
3. Make the row consistent: eliminate the coefficients of the current basic variables (subtract multiples of their rows). The new RHS will be negative.
4. Apply the dual simplex.

Adding a constraint can only make $z^*$ worse (or equal), never better.

---

# **Unit 5 — Goal Programming**

---

## **5.1 – 5.2 Characteristics and basic concepts**

Goal programming handles problems with **several objectives**, often in conflict (profit, cost, employment, pollution), where it is impossible to optimize them all at once. Instead of maximizing or minimizing each, the decision-maker sets a **target** (aspiration level) for each objective and looks for the solution that comes **as close as possible** to all targets.

| Concept | Meaning |
|---|---|
| **Goal** | an objective with a target value $g_i$: $f_i(\mathbf x) \ge g_i$, $\le g_i$ or $= g_i$ |
| **Hard (system) constraint** | a constraint that must be satisfied exactly (physical limits) |
| **Soft constraint (goal constraint)** | a goal that may be violated, at a penalty |
| **Deviational variables** | $d_i^{-}$ (under-achievement) and $d_i^{+}$ (over-achievement), both $\ge 0$ |
| **Priority / weight** | the relative importance of each goal |

---

## **5.3 Formulation**

Each goal $f_i(\mathbf x)$ with target $g_i$ becomes the **goal constraint**

$$
f_i(\mathbf x) + d_i^{-} - d_i^{+} = g_i,\qquad d_i^{-}, d_i^{+} \ge 0.
$$

At most one of $d_i^{-}, d_i^{+}$ is positive in an optimal (basic) solution, because their columns are linearly dependent (opposite signs), so no extra constraint $d_i^{-}d_i^{+} = 0$ is needed.

**What to minimize** depends on the type of goal:

| Goal | Undesired deviation | Minimize |
|---|---|---|
| $f_i(\mathbf x) \ge g_i$ (at least) | falling short | $d_i^{-}$ |
| $f_i(\mathbf x) \le g_i$ (at most) | exceeding | $d_i^{+}$ |
| $f_i(\mathbf x) = g_i$ (exactly) | both | $d_i^{-} + d_i^{+}$ |

**Formulation steps**

1. Define the decision variables.
2. Write the **hard** constraints as usual.
3. For each goal write its goal constraint with $d_i^{-}$, $d_i^{+}$.
4. Write the objective as a function of the **undesired** deviations, either weighted (5.6.2) or by priorities (5.6.3).

---

## **5.4 Single-goal models**

With one goal, the model is an ordinary LP: minimize its undesired deviation subject to the hard constraints and the goal constraint. If the goal is attainable the minimum deviation is 0 (often with many optimal solutions); otherwise the optimum is the point closest to the target. Example: "profit of at least 240" with limited resources is equivalent to maximizing profit, but stops improving once the target is reached.

---

## **5.5 Multiple-goal models**

Several goal constraints, and the objective must combine their deviations. Two main approaches:

- **Weighted (Archimedean):** a single objective $\min\sum w_i d_i$.
- **Preemptive (lexicographic):** goals ranked $P_1 \gg P_2 \gg \cdots$; a lower-priority goal is never improved at the expense of a higher one.

They can give different solutions; the choice depends on whether the goals are comparable (weighted) or strictly ranked (preemptive).

---

## **5.6 Solution methods**

### **5.6.1 Graphical solution (two decision variables)**

1. Draw the hard constraints: the feasible region.
2. Draw each goal as a line $f_i(\mathbf x) = g_i$, and mark the side that **satisfies** it.
3. **Preemptive:** take the $P_1$ goal; restrict the region to the part that satisfies it (if impossible, to the points closest to it, and record the deviation). Then, **inside that set**, do the same with $P_2$, and so on. Stop when the set reduces to a point, or after the last goal.
4. **Weighted:** the objective $\sum w_id_i$ is a piecewise-linear convex function of $(x_1, x_2)$; its minimum is at an intersection point of the lines (goal lines, constraint lines, axes). Evaluate it at those points.

### **5.6.2 Weighting algorithm**

$$
\min\ \sum_i w_i\,d_i^{(\text{undesired})}\quad\text{s.t. hard constraints, goal constraints, } \mathbf x, \mathbf d \ge \mathbf 0.
$$

A single LP, solved with the simplex. Weights reflect relative importance **and** should compensate for the units of each goal (a deviation of 1 peso is not comparable to a deviation of 1 hour); common practice is to divide each deviation by its target ($d_i/g_i$, percentage deviations). Different weights may give different solutions; when the weighted objective has ties there may be multiple optima.

### **5.6.3 Preemptive (priority) algorithm**

Goals are grouped by priority levels $P_1 > P_2 > \cdots > P_K$, with $P_k \gg P_{k+1}$ (no finite weight makes a lower priority more important).

**Sequential method**

1. Solve the LP $\min G_1$ (the deviations of priority 1) subject to all constraints. Let $G_1^*$ be the optimum.
2. Solve $\min G_2$ subject to all constraints **plus** $G_1 = G_1^*$ (or $\le G_1^*$).
3. Continue: at step $k$, add $G_1 = G_1^*, \dots, G_{k-1} = G_{k-1}^*$.

**Equivalent simplex method (Taha):** keep one objective row per priority level. Optimize the $P_1$ row with the simplex. Then optimize the $P_2$ row, but a variable may enter only if its coefficient is **0 in every higher-priority row** (otherwise entering would worsen a goal already optimized). Continue level by level; stop when no admissible entering variable remains.

**Important property:** a lower priority goal is satisfied only "with what is left"; the final solution depends on the ordering. Changing the ordering is a form of sensitivity analysis.

---

# **Quick reference**

| Situation | Method |
|---|---|
| 2 variables | graphical: vertices, isoprofit line |
| all $\le$, $b \ge 0$ | simplex with slacks as initial basis |
| $\ge$ or $=$ constraints | Big M or two-phase (artificials) |
| min with $\ge$, $c \ge 0$ | dual simplex (no artificials) |
| tie in ratio test | degeneracy (Bland's rule to avoid cycling) |
| no positive entry in entering column | unbounded |
| nonbasic with 0 in optimal $z$-row | alternative optima |
| artificial $> 0$ at the end | infeasible |
| dual prices | $\mathbf y^{T} = \mathbf c_B^{T}B^{-1}$; $z$-row under slacks |
| range of $b_i$ | $B^{-1}(\mathbf b + \Delta\mathbf e_i) \ge \mathbf 0$ |
| range of basic $c_k$ | $(z_j - c_j) + \delta\alpha_{rj} \ge 0$ |
| new product | profitable iff $\mathbf y^{T}\mathbf a - c < 0$ (max) |
| new constraint violated | add row, make consistent, dual simplex |
| goal $\ge$ / $\le$ / $=$ | minimize $d^-$ / $d^+$ / $d^- + d^+$ |

---

# **Glossary English–Spanish**

| English | Spanish |
|---|---|
| decision variable, objective function | variable de decisión, función objetivo |
| constraint, feasible region | restricción, región factible |
| extreme point (vertex), convex set | punto extremo (vértice), conjunto convexo |
| slack / surplus / artificial variable | variable de holgura / de exceso / artificial |
| standard form, augmented form | forma estándar, forma ampliada |
| basic (feasible) solution | solución básica (factible) |
| entering / leaving variable | variable de entrada / de salida |
| ratio test, pivot | prueba de la razón mínima, pivote |
| unbounded, degenerate, cycling | no acotado, degenerado, ciclaje |
| alternative optima | óptimos alternativos (soluciones múltiples) |
| Big M method, two-phase method | método de la M grande (Charnes), método de las dos fases |
| revised simplex, product form of the inverse | simplex revisado, forma producto de la inversa |
| dual, shadow price, reduced cost | dual, precio sombra, costo reducido |
| complementary slackness | holguras complementarias |
| dual simplex | dual simplex |
| sensitivity analysis | análisis de sensibilidad |
| goal programming, deviational variable | programación de metas, variable de desviación |
| preemptive priorities, weights | prioridades (preferencias), ponderaciones |

---
