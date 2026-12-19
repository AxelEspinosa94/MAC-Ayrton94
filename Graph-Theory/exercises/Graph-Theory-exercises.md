
---

# **Graph Theory — Extraordinary Exam Level Exercises**
*Organized by syllabus unit, aligned with the Graph Theory compendium. Worked solutions are in the separate solutions file.*

> Graphs are given by their edge lists so they can be drawn by hand: the edge joining $u$ and $v$ is written $uv$. Drawing each graph before answering is strongly recommended. Terminology (walk, trail, path, circuit, cycle) follows the table in section 1.8 of the notes.

---

# **Unit 1 — Introduction**

---

### **Exercise 1.1 — Basic concepts**
Let $G$ have vertices $a, b, c, d, e$ and edges

$$
e_1 = ab,\quad e_2 = bc,\quad e_3 = bc,\quad e_4 = cc,\quad e_5 = cd,\quad e_6 = de,\quad e_7 = ce.
$$

**a)** Is $G$ a simple graph, a multigraph or a pseudograph? Why?

```mermaid
graph TD
a --- b
b --- c
b --- c
c --- c
c --- d
d --- e
c --- e
```

It is a pseudograph since $e_2$ and $e_3$ are parallel and $c_{4}$ is a loop.

**b)** Find the degree of every vertex and verify the handshaking lemma.

$$
d(a)=1,\quad d(b)=3,\quad d(c)=6,\quad d(d)=2,\quad d(e)=2
$$

The sum of the degrees is 14, which is $2(7)=2e$.

**c)** Identify: the loops, the parallel edges, a pendant vertex, and all pairs of edges in series.

$e_4$ is the only loop, $e_2$ and $e_3$ are parallel, $a$ is a pendant vertex, since its degree is 1.

$e_6$ and $e_7$ are in series

**d)** List the vertices adjacent to $c$ and the edges incident with $b$.

vertices: b, c, d and e.

edges: $1_1,\quad e_2$ and $e_3$

**e)** How many vertices of odd degree are there? Which result does this illustrate?

a and b. The number of odd vertices is always even.

---

### **Exercise 1.2 — Handshaking lemma**

**a)** A graph has 21 edges, 7 vertices of degree 1, 3 of degree 2, 7 of degree 3 and the rest of degree 4. How many vertices does it have?

$$
\sum_{v\in V}=7(1)+3(2)+7(3)+4(x)=7+6+21+4x=2(21)=42
$$

This means $34+4x=42\equiv x=2$.

Therefore, the graph has 19 vertices

**b)** Is there a 3-regular graph with 7 vertices? Justify.

For this to happen $e=\frac{3*7}{2}$, however, 21 is odd which is a contradiction to the handshaking lemma.


**c)** A 4-regular simple graph has 10 edges. How many vertices does it have? Which graph is it?

Using the Corollary 1.4

$$
10=\frac{4n}{2}\Rightarrow 10=2n\Rightarrow n=5
$$

It would be a $K_5$

**d)** In a digraph with 6 vertices the out-degrees are $3, 2, 2, 1, 1, 0$. How many arcs does it have, and what is the sum of the in-degrees?

The number of arcs is the sum of the out-degrees, which is 9.

The sum of the in-degrees are also 9.

---

### **Exercise 1.3 — Havel–Hakimi**
Decide whether each sequence is graphical. If it is, draw a graph with that degree sequence.

**a)** $5, 4, 3, 3, 2, 2, 1$

$\sum = 20$ which is even.

$d_{1} = 5\leq 7-1=6$

$4,3,3,2,2,1\quad\rightarrow\quad 3,2,2,1,1,1$

$d_{1}=3\leq 6$

$3,2,2,1,1,1\quad\rightarrow\quad 1,1,0,1,1$

$d_{1}=1\leq 6$

$1,1,1,1,0\quad\rightarrow\quad 0,1,1,0$

$d_{1}=1\leq 6$

$1,1,0,0\quad\rightarrow\quad 0,0,0$

Therefore is grafical

**b)** $6, 6, 5, 4, 3, 3, 1$

$\sum=28$, even

$d_{1}=6\leq 7-1=6$

$6,6,5,4,3,3,1\quad\rightarrow\quad 5,4,3,2,2,0$

$d_{1}=5\leq 7-1=6$

$5,4,3,2,2,0\quad\rightarrow\quad 3,2,1,1,-1$

Since there is a negative number, then is not grafical

**c)** $4, 4, 4, 4, 1, 1$

$\sum = 18$, even

$d_{1}=4\leq 5$

$4,4,4,1,1\quad\rightarrow\quad 3,3,0,0$

$d_{1}=3\leq 5$

$3,3,0,0\quad\rightarrow\quad 2, -1, -1$

Since there are negatives, then is not graphical.

**d)** $3, 3, 3, 3, 3, 3$

$\sum = 18$ which is even.

$d_{1} = 3\leq 6-1=5$

$3,3,3,3,3,3\quad\rightarrow\quad 2,2,2,3,3$

$d_{1}=3\leq 6$

$3,3,2,2,2\quad\rightarrow\quad 2,1,1,2$

$d_{1}=2\leq 6$

$2,2,1,1\quad\rightarrow\quad 1,0,1$

$d_{1}=1\leq 6$

$1,1,0\quad\rightarrow\quad 0,0$

Therefore is grafical


---

