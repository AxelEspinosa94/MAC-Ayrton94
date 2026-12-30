
---

# **Optimization I — Linear Programming, Simplex, Duality and Goal Programming**
*Notes for Optimización I (MAC, FES Acatlán), Units 2–5 of the syllabus. Unit 1 (systems theory) and the software topics (2.7, 3.8, 4.7, 5.7) are omitted.*

> **Tableau convention (Taha).** The objective row is written as $z - \sum c_jx_j = 0$, so the initial $z$-row holds $-c_j$. For **maximization**, the entering variable has the **most negative** $z$-row coefficient and the tableau is optimal when all are $\ge 0$. For **minimization**, the entering variable has the **most positive** coefficient and the tableau is optimal when all are $\le 0$. Other books (Hillier–Lieberman uses the same convention; some use $c_j - z_j$) flip the signs: check which one your professor uses.

> **Running example (paint factory).** Most worked examples in Units 2–4 use the same small problem, so you can follow one model from formulation to sensitivity analysis:
> $$\max z = 5x_1 + 4x_2\quad\text{s.t.}\quad 6x_1 + 4x_2 \le 24,\quad x_1 + 2x_2 \le 6,\quad x_1, x_2 \ge 0.$$
> Optimum: $x_1 = 3$, $x_2 = \tfrac32$, $z = 21$; dual prices $y_1 = \tfrac34$, $y_2 = \tfrac12$. Examples are numbered by section (Example 3.4.1 is the first example of Section 3.4). None of them repeats a problem of the exercise file.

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

### **Example 2.3.1 (product mix — formulation of the running example)**

A factory makes exterior and interior paint from two raw materials:

| | Exterior (per ton) | Interior (per ton) | Available per day |
|---|---|---|---|
| Raw material M1 (tons) | 6 | 4 | 24 |
| Raw material M2 (tons) | 1 | 2 | 6 |
| Profit (thousand \$ per ton) | 5 | 4 | |

1. **Variables** (with units): $x_1$ = tons of exterior paint per day, $x_2$ = tons of interior paint per day.
2. **Objective:** profit in thousand \$ per day, $\max z = 5x_1 + 4x_2$.
3. **Constraints:** one per resource, "used ≤ available", in tons of raw material per day:
$$6x_1 + 4x_2 \le 24\quad(\text{M1}),\qquad x_1 + 2x_2 \le 6\quad(\text{M2}).$$
4. **Signs:** $x_1, x_2 \ge 0$.

Matrix form: $\mathbf c = \begin{pmatrix}5\\4\end{pmatrix}$, $A = \begin{pmatrix}6 & 4\\ 1 & 2\end{pmatrix}$, $\mathbf b = \begin{pmatrix}24\\6\end{pmatrix}$. If market studies added "the daily demand for interior paint is at most 2 tons", it would be one more row: $x_2 \le 2$.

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

### **Example 2.3.2 (blending)**

A feed mill mixes corn and soybean meal to produce **at least 800 kg** of feed per day. The feed must contain **at least 30% protein** and **at most 5% fiber**.

| Ingredient | Protein (fraction) | Fiber (fraction) | Cost (\$/kg) |
|---|---|---|---|
| Corn | 0.09 | 0.02 | 0.30 |
| Soybean meal | 0.44 | 0.06 | 0.90 |

*Variables:* $x_1$ = kg of corn, $x_2$ = kg of soybean meal (per day). Total feed $= x_1 + x_2$.

$$
\begin{aligned}
\min\ z &= 0.3x_1 + 0.9x_2 \\
\text{s.t. } & x_1 + x_2 \ge 800 && \text{(quantity)} \\
& 0.09x_1 + 0.44x_2 \ge 0.30\,(x_1 + x_2) && \text{(protein, ratio form)} \\
& 0.02x_1 + 0.06x_2 \le 0.05\,(x_1 + x_2) && \text{(fiber, ratio form)} \\
& x_1, x_2 \ge 0.
\end{aligned}
$$

*Linearize* by moving everything to the left:

$$
-0.21x_1 + 0.14x_2 \ge 0\quad(\Leftrightarrow x_2 \ge 1.5x_1),\qquad -0.03x_1 + 0.01x_2 \le 0\quad(\Leftrightarrow x_2 \le 3x_1).
$$

(Optimum, for reference: $x_1 = 320$, $x_2 = 480$, cost \$528: exactly 800 kg with exactly 30% protein, because corn is cheaper and the protein constraint stops us from using more of it.)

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

### **Example 2.4.1 (convexity and extreme points)**

1. $T = \{(x_1, x_2) : x_1 + x_2 \le 2,\ x_1, x_2 \ge 0\}$ is the triangle with corners $(0,0)$, $(2,0)$, $(0,2)$; it is convex by Theorem 2.1.
   - $(1,1)$ is **not** an extreme point: $(1,1) = \tfrac12(2,0) + \tfrac12(0,2)$, a convex combination of two other points of $T$.
   - $(2,0)$ **is** extreme: if $(2,0) = \lambda\mathbf u + (1-\lambda)\mathbf v$ with $\mathbf u, \mathbf v \in T$, $0 < \lambda < 1$, then the first coordinates give $2 = \lambda u_1 + (1-\lambda)v_1$ with $u_1, v_1 \le 2$, which forces $u_1 = v_1 = 2$, and then $u_2 = v_2 = 0$: $\mathbf u = \mathbf v = (2,0)$.
2. $U = \{(x_1, x_2) : \lvert x_1\rvert \ge 1\}$ is **not** convex: $(-1, 0)$ and $(1, 0)$ are in $U$, but their midpoint $(0, 0)$ is not. A set like this can never be the feasible region of an LP.

---

## **2.5 Graphical method (two variables)**

**Algorithm**

1. Draw each constraint as a line (use its intercepts), and shade the side that satisfies the inequality (test a point, e.g. the origin).
2. The feasible region is the intersection of all shaded half-planes and the first quadrant.
3. **Isoprofit/isocost line:** draw $c_1x_1 + c_2x_2 = k$ for some $k$; its normal vector $(c_1, c_2)$ points in the direction of increase.
4. Move the line parallel to itself in the improving direction (max: along $(c_1, c_2)$; min: opposite) until it last touches the region.
5. Find the coordinates of that vertex by solving the two binding equations simultaneously.

**Alternative (vertex enumeration):** list all vertices of the region, evaluate $z$ at each, and pick the best (valid when the region is bounded, or when an optimum is known to exist).

### **Example 2.5.1 (maximization — running example)**

$\max z = 5x_1 + 4x_2$ s.t. $6x_1 + 4x_2 \le 24$, $x_1 + 2x_2 \le 6$, $x_1, x_2 \ge 0$.

1. **Lines and intercepts.** M1: $6x_1 + 4x_2 = 24$ through $(4, 0)$ and $(0, 6)$. M2: $x_1 + 2x_2 = 6$ through $(6, 0)$ and $(0, 3)$. The origin satisfies both ($0 \le 24$, $0 \le 6$), so shade toward the origin.
2. **Vertices of the feasible region:** $(0,0)$; $(4,0)$ (M1 with $x_2 = 0$; M2 is not binding there, since $4 \le 6$); $(0,3)$ (M2 with $x_1 = 0$); and the intersection of M1 and M2:
$$
\begin{cases} 6x_1 + 4x_2 = 24 \\ x_1 + 2x_2 = 6 \end{cases}
\;\xrightarrow{\ \text{(1)} - 2\cdot\text{(2)}\ }\; 4x_1 = 12 \;\Rightarrow\; x_1 = 3,\ x_2 = \tfrac32.
$$
3. **Evaluate** $z$:

