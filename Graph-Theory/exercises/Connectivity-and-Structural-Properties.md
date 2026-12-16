
---

# Graph Theory – Connectivity and Applications  

---

## 1. Connectivity and Components

1. Let $G$ be a graph with 12 vertices and 8 edges.  
   a) Prove that $G$ must be disconnected.  
   
   A connected graph with $n$ vertices has at least $n-1$ edges. This means 11 edges, which is greater than 8 edges. Therefore is disconnected 

   b) Determine the maximum possible number of connected components.

    For a component with $n_i$ vertices, it needs at least $n_i - 1$ edges.  
    Let there be $k$ components, then:

    $$
    \begin{align*}
    \sum (n_i - 1) \le 8,\quad \sum n_i = 12    \\
    \Rightarrow 12 - k \le 8 \Rightarrow k \ge 4.
    \end{align*}
    $$
    
    Max components when edges are used minimally: $k = 4$.

2. Consider the graph  
   
   $$
   V = \{a,b,c,d,e,f\},\quad  
   E = \{ab, bc, cd, de, ea, bf\}.
   $$

   a) Identify all connected components.  
   $\{a, b, c, d, e\}$ connect as a cycle. $f$ and $b$ are connected
   b) Determine whether the graph is 1‑connected, 2‑connected, or neither.  
   
   c) Justify your answer.

3. Construct a connected graph with 10 vertices that becomes disconnected after removing exactly one vertex but remains connected after removing any single edge.

---

## 2. Cut Edges, Articulation Points, and Blocks

4. For the graph  
   \[
   E = \{ab, bc, cd, da, ae, ef, fg, ge\},
   \]
   a) Identify all articulation points.  
   b) Identify all cut edges.  
   c) Decompose the graph into its blocks.

5. Prove that every tree with at least two vertices has at least two articulation points.

6. Construct a graph with exactly:  
   - 2 articulation points,  
   - 3 blocks,  
   - no cut edges inside any block.

---

## 3. Vertex and Edge Connectivity

7. Let \(G\) be a simple graph with minimum degree \(\delta(G) = 4\).  
   a) Prove that the edge connectivity \(\lambda(G)\) satisfies \(\lambda(G) \ge 4\).  
   b) Give an example where \(\kappa(G) < \lambda(G)\).

8. Determine the vertex connectivity \(\kappa(G)\) and edge connectivity \(\lambda(G)\) of the complete bipartite graph \(K_{m,n}\).

9. Construct a 3‑connected graph with 8 vertices and prove that it is indeed 3‑connected.

---

## 4. Hall’s Marriage Theorem

10. Let  
    \[
    X = \{x_1, x_2, x_3, x_4\},\quad  
    Y = \{y_1, y_2, y_3, y_4\},
    \]
    with edges  
    \[
    E = \{x_1y_1, x_1y_2, x_2y_2, x_2y_3, x_3y_3, x_3y_4, x_4y_1\}.
    \]
    a) Determine whether a perfect matching exists.  
    b) Justify using Hall’s condition.

11. Construct a bipartite graph that violates Hall’s condition for exactly one subset \(S \subseteq X\).  
    Identify that subset and explain why no perfect matching exists.

12. Prove that every \(k\)-regular bipartite graph has a perfect matching.

---

## 5. Trees: Binary and Strictly Binary

13. Prove that a strictly binary tree with \(n\) internal nodes has exactly \(n+1\) leaves.

14. Construct a binary tree with 15 nodes and give its:  
    - preorder traversal,  
    - inorder traversal,  
    - postorder traversal.

15. Let \(T\) be a binary tree of height \(h\).  
    Prove that the number of leaves satisfies  
    \[
    L \le 2^h.
    \]

---

## 6. Kruskal’s Algorithm and Menger’s Theorem

16. Apply Kruskal’s algorithm to the weighted graph:

    \[
    V = \{1,2,3,4,5\},\quad  
    E = \{(1,2,3), (1,3,4), (2,3,1), (2,4,2), (3,5,5), (4,5,3)\},
    \]
    where each triple \((u,v,w)\) represents an edge of weight \(w\).  
    a) List the edges selected by Kruskal’s algorithm.  
    b) Draw the resulting minimum spanning tree.

17. Prove the **Cut Property** used in Kruskal’s algorithm:  
    > The lightest edge crossing any cut belongs to every minimum spanning tree.

18. State Menger’s theorem and explain how it relates to vertex connectivity.  
    Provide an example graph where the theorem applies.

---

## 7. Graph Ordering

19. Determine whether the following directed graph admits a topological ordering:

    \[
    A = \{(a,b), (a,c), (b,d), (c,d), (d,a)\}.
    \]

    If yes, provide one.  
    If not, explain why.

20. Construct a directed acyclic graph (DAG) with 7 vertices that has exactly 3 valid topological orderings.

---

## 8. Network Concepts: Communication and Dominance

21. For the directed graph  
    \[
    A = \{(a,b), (b,c), (c,a), (c,d), (d,e)\},
    \]
    a) Identify all strongly connected components.  
    b) Draw the condensation graph.

22. In a directed graph with start vertex \(s\), a vertex \(u\) **dominates** \(v\) if every path from \(s\) to \(v\) passes through \(u\).  
    For the graph above, determine all dominators of vertex \(e\).

23. Construct a directed graph where:  
    - communication is not symmetric,  
    - dominance is non‑trivial (at least one vertex dominates two others),  
    - the condensation graph is a DAG with at least 4 nodes.

---

