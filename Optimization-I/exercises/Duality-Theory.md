
---
title: "Optimization – Unit IV – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Optimization – Unit IV  
## Exercise Notebook – Extraordinary Level  
### Duality Theory

---

# 4.1 Definition of Duality and Dual Formulation

### **Exercise 4.1.1 — Constructing the Dual**
Formulate the dual of each primal LP:

1.  
   Maximize  
   

$$
   Z = 3x_1 + 5x_2
   $$


   Subject to:  
   

$$
   2x_1 + x_2 \le 8
   $$


   

$$
   x_1 + 3x_2 \le 15
   $$


   

$$
   x_1, x_2 \ge 0
   $$



2.  
   Minimize  
   

$$
   Z = 4x_1 + 6x_2
   $$


   Subject to:  
   

$$
   x_1 + 2x_2 \ge 10
   $$


   

$$
   3x_1 + x_2 \ge 12
   $$


   

$$
   x_1, x_2 \ge 0
   $$



---

### **Exercise 4.1.2 — Dual of Mixed Constraints**
Formulate the dual of:

Maximize  


$$
Z = 2x_1 + 4x_2 + 3x_3
$$


Subject to:  


$$
x_1 + x_2 + x_3 = 6
$$




$$
2x_1 - x_2 + x_3 \le 8
$$




$$
x_1, x_2, x_3 \ge 0
$$



---

### **Exercise 4.1.3 — Dual of Free Variables**
Convert the primal with a free variable into standard form and then formulate its dual:

Maximize  


$$
Z = 5x_1 + 2x_2
$$


Subject to:  


$$
x_1 - x_2 \le 4
$$




$$
x_1 \text{ is free},\quad x_2 \ge 0
$$



---

# 4.2 Fundamental Duality Theorem

### **Exercise 4.2.1 — Weak Duality Verification**
Given primal feasible $x = (2,3)$ and dual feasible $y = (1,2)$, verify weak duality for:



$$
Z = 3x_1 + 2x_2,\quad W = 8y_1 + 5y_2
$$



---

### **Exercise 4.2.2 — Strong Duality Example**
Solve the primal and dual pair:

Primal:  


$$
\text{Max } Z = 4x_1 + 3x_2
$$




$$
x_1 + x_2 \le 6
$$




$$
2x_1 + x_2 \le 8
$$




$$
x_1,x_2\ge 0
$$



Dual: formulate and solve.  
Verify that $Z^* = W^*$.

---

### **Exercise 4.2.3 — Duality Gap**
Give an example of:
1. A feasible primal and dual pair with zero duality gap  
2. A primal infeasible case  
3. A dual infeasible case  
Explain the duality gap in each scenario.

---

# 4.3 Complementary Slackness

### **Exercise 4.3.1 — Complementary Slackness Check**
Given primal optimal $x^* = (4,0)$ and dual optimal $y^* = (2,1)$, check complementary slackness for:

Primal constraints:  


$$
x_1 + x_2 \le 4
$$




$$
2x_1 + x_2 \le 8
$$



Dual constraints:  


$$
y_1 + 2y_2 \ge 3
$$




$$
y_1 + y_2 \ge 1
$$



---

### **Exercise 4.3.2 — Using Complementary Slackness to Solve**
Solve the primal:

Maximize  


$$
Z = 6x_1 + 4x_2
$$


Subject to:  


$$
x_1 + 2x_2 \le 8
$$




$$
3x_1 + x_2 \le 9
$$




$$
x_1,x_2\ge 0
$$



Using only complementary slackness (no simplex).

---

### **Exercise 4.3.3 — Identifying Binding Constraints**
Given primal optimal solution $x^* = (3,2)$, determine which constraints are binding using complementary slackness.

---

# 4.4 Economic Interpretation of the Dual

### **Exercise 4.4.1 — Shadow Prices**
Interpret the dual variables for the primal:

Maximize  


$$
Z = 5x_1 + 4x_2
$$


Subject to:  


$$
2x_1 + x_2 \le 10
$$




$$
x_1 + 3x_2 \le 12
$$



Explain the economic meaning of each dual variable.

---

### **Exercise 4.4.2 — Value of Resources**
If the dual optimal solution is $y^* = (1.5, 0)$, compute the value of increasing the first resource by:
1. 1 unit  
2. 3 units  

Explain why the second resource has zero value.

---

### **Exercise 4.4.3 — Activity Valuation**
Given dual solution $y^* = (2,1)$, compute the reduced cost of a new activity with column:



$$
A_{new} = (3,4)^T,\quad c_{new} = 10
$$



Determine whether the activity should enter the basis.

---

# 4.5 Dual Simplex Algorithm

### **Exercise 4.5.1 — Dual Simplex Pivot**
Given tableau:

| BV | x1 | x2 | s1 | RHS |
|----|----|----|----|-----|
| x2 | 1  | 1  | 0  | -2  |
| s1 | 2  | -1 | 1  | 3   |
| Z  | 0  | -3 | 0  | 0   |

1. Identify leaving variable  
2. Identify entering variable  
3. Perform pivot

---

### **Exercise 4.5.2 — Dual Feasibility**
Explain why dual simplex requires:
- RHS < 0 for leaving variable  
- Negative coefficient in leaving row for entering variable

---

### **Exercise 4.5.3 — Dual Simplex vs Simplex**
Give two advantages of dual simplex over primal simplex.

---

# 4.6 Sensitivity Analysis

## 4.6.1 Change in RHS Vector $b$

### **Exercise 4.6.1 — RHS Sensitivity**
Given dual optimal $y^* = (2,1)$, compute the change in optimal value if:



$$
b = (10,12) \rightarrow b' = (12,15)
$$



---

## 4.6.2 Change in Cost Vector $c$

### **Exercise 4.6.2 — Cost Sensitivity**
Given reduced costs:



$$
\bar{c}_1 = 0,\quad \bar{c}_2 = -3
$$



Determine allowable increase/decrease for $c_1$ and $c_2$.

---

## 4.6.3 Change in Matrix $A$

### **Exercise 4.6.3 — Coefficient Sensitivity**
Given dual optimal $y^* = (1,2)$, determine whether the coefficient change:



$$
A_{1,1}: 2 \rightarrow 3
$$



keeps the current basis optimal.

---

## 4.6.4 Introduction of a New Activity

### **Exercise 4.6.4 — New Variable Test**
Given dual optimal $y^* = (3,1)$, test whether a new variable with:



$$
A_{new} = (4,2)^T,\quad c_{new} = 14
$$



should enter the basis.

---

## 4.6.5 Introduction of a New Constraint

### **Exercise 4.6.5 — New Constraint**
Explain how adding a new constraint:



$$
x_1 + x_2 \le 20
$$



affects:
1. Feasibility  
2. Dual variables  
3. Need for dual simplex

---

# 4.7 Sensitivity Analysis Using Software

### **Exercise 4.7.1 — Software Interpretation**
Explain how to interpret:
- Shadow prices  
- Reduced costs  
- Allowable increases/decreases  
in LINDO or TORA output.

---

### **Exercise 4.7.2 — Parametric Analysis**
Describe how to perform parametric analysis on the RHS vector using any OR software.

---

# End of Exercise Notebook