### **Exercise 1.4 — Types of graphs**

**a)** How many edges do $K_7$ and $K_{3,5}$ have?

$K_7=\begin{pmatrix}7\\ 2\end{pmatrix}=\frac{7!}{(7-2)!(2!)}=\frac{7!}{5!2!}=21$

$K_{3,5}\rightarrow\quad$ 8 vertices, 15 edges

**b)** Which of $C_5$, $C_6$, $K_4$, $K_{2,3}$, $Q_3$ are bipartite?

$C_{6}, K_{2,3}, Q_{3}

**c)** A forest has 20 vertices and 4 components. How many edges does it have?

$e=20-4=16$

**d)** $T$ is a tree with 8 vertices. How many edges does its complement $\overline{T}$ have?

$T$ has 7 edges, its complement $\overline{T}=\begin{pmatrix}8\\ 2\end{pmatrix}-7=21$

**e)** A tree has 2 vertices of degree 4, 3 vertices of degree 3 and all other vertices are leaves. How many leaves and how many vertices does it have?

Let $L$ the number of leaves, this means $n=5+L,\quad e=n-1= 4+L$.

$$
\begin{align*}
2(4)+ 3(3)+L=2(4+L) \\
8+9+L=8+2L  \\
L=9
\end{align*}
$$

Therefore, there are 9 leafs and 14 vertices

**f)** Show that a $k$-regular bipartite graph ($k \ge 1$) has the same number of vertices in both parts.

Let $X$ and $Y$ both parts, the total number of vertices is given by

$$
n=\frac{2e}{k}
$$

Since every edge joins $X$ with $Y$, they must have the same number of vertices.

---

### **Exercise 1.5 — Isomorphism**

**a)** $G_1$ is the cycle $a\,b\,c\,d\,e\,a$ and $G_2$ has vertices $1, \dots, 5$ and edges $13, 35, 52, 24, 41$. Show that $G_1 \cong G_2$ by giving an isomorphism.

Let $f$ a function that

$$
f(a)=1,\quad f(b)=3,\quad f(c)=5,\quad f(d)=2,\quad f(e)=4
$$

edges would be $ab\rightarrow 13$, $bc\rightarrow 35$, $cd\rightarrow 52$, $de\rightarrow 24$, $ea\rightarrow 41$.

Therefore is an isomorphism

**b)** $H_1$ has edges $12, 23, 34, 45, 56, 61, 14, 25, 36$ and $H_2$ has edges $12, 23, 31, 45, 56, 64, 14, 25, 36$ (both on vertices $1, \dots, 6$). Are they isomorphic?

```mermaid
graph TD
1 --- 2
2 --- 3
3 --- 4
4 --- 5
5 --- 6
6 --- 1
1 --- 4
2 --- 5
3 --- 6
```

```mermaid
graph TD
1 --- 2
2 --- 3
3 --- 1
4 --- 5
5 --- 6
6 --- 4
1 --- 4
2 --- 5
3 --- 6
```

$H_1$ is bipartite, and $H_2$ has triangles

**c)** Give two non-isomorphic graphs with degree sequence $2, 2, 2, 2, 2, 2$.

$C_6$ and two disjoint triangles $2C_3$: same degree sequence, but one is connected and the other is not. (The degree sequence is not a complete invariant.)

**d)** Show that $C_5$ is self-complementary, and prove that a self-complementary graph must have $n \equiv 0$ or $1 \pmod 4$ vertices.

$\overline{C_5}$: in the cycle $1,2,3,4,5,1$ the non-edges are $13, 35, 52, 24, 41$, which is the graph $G_2$ of part (a), a 5-cycle. So $\overline{C_5} \cong C_5$.

In general, if $G \cong \overline{G}$ then $e(G) = e(\overline{G})$ and $e(G) + e(\overline{G}) = \binom{n}{2}$, so $e(G) = \dfrac{n(n-1)}{4}$ must be an integer. Since $n$ and $n - 1$ are consecutive, only one is even, and it must be divisible by 4: $n \equiv 0$ or $n \equiv 1 \pmod 4$.

---

### **Exercise 1.6 — Walks, paths and circuits**
Let $G$ have vertices $1, \dots, 6$ and edges $12, 23, 34, 45, 51, 25, 36$.

Classify each sequence as precisely as possible (walk, trail, path, circuit, cycle; open or closed) and give its length.

**a)** $1, 2, 3, 4, 5, 2, 1$

Closed Walk, of length 6

**b)** $1, 2, 5, 4, 3, 2$

Open Trail of length 5

**c)** $6, 3, 4, 5, 1$

Path of length 4

**d)** $2, 3, 4, 5, 2$

Cycle of length 4

**e)** $1, 2, 3, 6, 3, 4$

Open Walk of length 6

**f)** Find the distance $d(1, 6)$ and the girth of $G$. Is $G$ bipartite?

$d(1, 6) = 3$ (path $1, 2, 3, 6$; no shorter one, since 6 is adjacent only to 3 and 3 is not adjacent to 1). Girth $= 3$ (triangle $1, 2, 5$). Not bipartite, because it has an odd cycle.

---

### **Exercise 1.7 — Proofs**

**a)** Prove that if every vertex of a graph has degree at least 2, the graph contains a cycle.

