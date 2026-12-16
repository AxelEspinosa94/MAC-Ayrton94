
# 📘 Optimization – Unit V  
## Theorem Compendium  
### Goal Programming

---

# 5.1 Characteristics of Linear Problems Solved with Goal Programming

### **Definition — Goal Programming (GP)**
Goal Programming is an extension of Linear Programming designed to handle **multiple, conflicting objectives** by minimizing deviations from desired target levels.

### **Characteristics**
1. Multiple objectives expressed as **goals**.  
2. Goals may conflict → cannot all be satisfied simultaneously.  
3. Deviations from goals are measured using **underachievement** and **overachievement** variables.  
4. Priorities or weights determine the importance of each goal.  
5. Solution minimizes deviations according to priority structure.

### **Theorem — GP vs LP**
LP optimizes a single objective.  
GP optimizes **goal satisfaction**, not the original objective function.

---

# 5.2 Basic Concepts

### **Definition — Goal**
A desired target value for a linear function:


$$
f(x) = b
$$



### **Deviation Variables**
- **Negative deviation** $d_i^-$: underachievement  
- **Positive deviation** $d_i^+$: overachievement  

Goal equation:


$$
f_i(x) + d_i^- - d_i^+ = b_i
$$



### **Definition — Priority Levels**
Lexicographic ordering:


$$
P_1 \gg P_2 \gg P_3 \gg \cdots
$$


Higher priority goals must be satisfied before lower ones.

### **Definition — Weighted Goals**
Weights $w_i$ represent relative importance within the same priority level.

---

# 5.3 Formulation of Goal Programming Models

### **General GP Model**
Minimize:


$$
Z = \sum_{k=1}^K P_k \left( \sum_{i \in G_k} w_i (d_i^- + d_i^+) \right)
$$



Subject to:


$$
f_i(x) + d_i^- - d_i^+ = b_i,\quad \forall i
$$




$$
x \ge 0,\ d_i^-, d_i^+ \ge 0
$$



### **Theorem — Feasibility**
GP is always feasible because deviation variables allow any goal to be satisfied.

---

# 5.4 Single-Goal Models

### **Definition — Single-Goal GP**
Only one goal is considered:


$$
f(x) + d^- - d^+ = b
$$



### **Theorem — Equivalence to LP**
If only one goal exists and deviations are penalized equally:


$$
\text{Min } d^- + d^+
$$


GP reduces to an LP minimizing deviation from a target.

---

# 5.5 Multi-Goal Models

### **Definition — Multi-Goal GP**
Multiple goals with priorities:


$$
P_1: f_1(x) + d_1^- - d_1^+ = b_1
$$




$$
P_2: f_2(x) + d_2^- - d_2^+ = b_2
$$


etc.

### **Theorem — Lexicographic Optimization**
Goals at priority $P_k$ are optimized **only after** all goals at $P_1,\dots,P_{k-1}$ are optimized.

### **Corollary — No Trade-Off Across Priorities**
A lower-priority goal cannot be improved at the expense of a higher-priority goal.

---

# 5.6 Solution Methods

## 5.6.1 Graphical Solution

### **Principle — Graphical GP**
For two decision variables:
1. Plot feasible region.  
2. Plot each goal equation.  
3. Identify deviation variables geometrically.  
4. Minimize deviations according to priorities.

### **Theorem — Graphical Optimality**
Optimal solution lies at intersection of feasible region and goal hyperplanes minimizing deviations.

---

## 5.6.2 Weighting Algorithm

### **Definition — Weighted Goal Programming**
Minimize weighted sum of deviations:


$$
Z = \sum w_i(d_i^- + d_i^+)
$$



### **Theorem — Weighted Optimality**
If all goals share the same priority level, weighting produces a single-objective LP.

### **Corollary — Trade-Offs Allowed**
Weights allow trade-offs among goals within the same priority level.

---

## 5.6.3 Preemptive (Lexicographic) Algorithm

### **Definition — Preemptive GP**
Goals are ranked by priority:


$$
P_1 \gg P_2 \gg P_3
$$



### **Algorithm**
1. Optimize $P_1$.  
2. Fix optimal deviation of $P_1$.  
3. Optimize $P_2$.  
4. Continue until all priorities are optimized.

### **Theorem — Preemptive Optimality**
Higher-priority goals dominate completely; lower-priority goals cannot affect them.

---

# 5.7 Solving GP Using Software (TORA, LINDO, QSB)

### **Principle — Software-Assisted GP**
Software packages:
- Handle deviation variables automatically  
- Support weighted and preemptive GP  
- Provide graphical and numerical solutions  
- Allow sensitivity analysis on goals and weights

### **Theorem — Deterministic Output**
Given identical GP input, all solvers produce identical optimal deviation values up to machine precision.

---

# End of Theorem Compendium
