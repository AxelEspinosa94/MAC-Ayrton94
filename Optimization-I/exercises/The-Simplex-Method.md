
---
title: "Optimization – Unit III – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Optimization – Unit III  
## Exercise Notebook – Extraordinary Level  
### The Simplex Method

---

# 3.1 Slack and Surplus Variables

### **Exercise 3.1.1 — Slack Variables**
Convert the following constraints into equalities using slack variables:

1. $2x_1 + 3x_2 \le 12$  
2. $x_1 + x_2 \le 7$  
3. $5x_1 - x_2 \le 20$

---

### **Exercise 3.1.2 — Surplus Variables**
Convert the following constraints into equalities using surplus variables:

1. $3x_1 + 2x_2 \ge 18$  
2. $x_1 - 4x_2 \ge 10$

---

### **Exercise 3.1.3 — Slack vs Surplus**
Explain the difference between slack and surplus variables.  
Give one example of each and describe how they affect the feasible region.

---

# 3.2 Reduction to Standard Form

### **Exercise 3.2.1 — Standard Form Conversion**
Convert the following LP to standard form:

Maximize  


$$
Z = 4x_1 + 5x_2
$$


Subject to:  


$$
2x_1 - x_2 \ge 6
$$




$$
x_1 + 3x_2 \le 12
$$




$$
x_1 \text{ free},\quad x_2 \ge 0
$$



---

### **Exercise 3.2.2 — Free Variables**
Convert the free variable $x_1$ into non-negative variables.  
Rewrite the LP using $x_1 = x_1^+ - x_1^-$.

---

### **Exercise 3.2.3 — Matrix Standardization**
Write the LP in matrix form $Ax = b$ after adding slack/surplus/artificial variables.

---

# 3.3 Basis Matrix, Basic and Non-Basic Variables

### **Exercise 3.3.1 — Identify Basis**
Given the constraint matrix:


$$
A = 
\begin{bmatrix}
1 & 2 & 1 & 0 \\
3 & 1 & 0 & 1
\end{bmatrix}
$$


Identify a valid basis and list the basic variables.

---

### **Exercise 3.3.2 — Compute Basic Solution**
Let the basis be columns 1 and 4.  
Compute:


$$
x_B = B^{-1}b
$$


for $b = (8, 15)^T$.

---

### **Exercise 3.3.3 — Feasibility Check**
Determine whether the basic solution in Exercise 3.3.2 is feasible.

---

# 3.4 The Simplex Method

## 3.4.1 Initial BFS

### **Exercise 3.4.1 — Initial BFS**
For the LP:

Maximize  


$$
Z = 3x_1 + 2x_2
$$


Subject to:  


$$
x_1 + x_2 \le 8
$$




$$
2x_1 + x_2 \le 10
$$




$$
x_1, x_2 \ge 0
$$



Construct the initial BFS using slack variables.

---

## 3.4.2 Improving a BFS (Pivoting)

### **Exercise 3.4.2 — Entering Variable**
Given the tableau:

| BV | x1 | x2 | s1 | s2 | RHS |
|----|----|----|----|----|-----|
| s1 | 1  | 1  | 1  | 0  | 8   |
| s2 | 2  | 1  | 0  | 1  | 10  |
| Z  | -3 | -2 | 0  | 0  | 0   |

1. Identify the entering variable.  
2. Perform the minimum ratio test.  
3. Identify the leaving variable.

---

### **Exercise 3.4.3 — Pivot Operation**
Perform the pivot and write the new tableau.

---

## 3.4.3 Unboundedness, Degeneracy, Cycling

### **Exercise 3.4.4 — Unboundedness**
Construct a tableau where the entering column has no positive coefficients.  
Explain why the LP is unbounded.

---

### **Exercise 3.4.5 — Degeneracy**
Give an example of a degenerate BFS.  
Explain how degeneracy can lead to cycling.

---

### **Exercise 3.4.6 — Bland’s Rule**
Explain Bland’s anti-cycling rule and give an example where it prevents cycling.

---

## 3.4.4 Optimality Conditions

### **Exercise 3.4.7 — Optimality Check**
Given the tableau:

| BV | x1 | x2 | s1 | RHS |
|----|----|----|----|-----|
| x1 | 1  | 0  | 2  | 4   |
| x2 | 0  | 1  | -1 | 3   |
| Z  | 0  | 0  | 1  | 18  |

Determine whether the solution is optimal.

---

### **Exercise 3.4.8 — Multiple Optima**
Construct a tableau where a non-basic variable has reduced cost zero.  
Explain why this implies multiple optimal solutions.

---

# 3.5 Big-M Method (Charnes)

### **Exercise 3.5.1 — Big-M Formulation**
Formulate the LP using Big-M:

Minimize  


$$
Z = x_1 + x_2
$$


Subject to:  


$$
x_1 + x_2 = 5
$$




$$
x_1, x_2 \ge 0
$$



Add artificial variables and write the augmented objective.

---

### **Exercise 3.5.2 — Big-M Tableau**
Construct the initial Big-M tableau for the LP above.

---

# 3.6 Two-Phase Method

### **Exercise 3.6.1 — Phase I Objective**
For the LP:



$$
x_1 - x_2 = 4
$$




$$
x_1 + x_2 \ge 6
$$



1. Add artificial variables.  
2. Write the Phase I objective.  
3. Construct the Phase I tableau.

---

### **Exercise 3.6.2 — Phase II Transition**
Explain how the Phase I BFS is used to start Phase II.

---

# 3.7 Revised Simplex Method

### **Exercise 3.7.1 — Reduced Costs**
Given:



$$
c = (3, 2, 0, 0)^T,\quad
A = 
\begin{bmatrix}
1 & 1 & 1 & 0 \\
2 & 1 & 0 & 1
\end{bmatrix}
$$


Basis $B = [A_3, A_4]$.

Compute the reduced cost of $x_1$:


$$
\bar{c}_1 = c_1 - c_B^T B^{-1} A_1
$$



---

### **Exercise 3.7.2 — Basis Update**
Explain how the inverse basis matrix $B^{-1}$ is updated after a pivot.

---

# 3.8 Solving LPs Using Software

### **Exercise 3.8.1 — TORA / LINDO / QSB**
Describe the steps to solve a Simplex problem using any OR package:
1. Input model  
2. Select Simplex method  
3. Interpret tableau output  
4. Identify optimal solution  
5. Perform sensitivity analysis

---

### **Exercise 3.8.2 — Software vs Manual**
Explain two advantages and two disadvantages of solving LPs with software instead of manually.

---

# End of Exercise Notebook