Take a longest path $P = v_0, v_1, \dots, v_k$ (if the graph has a loop or parallel edges there is already a cycle, so assume it is simple). Since $d(v_0) \ge 2$, $v_0$ has a neighbour $w \ne v_1$. If $w$ were not on $P$, then $w, v_0, \dots, v_k$ would be a longer path, a contradiction. So $w = v_j$ with $j \ge 2$, and $v_0, v_1, \dots, v_j, v_0$ is a cycle. ∎

**b)** Prove that every tree with at least 2 vertices has at least 2 leaves.

A tree with $n \ge 2$ is connected, so every degree is at least 1. Let $L$ be the number of leaves. The other $n - L$ vertices have degree at least 2:

$$
2(n - 1) = \sum d(v) \ge L + 2(n - L) = 2n - L \Rightarrow L \ge 2.\ ∎
$$ 

---

# **Unit 2 — Algebraic Representation**

---

### **Exercise 2.1 — Adjacency matrix**
Let $G$ have vertices $1, \dots, 5$ and edges $12, 13, 23, 24, 34, 45$.

**a)** Write the adjacency matrix $A$.

$$
\begin{pmatrix}
0 & 1 & 1 & 0 & 0   \\
1 & 0 & 1 & 1 & 0   \\
1 & 1 & 0 & 1 & 0   \\
0 & 1 & 1 & 0 & 1   \\
0 & 0 & 0 & 1 & 0
\end{pmatrix}
$$

**b)** Compute $A^2$ and $A^3$.

$$
A^{2} = \begin{pmatrix}
2 & 1 & 1 & 2 & 0 \\
1 & 3 & 2 & 1 & 1 \\
1 & 2 & 3 & 1 & 1 \\
2 & 1 & 1 & 3 & 0 \\
0 & 1 & 1 & 0 & 1 
\end{pmatrix}
$$

$$
A^{3} = \begin{pmatrix}
2 & 5 & 5 & 2 & 2   \\
5 & 4 & 5 & 6 & 1   \\
5 & 5 & 4 & 6 & 1   \\
2 & 6 & 6 & 2 & 3   \\
2 & 1 & 1 & 3 & 0
\end{pmatrix}
$$

**c)** How many walks of length 2 and of length 3 go from vertex 1 to vertex 4? List them.

$\{A^{2}_{1,4}\}=2$ and $\{A^{3}_{1,4}\}=2$

$1,2,4$, $1,3,4$

$1,2,3,4$ and $1,3,2,4$

**d)** Use $A^2$ to read the degrees and the number of edges.

$2, 3, 3, 3, 1$, the sum of that is 12, by the Handshaking lemma $2e=12\equiv e=6$.

**e)** Use $A^3$ to find the number of triangles of $G$.

$$
\frac{tr(A^{3})}{6}=\frac{2+4+4+2+0}{6}=\frac{12}{6}=2
$$

---

### **Exercise 2.2 — Incidence matrix**

**a)** For the graph of Exercise 2.1 with $e_1 = 12$, $e_2 = 13$, $e_3 = 23$, $e_4 = 24$, $e_5 = 34$, $e_6 = 45$, write the incidence matrix. What do its row sums and column sums represent? What is its rank over $\mathbb{Z}_2$?

$$
\begin{pmatrix}
1 & 1 & 0 & 0 & 0 & 0 \\
1 & 0 & 1 & 1 & 0 & 0 \\
0 & 1 & 1 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 & 1 & 1 \\
0 & 0 & 0 & 0 & 0 & 1
\end{pmatrix}
$$

Row sums are 2, 3, 3, 3, 1, each column sums 2 (each edge has two ends.

G is connectes, so the rank over $\mathbb{Z}_2$ is $n-1=4$

**b)** Write the incidence matrix of the digraph $D$ with arcs $a_1 = (1,2)$, $a_2 = (2,3)$, $a_3 = (3,1)$, $a_4 = (3,4)$, $a_5 = (4,5)$.

$$
\begin{pmatrix}
1 & 0 & -1 & 0 & 0 \\
-1 & 1 & 0 & 0 & 0 \\
0 & -1 & 1 & 1 & 0 \\
0 & 0 & 0 & -1 & 1 \\
0 & 0 & 0 & 0 & -1
\end{pmatrix}
$$

---

### **Exercise 2.3 — Accessibility matrix**
For the digraph $D$ of Exercise 2.2(b):

**a)** Write its adjacency matrix and compute the accessibility matrix $R$.

$a_1 = (1,2)$, $a_2 = (2,3)$, $a_3 = (3,1)$, $a_4 = (3,4)$, $a_5 = (4,5)$.

$$
\begin{pmatrix}
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0
\end{pmatrix}
$$

$R=bool(I+A+A^{2}+A^{3}+A^{4})=\begin{pmatrix}
1 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 \\
0 & 0 & 0 & 1 & 1 \\
0 & 0 & 0 & 0 & 1
\end{pmatrix}$

1, 2 and 3 are strongly connected lying on the directed cycle $1\rightarrow 2\rightarrow 3\rightarrow 1$

**b)** Is $D$ strongly connected? Find its strong components.

Only 1, 2 and 3, but 4 and 5 are connected through 3 and 4 reaches 5 and 5 doesn't reach anything.

**c)** How many directed walks of length 2 start at vertex 2?

$$
\begin{pmatrix}
0 & 0 & 1 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0
\end{pmatrix}
$$

