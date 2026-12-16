
---

# **Exercise Set — Linear Graphs, Total Graphs, and Graph Factorization**  
### *Graph Theory — Unit 5 (Undergraduate Level)*

---

## **Section 5.1 — Line Graphs**

### **1. Basic Construction**
Given the graph \(G\):

```mermaid
graph LR
    A --- B
    B --- C
    C --- D
    A --- C
```

1. Construct the **line graph** \(L(G)\).  
2. List its vertex set and edge set explicitly.  
3. Determine whether \(L(G)\) is connected.

---

### **2. Degree Formula**
Let \(G\) be the graph below:

```mermaid
graph LR
    A --- B
    B --- D
    A --- C
    C --- D
    B --- C
```

Compute the degree of each vertex in \(L(G)\) using the formula:

\[
\deg_{L(G)}(uv) = (\deg_G(u)-1) + (\deg_G(v)-1).
\]

Verify your results by constructing \(L(G)\) directly.

---

### **3. Characterization Problem**
Determine whether each of the following graphs **can** be a line graph.  
Justify your answer using known characterizations (e.g., claw‑free property).

a) A star \(K_{1,4}\)  
b) A cycle \(C_6\)  
c) A complete graph \(K_5\)

---

### **4. Inverse Line Graph**
Given the graph \(H\):

```mermaid
graph LR
    x --- y
    y --- z
    z --- x
    x --- w
    y --- w
```

Determine whether there exists a graph \(G\) such that \(L(G) \cong H\).  
If it exists, construct \(G\).  
If not, explain why.

---

## **Section 5.2 — Total Graphs**

### **5. Constructing a Total Graph**
Given the graph:

```mermaid
graph LR
    A --- B
    B --- C
    C --- A
```

1. Construct the **total graph** \(T(G)\).  
2. Count the number of vertices and edges in \(T(G)\).  
3. Determine the degree of each vertex in \(T(G)\).

---

### **6. Degree Verification**
Let \(G\) be any graph.  
Verify the formulas:

- For a vertex \(v\):  
  \[
  \deg_{T(G)}(v) = 2\deg_G(v)
  \]

- For an edge \(e = uv\):  
  \[
  \deg_{T(G)}(e) = (\deg_G(u)-1) + (\deg_G(v)-1) + 2
  \]

Use the graph:

```mermaid
graph LR
    A --- B
    B --- D
    A --- C
```

---

### **7. Subgraph Identification**
Show that both \(G\) and \(L(G)\) appear as induced subgraphs of \(T(G)\).  
Illustrate this explicitly for the graph in Exercise 6.

---

## **Section 5.3 — Graph Factorization**

### **8. Factor Identification**
For the graph:

```mermaid
graph LR
    A --- B
    B --- C
    C --- D
    D --- A
    A --- C
    B --- D
```

1. Identify a **1‑factor**.  
2. Identify a **2‑factor**.  
3. Determine whether the graph is **1‑factorable**.

---

### **9. n‑Factor Problem**
Let \(G\) be a 4‑regular graph on 8 vertices.

1. Prove that \(G\) has a **2‑factor**.  
2. Decompose \(G\) into **two disjoint 2‑factors**.  
3. Explain why this is always possible for any even‑regular graph.

---

### **10. Factorization of \(K_{2n}\)**
For \(K_8\):

1. Construct a **1‑factorization** using the round‑robin method.  
2. Show that the number of 1‑factors is \(7\).  
3. Verify that the union of all 1‑factors equals the entire edge set.

---

### **11. 2‑Factorization Challenge**
Show that the complete graph \(K_6\) can be decomposed into **three 2‑factors**.  
Provide the explicit cycle decompositions.

---

## **Section 5.4 — Applications**

### **12. Tournament Scheduling**
Explain how a **1‑factorization** of \(K_{2n}\) can be used to schedule a round‑robin tournament with \(2n\) teams.  
Construct the schedule for \(n = 4\).

---

### **13. Communication Networks**
Explain how **line graphs** model interference in communication networks.  
Given a network graph \(G\), describe what adjacency in \(L(G)\) represents.

---

### **14. Chemical Graph Theory**
In molecular chemistry, line graphs represent bonds.  
Given the molecular graph of benzene (a 6‑cycle), draw its line graph and interpret the meaning of adjacency.

---

### **15. Routing and Cycles**
Explain how **2‑factors** can be used to design cyclic routing patterns in distributed systems.  
Give an example using a 2‑factor of \(K_6\).

---