| Vertex | $(0,0)$ | $(4,0)$ | $(3, \frac32)$ | $(0,3)$ |
|---|---|---|---|---|
| $z = 5x_1 + 4x_2$ | 0 | 20 | **21** | 12 |

**Optimum:** $x^* = (3, \tfrac32)$, $z^* = 21$; both constraints are binding (both raw materials are used up).

*With the isoprofit line:* $5x_1 + 4x_2 = k$ has slope $-\tfrac54$, between the slopes of M1 ($-\tfrac32$) and M2 ($-\tfrac12$), so moving it in the direction $(5, 4)$ it leaves the region exactly at the corner where M1 and M2 meet.

### **Example 2.5.2 (minimization over an unbounded region)**

$\min z = 4x_1 + 3x_2$ s.t. $2x_1 + x_2 \ge 6$, $x_1 + 2x_2 \ge 6$, $x_1, x_2 \ge 0$.

1. Lines: $2x_1 + x_2 = 6$ through $(3,0)$ and $(0,6)$; $x_1 + 2x_2 = 6$ through $(6,0)$ and $(0,3)$. The origin does **not** satisfy them ($0 \ge 6$ is false): shade **away** from the origin. The region is unbounded (it goes to infinity up and to the right).
2. Vertices: $(0,6)$, $(6,0)$ and the intersection: $2x_1 + x_2 = 6$, $x_1 + 2x_2 = 6$ give $x_1 = x_2 = 2$.
3. $z(0,6) = 18$, $z(2,2) = 14$, $z(6,0) = 24$. **Optimum $(2,2)$, $z^* = 14$.**

The region is unbounded but the **problem** is not: $z$ grows in the unbounded directions, and we are minimizing. (Had it been $\max z$, the problem would be unbounded.)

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

### **Example 2.6.1 (all basic solutions of the running example)**

With slacks: $6x_1 + 4x_2 + s_1 = 24$, $x_1 + 2x_2 + s_2 = 6$. Here $m = 2$ equations and $n = 4$ variables, so there are at most $\binom42 = 6$ basic solutions: choose 2 basic variables, set the other 2 to zero and solve.

| Basic | Nonbasic $= 0$ | Solve | Solution $(x_1, x_2, s_1, s_2)$ | Feasible? | Point | $z$ |
|---|---|---|---|---|---|---|
| $s_1, s_2$ | $x_1, x_2$ | — | $(0, 0, 24, 6)$ | yes | $(0,0)$ | 0 |
| $x_1, s_1$ | $x_2, s_2$ | $x_1 = 6$ from M2, $s_1 = 24 - 36$ | $(6, 0, -12, 0)$ | **no** | $(6,0)$ | — |
| $x_1, s_2$ | $x_2, s_1$ | $x_1 = 4$ from M1, $s_2 = 6 - 4$ | $(4, 0, 0, 2)$ | yes | $(4,0)$ | 20 |
| $x_2, s_1$ | $x_1, s_2$ | $x_2 = 3$ from M2, $s_1 = 24 - 12$ | $(0, 3, 12, 0)$ | yes | $(0,3)$ | 12 |
| $x_2, s_2$ | $x_1, s_1$ | $x_2 = 6$ from M1, $s_2 = 6 - 12$ | $(0, 6, 0, -6)$ | **no** | $(0,6)$ | — |
| $x_1, x_2$ | $s_1, s_2$ | intersection of M1 and M2 | $(3, \frac32, 0, 0)$ | yes | $(3, \frac32)$ | **21** |

The 4 feasible ones are exactly the 4 vertices of Example 2.5.1 (Theorem 2.4); the 2 infeasible ones are intersections of lines **outside** the region. No basic variable is 0, so no BFS is degenerate.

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

### **Example 3.2.1**

Write in standard form:
$$
\min z = 3x_1 - x_2 + 2x_3\quad\text{s.t.}\quad
\begin{cases}
x_1 - x_2 + x_3 \le -2 \\
2x_1 + x_2 \ge 3 \\
x_1 + x_3 = 5 \\
x_1 \ge 0,\ x_2 \le 0,\ x_3 \text{ free}
\end{cases}
$$

