
---

# **Graph Theory – Advanced Exercises (Set II)**

## 1. Degree Sequences and Graphicality

1. Determine whether the following sequences are graphical. If they are, construct **all non-isomorphic** simple graphs that realize them.  
   a) \( (5,4,4,3,2,2,1,1) \)  
   b) \( (6,6,5,4,3,3,2,1) \)

2. Prove or disprove:  
   “If a degree sequence is graphical, then any permutation of it is also graphical.”

3. Find a degree sequence that is graphical but **cannot** correspond to a connected graph.

4. Let  
   \[
   d = (d_1, d_2, \dots, d_n)
   \]
   be a non-increasing sequence of non-negative integers.  
   Prove that if \( d \) is graphical, then the sequence obtained by removing all zeros is also graphical.

---

## 2. Advanced Isomorphism Problems

5. Construct two **non-isomorphic** connected graphs with the same:  
   - number of vertices,  
   - number of edges,  
   - degree sequence,  
   - number of triangles,  
   - number of connected components.

6. Determine whether the following graphs are isomorphic. If yes, provide an explicit isomorphism; if not, justify using **graph invariants** (degree sequence, cycles, adjacency patterns, etc.).

   **Graph A:**  
   - Vertices: \( \{1,2,3,4,5,6\} \)  
   - Edges: \( \{12, 23, 34, 45, 56, 61, 13, 35\} \)

   **Graph B:**  
   - Vertices: \( \{a,b,c,d,e,f\} \)  
   - Edges: \( \{ab, bc, cd, de, ef, fa, ac, ce\} \)

7. Construct two graphs that are isomorphic but **look visually different** (different drawings, embeddings, or layouts).

---

## 3. Connectivity and Structure

8. Prove that any connected graph with \( n \) vertices and \( n-1 \) edges is a tree.

9. Construct a connected graph with 12 vertices that becomes disconnected if **any** vertex is removed, but remains connected if **any** single edge is removed.

10. Let \( G \) be a connected graph with minimum degree \( \delta(G) \ge 2 \).  
    Prove that \( G \) contains a cycle.

11. Construct a graph with 10 vertices that contains:  
    - exactly 3 cycles,  
    - exactly 2 cut vertices,  
    - exactly 1 bridge.

---

## 4. Walks, Paths, and Circuits (Advanced)

12. Let \( G \) be a graph with exactly two vertices of odd degree.  
    Prove that any walk starting at one odd-degree vertex must end at the other.

13. Construct a directed graph that contains:  
    - a directed Eulerian circuit,  
    - a directed Hamiltonian path,  
    - but **no** directed Hamiltonian cycle.

14. Determine whether the following graph contains a Hamiltonian cycle. Justify your answer using **Dirac’s** or **Ore’s** theorem when possible.

   \[
   V = \{1,2,3,4,5,6,7,8\},\quad  
   E = \{12,23,34,45,56,67,78,81,13,35,57\}
   \]

15. Prove that every tree with at least two vertices has at least two leaves.

---

## 5. Bipartite Graphs and Matchings

16. Prove that a graph is bipartite if and only if it contains no odd cycle.

17. Construct a bipartite graph with partitions \( X \) and \( Y \) such that:  
    - \( |X| = 5 \), \( |Y| = 7 \),  
    - every vertex in \( X \) has degree at least 3,  
    - every vertex in \( Y \) has degree at least 2,  
    - the graph has no perfect matching.

18. Let \( G \) be a bipartite graph with partitions \( X \) and \( Y \).  
    Prove that any closed walk in \( G \) has even length.

19. Construct a bipartite graph with 10 vertices that contains a cycle of length 8 but no cycle of length 4.

---

## 6. Advanced Havel–Hakimi Problems

20. Find a degree sequence of length 10 that is graphical but fails the Havel–Hakimi reduction unless the sequence is **sorted at every step**.

21. Construct a degree sequence that is graphical but becomes non-graphical if you remove any single term.

22. Let \( d = (d_1, \dots, d_n) \) be graphical.  
    Prove that the Havel–Hakimi algorithm always terminates in at most \( n \) iterations.

---

## 7. Edge Types and Structural Constraints

23. Construct a pseudograph with 8 vertices such that:  
    - it contains exactly 4 loops,  
    - exactly 3 pairs of parallel edges,  
    - removing all loops yields a simple connected graph.

24. In a multigraph with 6 vertices and 12 edges, prove that there must exist at least one vertex of degree at least 4.

25. Construct a graph with:  
    - at least one loop,  
    - at least one pair of parallel edges,  
    - no cycles of length 3 or 4.

---

## 8. Mixed Challenge Problems

26. Prove that any connected graph with all degrees even has an Eulerian circuit.

27. Construct two non-isomorphic trees with 9 vertices that have the same degree sequence.

28. Let \( G \) be a graph with 20 vertices and 90 edges.  
    Prove that \( G \) must contain a cycle of length 3.

29. Prove or disprove:  
    “Every connected graph with minimum degree at least \( n/2 \) is Hamiltonian.”

30. Construct a connected graph with 12 vertices that contains:  
    - exactly 4 vertices of odd degree,  
    - exactly 2 bridges,  
    - no cycles of length 3.

---