The second row sums 2, the walks 2, 3, 1 and 2, 3, 4

---

### **Exercise 2.4 — Reading a matrix**
A graph has adjacency matrix

$$
A = \begin{pmatrix}
0 & 1 & 1 & 0 & 0 & 0 \\
1 & 0 & 1 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 & 0 & 1 \\
0 & 0 & 0 & 0 & 1 & 0
\end{pmatrix}.
$$

Without drawing it first, determine: whether it is simple, its degree sequence, its number of edges, whether it is connected, its number of components, and whether it is bipartite.

The degree sequence is 2, 2, 2, 1, 2, 1

5 edges

not connected and simple graph, non-bipartite

2 Components, the triangle 1,2,3 and the path 4-5-6
---

### **Exercise 2.5 — Circuit and path matrices**
Let $G$ have vertices $1, 2, 3, 4$ and edges $e_1 = 12$, $e_2 = 23$, $e_3 = 34$, $e_4 = 41$, $e_5 = 13$.

**a)** List all the cycles of $G$ and write the circuit matrix $B$.

$C_{1}= e1 - e2 - e3 - e4$

$C_{2}= e1 - e2 - e5$

$C_{3}= e3 - e4 - e5$

$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 0   \\
0 & 0 & 1 & 1 & 1   \\
1 & 1 & 0 & 0 & 1
\end{pmatrix}
$$

**b)** Find the rank of $B$ over $\mathbb{Z}_2$ and compare with $e - n + 1$.

$\mu = 5 - 4 + 1 = 2

**c)** Using the spanning tree $T = \{e_1, e_2, e_3\}$, find the fundamental circuits and write $B_f$ in the form $[\,I \mid B_t\,]$.

Adding $e_5$ to $T$, it closes the cycle $\{e_{5},e_{1},e_{2}\}$, and $e_{4}$ closes $\{e_{4},e_{1},e_{2},e_{3}\}$

$$
B_f = \left(\begin{array}{cc|ccc}
1 & 0 & 1 & 1 & 1 \\
0 & 1 & 1 & 1 & 0
\end{array}\right)
$$

**d)** Verify that $MB^{T} \equiv 0 \pmod 2$, where $M$ is the incidence matrix.

Incidence matrix (rows $1,2,3,4$; columns $e_1, \dots, e_5$):

$$
M = \begin{pmatrix}
1 & 0 & 0 & 1 & 1 \\
1 & 1 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 1 \\
0 & 0 & 1 & 1 & 0
\end{pmatrix},\qquad
MB^{T} = \begin{pmatrix}
2 & 2 & 2 \\
2 & 0 & 2 \\
2 & 2 & 2 \\
0 & 2 & 2
\end{pmatrix} \equiv 0 \pmod 2\ ✓
$$

**e)** Write the path matrix $P(2, 4)$. Is there an edge that lies on every path from 2 to 4? What is the mod-2 sum of its first two rows?

$$
P(2,4) = \begin{pmatrix}
1 & 0 & 0 & 1 & 0 \\
0 & 1 & 1 & 0 & 0 \\
1 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 1 & 1
\end{pmatrix}
$$

No column is all 1's, so no edge lies on every path (no single edge separates 2 from 4). Row 1 + row 2 $= (1,1,1,1,0)$, the cycle $C_3$.


---

### **Exercise 2.6 — Software**
Write a short program (Python, or the tool of your choice) that receives an adjacency matrix and reports: the degree of each vertex, the number of edges, the number of triangles, and whether the graph is connected. Test it with the matrices of Exercises 2.1 and 2.4.

```python
import numpy as np

def analyze(A):
    A = np.array(A, dtype=int)
    n = len(A)
    degrees = A.sum(axis=1)
    edges = int(A.sum()) // 2
    triangles = int(np.trace(np.linalg.matrix_power(A, 3))) // 6
    R = np.linalg.matrix_power(np.eye(n, dtype=int) + A, n - 1)
    connected = bool((R > 0).all())
    return degrees.tolist(), edges, triangles, connected

A1 = [[0,1,1,0,0],[1,0,1,1,0],[1,1,0,1,0],[0,1,1,0,1],[0,0,0,1,0]]
A2 = [[0,1,1,0,0,0],[1,0,1,0,0,0],[1,1,0,0,0,0],
      [0,0,0,0,1,0],[0,0,0,1,0,1],[0,0,0,0,1,0]]

print(analyze(A1))   # ([2, 3, 3, 3, 1], 6, 2, True)
print(analyze(A2))   # ([2, 2, 2, 1, 2, 1], 5, 1, False)
```

---

# **Unit 3 — Connectivity**

---

### **Exercise 3.1 — Bridges, cut vertices, blocks**
Let $G$ have vertices $1, \dots, 8$ and edges $12, 23, 31, 34, 45, 56, 64, 67, 78, 86$.

The graph is three triangles $\{1,2,3\}$, $\{4,5,6\}$, $\{6,7,8\}$, with the edge $34$ joining the first two and the vertex 6 shared by the last two.

**a)** Find all bridges.

Bridge: only $34$ (the only edge on no cycle).

**b)** Find all cut vertices.

Cut vertices: $3$, $4$ and $6$.

**c)** Find the blocks of $G$.

Blocks: $\{1,2,3\}$, $\{3,4\}$, $\{4,5,6\}$, $\{6,7,8\}$.