1. **Variables:** $x_2 \le 0$ → $x_2 = -x_2'$ with $x_2' \ge 0$. $x_3$ free → $x_3 = x_3^{+} - x_3^{-}$ with $x_3^{+}, x_3^{-} \ge 0$.
2. **Substitute everywhere:**
   - objective: $3x_1 - (-x_2') + 2(x_3^{+} - x_3^{-}) = 3x_1 + x_2' + 2x_3^{+} - 2x_3^{-}$;
   - (1): $x_1 + x_2' + x_3^{+} - x_3^{-} \le -2$;
   - (2): $2x_1 - x_2' \ge 3$;
   - (3): $x_1 + x_3^{+} - x_3^{-} = 5$.
3. **Negative RHS first:** multiply (1) by $-1$, which flips the inequality: $-x_1 - x_2' - x_3^{+} + x_3^{-} \ge 2$.
4. **Slack/surplus:** (1) and (2) are $\ge$, so subtract surpluses $e_1, e_2$; (3) is already an equation.

$$
\begin{aligned}
\min z &= 3x_1 + x_2' + 2x_3^{+} - 2x_3^{-} \\
\text{s.t. } & -x_1 - x_2' - x_3^{+} + x_3^{-} - e_1 = 2 \\
& 2x_1 - x_2' - e_2 = 3 \\
& x_1 + x_3^{+} - x_3^{-} = 5 \\
& x_1, x_2', x_3^{+}, x_3^{-}, e_1, e_2 \ge 0.
\end{aligned}
$$

At the end translate back: $x_2 = -x_2'$, $x_3 = x_3^{+} - x_3^{-}$.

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

### **Example 3.3.1**

Running example in augmented form: $A = \begin{pmatrix} 6 & 4 & 1 & 0 \\ 1 & 2 & 0 & 1\end{pmatrix}$ (columns $x_1, x_2, s_1, s_2$), $\mathbf b = (24, 6)^T$, $\mathbf c = (5, 4, 0, 0)$. Take the basis $\mathbf x_B = (x_1, x_2)$:

$$
B = \begin{pmatrix} 6 & 4 \\ 1 & 2 \end{pmatrix},\quad \det B = 12 - 4 = 8,\quad
B^{-1} = \frac18\begin{pmatrix} 2 & -4 \\ -1 & 6 \end{pmatrix} = \begin{pmatrix} \frac14 & -\frac12 \\[2pt] -\frac18 & \frac34 \end{pmatrix}.
$$

$$
\mathbf x_B = B^{-1}\mathbf b = \begin{pmatrix} \frac14(24) - \frac12(6) \\[2pt] -\frac18(24) + \frac34(6) \end{pmatrix} = \begin{pmatrix} 3 \\ \frac32 \end{pmatrix} \ge \mathbf 0\ \text{(feasible)},\qquad
z = \mathbf c_B^T\mathbf x_B = 5(3) + 4\left(\tfrac32\right) = 21.
$$

Reduced costs of the nonbasic $s_1, s_2$: first $\mathbf c_B^TB^{-1} = (5, 4)B^{-1} = \left(\tfrac54 - \tfrac12,\ -\tfrac52 + 3\right) = \left(\tfrac34, \tfrac12\right)$; then $z_{s_1} - c_{s_1} = \left(\tfrac34, \tfrac12\right)\cdot(1, 0) - 0 = \tfrac34 \ge 0$ and $z_{s_2} - c_{s_2} = \tfrac12 \ge 0$. All $\ge 0$ in a max: this basis is **optimal** (compare with the final tableau of Example 3.4.1).

With the basis $(x_1, s_1)$ instead: $B = \begin{pmatrix} 6 & 1 \\ 1 & 0\end{pmatrix}$, $B^{-1} = \begin{pmatrix} 0 & 1 \\ 1 & -6 \end{pmatrix}$, $\mathbf x_B = (6, -12)$: a basic but **infeasible** solution (row 2 of Example 2.6.1).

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

### **Example 3.4.1 (simplex on the running example)**

**Initial tableau.** All constraints are $\le$ with $b \ge 0$, so $s_1, s_2$ form the starting basis (the origin). The $z$-row holds $-c_j$: $z - 5x_1 - 4x_2 = 0$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | **−5** | −4 | 0 | 0 | 0 |
| $s_1$ | **6** | 4 | 1 | 0 | 24 |
| $s_2$ | 1 | 2 | 0 | 1 | 6 |

- **Entering:** most negative in the $z$-row: $x_1$ ($-5$).
- **Ratio test** on the $x_1$ column: $s_1$: $24/6 = 4$; $s_2$: $6/1 = 6$. Minimum 4 → **$s_1$ leaves**. Pivot = 6.
- **Pivot:**
  - new $x_1$ row = ($s_1$ row)/6 $= \left(1,\ \tfrac23,\ \tfrac16,\ 0 \mid 4\right)$;
  - new $z$ row = $z$ row $+ 5\times$(new $x_1$ row) $= \left(0,\ -4 + \tfrac{10}{3},\ \tfrac56,\ 0 \mid 20\right)$;
  - new $s_2$ row = $s_2$ row $- 1\times$(new $x_1$ row) $= \left(0,\ \tfrac43,\ -\tfrac16,\ 1 \mid 2\right)$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | **−2/3** | 5/6 | 0 | 20 |
| $x_1$ | 1 | 2/3 | 1/6 | 0 | 4 |
| $s_2$ | 0 | **4/3** | −1/6 | 1 | 2 |

Now at vertex $(4, 0)$ with $z = 20$.

- **Entering:** $x_2$ ($-\tfrac23$, the only negative).
- **Ratio test:** $x_1$ row: $4 \big/ \tfrac23 = 6$; $s_2$ row: $2 \big/ \tfrac43 = \tfrac32$. Minimum → **$s_2$ leaves**. Pivot $= \tfrac43$.
- **Pivot:**
  - new $x_2$ row = ($s_2$ row)$\big/\tfrac43 = \left(0,\ 1,\ -\tfrac18,\ \tfrac34 \mid \tfrac32\right)$;
  - new $z$ row = $z$ row $+ \tfrac23\times$(new $x_2$ row): $s_1$: $\tfrac56 - \tfrac1{12} = \tfrac34$; $s_2$: $0 + \tfrac12 = \tfrac12$; RHS $20 + 1 = 21$;
  - new $x_1$ row = $x_1$ row $- \tfrac23\times$(new $x_2$ row): $s_1$: $\tfrac16 + \tfrac1{12} = \tfrac14$; $s_2$: $-\tfrac12$; RHS $4 - 1 = 3$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | 3/4 | 1/2 | **21** |
| $x_1$ | 1 | 0 | 1/4 | −1/2 | 3 |
| $x_2$ | 0 | 1 | −1/8 | 3/4 | 3/2 |

No negative coefficient in the $z$-row: **optimal**, $x_1 = 3$, $x_2 = \tfrac32$, $s_1 = s_2 = 0$, $z = 21$. The simplex visited $(0,0) \to (4,0) \to (3, \tfrac32)$: adjacent vertices of Example 2.5.1, with $z$ = 0, 20, 21.

**Things to read from the optimal tableau** (used in Unit 4): $B^{-1}$ is under $s_1, s_2$: $\begin{pmatrix} \frac14 & -\frac12 \\ -\frac18 & \frac34 \end{pmatrix}$, as in Example 3.3.1; the dual prices are the $z$-row entries under the slacks: $y_1 = \tfrac34$, $y_2 = \tfrac12$.

**Checks that catch most errors:** the basic columns must be unit vectors (with 0 in the $z$-row), the RHS must stay $\ge 0$, and $z$ must equal $\mathbf c^T\mathbf x$ for the current point ($5 \cdot 3 + 4 \cdot \tfrac32 = 21$ ✓).

### **3.4.3 Special cases: unboundedness, degeneracy, cycling**

| Case | Signal in the tableau | Interpretation |
|---|---|---|
| **Unbounded** | the entering column has **no positive** entries (no ratio) | the entering variable can grow forever; $z \to \infty$ (max) |
| **Degeneracy** | a **tie** in the ratio test; next tableau has a basic variable $= 0$ | the BFS is degenerate; an iteration may not improve $z$ |
| **Cycling** | the same sequence of bases repeats (only possible with degeneracy) | prevented by **Bland's rule**: among candidates, choose the variable with the smallest index both to enter and to leave |
| **Multiple optima** | optimal tableau with a **nonbasic** variable whose $z$-row coefficient is **0** | pivoting it in gives another optimal vertex; all convex combinations are optimal |
| **Infeasible** | optimal tableau (Big M / phase I) with an **artificial variable still positive** | the constraints are inconsistent |

Cycling is rare in practice, but degeneracy is common: the simplex may perform pivots that change the basis without moving the point.

### **Example 3.4.2 (unbounded)**

$\max z = 2x_1 + x_2$ s.t. $-x_1 + x_2 \le 1$, $x_2 \le 3$, $x_1, x_2 \ge 0$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | **−2** | −1 | 0 | 0 | 0 |
| $s_1$ | **−1** | 1 | 1 | 0 | 1 |
| $s_2$ | **0** | 1 | 0 | 1 | 3 |

$x_1$ enters, but its column has **no positive entry** ($-1$ and $0$): no ratio, nothing limits $x_1$. Increasing $x_1 = t$ with $x_2 = 0$ gives $s_1 = 1 + t \ge 0$, $s_2 = 3$, $z = 2t \to \infty$. **Unbounded**, along the direction $(1, 0)$.

### **Example 3.4.3 (degeneracy)**

$\max z = 2x_1 + x_2$ s.t. $x_1 + x_2 \le 4$, $x_1 \le 4$, $x_1, x_2 \ge 0$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | **−2** | −1 | 0 | 0 | 0 |
| $s_1$ | **1** | 1 | 1 | 0 | 4 |
| $s_2$ | 1 | 0 | 0 | 1 | 4 |

$x_1$ enters; ratios $4/1 = 4$ and $4/1 = 4$: a **tie**. Choose either (Bland: the smaller index, $s_1$). After pivoting:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 1 | 2 | 0 | 8 |
| $x_1$ | 1 | 1 | 1 | 0 | 4 |
| $s_2$ | 0 | −1 | −1 | 1 | **0** |

Optimal ($z$-row $\ge 0$): $x = (4, 0)$, $z = 8$. The basic variable $s_2 = 0$: the BFS is **degenerate**. Graphically, three lines ($x_1 + x_2 = 4$, $x_1 = 4$ and $x_2 = 0$) pass through the vertex $(4, 0)$; with only 2 variables, one of them is redundant there.

### **Example 3.4.4 (alternative optima)**

$\max z = x_1 + x_2$ s.t. $x_1 + x_2 \le 4$, $x_1 \le 3$, $x_1, x_2 \ge 0$.

After two pivots ($x_1$ enters, $s_2$ leaves; then $x_2$ enters, $s_1$ leaves):

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | 1 | **0** | 4 |
| $x_2$ | 0 | 1 | 1 | −1 | 1 |
| $x_1$ | 1 | 0 | 0 | **1** | 3 |

Optimal: $(3, 1)$, $z = 4$. But the **nonbasic** $s_2$ has a **0** in the $z$-row: bringing it in does not change $z$. Ratio test on the $s_2$ column: only the $x_1$ row is positive ($3/1$), so $x_1$ leaves. The new tableau gives $x_2 = 4$, $x_1 = 0$, $s_2 = 3$, again $z = 4$.

All optimal solutions: the segment $\lambda(3, 1) + (1 - \lambda)(0, 4)$, $0 \le \lambda \le 1$. The objective $x_1 + x_2$ is parallel to the binding constraint $x_1 + x_2 = 4$.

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

La regla general:

- $\le$ (con $b \ge 0$): solo holgura; ella es la básica.
- $\ge$: exceso y artificial. El exceso entra con signo menos, así que no sirve como básica.
- $=$: solo artificial.

### **Example 3.5.1**

$$
\begin{align*}
\min z = 2x_1 + x_2 \\
\text{s.t.} \\
3x_1 + x_2 \ge 3  \\
x_1 + x_2 \ge 2   \\
x_1, x_2 \ge 0
\end{align*}
$$

1. **Augmented form** (surplus $e_i$ and artificial $R_i$ in each $\ge$ row):
$$3x_1 + x_2 - e_1 + R_1 = 3,\qquad x_1 + x_2 - e_2 + R_2 = 2.$$
2. **Objective** (min, penalize with $+M$): $z = 2x_1 + x_2 + MR_1 + MR_2$, i.e. $z - 2x_1 - x_2 - MR_1 - MR_2 = 0$.
3. **Make the $z$-row consistent** (min: add $M\times$ each artificial row):

$$
\begin{array}{lcccccc|c}
 & x_1 & x_2 & e_1 & e_2 & R_1 & R_2 & \\ \hline
z\text{-row} & -2 & -1 & 0 & 0 & -M & -M & 0 \\
+M\cdot\text{row 1} & 3M & M & -M & 0 & M & 0 & 3M \\
+M\cdot\text{row 2} & M & M & 0 & -M & 0 & M & 2M \\ \hline
\text{new } z & 4M - 2 & 2M - 1 & -M & -M & 0 & 0 & 5M
\end{array}
$$

| Basic | $x_1$ | $x_2$ | $e_1$ | $e_2$ | $R_1$ | $R_2$ | Solution |
|---|---|---|---|---|---|---|---|
| $z$ | **4M − 2** | 2M − 1 | −M | −M | 0 | 0 | 5M |
| $R_1$ | **3** | 1 | −1 | 0 | 1 | 0 | 3 |
| $R_2$ | 1 | 1 | 0 | −1 | 0 | 1 | 2 |

4. **Iteration 1** (min: most **positive**; compare the $M$ parts first): $x_1$ enters ($4M - 2$). Ratios $3/3 = 1$, $2/1 = 2$: **$R_1$ leaves** (drop its column from now on).
   - $x_1$ row $= \tfrac13$ ($R_1$ row) $= \left(1, \tfrac13, -\tfrac13, 0 \mid 1\right)$.
   - $z$ row $-(4M - 2)\times$ $x_1$ row: $x_2$: $(2M - 1) - \tfrac{4M - 2}{3} = \tfrac{2M - 1}{3}$; $e_1$: $-M + \tfrac{4M - 2}{3} = \tfrac{M - 2}{3}$; $e_2$: $-M$; RHS $5M - (4M - 2) = M + 2$.
   - $R_2$ row $- x_1$ row $= \left(0, \tfrac23, \tfrac13, -1 \mid 1\right)$.

| Basic | $x_1$ | $x_2$ | $e_1$ | $e_2$ | $R_2$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | 0 | **(2M − 1)/3** | (M − 2)/3 | −M | 0 | M + 2 |
| $x_1$ | 1 | 1/3 | −1/3 | 0 | 0 | 1 |
| $R_2$ | 0 | **2/3** | 1/3 | −1 | 1 | 1 |

5. **Iteration 2:** positive candidates $x_2$ ($\tfrac23M$) and $e_1$ ($\tfrac13M$): $x_2$ enters. Ratios: $1 \big/ \tfrac13 = 3$, $1 \big/ \tfrac23 = \tfrac32$: **$R_2$ leaves**.
   - $x_2$ row $= \tfrac32$ ($R_2$ row) $= \left(0, 1, \tfrac12, -\tfrac32 \mid \tfrac32\right)$.
   - $z$ row $- \tfrac{2M - 1}{3}\times$ $x_2$ row: $e_1$: $\tfrac{M - 2}{3} - \tfrac{2M - 1}{6} = -\tfrac12$; $e_2$: $-M + \tfrac{2M - 1}{2} = -\tfrac12$; RHS $M + 2 - \tfrac{2M - 1}{2} = \tfrac52$.
   - $x_1$ row $- \tfrac13\times$ $x_2$ row $= \left(1, 0, -\tfrac12, \tfrac12 \mid \tfrac12\right)$.

| Basic | $x_1$ | $x_2$ | $e_1$ | $e_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | −1/2 | −1/2 | 5/2 |
| $x_1$ | 1 | 0 | −1/2 | 1/2 | 1/2 |
| $x_2$ | 0 | 1 | 1/2 | −3/2 | 3/2 |

6. All $z$-row coefficients $\le 0$ (min) and no artificial is basic: **optimal**, $x_1 = \tfrac12$, $x_2 = \tfrac32$, $z = 2\cdot\tfrac12 + \tfrac32 = \tfrac52$ ✓. Both $\ge$ constraints are binding ($e_1 = e_2 = 0$).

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

### **Example 3.6.1 (same problem as Example 3.5.1)**

**Phase I:** $\min r = R_1 + R_2$, i.e. $r - R_1 - R_2 = 0$. Make it consistent by **adding** both artificial rows: $r$-row $= (4, 2, -1, -1, 0, 0 \mid 5)$.

| Basic | $x_1$ | $x_2$ | $e_1$ | $e_2$ | $R_1$ | $R_2$ | Solution |
|---|---|---|---|---|---|---|---|
| $r$ | **4** | 2 | −1 | −1 | 0 | 0 | 5 |
| $R_1$ | **3** | 1 | −1 | 0 | 1 | 0 | 3 |
| $R_2$ | 1 | 1 | 0 | −1 | 0 | 1 | 2 |

The pivots are the same as in Big M (the $M$ parts of the $z$-row **are** the $r$-row): $x_1$ enters, $R_1$ leaves; then $x_2$ enters, $R_2$ leaves.

| Basic | $x_1$ | $x_2$ | $e_1$ | $e_2$ | Solution |
|---|---|---|---|---|---|
| $r$ | 0 | 0 | 0 | 0 | **0** |
| $x_1$ | 1 | 0 | −1/2 | 1/2 | 1/2 |
| $x_2$ | 0 | 1 | 1/2 | −3/2 | 3/2 |

$\min r = 0$: the problem is feasible and $(x_1, x_2) = (\tfrac12, \tfrac32)$ is a BFS. Delete the artificial columns.

**Phase II:** original objective $z - 2x_1 - x_2 = 0$. Since $x_1$ and $x_2$ are basic, their $z$-row coefficients must become 0: new $z$-row $= (z\text{-row}) + 2\times(x_1\text{ row}) + 1\times(x_2\text{ row})$:

$$
e_1:\ 2\left(-\tfrac12\right) + \tfrac12 = -\tfrac12,\qquad e_2:\ 2\left(\tfrac12\right) - \tfrac32 = -\tfrac12,\qquad \text{RHS}:\ 2\left(\tfrac12\right) + \tfrac32 = \tfrac52.
$$

| Basic | $x_1$ | $x_2$ | $e_1$ | $e_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | −1/2 | −1/2 | 5/2 |
| $x_1$ | 1 | 0 | −1/2 | 1/2 | 1/2 |
| $x_2$ | 0 | 1 | 1/2 | −3/2 | 3/2 |

Already optimal (all $\le 0$, min): same answer as Big M, $z^* = \tfrac52$. In general phase II may need more pivots.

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

### **Example 3.7.1 (revised simplex on the running example)**

Data: $\mathbf a_1 = (6, 1)^T$, $\mathbf a_2 = (4, 2)^T$, slack columns $\mathbf e_1, \mathbf e_2$, $\mathbf b = (24, 6)^T$, $\mathbf c = (5, 4, 0, 0)$.

**Iteration 0.** Basis $(s_1, s_2)$, $B = B^{-1} = I$, $\mathbf x_B = (24, 6)$, $\boldsymbol\pi = (0, 0)$. Reduced costs: $x_1$: $0 - 5 = -5$, $x_2$: $0 - 4 = -4$ → $x_1$ enters. $\boldsymbol\alpha_1 = B^{-1}\mathbf a_1 = (6, 1)$. Ratios $24/6 = 4$, $6/1 = 6$ → row 1 ($s_1$) leaves. Eta vector $\boldsymbol\eta = \left(\tfrac16, -\tfrac16\right)$:

$$
B^{-1}_{\text{new}} = E\,B^{-1} = \begin{pmatrix} \frac16 & 0 \\ -\frac16 & 1 \end{pmatrix} I = \begin{pmatrix} \frac16 & 0 \\ -\frac16 & 1 \end{pmatrix}.
$$

**Iteration 1.** Basis $(x_1, s_2)$, $\mathbf c_B = (5, 0)$.
- $\mathbf x_B = B^{-1}\mathbf b = (4,\ -4 + 6) = (4, 2)$.
- $\boldsymbol\pi = \mathbf c_B^TB^{-1} = \left(\tfrac56, 0\right)$.
- Reduced costs: $x_2$: $\boldsymbol\pi\cdot\mathbf a_2 - 4 = \tfrac{20}{6} - 4 = -\tfrac23$; $s_1$: $\tfrac56$ → $x_2$ enters.
- $\boldsymbol\alpha_2 = B^{-1}\mathbf a_2 = \left(\tfrac46,\ -\tfrac46 + 2\right) = \left(\tfrac23, \tfrac43\right)$. Ratios: $4 \big/ \tfrac23 = 6$, $2 \big/ \tfrac43 = \tfrac32$ → row 2 ($s_2$) leaves; pivot $\alpha_{22} = \tfrac43$.
- $\boldsymbol\eta = \left(-\tfrac{2/3}{4/3},\ \tfrac{1}{4/3}\right) = \left(-\tfrac12, \tfrac34\right)$:
$$
B^{-1}_{\text{new}} = \begin{pmatrix} 1 & -\frac12 \\ 0 & \frac34 \end{pmatrix}\begin{pmatrix} \frac16 & 0 \\ -\frac16 & 1 \end{pmatrix} = \begin{pmatrix} \frac16 + \frac1{12} & -\frac12 \\[2pt] -\frac18 & \frac34 \end{pmatrix} = \begin{pmatrix} \frac14 & -\frac12 \\[2pt] -\frac18 & \frac34 \end{pmatrix}.
$$

**Iteration 2.** Basis $(x_1, x_2)$, $\mathbf c_B = (5, 4)$.
- $\mathbf x_B = B^{-1}\mathbf b = \left(6 - 3,\ -3 + \tfrac92\right) = \left(3, \tfrac32\right)$.
- $\boldsymbol\pi = (5, 4)B^{-1} = \left(\tfrac34, \tfrac12\right)$.
- Reduced costs of $s_1, s_2$: $\tfrac34, \tfrac12 \ge 0$ → **optimal**, $z = \boldsymbol\pi\cdot\mathbf b = 18 + 3 = 21$.

Same path and same $B^{-1}$ as the tableau method (Example 3.4.1), but only $2 \times 2$ matrices and the needed columns were computed.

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

### **Example 4.1.1 (symmetric pair — running example)**

Primal: 

$$
\begin{aligned}
\max z = 5x_1 + 4x_2 \\
\text{s.t.} \\
6x_1 + 4x_2 \le 24\ (y_1)  \\
x_1 + 2x_2 \le 6\ (y_2) \\
x \ge 0
\end{aligned}
$$ 

Transpose $A$, swap $\mathbf b$ and $\mathbf c$:

$$
\begin{aligned}
\min w = 24y_1 + 6y_2   \\
\text{s.t.} \\
6y_1 + y_2 \ge 5\ (x_1),\\
4y_1 + 2y_2 \ge 4\ (x_2) \\
y_1, y_2 \ge 0
\end{aligned}
$$

*Reading:* $y_i$ is the value of one ton of raw material $i$. Each dual constraint says that the raw materials used by one ton of paint must be worth at least the profit of that ton.

### **Example 4.1.2 (general rules)**

$$
\max z = 2x_1 + x_2 - x_3\quad\text{s.t.}\quad
\begin{cases}
x_1 + x_2 + x_3 \le 8 & (y_1) \\
x_1 - x_2 \ge 2 & (y_2) \\
2x_1 + x_3 = 6 & (y_3) \\
x_1 \ge 0,\ x_2 \text{ free},\ x_3 \le 0
\end{cases}
$$

Apply the table (primal is a max):

| Primal | Dual |
|---|---|
| (1) is $\le$ | $y_1 \ge 0$ |
| (2) is $\ge$ | $y_2 \le 0$ |
| (3) is $=$ | $y_3$ free |
| $x_1 \ge 0$ | dual constraint 1 is $\ge$ |
| $x_2$ free | dual constraint 2 is $=$ |
| $x_3 \le 0$ | dual constraint 3 is $\le$ |

The coefficients of dual constraint $j$ are the **column** of $x_j$, and its RHS is $c_j$:

$$
\min w = 8y_1 + 2y_2 + 6y_3\quad\text{s.t.}\quad
\begin{cases}
y_1 + y_2 + 2y_3 \ge 2 & (x_1) \\
y_1 - y_2 = 1 & (x_2) \\
y_1 + y_3 \le -1 & (x_3) \\
y_1 \ge 0,\ y_2 \le 0,\ y_3 \text{ free}
\end{cases}
$$

### **Theorem 4.1**

The dual of the dual is the primal.

---

## **4.2 Fundamental theorems of duality**

### **Theorem 4.2 (Weak duality)**

If $\mathbf x$ is feasible for the primal (max) and $\mathbf y$ feasible for the dual (min), then

$$
\mathbf c^{T}\mathbf x \le \mathbf b^{T}\mathbf y.
$$

**Proof.** 

$$
\begin{aligned}
\mathbf c^{T}\mathbf x \le (A^{T}\mathbf y)^{T}\mathbf x = \mathbf y^{T}A\mathbf x \le \mathbf y^{T}\mathbf b \\
\text{using}\quad \mathbf x \ge \mathbf 0\quad\text{and}\quad A^{T}\mathbf y \ge \mathbf c,    \\
\mathbf y \ge \mathbf 0\quad \text{and}\quad A\mathbf x \le \mathbf b
\end{aligned}
$$. ∎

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

### **Example 4.2.1 (weak and strong duality — running example)**

- **Weak duality.** $\mathbf x = (1, 1)$ is primal feasible ($10 \le 24$, $3 \le 6$) with $z = 9$. $\mathbf y = (1, 1)$ is dual feasible ($6 + 1 = 7 \ge 5$, $4 + 2 = 6 \ge 4$) with $w = 24 + 6 = 30$. As the theorem says, $9 \le 30$. So, without solving anything: $9 \le z^* \le 30$.
- **Reading the dual from the optimal tableau** (Example 3.4.1): the $z$-row under $s_1, s_2$ is $\left(\tfrac34, \tfrac12\right)$, so $\mathbf y^* = \left(\tfrac34, \tfrac12\right)$. Equivalently $\mathbf y^T = \mathbf c_B^TB^{-1} = (5, 4)\begin{pmatrix} \frac14 & -\frac12 \\ -\frac18 & \frac34\end{pmatrix} = \left(\tfrac34, \tfrac12\right)$.
- **Check** that it is dual feasible: $6\cdot\tfrac34 + \tfrac12 = 5 \ge 5$ ✓, $4\cdot\tfrac34 + 2\cdot\tfrac12 = 4 \ge 4$ ✓ (both binding: the $z$-row entries under $x_1, x_2$ are 0).
- **Strong duality:** $w^* = 24\cdot\tfrac34 + 6\cdot\tfrac12 = 18 + 3 = 21 = z^*$ ✓.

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

### **Example 4.3.1 (solve the dual graphically, recover the primal)**

$$
\min z = 4x_1 + 6x_2 + 3x_3\quad\text{s.t.}\quad x_1 + 2x_2 + x_3 \ge 3\ (y_1),\quad 2x_1 + x_2 + x_3 \ge 4\ (y_2),\quad x_j \ge 0.
$$

**1. Dual** (2 variables):
$$
\max w = 3y_1 + 4y_2\quad\text{s.t.}\quad y_1 + 2y_2 \le 4\ (x_1),\quad 2y_1 + y_2 \le 6\ (x_2),\quad y_1 + y_2 \le 3\ (x_3),\quad y \ge 0.
$$

**2. Graphical solution of the dual.** Vertices: $(0,0)$: $w = 0$; $(3, 0)$: $w = 9$; $(0, 2)$: $w = 8$; intersection of $y_1 + 2y_2 = 4$ and $y_1 + y_2 = 3$: $y_2 = 1$, $y_1 = 2$, $w = 10$ (check $2y_1 + y_2 = 5 \le 6$ ✓). **Dual optimum $\mathbf y^* = (2, 1)$, $w^* = 10$.**

**3. Complementary slackness.**
- $y_1 = 2 > 0$ and $y_2 = 1 > 0$ → **both** primal constraints are binding:
$$x_1 + 2x_2 + x_3 = 3,\qquad 2x_1 + x_2 + x_3 = 4.$$
- Dual constraint 2 is **not** binding ($5 < 6$) → $x_2 = 0$.
- Dual constraints 1 and 3 are binding → $x_1, x_3$ may be positive.

**4. Solve:** with $x_2 = 0$: $x_1 + x_3 = 3$ and $2x_1 + x_3 = 4$, so $x_1 = 1$, $x_3 = 2$.

**Primal optimum** $\mathbf x^* = (1, 0, 2)$, $z^* = 4 + 6 = 10 = w^*$ ✓ (strong duality confirms it).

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

### **Example 4.4.1 (paint factory)**

With $y_1 = \tfrac34$ and $y_2 = \tfrac12$ (thousand \$ per ton):

- **Shadow prices:** one more ton of M1 raises the daily profit by \$750; one more ton of M2 by \$500, as long as the basis stays optimal (Example 4.6.1: $12 \le b_1 \le 36$ and $4 \le b_2 \le 12$).
- **Buying decision:** a supplier offers extra M1 at \$600 per ton. Buy, since $600 < 750$: the net gain is \$150 per ton, and it is valid for up to $36 - 24 = 12$ extra tons. M2 at \$800 per ton: do not buy ($800 > 500$).
- **Value of resources:** $24\cdot\tfrac34 + 6\cdot\tfrac12 = 21 = z^*$: the profit is entirely explained by the value of the scarce resources.
- **Imputed cost of products:** one ton of exterior paint uses resources worth $6\cdot\tfrac34 + 1\cdot\tfrac12 = 5$, exactly its profit, so its reduced cost is 0 and it is produced. Any product whose profit is less than the value of the resources it uses would not be produced (Example 4.6.3).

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

### **Example 4.5.1**

$\min z = 4x_1 + 3x_2$ s.t. $2x_1 + x_2 \ge 6$, $x_1 + 2x_2 \ge 6$, $x_1, x_2 \ge 0$ (Example 2.5.2).

**Set-up without artificials:** multiply each $\ge$ row by $-1$ and add a slack: $-2x_1 - x_2 + s_1 = -6$, $-x_1 - 2x_2 + s_2 = -6$. The basis $(s_1, s_2)$ is infeasible (negative RHS) but the $z$-row $(-4, -3)$ already has the optimal sign for a min ($\le 0$).

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | −4 | −3 | 0 | 0 | 0 |
| $s_1$ | **−2** | −1 | 1 | 0 | **−6** |
| $s_2$ | −1 | −2 | 0 | 1 | −6 |

**Iteration 1.**
- **Leaving:** most negative RHS; tie ($-6$, $-6$): take $s_1$.
- **Entering:** negative entries of the $s_1$ row: $x_1$ ($-2$) and $x_2$ ($-1$). Ratios $\left\lvert\tfrac{-4}{-2}\right\rvert = 2$, $\left\lvert\tfrac{-3}{-1}\right\rvert = 3$. Minimum → **$x_1$ enters**, pivot $-2$.
- **Pivot:** $x_1$ row $= \left(1, \tfrac12, -\tfrac12, 0 \mid 3\right)$; $z$ row $+ 4\times$: $\left(0, -1, -2, 0 \mid 12\right)$; $s_2$ row $+ 1\times$: $\left(0, -\tfrac32, -\tfrac12, 1 \mid -3\right)$.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | −1 | −2 | 0 | 12 |
| $x_1$ | 1 | 1/2 | −1/2 | 0 | 3 |
| $s_2$ | 0 | **−3/2** | −1/2 | 1 | **−3** |

**Iteration 2.**
- **Leaving:** $s_2$ ($-3$).
- **Entering:** ratios $\left\lvert\tfrac{-1}{-3/2}\right\rvert = \tfrac23$ ($x_2$), $\left\lvert\tfrac{-2}{-1/2}\right\rvert = 4$ ($s_1$) → **$x_2$ enters**, pivot $-\tfrac32$.
- **Pivot:** $x_2$ row $= \left(0, 1, \tfrac13, -\tfrac23 \mid 2\right)$; $z$ row $+ 1\times$: $s_1$: $-2 + \tfrac13 = -\tfrac53$, $s_2$: $-\tfrac23$, RHS 14; $x_1$ row $- \tfrac12\times$: $s_1$: $-\tfrac23$, $s_2$: $\tfrac13$, RHS 2.

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | −5/3 | −2/3 | 14 |
| $x_1$ | 1 | 0 | −2/3 | 1/3 | 2 |
| $x_2$ | 0 | 1 | 1/3 | −2/3 | 2 |

All RHS $\ge 0$: **optimal and feasible**, $x = (2, 2)$, $z = 14$, as in Example 2.5.2. Notice $z$ went $0 \to 12 \to 14$: in the dual simplex, $z$ moves toward the optimum from the "too good" side.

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

### **Example 4.6.1 (running example)**

From the optimal tableau: $\mathbf x_B = (x_1, x_2) = \left(3, \tfrac32\right)$, $B^{-1} = \begin{pmatrix} \frac14 & -\frac12 \\ -\frac18 & \frac34\end{pmatrix}$, $\mathbf y = \left(\tfrac34, \tfrac12\right)$.

**Feasibility range of $b_1$** (M1): $b_1 = 24 + \Delta$, using column 1 of $B^{-1}$:
$$
\begin{pmatrix} 3 \\ \frac32 \end{pmatrix} + \Delta\begin{pmatrix} \frac14 \\ -\frac18 \end{pmatrix} \ge \mathbf 0 \;\Rightarrow\;
\begin{cases} 3 + \frac{\Delta}{4} \ge 0 \Rightarrow \Delta \ge -12 \\ \frac32 - \frac{\Delta}{8} \ge 0 \Rightarrow \Delta \le 12 \end{cases}
\;\Rightarrow\; 12 \le b_1 \le 36.
$$

**Feasibility range of $b_2$** (M2), column 2 of $B^{-1}$:
$$
\begin{cases} 3 - \frac{\Delta}{2} \ge 0 \Rightarrow \Delta \le 6 \\ \frac32 + \frac{3\Delta}{4} \ge 0 \Rightarrow \Delta \ge -2 \end{cases}
\;\Rightarrow\; 4 \le b_2 \le 12.
$$

**Change inside the range:** $b_2 = 8$ ($\Delta = 2$). New solution $\mathbf x_B = \left(3 - 1,\ \tfrac32 + \tfrac32\right) = (2, 3)$, $z = 21 + y_2\Delta = 21 + \tfrac12(2) = 22$ (check: $5\cdot2 + 4\cdot3 = 22$ ✓). Same basis, new point.

**Change outside the range:** $b_2 = 14$ ($\Delta = 8$). $\mathbf x_B = \left(3 - 4,\ \tfrac32 + 6\right) = \left(-1, \tfrac{15}{2}\right)$: infeasible. Put the new RHS in the optimal tableau ($z = 21 + \tfrac12\cdot8 = 25$) and apply the **dual simplex**:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 0 | 0 | 3/4 | 1/2 | 25 |
| $x_1$ | 1 | 0 | 1/4 | **−1/2** | **−1** |
| $x_2$ | 0 | 1 | −1/8 | 3/4 | 15/2 |

$x_1$ leaves; the only negative entry in its row is under $s_2$ → **$s_2$ enters** (pivot $-\tfrac12$):

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|
| $z$ | 1 | 0 | 1 | 0 | 24 |
| $s_2$ | −2 | 0 | −1/2 | 1 | 2 |
| $x_2$ | 3/2 | 1 | 1/4 | 0 | 6 |

New optimum: $x_1 = 0$, $x_2 = 6$, $z = 24$. With so much M2, it is better to produce only interior paint, and now M2 is not used up ($s_2 = 2$): its shadow price drops to 0.

### **4.6.2 Change in $\mathbf c$ (costs/profits)**

- **Nonbasic** $x_j$: only its own reduced cost changes: $z_j - (c_j + \delta)$. The basis stays optimal (max) while $\delta \le z_j - c_j$.
- **Basic** $x_k$ (in row $r$ of the tableau): if $c_k$ changes by $\delta$, each nonbasic reduced cost becomes
$$
(z_j - c_j) + \delta\,\alpha_{rj},
$$
where $\alpha_{rj}$ is the entry of row $r$ (the row of $x_k$) in column $j$. Requiring all of them $\ge 0$ (max) gives the **optimality range** of $c_k$. The optimal **point** does not change inside the range; the optimal **value** does ($z^* + \delta x_k^*$).

If optimality is lost, continue with the primal simplex.

### **Example 4.6.2 (optimality range of $c_1$)**

$x_1$ is basic in row 1 of the optimal tableau; that row has $\alpha_{1,s_1} = \tfrac14$ and $\alpha_{1,s_2} = -\tfrac12$ under the nonbasic columns. With $c_1 = 5 + \delta$:

$$
s_1:\ \tfrac34 + \tfrac14\delta \ge 0 \Rightarrow \delta \ge -3,\qquad s_2:\ \tfrac12 - \tfrac12\delta \ge 0 \Rightarrow \delta \le 1.
$$

So $2 \le c_1 \le 6$: inside this range the optimal **point** stays $\left(3, \tfrac32\right)$ and $z^* = 21 + 3\delta$. (Graphical check: the isoprofit slope $-c_1/4$ must stay between the slopes of M2, $-\tfrac12$, and M1, $-\tfrac32$; that gives $2 \le c_1 \le 6$ ✓.)

*If $c_1 = 7$* ($\delta = 2$): the $s_2$ entry becomes $\tfrac12 - 1 = -\tfrac12 < 0$, so the basis is no longer optimal: $s_2$ enters and the primal simplex continues (the new optimum is $(4, 0)$, $z = 28$, where only M1 is binding).

*Nonbasic case:* if a nonbasic decision variable $x_j$ has reduced cost $z_j - c_j = 2$ in an optimal tableau, its profit can rise by up to 2 before it becomes worth producing; only that one entry changes.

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

### **Example 4.6.3 (new product)**

A third paint needs $\mathbf a_3 = (3, 2)^T$ tons of M1 and M2 per ton. Value of the resources it uses: $\mathbf y^T\mathbf a_3 = \tfrac34(3) + \tfrac12(2) = \tfrac{13}{4} = 3.25$ thousand \$.

- If its profit is $c_3 = 3$: $z_3 - c_3 = 3.25 - 3 = 0.25 \ge 0$ → **not worth producing**; the solution does not change. (The same test applies after a change in the column of a nonbasic variable, Section 4.6.3.)
- If its profit is $c_3 = 4$: $z_3 - c_3 = -0.75 < 0$ → **worth producing**. Its column in the optimal tableau is $B^{-1}\mathbf a_3 = \left(\tfrac34 - 1,\ -\tfrac38 + \tfrac32\right) = \left(-\tfrac14, \tfrac98\right)$:

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | 0 | 0 | **−3/4** | 3/4 | 1/2 | 21 |
| $x_1$ | 1 | 0 | −1/4 | 1/4 | −1/2 | 3 |
| $x_2$ | 0 | 1 | **9/8** | −1/8 | 3/4 | 3/2 |

$x_3$ enters; only the $x_2$ row has a positive entry ($\tfrac32 \big/ \tfrac98 = \tfrac43$) → $x_2$ leaves. After the pivot:

| Basic | $x_1$ | $x_2$ | $x_3$ | $s_1$ | $s_2$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | 0 | 2/3 | 0 | 2/3 | 1 | 22 |
| $x_1$ | 1 | 2/9 | 0 | 2/9 | −1/3 | 10/3 |
| $x_3$ | 0 | 8/9 | 1 | −1/9 | 2/3 | 4/3 |

Optimal: produce $\tfrac{10}{3}$ tons of exterior and $\tfrac43$ of the new paint, drop interior paint; $z = 22$ (check: $5\cdot\tfrac{10}{3} + 4\cdot\tfrac43 = \tfrac{66}{3} = 22$ ✓).

### **4.6.5 New constraint**

1. Check whether the current optimum satisfies it. If yes, it is redundant at the optimum: nothing changes.
2. If not: add the constraint with its slack (or surplus) as a new row and new basic variable.
3. Make the row consistent: eliminate the coefficients of the current basic variables (subtract multiples of their rows). The new RHS will be negative.
4. Apply the dual simplex.

Adding a constraint can only make $z^*$ worse (or equal), never better.

### **Example 4.6.4 (new constraint)**

Add $x_1 - x_2 \le 1$ (exterior production may exceed interior by at most 1 ton).

1. **Check the current optimum:** $3 - \tfrac32 = \tfrac32 > 1$ → **violated**; the solution must change.
2. **New row** with its slack: $x_1 - x_2 + s_3 = 1$.
3. **Make it consistent:** $x_1$ and $x_2$ are basic, so subtract (row of $x_1$) and add (row of $x_2$):

$$
\begin{array}{lccccc|c}
 & x_1 & x_2 & s_1 & s_2 & s_3 & \\ \hline
\text{new row} & 1 & -1 & 0 & 0 & 1 & 1 \\
-(x_1\text{ row}) & -1 & 0 & -\frac14 & \frac12 & 0 & -3 \\
+(x_2\text{ row}) & 0 & 1 & -\frac18 & \frac34 & 0 & \frac32 \\ \hline
\text{result} & 0 & 0 & -\frac38 & \frac54 & 1 & -\frac12
\end{array}
$$

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | 0 | 0 | 3/4 | 1/2 | 0 | 21 |
| $x_1$ | 1 | 0 | 1/4 | −1/2 | 0 | 3 |
| $x_2$ | 0 | 1 | −1/8 | 3/4 | 0 | 3/2 |
| $s_3$ | 0 | 0 | **−3/8** | 5/4 | 1 | **−1/2** |

4. **Dual simplex:** $s_3$ leaves (negative RHS). The only negative entry in its row is under $s_1$ → $s_1$ enters, pivot $-\tfrac38$:

| Basic | $x_1$ | $x_2$ | $s_1$ | $s_2$ | $s_3$ | Solution |
|---|---|---|---|---|---|---|
| $z$ | 0 | 0 | 0 | 3 | 2 | 20 |
| $x_1$ | 1 | 0 | 0 | 1/3 | 2/3 | 8/3 |
| $x_2$ | 0 | 1 | 0 | 1/3 | −1/3 | 5/3 |
| $s_1$ | 0 | 0 | 1 | −10/3 | −8/3 | 4/3 |

New optimum: $x_1 = \tfrac83$, $x_2 = \tfrac53$, $z = 20$ (worse than 21, as it must be). Check: $\tfrac83 - \tfrac53 = 1$ ✓, $x_1 + 2x_2 = 6$ ✓, $6x_1 + 4x_2 = \tfrac{68}{3} \le 24$ ($s_1 = \tfrac43$ tons of M1 left over).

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

### **Example 5.3.1 (formulation)**

A shop makes $x_1$ units of product A and $x_2$ of product B per week. Hard constraint: at most 10 units in total (warehouse), $x_1 + x_2 \le 10$. Management goals:

- $G_1$: profit $4x_1 + 2x_2$ of **at least** 32 (thousand \$);
- $G_2$: labor $2x_1 + 3x_2$ of **at most** 18 hours (no overtime);
- $G_3$: **at least** 4 units of B (a customer contract).

Goal constraints and undesired deviations:

| Goal | Goal constraint | Minimize |
|---|---|---|
| $G_1$ (at least) | $4x_1 + 2x_2 + d_1^{-} - d_1^{+} = 32$ | $d_1^{-}$ |
| $G_2$ (at most) | $2x_1 + 3x_2 + d_2^{-} - d_2^{+} = 18$ | $d_2^{+}$ |
| $G_3$ (at least) | $x_2 + d_3^{-} - d_3^{+} = 4$ | $d_3^{-}$ |

plus $x_1 + x_2 \le 10$ and all variables $\ge 0$. *Weighted* objective: $\min w_1d_1^{-} + w_2d_2^{+} + w_3d_3^{-}$. *Preemptive*, with priorities $G_1 > G_3 > G_2$: $\min\ P_1d_1^{-} + P_2d_3^{-} + P_3d_2^{+}$.

---

## **5.4 Single-goal models**

With one goal, the model is an ordinary LP: minimize its undesired deviation subject to the hard constraints and the goal constraint. If the goal is attainable the minimum deviation is 0 (often with many optimal solutions); otherwise the optimum is the point closest to the target. Example: "profit of at least 240" with limited resources is equivalent to maximizing profit, but stops improving once the target is reached.

### **Example 5.4.1**

Keep only the hard constraint $x_1 + x_2 \le 10$ and the single goal "profit $4x_1 + 2x_2$ at least 48": $\min d_1^{-}$ s.t. $4x_1 + 2x_2 + d_1^{-} - d_1^{+} = 48$. The largest possible profit is at $(10, 0)$: 40. The goal is **not attainable**; the closest point is $(10, 0)$ with $d_1^{-} = 48 - 40 = 8$. With target 32 instead, every point with $4x_1 + 2x_2 \ge 32$ gives $d_1^{-} = 0$: infinitely many optimal solutions.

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

### **Example 5.6.1 (preemptive, graphical)**

Model of Example 5.3.1 with priorities $P_1: G_1$, $P_2: G_3$, $P_3: G_2$.

1. **Hard region:** $x_1 + x_2 \le 10$, $x \ge 0$ (triangle with corners $(0,0)$, $(10,0)$, $(0,10)$).
2. **$P_1$ ($G_1$: $4x_1 + 2x_2 \ge 32$):** the line goes through $(8, 0)$ and $(0, 16)$. Part of the triangle lies on the good side (e.g. $(10, 0)$ gives 40), so $d_1^{-} = 0$ is attainable. New region $R_1$: the triangle with corners $(8, 0)$, $(10, 0)$, $(6, 4)$ (where $4x_1 + 2x_2 = 32$ meets $x_1 + x_2 = 10$: subtract $2\times$ the second, $2x_1 = 12$).
3. **$P_2$ ($G_3$: $x_2 \ge 4$):** inside $R_1$ the largest $x_2$ is 4, reached only at $(6, 4)$. So $d_3^{-} = 0$ is attainable, but only at that point: $R_2 = \{(6, 4)\}$.
4. **$P_3$ ($G_2$: $2x_1 + 3x_2 \le 18$):** nothing left to choose. At $(6, 4)$: $12 + 12 = 24$, so $d_2^{+} = 6$.

**Solution:** $(6, 4)$; $G_1$ and $G_3$ are met exactly, $G_2$ is exceeded by 6 hours of overtime. The lowest priority pays for the higher ones.

### **Example 5.6.2 (weighted, same model)**

$\min d_1^{-} + d_2^{+} + d_3^{-}$ (all weights 1). Evaluate the total undesired deviation at the intersection points of the goal lines, constraint lines and axes:

| Point | Profit ($\ge 32$) | Labor ($\le 18$) | $x_2$ ($\ge 4$) | $d_1^{-} + d_2^{+} + d_3^{-}$ |
|---|---|---|---|---|
| $(6, 4)$: $G_1$ ∩ $G_3$ ∩ hard | 32 | 24 | 4 | $0 + 6 + 0 = 6$ |
| $(7.5, 1)$: $G_1$ ∩ $G_2$ | 32 | 18 | 1 | $0 + 0 + 3 = \mathbf 3$ |
| $(8, 0)$: $G_1$ ∩ axis | 32 | 16 | 0 | $0 + 0 + 4 = 4$ |
| $(3, 4)$: $G_2$ ∩ $G_3$ | 20 | 18 | 4 | $12 + 0 + 0 = 12$ |
| $(10, 0)$: hard ∩ axis | 40 | 20 | 0 | $0 + 2 + 4 = 6$ |

($G_1$ ∩ $G_2$: $4x_1 + 2x_2 = 32$ and $2x_1 + 3x_2 = 18$; doubling the second and subtracting, $4x_2 = 4$, so $x_2 = 1$, $x_1 = 7.5$.)

**Weighted solution:** $(7.5, 1)$ with total deviation 3: profit and labor goals met, contract short by 3 units. Compare with the preemptive solution $(6, 4)$: with equal weights, giving up 3 units of B "costs" less than 6 hours of overtime. The method and the priorities change the answer.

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