
---

# 📘 Optimization – Unit III  
## Theorem Compendium  
### The Simplex Method

---

# 3.1 Slack and Surplus Variables

### **Definition — Slack Variable**
For a constraint of the form:


$$
a_1x_1 + a_2x_2 + \cdots + a_nx_n \le b,
$$


a **slack variable** $s \ge 0$ is added:


$$
a_1x_1 + \cdots + a_nx_n + s = b.
$$



### **Definition — Surplus Variable**
For a constraint of the form:


$$
a_1x_1 + \cdots + a_nx_n \ge b,
$$


a **surplus variable** $e \ge 0$ is subtracted:


$$
a_1x_1 + \cdots + a_nx_n - e = b.
$$



### **Theorem — Standardization**
Slack variables convert inequalities into equalities without altering feasible solutions.

---

# 3.2 Reduction of an LP to Standard Form

### **Definition — Standard Form**
An LP is in standard form if:
1. All constraints are equalities.  
2. All variables are non-negative.  
3. Objective is maximization.

### **Theorem — Standard Form Conversion**
Any LP can be converted to standard form using:
- Slack variables  
- Surplus variables  
- Artificial variables (if needed)

---

# 3.3 Basis Matrix, Basic and Non-Basic Variables

### **Definition — Basis Matrix**
Given constraint matrix $A$, a **basis** is a set of $m$ linearly independent columns of $A$.  
The corresponding matrix is $B$.

### **Definition — Basic Variables**
Variables associated with columns in the basis.

### **Definition — Non-Basic Variables**
Variables associated with columns outside the basis; set to zero in a basic solution.

### **Theorem — Basic Solution**
A basic solution is:


$$
x_B = B^{-1}b,\quad x_N = 0.
$$



### **Theorem — Basic Feasible Solution (BFS)**
A basic solution is feasible if:


$$
x_B = B^{-1}b \ge 0.
$$



---

# 3.4 The Simplex Method

## 3.4.1 Initial Basic Feasible Solution

### **Theorem — Existence of BFS**
A BFS exists if the identity matrix can be extracted from the constraint matrix.

### **Principle — Starting Point**
Simplex begins at a BFS and moves along edges of the feasible polyhedron.

---

## 3.4.2 Improving a BFS

### **Definition — Entering Variable**
Chosen by selecting the most negative reduced cost (for maximization).

### **Definition — Leaving Variable**
Chosen by the minimum ratio test:


$$
\frac{b_i}{a_{i,j}} \quad \text{for } a_{i,j} > 0.
$$



### **Theorem — Improvement Step**
Each pivot moves to an adjacent BFS with strictly better objective value (unless degenerate).

---

## 3.4.3 Unboundedness, Degeneracy, Cycling

### **Definition — Unboundedness**
Occurs when the entering column has no positive coefficients → objective increases indefinitely.

### **Definition — Degeneracy**
A BFS is degenerate if at least one basic variable equals zero.

### **Theorem — Cycling**
Degeneracy may cause Simplex to revisit the same BFS.  
Anti-cycling rules (e.g., Bland’s Rule) prevent infinite loops.

---

## 3.4.4 Optimality Conditions

### **Theorem — Optimality Condition**
A BFS is optimal if all reduced costs satisfy:


$$
\bar{c}_j \le 0 \quad \text{for all non-basic } j.
$$



### **Corollary — Multiple Optima**
If a non-basic variable has reduced cost zero, the LP has multiple optimal solutions.

---

## 3.4.5 Artificial Variables and the Augmented Form

### **Definition — Artificial Variable**
Added to constraints that cannot produce an initial BFS.

### **Theorem — Augmented System**
Artificial variables allow construction of an initial BFS for constraints of type:
- Equality  
- ≥ inequalities

---

# 3.5 Charnes’ Method (Big-M Method)

### **Definition — Big-M Method**
Artificial variables are penalized in the objective function with a large constant $M$:


$$
Z = c^Tx - M\sum a_i.
$$



### **Theorem — Big-M Correctness**
If $M$ is sufficiently large, any optimal solution will force artificial variables to zero.

### **Principle — One-Phase Method**
Big-M solves feasibility and optimality simultaneously.

---

# 3.6 Two-Phase Method

### **Phase I**
Minimize:


$$
Z = \sum a_i
$$


to eliminate artificial variables and find a BFS.

### **Phase II**
Use the BFS from Phase I to optimize the original objective.

### **Theorem — Two-Phase Correctness**
If Phase I yields $Z=0$, a feasible solution exists; otherwise, the LP is infeasible.

---

# 3.7 Revised Simplex Method (Matrix Form)

### **Definition — Revised Simplex**
Uses matrix operations instead of full tableau.

### **Key Components**
- Basis matrix $B$  
- Inverse basis matrix $B^{-1}$  
- Reduced costs:


$$
\bar{c}_j = c_j - c_B^T B^{-1}A_j
$$



### **Theorem — Efficiency**
Revised Simplex is computationally more efficient for large LPs because it updates only necessary matrix components.

---

# 3.8 Solving LPs Using Software (TORA, LINDO, QSB)

### **Principle — Software-Assisted Simplex**
Software packages:
- Automate pivoting  
- Detect degeneracy, unboundedness, infeasibility  
- Provide sensitivity analysis  
- Implement Revised Simplex internally

### **Theorem — Deterministic Output**
Given identical LP input, all Simplex solvers produce identical optimal solutions up to machine precision.

---

# End of Theorem Compendium