**d)** Find the components of $G - 6$ (deleting vertex 6) and of $G - 34$ (deleting the edge).

$G - 6$: components $\{1,2,3,4,5\}$ and $\{7,8\}$. $G - 34$: components $\{1,2,3\}$ and $\{4,5,6,7,8\}$.

**e)** Find $\kappa(G)$, $\lambda(G)$ and $\delta(G)$.

$\kappa = 1$ (there is a cut vertex), $\lambda = 1$ (there is a bridge), $\delta = 2$.

---

### **Exercise 3.2 — Connectivity numbers**

**a)** Find $\kappa$, $\lambda$ and $\delta$ for $K_5$, $K_{3,4}$, $C_7$, $Q_3$ and the Petersen graph.

| Graph | $\kappa$ | $\lambda$ | $\delta$ |
|---|---|---|---|
| $K_5$ | 4 | 4 | 4 |
| $K_{3,4}$ | 3 | 3 | 3 |
| $C_7$ | 2 | 2 | 2 |
| $Q_3$ | 3 | 3 | 3 |
| Petersen | 3 | 3 | 3 |

**b)** $G$ consists of two copies of $K_4$ sharing exactly one vertex. Find $\kappa$, $\lambda$, $\delta$.

$\kappa = 1$ (the shared vertex is a cut vertex). $\delta = 3$ (the six non-shared vertices). $\lambda = 3$: removing the three edges from the shared vertex to one copy disconnects the graph, and no two edges do (each copy of $K_4$ is 3-edge-connected). This is a case of $\kappa < \lambda = \delta$.

**c)** Can a graph have $\kappa = 3$ and $\lambda = 2$? Why?

No: Whitney's inequality gives $\kappa \le \lambda$.

**d)** What is the minimum number of edges of a 3-connected graph with 8 vertices?

Every vertex needs degree at least 3, so $e \ge \left\lceil \frac{3 \cdot 8}{2} \right\rceil = 12$. This is attained, e.g. by $Q_3$.

---

### **Exercise 3.3 — Hall's theorem**

**a)** $X = \{a, b, c, d\}$, $Y = \{1, 2, 3, 4\}$, with $N(a) = \{1, 2\}$, $N(b) = \{2\}$, $N(c) = \{1, 2\}$, $N(d) = \{3, 4\}$. Is there a matching that saturates $X$?

No. For $S = \{a, b, c\}$: $N(S) = \{1, 2\}$, so $|N(S)| = 2 < 3 = |S|$ and Hall's condition fails. (A maximum matching has 3 edges, e.g. $a1, b2, d3$.)

**b)** Four applicants qualify for these jobs: $A\colon \{1, 2\}$, $B\colon \{2, 3\}$, $C\colon \{1, 3, 4\}$, $D\colon \{3, 4\}$. Can every applicant get a different job? If so, give an assignment.

Yes, for example

$$
A \to 1,\quad B \to 2,\quad C \to 4,\quad D \to 3.
$$

**c)** Do the sets $A_1 = \{1, 2\}$, $A_2 = \{2, 3\}$, $A_3 = \{1, 3\}$, $A_4 = \{1, 2, 3\}$ have a system of distinct representatives?

No: the union of the four sets is $\{1, 2, 3\}$, with 3 elements for 4 sets.

**d)** At a party with $n$ women and $n$ men, each woman knows exactly $k$ men and each man knows exactly $k$ women ($k \ge 1$). Prove that they can be paired into $n$ couples of acquaintances.

Form the bipartite graph women–men with an edge for each acquaintance; it is $k$-regular. For any set $S$ of women, the $k|S|$ edges leaving $S$ end in $N(S)$, and the men of $N(S)$ receive at most $k|N(S)|$ edges in total, so $k|S| \le k|N(S)|$ and $|N(S)| \ge |S|$. By Hall's theorem there is a matching saturating the women; since there are $n$ of each, it is perfect. ∎

---

### **Exercise 3.4 — Trees and binary trees**

**a)** A binary tree has root $A$; the children of $A$ are $B$ (left) and $C$ (right); the children of $B$ are $D$ (left) and $E$ (right); the children of $E$ are $G$ (left) and $H$ (right); $C$ has only a right child $F$; $F$ has only a left child $I$. Give its preorder, inorder and postorder traversals. Is it strictly binary?

- Preorder: $A\,B\,D\,E\,G\,H\,C\,F\,I$
- Inorder: $D\,B\,G\,E\,H\,A\,C\,I\,F$
- Postorder: $D\,G\,H\,E\,B\,I\,F\,C\,A$

Not strictly binary: $C$ and $F$ have exactly one child.

**b)** A binary tree has preorder $F\,B\,A\,D\,C\,E\,G\,I\,H$ and inorder $A\,B\,C\,D\,E\,F\,G\,H\,I$. Reconstruct the tree and give its postorder.

The first preorder element, $F$, is the root; in the inorder it splits $A\,B\,C\,D\,E$ (left subtree) from $G\,H\,I$ (right subtree).

- Left subtree: preorder $B\,A\,D\,C\,E$ → root $B$; inorder gives left $A$ and right $C\,D\,E$ → root $D$ with children $C$ and $E$.
- Right subtree: preorder $G\,I\,H$ → root $G$; inorder $G\,H\,I$ → nothing to the left, right subtree $H\,I$ → root $I$ with left child $H$.

