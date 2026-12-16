
---

# 📘 Optimization – Unit IV  
## Theorem Compendium  
### Duality Theory

---

# 4.1 Definition of Duality and Dual Formulation

### **Definition — Duality**
Every linear programming (LP) problem has an associated **dual problem** whose structure mirrors the primal.  
The dual provides:
- Bounds on the primal optimal value  
- Economic interpretation of constraints  
- Sensitivity information

### **Primal–Dual Pair (Standard Form)**

**Primal (Maximization):**


$$
\text{Max } Z = c^T x
$$


subject to:


$$
Ax \le b,\quad x \ge 0
$$



**Dual (Minimization):**


$$
\text{Min } W = b^T y
$$


subject to:


$$
A^T y \ge c,\quad y \ge 0
$$



### **Theorem — Dual Construction Rules**
1. Each primal constraint → one dual variable  
2. Each primal variable → one dual constraint  
3. Max ↔ Min  
4. ≤ ↔ ≥  
5. RHS becomes objective coefficients  
6. Objective coefficients become RHS of dual

---

# 4.2 Fundamental Duality Theorem

### **Theorem — Weak Duality**
For any feasible primal solution $x$ and dual solution $y$:


$$
c^T x \le b^T y
$$


Max primal ≤ Min dual.

### **Theorem — Strong Duality**
If the primal has an optimal solution, then the dual also has an optimal solution and:


$$
c^T x^* = b^T y^*
$$



### **Corollary — Optimality Equivalence**
Primal optimality ⇔ Dual optimality.

---

# 4.3 Complementary Slackness Theorem

### **Theorem — Complementary Slackness**
Let $x^*$ be primal optimal and $y^*$ dual optimal. Then:


$$
y_i^*(b_i - A_i x^*) = 0 \quad \forall i
$$




$$
x_j^*(c_j - A_j^T y^*) = 0 \quad \forall j
$$



### **Interpretation**
- If a primal constraint is not tight → corresponding dual variable = 0  
- If a dual constraint is not tight → corresponding primal variable = 0

### **Corollary — Optimality Test**
A feasible pair $(x,y)$ is optimal iff complementary slackness holds.

---

# 4.4 Economic Interpretation of the Dual

### **Definition — Shadow Price**
Dual variable $y_i$ represents the **marginal value** of one additional unit of resource $b_i$.

### **Interpretation Rules**
1. If $y_i > 0$: resource is scarce → increasing $b_i$ increases optimal value.  
2. If $y_i = 0$: resource is non-binding → increasing $b_i$ has no effect.  
3. Dual constraints represent **value of activities**.

### **Theorem — Resource Valuation**


$$
\Delta Z = y_i \Delta b_i
$$


valid within allowable ranges.

---

# 4.5 Dual Simplex Algorithm

### **Definition — Dual Simplex**
An algorithm that:
- Starts with a **dual feasible** but primal **infeasible** solution  
- Iteratively restores primal feasibility while maintaining dual feasibility

### **Pivot Rules**
1. **Leaving variable:** most negative RHS  
2. **Entering variable:** column with negative coefficient in leaving row that satisfies dual feasibility

### **Theorem — Dual Simplex Convergence**
Dual simplex converges to the primal optimal solution if:
- Dual feasibility is maintained  
- Primal infeasibility decreases each pivot

---

# 4.6 Sensitivity Analysis

### **Definition — Sensitivity Analysis**
Study of how changes in:
- RHS vector $b$  
- Cost vector $c$  
- Technology matrix $A$  
affect the optimal solution.

---

## 4.6.1 Change in RHS Vector $b$

### **Theorem — RHS Sensitivity**
If dual variables are $y^*$, then:


$$
\Delta Z = y^{*T} \Delta b
$$


valid within allowable RHS ranges.

### **Corollary — Allowable Increase/Decrease**
Ranges where the current basis remains optimal.

---

## 4.6.2 Change in Cost Vector $c$

### **Theorem — Cost Sensitivity**
Reduced costs determine allowable changes in objective coefficients:


$$
\bar{c}_j = c_j - y^{*T} A_j
$$


Basis remains optimal if:


$$
\bar{c}_j \le 0 \quad \text{(maximization)}
$$



---

## 4.6.3 Change in Technology Matrix $A$

### **Theorem — Coefficient Sensitivity**
Changing a column $A_j$ affects:
- Reduced cost of variable $x_j$  
- Feasibility of basis  
- Shadow prices

Small changes preserve optimality if:


$$
c_j - y^{*T} A_j \le 0
$$



---

## 4.6.4 Introduction of a New Activity (New Variable)

### **Theorem — New Variable Test**
A new variable with column $A_{new}$ and cost $c_{new}$ enters the basis if:


$$
\bar{c}_{new} = c_{new} - y^{*T} A_{new} > 0
$$


(maximization)

---

## 4.6.5 Introduction of a New Constraint

### **Theorem — New Constraint Test**
Adding a new constraint requires:
- Checking feasibility of current solution  
- Possibly adding a new dual variable  
- Running dual simplex if infeasible

---

# 4.7 Sensitivity Analysis Using Software (TORA, LINDO, QSB)

### **Principle — Software-Assisted Sensitivity**
Software packages provide:
- Shadow prices  
- Reduced costs  
- Allowable increases/decreases  
- Dual values  
- Binding/non-binding constraints  
- Parametric analysis

### **Theorem — Deterministic Output**
Given identical LP input, all solvers produce identical dual and sensitivity results up to machine precision.

---

# End of Theorem Compendium
