
---

# **Graph Theory – Advanced Problem Set III (Olympiad & Research Level)**

## 1. Extremal Graph Theory

1. Let \( G \) be a simple graph with 20 vertices and no cycles of length 3.  
   Prove that  
   \[
   |E(G)| \le 50.
   \]

2. For a graph \( G \) with \( n \) vertices and minimum degree \( \delta(G) \ge \frac{n}{2} \), prove or disprove that \( G \) must contain a Hamiltonian cycle **without using Dirac’s theorem**.

3. Construct a graph with 12 vertices that has:  
   - no cycles of length 3,  
   - no cycles of length 4,  
   - but at least 20 edges.

4. Let \( G \) be a graph with average degree greater than 4.  
   Prove that \( G \) must contain a cycle of length at most 5.

---

## 2. Trees and Structural Properties

5. Prove that in any tree, the number of vertices of degree 1 is at least  
   \[
   2 + \sum_{v : \deg(v) \ge 3} (\deg(v) - 2).
   \]

6. Construct two non-isomorphic trees with 12 vertices that have:  
   - the same degree sequence,  
   - the same number of leaves,  
   - the same diameter.

7. Let \( T \) be a tree with diameter \( d \).  
   Prove that \( T \) has at most 2 vertices whose eccentricity equals \( d \).

8. Prove that every tree with maximum degree \( \Delta \) has at least  
   \[
   \frac{n}{\Delta}
   \]
   leaves.

---

## 3. Graph Isomorphism (Deep)

9. Construct two non-isomorphic graphs with:  
   - the same degree sequence,  
   - the same number of cycles of each length,  
   - the same number of connected components,  
   - the same adjacency spectrum (eigenvalues).

10. Prove that if two trees have the same Prüfer code, then they are identical.

11. Construct two non-isomorphic trees with the same Laplacian spectrum.

12. Let \( G \) and \( H \) be two graphs with the same degree sequence.  
    Prove or disprove:  
    “If \( G \) and \( H \) have the same number of spanning trees, then they are isomorphic.”

---

## 4. Connectivity and Cuts

13. Construct a 3-connected graph with 10 vertices that becomes disconnected after removing any 3 vertices, but remains connected after removing any 2 vertices.

14. Prove that any 2-connected graph contains a cycle that includes any given pair of vertices.

15. Let \( G \) be a connected graph with minimum degree \( \delta(G) \ge k \).  
    Prove that \( G \) contains a path of length at least \( k+1 \).

16. Construct a graph with 15 vertices that has:  
    - exactly 3 articulation points,  
    - exactly 4 bridges,  
    - no cycles of length 3.

---

## 5. Walks, Paths, and Cycles (High Difficulty)

17. Prove that every Eulerian graph can be decomposed into edge-disjoint cycles.

18. Construct a directed graph with 8 vertices that has:  
    - a directed Eulerian circuit,  
    - a directed Hamiltonian cycle,  
    - but **no** directed Hamiltonian path starting at vertex 1.

19. Let \( G \) be a graph with adjacency matrix \( A \).  
    Prove that the number of walks of length \( k \) from vertex \( i \) to vertex \( j \) is given by  
    \[
    (A^k)_{ij}.
    \]

20. Prove that every connected graph with minimum degree at least 2 contains a cycle of even length.

---

## 6. Bipartite Graphs and Matchings (Advanced)

21. Prove Hall’s Marriage Theorem using augmenting paths.

22. Construct a bipartite graph with partitions \( X \) and \( Y \) such that:  
    - \( |X| = |Y| = 6 \),  
    - every vertex has degree at least 3,  
    - the graph has **no** perfect matching.

23. Let \( G \) be a bipartite graph with partitions \( X \) and \( Y \).  
    Prove that the number of perfect matchings in \( G \) equals the permanent of its biadjacency matrix.

24. Construct a bipartite graph with 14 vertices that contains cycles of lengths 6, 8, 10, and 12, but no cycle of length 4.

---

## 7. Havel–Hakimi and Degree Sequences (Hard)

25. Construct a degree sequence that is graphical but fails the Erdős–Gallai criterion unless the sequence is sorted at every step.

26. Prove that the Havel–Hakimi algorithm produces a unique reduced sequence at each step, regardless of tie-breaking.

27. Let \( d = (d_1, \dots, d_n) \) be graphical.  
    Prove that the number of simple graphs with degree sequence \( d \) is at least 1 and at most  
    \[
    \prod_{i=1}^n \binom{n-1}{d_i}.
    \]

28. Construct a degree sequence that is graphical but cannot be realized by any connected graph.

---

## 8. Mixed Olympiad Problems

29. Prove that every connected graph with at least two vertices has at least two vertices whose removal does not disconnect the graph.

30. Let \( G \) be a graph with 30 vertices and 200 edges.  
    Prove that \( G \) must contain a cycle of length 3.

31. Construct a graph with 20 vertices that has:  
    - exactly 4 vertices of odd degree,  
    - exactly 3 bridges,  
    - exactly 2 cut vertices,  
    - no cycles of length 3 or 4.

32. Prove that every connected graph contains a spanning tree, and that the number of spanning trees is at least 1 and at most \( n^{n-2} \).

---