```
          F
        /   \
       B     G
      / \     \
     A   D     I
        / \   /
       C   E H
```

Postorder: $A\,C\,E\,D\,B\,H\,I\,G\,F$.

**c)** A strictly binary tree has 10 internal vertices. How many leaves, vertices and edges does it have? What is its minimum possible height? Can a strictly binary tree have 30 vertices?

$\ell = i + 1 = 11$ leaves, $n = 2i + 1 = 21$ vertices, $e = n - 1 = 20$ edges. Height $h \ge \lceil \log_2 11 \rceil = 4$ (a binary tree of height 3 has at most 8 leaves). A strictly binary tree cannot have 30 vertices because $n = 2i + 1$ is always odd.

**d)** Draw the expression tree of $(a + b) * (c - d / e)$ and write the expression in prefix and postfix notation.

```
            *
          /   \
         +     -
        / \   / \
       a   b c   /
                / \
               d   e
```

Prefix (preorder): $*\;+\;a\;b\;-\;c\;/\;d\;e$. Postfix (postorder): $a\;b\;+\;c\;d\;e\;/\;-\;*$.

---

### **Exercise 3.5 — Kruskal**
A network has nodes $A, \dots, F$ and links with costs

$$
AB\,(4),\; AC\,(2),\; BC\,(1),\; BD\,(5),\; CD\,(8),\; CE\,(10),\; DE\,(2),\; DF\,(6),\; EF\,(3).
$$

**a)** Apply Kruskal's algorithm step by step, indicating which edges are accepted and which are rejected.

Sorted edges: $BC(1)$, $AC(2)$, $DE(2)$, $EF(3)$, $AB(4)$, $BD(5)$, $DF(6)$, $CD(8)$, $CE(10)$.

| Step | Edge | Decision | Components after |
|---|---|---|---|
| 1 | $BC$ (1) | accept | $\{B,C\}$ |
| 2 | $AC$ (2) | accept | $\{A,B,C\}$ |
| 3 | $DE$ (2) | accept | $\{A,B,C\}, \{D,E\}$ |
| 4 | $EF$ (3) | accept | $\{A,B,C\}, \{D,E,F\}$ |
| 5 | $AB$ (4) | **reject** (cycle $A,C,B$) | |
| 6 | $BD$ (5) | accept | all connected |

Five edges $= n - 1$: stop. ($DF$, $CD$, $CE$ are never needed.)

**b)** Give the minimum spanning tree and its total cost.

MST: $BC, AC, DE, EF, BD$, with total cost $1 + 2 + 2 + 3 + 5 = 13$.

**c)** How many spanning trees does $K_4$ have?

By Cayley's formula, $4^{4-2} = 16$.

---

### **Exercise 3.6 — Menger's theorem**

**a)** In the cube $Q_3$ (vertices are the binary strings of length 3; two are adjacent when they differ in one position), find the maximum number of internally disjoint paths from $000$ to $111$ and a minimum set of vertices separating them.

Three internally disjoint paths:

$$
000, 100, 110, 111 \qquad 000, 010, 011, 111 \qquad 000, 001, 101, 111.
$$

There cannot be more because $d(000) = 3$. A separating set of 3 vertices: the neighbours $\{100, 010, 001\}$ of $000$. By Menger's theorem the maximum number of disjoint paths and the minimum separator are both 3 (consistent with $\kappa(Q_3) = 3$).

**b)** In the graph of Exercise 3.1, find the maximum number of internally disjoint paths between 1 and 8, and the maximum number of edge-disjoint paths between 1 and 2.

Between 1 and 8: **one**. Every path from 1 to 8 passes through the cut vertex 3 (also through 4 and 6), so $\{3\}$ separates them and two internally disjoint paths cannot exist.

Edge-disjoint paths between 1 and 2: **two** ($1, 2$ and $1, 3, 2$). There cannot be three because $d(1) = 2$; deleting the two edges at 1 separates them.

---

### **Exercise 3.7 — Ordering**
Tasks $1, \dots, 6$ have precedence arcs $(1,2), (1,3), (2,4), (3,4), (4,5), (3,6), (6,5)$.

**a)** Give a topological ordering using Kahn's algorithm.

In-degrees: $1{:}0$, $2{:}1$, $3{:}1$, $4{:}2$, $5{:}2$, $6{:}1$.

- Output 1 (the only source); now 2 and 3 have in-degree 0.
- Output 2; then 3 (now 4 and 6 are free); then 4; then 6; then 5.

Ordering: $1, 2, 3, 4, 6, 5$.

**b)** How many topological orderings are there?

Vertex 1 is first and 5 is last. The middle vertices $2, 3, 4, 6$ must satisfy: $2$ before $4$, $3$ before $4$, $3$ before $6$. The valid arrangements are

$$
2,3,4,6 \quad 2,3,6,4 \quad 3,2,4,6 \quad 3,2,6,4 \quad 3,6,2,4
$$

so there are **5** topological orderings.

**c)** If the arc $(5, 1)$ is added, is there still a topological ordering?

No: $1 \to 2 \to 4 \to 5 \to 1$ is a directed cycle, and a digraph with a directed cycle has no topological ordering.

---

### **Exercise 3.8 — Networks**

