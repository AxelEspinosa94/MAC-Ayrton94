---
title: "Optimization – Unit V – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Optimization – Unit V  
## Exercise Notebook – Extraordinary Level  
### Goal Programming

---

# 5.1 Characteristics of Goal Programming Problems

### **Exercise 5.1.1 — Identify GP Characteristics**
For each scenario, explain why Goal Programming (GP) is appropriate:

1. A company wants to maximize profit, minimize overtime, and meet minimum production quotas.  
2. A hospital wants to minimize patient waiting time while maximizing staff satisfaction.  
3. A university wants to increase enrollment, reduce costs, and improve graduation rates.

---

### **Exercise 5.1.2 — LP vs GP**
Explain the difference between Linear Programming and Goal Programming using:

1. A single-objective production model  
2. A multi-objective production model  
3. A conflicting-objective model (profit vs quality)

---

# 5.2 Basic Concepts

### **Exercise 5.2.1 — Deviation Variables**
For each goal equation, identify $d^-$ and $d^+$:

1. $x_1 + x_2 = 100$  
2. $3x_1 + x_2 = 40$  
3. $2x_1 - x_2 = 10$

Rewrite each using deviation variables.

---

### **Exercise 5.2.2 — Priority Levels**
Explain the difference between:

1. Weighted goals  
2. Preemptive (lexicographic) priorities  

Give one example of each.

---

### **Exercise 5.2.3 — Goal Structure**
Given goals:

- Meet demand: $x_1 + x_2 = 50$  
- Limit overtime: $x_1 \le 30$  
- Achieve minimum quality: $2x_1 + 3x_2 \ge 120$

Rewrite all goals in GP form with deviation variables.

---

# 5.3 Formulation of Goal Programming Models

### **Exercise 5.3.1 — GP Formulation**
Formulate a GP model for:

A company produces products $x_1$ and $x_2$. Goals:

1. Reach profit target: $6x_1 + 4x_2 = 200$  
2. Limit labor hours: $3x_1 + 2x_2 \le 120$  
3. Meet minimum production: $x_1 + x_2 \ge 40$

Use deviation variables and write the full GP model.

---

### **Exercise 5.3.2 — Weighted GP**
Assign weights:

- Profit deviation weight: 5  
- Labor deviation weight: 2  
- Production deviation weight: 3  

Write the weighted objective function.

---

### **Exercise 5.3.3 — Preemptive GP**
Assign priorities:

- $P_1$: Meet production  
- $P_2$: Meet profit  
- $P_3$: Limit labor  

Write the lexicographic objective.

---

# 5.4 Single-Goal Models

### **Exercise 5.4.1 — Single Goal**
Solve the GP model:

Goal:  


$$
x_1 + 2x_2 = 30
$$



Constraints:  


$$
x_1 + x_2 \le 40
$$




$$
x_1, x_2 \ge 0
$$



Formulate and solve graphically.

---

### **Exercise 5.4.2 — Deviation Minimization**
Minimize $d^- + d^+$ for:



$$
4x_1 + x_2 = 50
$$



Subject to:  


$$
x_1 + x_2 \le 40
$$



---

# 5.5 Multi-Goal Models

### **Exercise 5.5.1 — Multi-Goal Formulation**
Formulate a GP model with goals:

1. Meet sales target: $3x_1 + 2x_2 = 100$  
2. Limit cost: $5x_1 + 4x_2 \le 200$  
3. Achieve minimum quality: $x_1 + 3x_2 \ge 60$

Include deviation variables.

---

### **Exercise 5.5.2 — Priority Assignment**
Assign priorities:

- $P_1$: Quality  
- $P_2$: Sales  
- $P_3$: Cost  

Write the lexicographic objective.

---

### **Exercise 5.5.3 — Weighted Multi-Goal**
Assign weights:

- Sales: 4  
- Cost: 2  
- Quality: 3  

Write the weighted objective.

---

# 5.6 Solution Methods

## 5.6.1 Graphical Solution

### **Exercise 5.6.1 — Graphical GP**
Solve graphically:

Goals:  


$$
x_1 + x_2 = 40
$$




$$
2x_1 + x_2 = 60
$$



Constraints:  


$$
x_1, x_2 \ge 0
$$



Plot goals and minimize deviations.

---

## 5.6.2 Weighting Algorithm

### **Exercise 5.6.2 — Weighted Solution**
Solve:

Goals:  


$$
3x_1 + x_2 = 30
$$




$$
x_1 + 2x_2 = 20
$$



Weights:  
- First goal: 5  
- Second goal: 3  

Minimize weighted deviations.

---

## 5.6.3 Preference Algorithm

### **Exercise 5.6.3 — Preemptive Solution**
Solve:

Goals:  


$$
x_1 + x_2 = 50
$$




$$
2x_1 + x_2 = 60
$$



Priorities:  
- $P_1$: First goal  
- $P_2$: Second goal  

Solve lexicographically.

---

# 5.7 Solving GP Using Software

### **Exercise 5.7.1 — Software Setup**
Explain how to set up a GP model in:

- TORA  
- LINDO  
- QSB  

Describe how deviation variables are entered.

---

### **Exercise 5.7.2 — Software Interpretation**
Given software output:

- Deviations for each goal  
- Final decision variables  
- Priority satisfaction  

Explain how to interpret the results.

---

# End of Exercise Notebook
