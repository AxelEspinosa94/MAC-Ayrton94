
---

# **Exercise Set — Special Graph Types (Undergraduate / Extraordinary Exam Level)**

## **Section 1 — Eulerian and Unicursal Graphs**

### **1.1 Characterization Problems**
1. For each of the following graphs, determine whether it is **Eulerian**, **unicursal**, or **neither**. Justify using vertex degrees.  
   a) A connected graph with degree sequence: \( (4,4,2,2,2,2) \)  
   b) A connected graph with degree sequence: \( (3,3,3,3,3,3) \)  
   c) A graph with vertices \( \{a,b,c,d\} \) and edges \( \{ab,bc,cd,da,ac\} \)

2. Prove or disprove:  
   **“If a connected graph has exactly two vertices of odd degree, then it must contain an Eulerian trail.”**

3. Construct a connected graph on **8 vertices** that is **not Eulerian** but **becomes Eulerian** after adding exactly **one edge**. Explain why.

---

## **Section 2 — Arbitrarily Traceable Graphs**

### **2.1 Conceptual and Construction Problems**
4. Prove that every complete graph \(K_n\) with \(n \ge 2\) is **arbitrarily traceable**.

5. Give an example of a graph that is **Hamiltonian** but **not arbitrarily traceable**. Explain why it fails the definition.

6. Let \(G\) be a connected graph where every vertex has degree at least \(n-2\).  
   Determine whether \(G\) must be arbitrarily traceable. Justify your answer.

---

## **Section 3 — Hamiltonian Graphs**

### **3.1 Hamiltonian Path and Circuit Identification**
7. For the following graph, determine whether it contains:  
   - a Hamiltonian path  
   - a Hamiltonian circuit  
   Provide explicit sequences if they exist.

```mermaid
graph LR
    A --- B
    B --- C
    C --- D
    D --- E
    E --- F
    A --- F
    B --- E
    C --- F
```

8. Consider a graph \(G\) with degree sequence  
   \((5,5,4,4,4,3,3,2)\).  
   Use **Dirac’s** and **Ore’s** theorems to determine whether these conditions guarantee that \(G\) is Hamiltonian.  
   If not guaranteed, construct a counterexample or explain why one must exist.

---

## **Section 4 — Counting Hamiltonian Circuits**

### **4.1 Complete Graphs**
9. Compute the number of Hamiltonian circuits in:  
   a) \(K_6\)  
   b) \(K_7\)  
   Explain the combinatorial reasoning behind the formula  
   \(\frac{(n-1)!}{2}\).

### **4.2 Non‑Complete Hamiltonian Graphs**
10. The following graph is Hamiltonian:

```mermaid
graph LR
    A --- B
    B --- C
    C --- D
    D --- E
    E --- A
    A --- C
    B --- D
```

List **all** Hamiltonian circuits in this graph.  
Explain why the number differs from the complete graph \(K_5\).

11. Construct a Hamiltonian graph on **7 vertices** that has **exactly 2** Hamiltonian circuits.  
   Prove that no additional Hamiltonian circuits exist.

---

## **Section 5 — Applications**

### **5.1 Real‑World Modeling**
12. A garbage collection route must traverse **every street exactly once**, but the truck may start and end at different locations.  
   - Model this as a graph problem.  
   - State the necessary and sufficient conditions for such a route to exist.  
   - Provide an example of a small city map (graph) where this is possible.

13. In genome assembly, Eulerian paths are used instead of Hamiltonian paths.  
   Explain **why Eulerian paths are computationally preferable** in this context.

### **5.2 TSP and Hamiltonicity**
14. Consider the Traveling Salesman Problem (TSP).  
   - Explain why TSP is fundamentally a **Hamiltonian circuit** problem.  
   - Give an example of a weighted graph where the **shortest Hamiltonian circuit** is **not** the one suggested by greedy heuristics.

---

## **Section 6 — Mixed Challenge Problems**

15. Construct a graph on **10 vertices** that is:  
   - Hamiltonian  
   - Not Eulerian  
   - Not arbitrarily traceable  
   Provide justification for each property.

16. Let \(G\) be a bipartite graph with partitions of sizes \(4\) and \(5\).  
   Determine whether \(G\) can be Hamiltonian.  
   Provide necessary and sufficient conditions.

17. Show that for \(n \ge 3\), the complete bipartite graph \(K_{n,n}\) has exactly  
\[
\frac{(n-1)!^2}{2}
\]  
Hamiltonian cycles.  
Give a combinatorial argument.

---