**a)** *(Dominance.)* In a round-robin tournament with five players: $P_1$ beat $P_2, P_3, P_4$; $P_2$ beat $P_3, P_5$; $P_3$ beat $P_4$; $P_4$ beat $P_2, P_5$; $P_5$ beat $P_1, P_3$. Write the dominance matrix $A$, compute $A^2$ and the power of each player, and rank the players.

$$
A = \begin{pmatrix}
0 & 1 & 1 & 1 & 0 \\
0 & 0 & 1 & 0 & 1 \\
0 & 0 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 & 1 \\
1 & 0 & 1 & 0 & 0
\end{pmatrix},\qquad
A^2 = \begin{pmatrix}
0 & 1 & 1 & 1 & 2 \\
1 & 0 & 1 & 1 & 0 \\
0 & 1 & 0 & 0 & 1 \\
1 & 0 & 2 & 0 & 1 \\
0 & 1 & 1 & 2 & 0
\end{pmatrix}
$$

| Player | Wins (row sum of $A$) | Two-stage (row sum of $A^2$) | Power |
|---|---|---|---|
| $P_1$ | 3 | 5 | 8 |
| $P_2$ | 2 | 3 | 5 |
| $P_3$ | 1 | 2 | 3 |
| $P_4$ | 2 | 4 | 6 |
| $P_5$ | 2 | 4 | 6 |

Ranking: $P_1$ (8); $P_4$ and $P_5$ tied (6); $P_2$ (5); $P_3$ (3). The two-stage dominances break part of the three-way tie in wins between $P_2$, $P_4$, $P_5$.

**b)** *(Communication.)* A communication network has channels $1 \to 2$, $2 \to 3$, $2 \to 4$, $3 \to 1$, $4 \to 3$, $4 \to 5$, $5 \to 1$. Write the communication matrix $C$ and compute $C^2$. In how many ways can station 4 reach station 1 in exactly two stages? Which ordered pairs cannot communicate in at most two stages? Can every station eventually reach every other?

$$
C = \begin{pmatrix}
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 0 \\
1 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 1 \\
1 & 0 & 0 & 0 & 0
\end{pmatrix},\qquad
C^2 = \begin{pmatrix}
0 & 0 & 1 & 1 & 0 \\
1 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 0 \\
2 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0
\end{pmatrix}
$$

- $(C^2)_{41} = 2$: station 4 reaches station 1 in two stages in two ways, $4 \to 3 \to 1$ and $4 \to 5 \to 1$.
- $C + C^2$ has zeros (off the diagonal) at positions $(1,5)$, $(3,4)$, $(3,5)$, $(4,2)$, $(5,3)$, $(5,4)$: those ordered pairs cannot communicate in at most two stages.
- Yes: $1 \to 2 \to 4 \to 5 \to 1$ is a directed cycle through $1, 2, 4, 5$, and 3 is on the cycle $1 \to 2 \to 3 \to 1$. The network is strongly connected, so the accessibility matrix is all 1's.


---

# **Unit 4 — Special Graphs**

---

### **Exercise 4.1 — Eulerian or unicursal?**

**a)** Classify each graph as Eulerian, unicursal or neither: $K_4$, $K_5$, $K_{2,3}$, $K_{3,3}$, $K_{2,4}$, $Q_3$.

**b)** For which $n$ is $K_n$ Eulerian? For which $m, n$ is $K_{m,n}$ Eulerian?

**c)** The Königsberg multigraph has vertices $A, B, C, D$ with degrees $5, 3, 3, 3$. Is it Eulerian or unicursal? What is the minimum number of trails needed to cover all its edges? What is the minimum number of bridges that must be built to obtain an Euler circuit?

---

### **Exercise 4.2 — Finding Euler trails**

**a)** $H$ has vertices $1, \dots, 6$ and edges $12, 23, 31, 34, 45, 53, 46, 65$. Decide whether it is Eulerian or unicursal and give an Euler circuit or trail.

**b)** A digraph has arcs $(1,2), (2,3), (3,1), (1,3), (3,4), (4,1)$. Is it Eulerian? If so, give a directed Euler circuit.

---

### **Exercise 4.3 — Arbitrarily traceable graphs**
From which vertices (if any) is each Eulerian graph arbitrarily traceable?

**a)** The cycle $C_6$.

**b)** The "bow-tie": edges $12, 23, 31, 34, 45, 53$.

**c)** $K_5$.

**d)** $K_{2,4}$ with parts $\{u, v\}$ and $\{a, b, c, d\}$.

---

### **Exercise 4.4 — Hamiltonian graphs**
Decide whether each graph has a Hamiltonian circuit; if not, whether it has a Hamiltonian path.

**a)** $K_{3,3}$

**b)** $K_{2,3}$

**c)** $Q_3$

**d)** The graph of Exercise 3.1.

**e)** A simple graph with 10 vertices in which every vertex has degree 5.

**f)** Show with an example that Dirac's condition is not necessary.

---

### **Exercise 4.5 — Counting circuits**

**a)** How many Hamiltonian circuits do $K_5$, $K_6$ and $K_7$ have?

**b)** How many edge-disjoint Hamiltonian circuits do $K_7$ and $K_9$ have?

**c)** How many Hamiltonian circuits do $K_{3,3}$ and $K_{4,4}$ have?

**d)** How many cycles (of any length) do $K_4$ and $K_5$ have?

**e)** How many fundamental circuits do $K_5$ and the Petersen graph have?

---

### **Exercise 4.6 — Applications**

**a)** *(TSP.)* Four cities have distances $AB = 10$, $AC = 15$, $AD = 20$, $BC = 35$, $BD = 25$, $CD = 30$. List all the Hamiltonian circuits with their lengths and find the shortest tour. What does the nearest-neighbour heuristic give starting from $A$?

**b)** *(Round table.)* Nine people dine together at a round table. On how many evenings can they be seated so that nobody sits next to the same person twice? Give the seatings.

---

# **Unit 5 — Line Graphs, Total Graphs and Factorization**

---

### **Exercise 5.1 — Constructing a line graph**
$G$ has vertices $1, 2, 3, 4$ and edges $a = 12$, $b = 23$, $c = 34$, $d = 24$.

**a)** Construct $L(G)$ (give its edges).

**b)** Verify the number of edges of $L(G)$ and the degree of each of its vertices with the formulas.

---

### **Exercise 5.2 — Properties of line graphs**

**a)** Find the number of vertices, the degree of regularity and the number of edges of $L(K_5)$, $L(K_{3,3})$ and $L(P)$, where $P$ is the Petersen graph.

**b)** Identify $L(K_{1,5})$, $L(C_6)$ and $L(P_5)$.

**c)** Which of these graphs are line graphs: $K_{1,3}$, $K_4$, $C_5$?

**d)** Give an example of a non-Eulerian graph whose line graph is Eulerian.

**e)** Find all connected graphs $G$ with $L(G) \cong G$.

---

### **Exercise 5.3 — Total graphs**

**a)** Construct $T(P_3)$, where $P_3$ is the path $1 - 2 - 3$ with edges $a = 12$, $b = 23$. Give its edges and degrees and verify the formulas.

**b)** Find the number of vertices, the degrees and the number of edges of $T(K_3)$, $T(K_4)$, $T(C_5)$ and $T(K_{1,3})$.

**c)** Show that $T(K_3) \cong L(K_4)$.

---

### **Exercise 5.4 — Factorization**

**a)** Construct a 1-factorization of $K_6$.

**b)** Construct a 2-factorization of $K_7$ into Hamiltonian circuits.

**c)** Does $K_5$ have a 1-factor? Does $C_5$? Does $C_6$ have a 1-factorization?

**d)** Give a 1-factorization of $K_{3,3}$.

**e)** How many different 1-factors do $K_6$, $K_8$ and $K_{4,4}$ have?

**f)** The Petersen graph is 3-regular. Does it have a 1-factor? A 2-factor? Is it 1-factorable?

**g)** Can a 4-regular graph with 9 vertices be 1-factorable? 2-factorable?

---

### **Exercise 5.5 — Application**
Six teams play a league in which each pair of teams meets exactly once and every team plays one match per round. How many rounds are needed? Give a complete schedule. What changes with seven teams?

---

# **Unit 6 — Planar Graphs and Coloring**

---

### **Exercise 6.1 — Euler's formula**

**a)** A connected planar graph has 10 vertices, all of degree 3. How many faces does a plane drawing of it have?

**b)** A connected plane graph has 12 edges and 6 faces. How many vertices does it have?

**c)** What is the maximum number of edges of a simple planar graph with 8 vertices? And if it is bipartite?

**d)** A plane graph has 9 vertices, 10 edges and 2 components. How many faces does it have?

**e)** A polyhedron has only pentagonal and hexagonal faces, and exactly three faces meet at each vertex. Prove that it has exactly 12 pentagons.

---

### **Exercise 6.2 — Planar or not?**
Decide whether each graph is planar and justify.

**a)** $K_5$ minus one edge

**b)** $K_6$ minus one edge

**c)** $K_{3,3}$ minus one edge

**d)** $K_{2,5}$

**e)** $Q_3$

**f)** $Q_4$

**g)** The Petersen graph

---

### **Exercise 6.3 — Chromatic number and chromatic index**
Find $\chi(G)$ and $\chi'(G)$ for:

**a)** $C_7$

**b)** $K_{3,4}$

**c)** $K_6$

**d)** $K_7$

**e)** The wheel $W_5$ (a hub joined to every vertex of $C_5$)

**f)** The Petersen graph

---

### **Exercise 6.4 — Scheduling by coloring**
Six exams $A, \dots, F$ must be scheduled. Two exams cannot share a time slot if some student takes both; the conflicts are

$$
AB,\; AC,\; BC,\; BD,\; CD,\; CE,\; DE,\; DF,\; EF.
$$

What is the minimum number of time slots? Give a schedule.

---

### **Exercise 6.5 — Dual graphs**

**a)** The cube $Q_3$ is drawn in the plane. Find the number of vertices, edges and faces of its dual, and the degree of each vertex of the dual. Which graph is it?

**b)** The triangular prism (edges $12, 23, 31, 45, 56, 64, 14, 25, 36$) is drawn in the plane. Describe its dual: number of vertices, edges, faces, and degree sequence.

**c)** Show that $K_4$ is self-dual.

**d)** A plane graph has a bridge. What does the bridge become in the dual?

---

### **Exercise 6.6 — Proofs and the four color theorem**

**a)** Prove that every simple planar graph has a vertex of degree at most 5.

**b)** Using (a), prove that every planar graph is 6-colorable.

**c)** State the four color theorem. Give a planar graph that needs four colors, and explain why $K_5$ is not a counterexample.

---
