
---

# **Graph Theory — Theorems, Algorithms and Methods Compendium**
*Notes for Teoría de Gráficas (MAC, FES Acatlán), Units 1–6 of the syllabus.*

> Spanish terms used in the syllabus appear in *(italics)* next to the English term the first time. Unless stated otherwise, $G = (V, E)$ is a finite graph with $n = |V|$ vertices and $e = |E|$ edges, $d(v)$ is the degree of $v$, $\delta$ and $\Delta$ the minimum and maximum degree.

---

# **Table of Contents**

- [Unit 1 — Introduction](#unit-1--introduction-to-graph-theory)
- [Unit 2 — Algebraic representation](#unit-2--algebraic-representation)
- [Unit 3 — Connectivity](#unit-3--connectivity)
- [Unit 4 — Special graphs: Eulerian and Hamiltonian](#unit-4--special-graphs)
- [Unit 5 — Line graphs, total graphs and factorization](#unit-5--line-graphs-total-graphs-and-factorization)
- [Unit 6 — Planar graphs and coloring](#unit-6--planar-graphs-and-coloring)
- [Quick reference](#quick-reference)
- [Glossary English–Spanish](#glossary-englishspanish)

---

# **Unit 1 — Introduction to Graph Theory**

---

> **Running example.** Many examples in Units 1 and 2 use the **house graph** $H$: vertices $1, \dots, 5$ and edges
> $$e_1 = 12,\quad e_2 = 23,\quad e_3 = 34,\quad e_4 = 41,\quad e_5 = 15,\quad e_6 = 25.$$
> ```
>        5
>       / \
>    e5/   \e6
>     /     \
>    1 ——e1—— 2
>    |         |
>  e4|         |e2
>    |         |
>    4 ——e3—— 3
> ```
> A square $1\,2\,3\,4$ with a "roof" vertex $5$ joined to $1$ and $2$: $n = 5$, $e = 6$.

## **1.1 Graphs, digraphs, multigraphs, pseudographs**

### **Definition 1.1**

A **graph** *(gráfica)* $G = (V, E)$ consists of a nonempty finite set $V$ of **vertices** *(vértices, puntos)* and a set $E$ of **edges** *(líneas, aristas)*, each edge joining an unordered pair of vertices.

| Object | Edges are | Parallel edges | Loops |
|---|---|---|---|
| **Simple graph** *(gráfica simple)* | unordered pairs | no | no |
| **Multigraph** *(multigrafo)* | unordered pairs | yes | no |
| **Pseudograph / general graph** *(seudografo, gráfica general)* | unordered pairs | yes | yes |
| **Digraph** *(digráfica)* | ordered pairs (arcs) | no | no |
| **Multidigraph** *(multidigrafo)* | ordered pairs | yes | no |
| **Pseudodigraph** *(seudodigrafo)* | ordered pairs | yes | yes |

In a digraph the arc $(u, v)$ goes **from** $u$ (tail) **to** $v$ (head). Two arcs are parallel only if they have the same tail and the same head; $(u,v)$ and $(v,u)$ are not parallel.

### **Example 1.2**

Classify each object on $V = \{a, b, c\}$:

1. $E = \{ab, bc, ca\}$: unordered pairs, no repeats, no loops → **simple graph** (the triangle $K_3$).
2. $E = \{ab, ab, bc\}$: the edge $ab$ appears twice (parallel edges), no loops → **multigraph**.
3. $E = \{ab, bc, cc\}$: $cc$ is a loop → **pseudograph** (also called general graph).
4. $E = \{(a,b), (b,a), (b,c)\}$: ordered pairs. $(a,b)$ and $(b,a)$ have opposite directions, so they are **not** parallel → **digraph** (simple).
5. $E = \{(a,b), (a,b), (b,c)\}$: two arcs with the same tail and head → **multidigraph**.

How to decide: first ask *ordered or unordered?* (digraph or graph), then *repeated pairs?* (multi-), then *loops?* (pseudo-).

## **1.2 Incidence and adjacency**

- An edge $e = uv$ is **incident** *(incidente)* with its end vertices $u$ and $v$.
- Two vertices are **adjacent** *(adyacentes)* if an edge joins them.
- Two edges are **adjacent** if they share an end vertex.

Incidence relates a vertex with an edge; adjacency relates two objects of the same kind.

### **Example 1.3**

In the house graph $H$:

- $e_5 = 15$ is incident with vertices $1$ and $5$.
- Vertices $1$ and $2$ are adjacent (edge $e_1$); vertices $1$ and $3$ are **not** adjacent (no edge $13$).
- Edges $e_1 = 12$ and $e_6 = 25$ are adjacent (common vertex $2$); $e_1$ and $e_3 = 34$ are not adjacent.
- The edges incident with vertex $1$ are $e_1, e_4, e_5$.

## **1.3 Degree of a vertex**

The **degree** *(grado)* $d(v)$ is the number of edges incident with $v$, **a loop counting twice**.

- $d(v) = 0$: **isolated** vertex. $d(v) = 1$: **pendant** vertex (leaf).
- In a digraph: **out-degree** $d^+(v)$ (arcs leaving $v$) and **in-degree** $d^-(v)$ (arcs entering $v$).
- **Degree sequence**: the degrees listed in non-increasing order.

### **Example 1.4**

*House graph.* $d(1) = 3$ ($e_1, e_4, e_5$), $d(2) = 3$, $d(3) = 2$, $d(4) = 2$, $d(5) = 2$. Degree sequence: $3, 3, 2, 2, 2$. No isolated or pendant vertices.

*Pseudograph* with edges $ab, ab, bc, cc$: $d(a) = 2$, $d(b) = 3$, $d(c) = 1 + 2 = 3$ (the loop counts twice).

*Digraph* $D$ with arcs $(1,2), (2,1), (2,3), (3,4), (4,3)$:

| $v$ | $d^+(v)$ (out) | $d^-(v)$ (in) |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 1 | 2 |
| 4 | 1 | 1 |
| **sum** | **5** | **5** |

## **1.4 Theorems**

### **Theorem 1.5 (Handshaking lemma — *lema del apretón de manos*)**

$$
\sum_{v \in V} d(v) = 2e.
$$

**Proof.** Each edge contributes exactly 2 to the sum: one for each end (a loop contributes 2 to the same vertex). ∎

For digraphs: $\sum d^+(v) = \sum d^-(v) = e$ (see the table of Example 1.4: both columns add up to $e = 5$).

### **Corollary 1.6 (Odd vertices)**

In every graph the number of vertices of odd degree is **even**.

**Proof.** Split the sum: $\sum_{d(v)\text{ even}} d(v) + \sum_{d(v)\text{ odd}} d(v) = 2e$. The first sum and the total are even, so the second is even. A sum of odd numbers is even only if it has an even number of terms. ∎

### **Corollary 1.7**

A $k$-regular graph on $n$ vertices has $e = \dfrac{nk}{2}$ edges; in particular $nk$ must be even.

### **Example 1.8**

1. *House graph:* $3 + 3 + 2 + 2 + 2 = 12 = 2 \cdot 6$ ✓, and it has two odd vertices ($1$ and $2$): an even number ✓.
2. *Can a graph have degrees $3, 3, 3, 2, 1$?* The sum is $12$, even, so the handshaking lemma does not rule it out (it would have $6$ edges). The number of odd vertices is $4$, even ✓. Possible so far; Havel–Hakimi (below) decides for simple graphs.
3. *Is there a 3-regular graph on 7 vertices?* $nk = 21$ is odd, so **no** (Corollary 1.7).
4. *A graph has 10 edges and every vertex has degree 4. How many vertices?* $4n = 2 \cdot 10$, so $n = 5$ (it is $K_5$).

### **Algorithm 1.9 (Havel–Hakimi)**

A sequence is **graphical** *(gráfica)* if it is the degree sequence of some **simple** graph.

**Theorem.** A non-increasing sequence $d_1 \ge d_2 \ge \dots \ge d_n$ (with $n \ge 2$, $d_1 \ge 1$) is graphical **iff** the sequence obtained by deleting $d_1$ and subtracting 1 from the next $d_1$ terms is graphical.

**Algorithm**

1. Quick checks: the sum must be even and $d_1 \le n - 1$. If either fails: **not graphical**.
2. Sort in non-increasing order.
3. Delete the first term $d_1$ and subtract 1 from each of the next $d_1$ terms.
4. If a negative number appears (or there are fewer than $d_1$ terms left): **not graphical**.
5. If all terms are $0$: **graphical**. Otherwise go to step 2.

To **build** the graph, undo the steps from the last sequence back to the first: each step adds a new vertex joined to the vertices whose degrees were reduced.

### **Example 1.10**

$4, 3, 3, 2, 2$ (sum 14, even).

$$
4,3,3,2,2 \;\to\; 2,2,1,1 \;\to\; 1,0,1 \;\text{(sort: } 1,1,0) \;\to\; 0,0
$$

All zeros: graphical.

### **Example 1.11**

$5, 5, 4, 3, 2, 1$ (sum 20, even; $d_1 = 5 \le n - 1 = 5$, so the quick checks pass).

$$
5,5,4,3,2,1 \;\to\; 4,3,2,1,0 \;\to\; 2,1,0,-1
$$

A negative number appears: **not graphical**. (Intuition: the two vertices of degree 5 must be joined to all the others, so the last vertex would have degree at least 2, not 1.)

And $3, 3, 3, 2, 1$ from Example 1.8: $\;3,3,3,2,1 \to 2,2,1,1 \to 1,0,1 \;(\text{sort } 1,1,0) \to 0,0$: graphical.

## **1.5 Types of edges**

| Type | Definition |
|---|---|
| **Adjacent** *(adyacentes)* | two edges with a common end vertex |
| **Parallel** *(paralelas)* | two or more edges with the same pair of end vertices (same direction, in digraphs) |
| **Loop** *(bucle, lazo)* | an edge whose two ends are the same vertex |
| **In series** *(en serie)* | two adjacent edges whose common vertex has degree exactly 2 |

Merging two edges in series into one (or the reverse, inserting a vertex of degree 2 in an edge, called **subdivision**) does not change planarity; this is used in Kuratowski's theorem (6.4).

### **Example 1.12**

In the house graph, vertex $3$ has degree 2, so $e_2 = 23$ and $e_3 = 34$ are **in series**; the same holds for $e_3, e_4$ (vertex 4) and for $e_5, e_6$ (vertex 5). Edges $e_1$ and $e_5$ are adjacent (vertex 1) but **not** in series, because $d(1) = 3$. Merging $e_5, e_6$ into one edge $12$ would create a pair of **parallel** edges with $e_1$.

## **1.6 Types of graphs**

| Graph | Definition | Key facts |
|---|---|---|
| **Null** *(nula)* $N_n$ | $n$ vertices, no edges | every vertex isolated |
| **Regular** *(regular)* | every vertex has the same degree $k$ | $e = nk/2$ |
| **Complete** *(completa)* $K_n$ | simple, every pair of vertices adjacent | $e = \binom{n}{2}$, $(n-1)$-regular |
| **Cycle** $C_n$ | $n \ge 3$ vertices in a closed chain | 2-regular, $e = n$ |
| **Path** $P_n$ | $n$ vertices in an open chain | $e = n - 1$ |
| **Connected** *(conectada, conexa)* | a path joins every pair of vertices | |
| **Bipartite** *(bipartida)* | $V = X \cup Y$ disjoint, every edge joins $X$ with $Y$ | no odd cycles |
| **Complete bipartite** $K_{m,n}$ | every vertex of $X$ joined to every vertex of $Y$ | $m + n$ vertices, $mn$ edges |
| **Tree** *(árbol)* | connected, no cycles | $e = n - 1$ |
| **Forest** *(bosque)* | no cycles (each component is a tree) | $e = n - k$ with $k$ components |
| **Subgraph** *(subgráfica)* | $H \subseteq G$: $V(H) \subseteq V(G)$, $E(H) \subseteq E(G)$ | |
| **Spanning subgraph** *(subgráfica generadora)* | subgraph with $V(H) = V(G)$ | |
| **Induced subgraph** *(subgráfica inducida)* | chosen vertices and **all** edges of $G$ among them | |
| **Complement** $\overline{G}$ | same vertices; $uv$ is an edge iff it is not an edge of $G$ | $e(G) + e(\overline{G}) = \binom{n}{2}$ |

### **Theorem 1.13 (Bipartite characterization)**

A graph is bipartite **iff** it contains no cycle of odd length.

### **Theorem 1.14 (Characterizations of trees)**

For a graph $T$ with $n$ vertices the following are equivalent:

1. $T$ is connected and has no cycles.
2. $T$ is connected and has $n - 1$ edges.
3. $T$ has no cycles and has $n - 1$ edges.
4. Exactly one path joins every pair of vertices.
5. $T$ is connected and every edge is a bridge.

Every tree with $n \ge 2$ has at least two leaves.

### **Example 1.15 (classifying the house graph)**

| Question | Answer | Why |
|---|---|---|
| Simple? | yes | no loops, no parallel edges |
| Regular? | no | degrees $3, 3, 2, 2, 2$ |
| Complete? | no | $e = 6 < \binom{5}{2} = 10$ |
| Connected? | yes | the square plus the roof reach every vertex |
| Bipartite? | **no** | it has the odd cycle (triangle) $1\,2\,5$ (Theorem 1.13) |
| Tree? | no | $e = 6 \ne n - 1 = 4$ (it has cycles) |

*Complement.* $\overline{H}$ has $10 - 6 = 4$ edges: the pairs of $\{1,\dots,5\}$ that are **not** edges of $H$, namely $13, 24, 35, 45$. They form the path $1 - 3 - 5 - 4 - 2$, so $\overline{H} \cong P_5$: a **tree** (connected, $e = n - 1$), hence bipartite with $X = \{1, 5, 2\}$, $Y = \{3, 4\}$.

*Subgraphs.* Deleting $e_5$ and $e_6$ gives a spanning subgraph (all 5 vertices kept; vertex 5 becomes isolated). The subgraph **induced** by $\{1, 2, 5\}$ must contain all the edges of $H$ among these vertices: $e_1, e_5, e_6$, the triangle $K_3$.

## **1.7 Isomorphism**

### **Definition 1.16**

$G$ and $H$ are **isomorphic** *(isomorfas)*, $G \cong H$, if there is a bijection $f\colon V(G) \to V(H)$ such that $uv \in E(G) \iff f(u)f(v) \in E(H)$.

**Invariants** (properties that isomorphic graphs must share):

- number of vertices and of edges,
- degree sequence,
- number of components, connectivity,
- number of cycles of each length (in particular triangles), girth,
- being bipartite, planar, Eulerian, Hamiltonian,
- chromatic number.

**Method**

- To show $G \not\cong H$: find **one** invariant that differs.
- To show $G \cong H$: give the bijection explicitly and check that it preserves **all** edges (comparing invariants is not a proof).
- Useful trick: $G \cong H \iff \overline{G} \cong \overline{H}$; work with complements when the graphs have many edges.

A graph is **self-complementary** if $G \cong \overline{G}$; then $e = \frac{1}{2}\binom{n}{2}$, which forces $n \equiv 0$ or $1 \pmod 4$.

**Recommended order of checks** (cheapest first): $n$ and $e$ → degree sequence → connected? → triangles / short cycles → bipartite? Only if everything agrees, look for the bijection, matching vertices of equal degree whose neighbors also have matching degrees.

### **Example 1.17 (not isomorphic)**

$G = C_6$ (a hexagon) and $H = $ two disjoint triangles. Both have $n = 6$, $e = 6$ and degree sequence $2,2,2,2,2,2$, so the first checks agree. But:

- $G$ is connected and $H$ has 2 components, **or**
- $H$ has triangles and $G$ has none.

One differing invariant is enough: $G \not\cong H$.

### **Example 1.18 (isomorphic)**

$G = C_5$ with edges $12, 23, 34, 45, 51$, and $H$ on $\{a, b, c, d, e\}$ with edges $ac, ce, eb, bd, da$ (a five-pointed star). Both are 2-regular with 5 vertices and 5 edges, connected, with no triangles. Follow the edges of $H$ as a closed walk: $a \to c \to e \to b \to d \to a$. Map $G$'s cycle onto it:

$$
f(1) = a,\quad f(2) = c,\quad f(3) = e,\quad f(4) = b,\quad f(5) = d.
$$

Check **every** edge:

| Edge of $G$ | Image | In $E(H)$? |
|---|---|---|
| $12$ | $ac$ | ✓ |
| $23$ | $ce$ | ✓ |
| $34$ | $eb$ | ✓ |
| $45$ | $bd$ | ✓ |
| $51$ | $da$ | ✓ |

$f$ is a bijection and preserves all 5 edges (and $e(G) = e(H)$, so non-edges are preserved too): $G \cong H$. In fact $H = \overline{C_5}$, so $C_5$ is self-complementary ($n = 5 \equiv 1 \pmod 4$ ✓).

## **1.8 Walks, paths and circuits**

A sequence $v_0, e_1, v_1, e_2, \dots, e_k, v_k$ where each $e_i$ joins $v_{i-1}$ and $v_i$. Its **length** is the number of edges $k$. It is **closed** *(cerrado)* if $v_0 = v_k$ and **open** *(abierto)* otherwise.

| Name used here | Repeated edges | Repeated vertices | Closed? |
|---|---|---|---|
| **Walk** (edge sequence) | allowed | allowed | either |
| **Trail** | no | allowed | either |
| **Path** *(trayectoria)* | no | no | open |
| **Circuit** (closed trail) | no | allowed | closed |
| **Cycle** *(circuito, ciclo)* | no | no (only $v_0 = v_k$) | closed |

> **Warning about names.** Authors disagree. In Deo's book, which the syllabus follows closely, a **walk** *(paseo)* is what is called *trail* here (no repeated edges, open or closed), a **path** *(trayectoria)* has no repeated vertices, and a **circuit** *(circuito)* is a closed walk with no repeated vertices, i.e. the *cycle* of this table. Check which convention your professor uses.

In a digraph the same notions are **directed** when every arc is traversed from tail to head, and **undirected** (semi-walk, semi-path) when directions are ignored.

### **Theorem 1.19**

1. Every $u$–$v$ walk contains a $u$–$v$ path.
2. If $\delta(G) \ge 2$ then $G$ contains a cycle.
3. A simple graph with $n$ vertices and $k$ components has at most $\dfrac{(n-k)(n-k+1)}{2}$ edges.

The **distance** $d(u,v)$ is the length of a shortest $u$–$v$ path; the **girth** is the length of a shortest cycle.

### **Example 1.20**

Classify each sequence of vertices in the house graph (check repeated **edges** first, then repeated **vertices**):

| Sequence | Edges used | Repeated edge? | Repeated vertex? | Type (length) |
|---|---|---|---|---|
| $5,1,2,5,1$ | $e_5, e_1, e_6, e_5$ | yes ($e_5$) | yes | walk (4) |
| $5,1,2,3,4,1$ | $e_5, e_1, e_2, e_3, e_4$ | no | yes ($1$) | trail, open (5) |
| $3,2,1,5$ | $e_2, e_1, e_5$ | no | no | path (3) |
| $1,2,3,4,1$ | $e_1, e_2, e_3, e_4$ | no | only start = end | cycle (4) |
| $1,2,5,1$ | $e_1, e_6, e_5$ | no | only start = end | cycle (3) |

Also: $d(3, 5) = 2$ (path $3, 2, 5$), and the girth of $H$ is $3$ (the triangle $1\,2\,5$). Since $\delta(H) = 2$, Theorem 1.19(2) guarantees a cycle ✓. The trail $5,1,2,3,4,1$ contains the path $5, 1$ from $5$ to $1$ (Theorem 1.19(1): cut out the closed part $1,2,3,4,1$).

---

# **Unit 2 — Algebraic Representation**

---

## **2.1 Adjacency matrix**

### **Definition 2.1**

For vertices $v_1, \dots, v_n$, the **adjacency matrix** *(matriz de adyacencia)* is the $n \times n$ matrix $A = [a_{ij}]$ with

$$
a_{ij} = \text{number of edges joining } v_i \text{ and } v_j
$$

(for digraphs: number of arcs **from** $v_i$ **to** $v_j$). A loop at $v_i$ is recorded on the diagonal, $a_{ii} = $ number of loops at $v_i$ (some books write 2 per loop: check your professor's convention).

**Properties (simple undirected graph)**

- $A$ is symmetric, with entries 0/1 and zero diagonal.
- Row sum $i$ = column sum $i$ = $d(v_i)$.
- For digraphs: row sum = out-degree, column sum = in-degree; $A$ need not be symmetric.
- Relabeling the vertices replaces $A$ by $P^{T}AP$ with $P$ a permutation matrix: $G \cong H$ iff their matrices are related this way.

### **Theorem 2.2 (Powers of the adjacency matrix)**

The entry $(i,j)$ of $A^k$ is the number of walks of length $k$ from $v_i$ to $v_j$ (directed walks, in a digraph).

**Proof (induction).** True for $k = 1$. A walk of length $k + 1$ from $v_i$ to $v_j$ is a walk of length $k$ from $v_i$ to some $v_m$ followed by an edge $v_mv_j$: $\sum_m (A^k)_{im}a_{mj} = (A^{k+1})_{ij}$. ∎

**Consequences (simple graph)**

- $(A^2)_{ii} = d(v_i)$ and $\operatorname{tr}(A^2) = 2e$.
- $(A^3)_{ii} = 2 \times$ (number of triangles through $v_i$); number of triangles $= \dfrac{\operatorname{tr}(A^3)}{6}$.
- $d(v_i, v_j)$ is the smallest $k$ with $(A^k)_{ij} \ne 0$.
- $G$ is connected iff $(I + A)^{n-1}$ has no zero entry.

### **Example 2.3**

For the house graph (rows and columns in the order $1, 2, 3, 4, 5$): $a_{ij} = 1$ exactly for the pairs $12, 23, 34, 41, 15, 25$ (and their mirror images).

$$
A = \begin{pmatrix}
0 & 1 & 0 & 1 & 1 \\
1 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 1 & 0 \\
1 & 0 & 1 & 0 & 0 \\
1 & 1 & 0 & 0 & 0
\end{pmatrix},\qquad
A^2 = \begin{pmatrix}
3 & 1 & 2 & 0 & 1 \\
1 & 3 & 0 & 2 & 1 \\
2 & 0 & 2 & 0 & 1 \\
0 & 2 & 0 & 2 & 1 \\
1 & 1 & 1 & 1 & 2
\end{pmatrix},\qquad
A^3 = \begin{pmatrix}
2 & 6 & 1 & 5 & 4 \\
6 & 2 & 5 & 1 & 4 \\
1 & 5 & 0 & 4 & 2 \\
5 & 1 & 4 & 0 & 2 \\
4 & 4 & 2 & 2 & 2
\end{pmatrix}.
$$

*How to compute one entry:* $(A^2)_{13}$ = row 1 of $A$ times column 3 of $A$ $= 0\cdot0 + 1\cdot1 + 0\cdot0 + 1\cdot1 + 1\cdot0 = 2$.

**Reading the matrices**

- Row sums of $A$: $3, 3, 2, 2, 2$ = the degrees ✓. Diagonal of $A^2$: $3, 3, 2, 2, 2$ = the degrees again, and $\operatorname{tr}(A^2) = 12 = 2e$ ✓.
- $(A^2)_{13} = 2$: two walks of length 2 from 1 to 3, namely $1,2,3$ and $1,4,3$. Since $a_{13} = 0$, $d(1,3) = 2$.
- $(A^2)_{14} = 0$: no walk of length 2 from 1 to 4 (but $a_{14} = 1$, they are adjacent).
- $(A^3)_{12} = 6$: the walks of length 3 from 1 to 2 are $1,2,1,2$; $1,4,1,2$; $1,5,1,2$; $1,2,3,2$; $1,4,3,2$; $1,2,5,2$.
- $\operatorname{tr}(A^3) = 2+2+0+0+2 = 6$, so the number of triangles is $6/6 = 1$ (the triangle $1\,2\,5$). $(A^3)_{33} = 0$: vertex 3 lies on no triangle.

## **2.2 Incidence matrix**

### **Definition 2.4**

For vertices $v_1, \dots, v_n$ and edges $e_1, \dots, e_m$, the **incidence matrix** *(matriz de incidencia)* is the $n \times m$ matrix $M = [m_{ij}]$:

- Undirected: $m_{ij} = 1$ if $v_i$ is an end of $e_j$, $0$ otherwise (a loop is usually recorded as 2).
- Directed: $m_{ij} = +1$ if $e_j$ leaves $v_i$, $-1$ if $e_j$ enters $v_i$, $0$ otherwise.

**Properties (no loops)**

- Every column has exactly two nonzero entries (two 1's; or one $+1$ and one $-1$).
- Row sum $i$ = $d(v_i)$ (undirected).
- Parallel edges give identical columns; a pendant vertex gives a row with a single 1.
- $MM^{T} = D + A$ (undirected), where $D$ is the diagonal matrix of degrees.
- **Rank:** over $\mathbb{Z}_2$ (and for the directed version, over $\mathbb{R}$) the rank is $n - k$, with $k$ the number of components. A connected graph has rank $n - 1$: deleting any one row gives the **reduced incidence matrix**.

### **Example 2.5**

House graph. Rows = vertices, columns = edges; column $e_j$ has a 1 in the rows of the two ends of $e_j$:

$$
M = \begin{array}{c|cccccc}
 & e_1 & e_2 & e_3 & e_4 & e_5 & e_6 \\ \hline
1 & 1 & 0 & 0 & 1 & 1 & 0 \\
2 & 1 & 1 & 0 & 0 & 0 & 1 \\
3 & 0 & 1 & 1 & 0 & 0 & 0 \\
4 & 0 & 0 & 1 & 1 & 0 & 0 \\
5 & 0 & 0 & 0 & 0 & 1 & 1
\end{array}
$$

- Each column has exactly two 1's (no loops); all columns are different (no parallel edges).
- Row sums $3, 3, 2, 2, 2$: the degrees.
- $MM^{T}$: diagonal $= 3, 3, 2, 2, 2$ (degrees, $D$) and off-diagonal entries $= A$. For instance $(MM^T)_{12}$ = row 1 · row 2 $= 1$ (they share one edge, $e_1$).
- The graph is connected, so $\operatorname{rank}_{\mathbb{Z}_2} M = n - 1 = 4$: adding all 5 rows mod 2 gives the zero row (each column has two 1's), so the rows are dependent, while any 4 of them are independent.

### **Example 2.6 (digraph)**

Digraph $D$ of Example 1.4 with arcs $a_1 = (1,2)$, $a_2 = (2,1)$, $a_3 = (2,3)$, $a_4 = (3,4)$, $a_5 = (4,3)$: put $+1$ at the tail and $-1$ at the head.

$$
M = \begin{array}{c|ccccc}
 & a_1 & a_2 & a_3 & a_4 & a_5 \\ \hline
1 & +1 & -1 & 0 & 0 & 0 \\
2 & -1 & +1 & +1 & 0 & 0 \\
3 & 0 & 0 & -1 & +1 & -1 \\
4 & 0 & 0 & 0 & -1 & +1
\end{array}
$$

Each column adds up to $0$. In row $i$, the number of $+1$'s is $d^+(v_i)$ and the number of $-1$'s is $d^-(v_i)$: row 2 has two $+1$ and one $-1$, so $d^+(2) = 2$, $d^-(2) = 1$, as in Example 1.4.

### **Classifying a graph from its matrices**

| What you see | In $A$ | In $M$ |
|---|---|---|
| Directed? | $A$ **not** symmetric | entries $\pm 1$ |
| Loops? | nonzero diagonal entry | a column with a single nonzero entry (or a 2) |
| Parallel edges? | an entry $\ge 2$ | two identical columns |
| Simple? | symmetric, 0/1, zero diagonal | 0/1, two 1's per column, no repeated columns |
| Number of vertices / edges | $n$ = size; $e$ = (sum of entries off the diagonal)/2 + loops | $n$ = rows; $e$ = columns |
| Degrees | row sums (+ loops counted twice) | row sums (undirected) |
| Regular? | all row sums equal | all row sums equal |
| Complete? | all off-diagonal entries 1 | $e = \binom{n}{2}$ and simple |
| Isolated vertex? | a zero row | a zero row |
| Connected? | $(I+A)^{n-1}$ has no zeros; or no reordering gives a block-diagonal $A$ | $\operatorname{rank}_{\mathbb{Z}_2} M = n - 1$ |
| Bipartite? | vertices can be reordered so that $A = \begin{pmatrix} 0 & B \\ B^T & 0\end{pmatrix}$ | 2-color the rows so each column joins two colors |
| Tree? | connected and $e = n - 1$ | connected and $m = n - 1$ |

### **Example 2.7 (classify from $A$)**

$$
A = \begin{pmatrix}
0 & 2 & 1 & 0 \\
2 & 0 & 1 & 0 \\
1 & 1 & 1 & 1 \\
0 & 0 & 1 & 0
\end{pmatrix}
$$

1. **Directed?** $A = A^T$: undirected.
2. **Loops?** $a_{33} = 1$: one loop at $v_3$.
3. **Parallel edges?** $a_{12} = 2$: two edges join $v_1$ and $v_2$.
4. **Type:** loops and parallel edges → **pseudograph** (general graph).
5. **Edges:** above the diagonal $a_{12} + a_{13} + a_{23} + a_{34} = 2 + 1 + 1 + 1 = 5$, plus 1 loop: $e = 6$.
6. **Degrees** (loop counts twice): $d(v_1) = 2 + 1 = 3$, $d(v_2) = 3$, $d(v_3) = 1 + 1 + 1 + 2 = 5$, $d(v_4) = 1$. Check: $3 + 3 + 5 + 1 = 12 = 2e$ ✓. Not regular; $v_4$ is pendant.
7. **Connected?** $v_4 - v_3$, and $v_3$ is adjacent to $v_1$ and $v_2$: every vertex reaches $v_3$, so yes.
8. **Bipartite?** $a_{12}, a_{23}, a_{13} \ne 0$: triangle $v_1 v_2 v_3$ (odd cycle). Also, a loop alone already rules out bipartite. **No.**

**Answer:** a connected pseudograph with 4 vertices and 6 edges, degree sequence $5, 3, 3, 1$; not regular, not bipartite, not a tree.

### **Example 2.8 (classify from $M$)**

$$
M = \begin{array}{c|cccc}
 & e_1 & e_2 & e_3 & e_4 \\ \hline
v_1 & 1 & 1 & 0 & 0 \\
v_2 & 1 & 0 & 1 & 1 \\
v_3 & 0 & 1 & 0 & 0 \\
v_4 & 0 & 0 & 1 & 0 \\
v_5 & 0 & 0 & 0 & 1
\end{array}
$$

1. **Read the edges** from the columns: $e_1 = v_1v_2$, $e_2 = v_1v_3$, $e_3 = v_2v_4$, $e_4 = v_2v_5$.
2. Entries 0/1, two 1's per column (no loops), no repeated columns (no parallel edges): **simple, undirected**.
3. $n = 5$ rows, $m = 4$ columns. Degrees (row sums): $2, 3, 1, 1, 1$. Not regular; $v_3, v_4, v_5$ are pendant.
4. **Connected?** From $v_1$: $v_2, v_3$ ($e_1, e_2$); from $v_2$: $v_4, v_5$ ($e_3, e_4$). All 5 vertices reached: connected.
5. **Tree:** connected and $m = n - 1 = 4$ → **tree** (Theorem 1.14).
6. **Bipartite:** every tree is (no cycles at all). Color by parity of the distance from $v_1$: $X = \{v_1, v_4, v_5\}$, $Y = \{v_2, v_3\}$. Check each column: $e_1 = v_1v_2$ ($X$–$Y$), $e_2 = v_1v_3$ ($X$–$Y$), $e_3 = v_2v_4$ ($Y$–$X$), $e_4 = v_2v_5$ ($Y$–$X$) ✓.

**Answer:** a simple tree with 5 vertices; bipartite, not complete bipartite ($v_3v_4$ is missing).

## **2.3 Accessibility (reachability) matrix**

### **Definition 2.9**

The **accessibility matrix** *(matriz de accesibilidad)* $R = [r_{ij}]$ has $r_{ij} = 1$ if there is a (directed) walk from $v_i$ to $v_j$, including the trivial one from $v_i$ to itself, and $0$ otherwise.

**Computation.** A path never needs more than $n - 1$ edges, so

$$
R = \operatorname{bool}\left(I + A + A^2 + \cdots + A^{n-1}\right) = \operatorname{bool}\left((I + A)^{n-1}\right),
$$

where $\operatorname{bool}$ replaces every nonzero entry by 1. (Some texts omit $I$ and use $A + \cdots + A^{n}$; then $r_{ii} = 1$ only if $v_i$ lies on a closed walk.)

**Warshall's algorithm** computes $R$ in $O(n^3)$: for $k = 1, \dots, n$, set $r_{ij} \leftarrow r_{ij} \lor (r_{ik} \land r_{kj})$.

**Reading $R$**

- Undirected: $G$ is connected iff $R$ is all 1's; equal rows identify the components.
- Directed: $D$ is **strongly connected** iff $R$ is all 1's. $v_i$ and $v_j$ are in the same **strong component** iff $r_{ij} = r_{ji} = 1$, i.e. the strong components are read from $R \circ R^{T}$ (entrywise product).

### **Example 2.10**

Digraph $D$ of Example 1.4: arcs $(1,2), (2,1), (2,3), (3,4), (4,3)$, so $n = 4$.

$$
A = \begin{pmatrix}
0 & 1 & 0 & 0 \\
1 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
0 & 0 & 1 & 0
\end{pmatrix},\qquad
(I + A)^2 = \begin{pmatrix}
2 & 2 & 1 & 0 \\
2 & 2 & 2 & 1 \\
0 & 0 & 2 & 2 \\
0 & 0 & 2 & 2
\end{pmatrix}
$$

$(I+A)^3$ has the same zero pattern as $(I+A)^2$ except that the entry $(1,4)$ becomes nonzero ($1 \to 2 \to 3 \to 4$ needs 3 arcs):

$$
R = \operatorname{bool}\left((I+A)^3\right) = \begin{pmatrix}
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 \\
0 & 0 & 1 & 1 \\
0 & 0 & 1 & 1
\end{pmatrix},\qquad
R \circ R^T = \begin{pmatrix}
1 & 1 & 0 & 0 \\
1 & 1 & 0 & 0 \\
0 & 0 & 1 & 1 \\
0 & 0 & 1 & 1
\end{pmatrix}.
$$

- $R$ has zeros, so $D$ is **not** strongly connected: from 3 or 4 you can never get back to 1 or 2.
- Ignoring directions every vertex is reached, so $D$ is **weakly connected**.
- Strong components (blocks of 1's in $R \circ R^T$): $\{1, 2\}$ and $\{3, 4\}$.

## **2.4 Circuit matrix**

### **Definition 2.11**

List all the cycles $C_1, \dots, C_q$ of $G$ and its edges $e_1, \dots, e_m$. The **circuit matrix** *(matriz circuito)* is the $q \times m$ matrix $B = [b_{ij}]$ with $b_{ij} = 1$ if $e_j$ belongs to $C_i$ and $0$ otherwise.

**Properties**

- A column of zeros corresponds to an edge in no cycle, i.e. a bridge.
- Each row is the edge set of a cycle; the number of 1's is its length.
- **Orthogonality:** with the incidence matrix $M$ (same edge order), $MB^{T} \equiv 0 \pmod 2$. (A cycle uses 0 or 2 of the edges at each vertex.)
- **Rank** over $\mathbb{Z}_2$: $\mu = e - n + k$, the **circuit rank** (cyclomatic number). For connected $G$: $\mu = e - n + 1$.

### **Example 2.12**

The house graph has exactly three cycles:

- $C_1$: the square $1,2,3,4,1$ $= \{e_1, e_2, e_3, e_4\}$,
- $C_2$: the triangle $1,2,5,1$ $= \{e_1, e_5, e_6\}$,
- $C_3$: the outer pentagon $1,5,2,3,4,1$ $= \{e_2, e_3, e_4, e_5, e_6\}$.

$$
B = \begin{array}{c|cccccc}
 & e_1 & e_2 & e_3 & e_4 & e_5 & e_6 \\ \hline
C_1 & 1 & 1 & 1 & 1 & 0 & 0 \\
C_2 & 1 & 0 & 0 & 0 & 1 & 1 \\
C_3 & 0 & 1 & 1 & 1 & 1 & 1
\end{array}
$$

- No zero column: no bridges.
- $C_1 + C_2 \pmod 2 = (0,1,1,1,1,1) = C_3$, so the rank over $\mathbb{Z}_2$ is $2 = e - n + 1 = 6 - 5 + 1$ ✓.
- Orthogonality, e.g. row 1 of $M$ (vertex 1, edges $e_1, e_4, e_5$) against $C_1$: $1 + 1 + 0 = 2 \equiv 0$ ✓. Every vertex meets every cycle in 0 or 2 edges.

### **Fundamental circuits**

Let $T$ be a spanning tree of a connected graph. The $e - n + 1$ edges not in $T$ are **chords** *(cuerdas)*. Adding one chord to $T$ creates exactly one cycle: a **fundamental circuit**. The matrix $B_f$ of the $\mu$ fundamental circuits, with chord columns first, has the form

$$
B_f = \left[\, I_{\mu} \mid B_t \,\right]
$$

and every cycle of $G$ is a mod-2 sum (symmetric difference) of fundamental circuits.

**How to build $B_f$, step by step**

1. **Choose a spanning tree $T$**: $n - 1$ edges that connect all vertices without forming a cycle. (Any one works; different trees give different $B_f$.)
2. **List the chords**: the $\mu = e - n + 1$ edges **not** in $T$.
3. **For each chord $c = uv$**: find the unique path from $u$ to $v$ **inside $T$**. The fundamental circuit of $c$ is $c$ plus that path.
4. **Order the columns**: chords first (in the same order as the rows), then the tree edges.
5. **Write one row per chord**: 1 in the columns of the edges of its fundamental circuit. Each circuit contains its own chord and no other chord, so the left block is automatically the identity $I_\mu$; the right block $B_t$ says which tree edges each circuit uses.

### **Example 2.13**

House graph ($n = 5$, $e = 6$, so $\mu = 2$ chords).

1. **Tree:** $T = \{e_1, e_2, e_3, e_5\} = \{12, 23, 34, 15\}$. It has $4 = n - 1$ edges, reaches all 5 vertices ($4 - 3 - 2 - 1 - 5$) and has no cycle ✓.
2. **Chords:** the edges not in $T$: $e_4 = 41$ and $e_6 = 25$.
3. **Fundamental circuits:**
   - Chord $e_4 = 41$: path from 4 to 1 in $T$ is $4 \xrightarrow{e_3} 3 \xrightarrow{e_2} 2 \xrightarrow{e_1} 1$. Circuit: $\{e_4, e_3, e_2, e_1\}$ (the square).
   - Chord $e_6 = 25$: path from 2 to 5 in $T$ is $2 \xrightarrow{e_1} 1 \xrightarrow{e_5} 5$. Circuit: $\{e_6, e_1, e_5\}$ (the triangle).
4. **Columns:** chords $e_4, e_6$, then tree edges $e_1, e_2, e_3, e_5$.
5. **Matrix:**

$$
B_f = \begin{array}{c|cc|cccc}
 & e_4 & e_6 & e_1 & e_2 & e_3 & e_5 \\ \hline
C(e_4) & 1 & 0 & 1 & 1 & 1 & 0 \\
C(e_6) & 0 & 1 & 1 & 0 & 0 & 1
\end{array}
= \left[\, I_2 \mid B_t \,\right],\qquad
B_t = \begin{pmatrix} 1 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}.
$$

**Getting the remaining cycle.** Add the two rows mod 2 (an edge in both rows cancels):

$$
C(e_4) + C(e_6) = (1, 1 \mid 0, 1, 1, 1) = \{e_4, e_6, e_2, e_3, e_5\},
$$

the pentagon $C_3$ of Example 2.12. So the 2 fundamental circuits generate all 3 cycles. $B_f$ has rank 2 because of the identity block, which proves $\operatorname{rank} B \ge \mu$.

*Another tree gives another $B_f$:* with $T' = \{e_2, e_3, e_4, e_5\}$ the chords are $e_1, e_6$, with circuits $\{e_1, e_2, e_3, e_4\}$ (square) and $\{e_6, e_2, e_3, e_4, e_5\}$ (pentagon). The triangle is then their sum.

## **2.5 Path matrix**

### **Definition 2.14**

For two fixed vertices $x, y$, list all the $x$–$y$ paths $p_1, \dots, p_r$. The **path matrix** *(matriz trayectoria)* $P(x,y) = [p_{ij}]$ is the $r \times m$ matrix with $p_{ij} = 1$ if $e_j$ lies on path $p_i$ and $0$ otherwise.

**Properties**

- A column of zeros: the edge lies on no $x$–$y$ path.
- A column of ones: the edge lies on **every** $x$–$y$ path (removing it disconnects $x$ from $y$).
- No two rows are equal.
- The mod-2 sum of two rows is a cycle or an edge-disjoint union of cycles.
- $M\,P(x,y)^{T} \equiv N \pmod 2$, where $N$ has 1's in rows $x$ and $y$ and 0's elsewhere (inner vertices of a path have 2 path edges; the ends have 1).

### **Example 2.15**

House graph, $P(3, 5)$. The paths from 3 to 5 (no repeated vertices) are:

- $p_1$: $3, 2, 5$ $= \{e_2, e_6\}$
- $p_2$: $3, 2, 1, 5$ $= \{e_2, e_1, e_5\}$
- $p_3$: $3, 4, 1, 5$ $= \{e_3, e_4, e_5\}$
- $p_4$: $3, 4, 1, 2, 5$ $= \{e_3, e_4, e_1, e_6\}$

$$
P(3,5) = \begin{array}{c|cccccc}
 & e_1 & e_2 & e_3 & e_4 & e_5 & e_6 \\ \hline
p_1 & 0 & 1 & 0 & 0 & 0 & 1 \\
p_2 & 1 & 1 & 0 & 0 & 1 & 0 \\
p_3 & 0 & 0 & 1 & 1 & 1 & 0 \\
p_4 & 1 & 0 & 1 & 1 & 0 & 1
\end{array}
$$

- No zero column: every edge lies on some 3–5 path. No column of ones: no single edge separates 3 from 5.
- $p_1 + p_2 \pmod 2 = (1, 0, 0, 0, 1, 1) = \{e_1, e_5, e_6\}$: the triangle ✓.
- $p_1 + p_3 \pmod 2 = (0, 1, 1, 1, 1, 1)$: the pentagon ✓.

## **2.6 Applications with software**

```python
import numpy as np
import networkx as nx

G = nx.Graph([(1, 2), (2, 3), (3, 4), (4, 1), (1, 5), (2, 5)])   # house graph
nodes = sorted(G)

A = nx.to_numpy_array(G, nodelist=nodes, dtype=int)     # adjacency
M = nx.incidence_matrix(G, nodelist=nodes).toarray()    # incidence (oriented=True for digraphs)

A3 = np.linalg.matrix_power(A, 3)        # walks of length 3
triangles = np.trace(A3) // 6            # 1

n = len(nodes)
R = (np.linalg.matrix_power(np.eye(n, dtype=int) + A, n - 1) > 0).astype(int)   # accessibility

nx.cycle_basis(G)                        # a set of fundamental circuits
list(nx.all_simple_paths(G, 3, 5))       # rows of the path matrix P(3,5)
```

In Excel: `=MMULT(A; A)` gives $A^2$ for a range `A`; apply `=--(range>0)` to obtain the boolean matrix.

---


# **Unit 3 — Connectivity**

---

> From here on, worked examples are numbered by section (Example 3.4.1 is the first example of Section 3.4), so that the theorem numbers do not change. Several examples reuse the **house graph** $H$ of Units 1–2 (square $1\,2\,3\,4$ plus vertex 5 joined to 1 and 2). No example repeats a problem of the exercise file.

## **3.1 Connection**

$G$ is **connected** if every pair of vertices is joined by a path. A **component** *(componente)* is a maximal connected subgraph; $k(G)$ denotes the number of components.

### **3.1.1 Cut edges (bridges)**

An edge is a **bridge** *(línea de corte, puente)* if deleting it increases the number of components.

**Theorem 3.1.** An edge is a bridge **iff** it lies on no cycle.

A **cut set** (edge cut) is a minimal set of edges whose removal disconnects the graph; a bridge is a cut set with one edge.

### **3.1.2 Articulation points (cut vertices)**

A vertex is a **cut vertex** *(punto de articulación, vértice de corte)* if deleting it (with its incident edges) increases the number of components.

**Theorem 3.2.** $v$ is a cut vertex of a connected graph iff there are vertices $u, w \ne v$ such that **every** $u$–$w$ path passes through $v$.

- Every non-pendant end of a bridge is a cut vertex. The converse fails (the centre of a "bow-tie" is a cut vertex with no bridge).
- A leaf is never a cut vertex. Every nontrivial connected graph has at least two vertices that are not cut vertices.

### **3.1.3 Blocks**

A **block** *(bloque)* is a maximal connected subgraph with no cut vertex of its own. Blocks are: bridges (as $K_2$), and maximal 2-connected subgraphs.

- Two blocks share at most one vertex, and that vertex is a cut vertex of $G$.
- Every edge lies in exactly one block; every cycle lies inside one block.

### **3.1.4 Components**

For a simple graph with $n$ vertices, $e$ edges and $k$ components:

$$
n - k \;\le\; e \;\le\; \frac{(n-k)(n-k+1)}{2}.
$$

In particular, if $e > \binom{n-1}{2}$ the graph is connected.

For digraphs: **strongly connected** (directed path both ways between every pair), **unilaterally connected** (in at least one direction), **weakly connected** (the underlying graph is connected).

### **Example 3.1.1 (bridges, cut vertices, blocks)**

$G$: vertices $1, \dots, 7$, edges $12, 23, 34, 41, 13, 45, 56, 57$ (a square with diagonal $13$, a "tail" $45$ and two pendant edges at 5).

```
  1 ——— 2
  | \   |
  |   \ |
  4 ——— 3
  |
  5
 / \
6   7
```

1. **Bridges** (edges on no cycle, Theorem 3.1): $12, 23, 34, 41, 13$ all lie on cycles (e.g. $1,2,3,1$ and $1,3,4,1$). $45$, $56$, $57$ lie on no cycle → **bridges: $45, 56, 57$**.
2. **Cut vertices:** delete each vertex and count components.
   - $G - 4$: $\{1,2,3\}$ and $\{5,6,7\}$ → 2 components → **4 is a cut vertex**.
   - $G - 5$: $\{1,2,3,4\}$, $\{6\}$, $\{7\}$ → 3 components → **5 is a cut vertex**.
   - $G - 1$, $G - 2$, $G - 3$: still connected (the square with diagonal has no cut vertex). $6, 7$ are leaves: never cut vertices.
3. **Blocks:** $B_1 = \{1,2,3,4\}$ with its 5 edges (2-connected), and the three bridges as $K_2$'s: $B_2 = 45$, $B_3 = 56$, $B_4 = 57$. Blocks meet only at cut vertices: $B_1 \cap B_2 = \{4\}$, $B_2 \cap B_3 = B_3 \cap B_4 = \{5\}$ ✓.
4. **Connectivity:** $\kappa = 1$ (vertex 4), $\lambda = 1$ (bridge 45), $\delta = 1$ (leaves 6, 7): $\kappa = \lambda = \delta = 1$.

### **Example 3.1.2 (counting bound)**

A simple graph has 10 vertices and 37 edges. Must it be connected? With $k = 2$ components the upper bound is $\frac{(n-k)(n-k+1)}{2} = \frac{8 \cdot 9}{2} = 36 < 37$, so 2 or more components are impossible: **yes, it is connected** (equivalently $37 > \binom{9}{2} = 36$). With 36 edges it could be $K_9$ plus an isolated vertex.

### **3.1.5 $n$-connected graphs**

- **Vertex connectivity** $\kappa(G)$: minimum number of vertices whose removal disconnects $G$ or leaves a single vertex. ($\kappa(K_n) = n - 1$.)
- **Edge connectivity** $\lambda(G)$: minimum number of edges whose removal disconnects $G$.
- $G$ is **$k$-connected** *(k-conexa)* if $\kappa(G) \ge k$, and **$k$-edge-connected** if $\lambda(G) \ge k$.

### **Theorem 3.3 (Whitney's inequality)**

$$
\kappa(G) \le \lambda(G) \le \delta(G).
$$

Also $\lambda \le \left\lfloor \dfrac{2e}{n} \right\rfloor$, so a $k$-connected graph has at least $\left\lceil \dfrac{kn}{2} \right\rceil$ edges.

| Graph | $\kappa$ | $\lambda$ | $\delta$ |
|---|---|---|---|
| $K_n$ | $n-1$ | $n-1$ | $n-1$ |
| $C_n$ | 2 | 2 | 2 |
| tree ($n \ge 2$) | 1 | 1 | 1 |
| $K_{m,n}$, $m \le n$ | $m$ | $m$ | $m$ |
| $Q_k$ (hypercube) | $k$ | $k$ | $k$ |
| Petersen | 3 | 3 | 3 |

### **Example 3.1.3 ($\kappa$, $\lambda$, $\delta$ can differ)**

1. **Bow-tie** (two triangles sharing vertex $c$): deleting $c$ disconnects it, so $\kappa = 1$. No single edge disconnects it (every edge is on a triangle), but deleting the two edges of one triangle at $c$ does: $\lambda = 2$. $\delta = 2$. So $\kappa = 1 < \lambda = 2 = \delta$.
2. **Two $K_4$ joined by two edges:** $K_4$ on $\{1,2,3,4\}$, $K_4$ on $\{5,6,7,8\}$, plus edges $15$ and $26$.
   - $\delta = 3$ (vertices 3, 4, 7, 8).
   - Deleting the vertices $\{1, 2\}$ disconnects: $\kappa \le 2$; no single vertex does (at least one of the cross edges $15$, $26$ survives): $\kappa = 2$.
   - Deleting the edges $\{15, 26\}$ disconnects: $\lambda \le 2$; no single edge does: $\lambda = 2$.
   - So $\kappa = \lambda = 2 < \delta = 3$: high minimum degree does not guarantee high connectivity.

### **Theorem 3.4 (Whitney, 2-connected graphs)**

A graph with $n \ge 3$ is 2-connected iff every two vertices lie on a common cycle.

### **Theorem 3.5 (Menger)**

Let $u, v$ be non-adjacent vertices. The maximum number of **internally disjoint** $u$–$v$ paths equals the minimum number of vertices whose removal separates $u$ from $v$.

*Edge version:* the maximum number of edge-disjoint $u$–$v$ paths equals the minimum number of edges separating $u$ from $v$.

*Global version:* $G$ is $k$-connected iff every pair of vertices is joined by $k$ internally disjoint paths.

**How to use it in exercises.** Exhibit $k$ disjoint paths (so the maximum is $\ge k$) and a separating set of $k$ vertices (so it is $\le k$). Both together prove the value is $k$.

### **Example 3.1.4 (Menger)**

In graph 2 of Example 3.1.3, take $u = 3$ and $v = 7$ (non-adjacent).

- **Two internally disjoint paths:** $3, 1, 5, 7$ and $3, 2, 6, 7$ (no common inner vertex). So the maximum is $\ge 2$.
- **A separating set of 2 vertices:** $\{1, 2\}$ (every path from the left $K_4$ to the right one starts with edge $15$ or $26$). So the maximum is $\le 2$.

By Menger, exactly **2** internally disjoint $3$–$7$ paths. Edge version: $\{15, 26\}$ separates them and the two paths above are edge-disjoint, so the maximum number of edge-disjoint paths is also 2.

## **3.2 Hall's marriage theorem**

A **matching** *(apareamiento, emparejamiento)* is a set of edges with no common vertices. In a bipartite graph with parts $X, Y$, a matching **saturates** $X$ if every vertex of $X$ is matched. $N(S)$ is the set of neighbours of $S$.

### **Theorem 3.6 (Hall, *teorema matrimonial*)**

A bipartite graph has a matching saturating $X$ **iff**

$$
|N(S)| \ge |S| \quad \text{for every } S \subseteq X.
$$

**Using it**

- To prove there is **no** such matching: exhibit one set $S$ with $|N(S)| < |S|$.
- To prove there **is** one: exhibit the matching (or verify the condition).

### **Corollary 3.7**

Every $k$-regular bipartite graph ($k \ge 1$) has a perfect matching.

**Proof.** Counting edges, $k|X| = k|Y|$, so $|X| = |Y|$. For $S \subseteq X$, the $k|S|$ edges leaving $S$ all end in $N(S)$, which can absorb at most $k|N(S)|$ edges; hence $|N(S)| \ge |S|$. ∎

### **Example 3.2.1 (Hall: no matching)**

$X = \{a, b, c, d\}$, $Y = \{1, 2, 3, 4\}$, $N(a) = \{1, 3\}$, $N(b) = \{1\}$, $N(c) = \{3\}$, $N(d) = \{2, 3, 4\}$.

Look for a "crowded" set: $S = \{a, b, c\}$ has $N(S) = \{1, 3\}$, so $\lvert N(S)\rvert = 2 < 3 = \lvert S\rvert$. Hall's condition fails: **no matching saturates $X$** (three people competing for two jobs).

The largest matching has size 3, e.g. $\{b1, a3, d2\}$, and $\{1, 3, d\}$ is a vertex cover of size 3 (every edge touches 1, 3 or $d$): König's theorem ✓.

*Tip:* look for vertices with few neighbours (here $b$ and $c$) and the vertices that share those neighbours.

### **Example 3.2.2 (Hall: matching exists)**

$N(a) = \{1, 2\}$, $N(b) = \{1, 3\}$, $N(c) = \{2, 4\}$, $N(d) = \{3, 4\}$. Every vertex of $X$ has 2 neighbours, every pair of them has at least 3, all four have 4: the condition holds. Exhibit the matching (easier than checking all 15 subsets): $a1$, $b3$, $c2$, $d4$.

**Equivalent form (systems of distinct representatives).** Sets $A_1, \dots, A_m$ have distinct representatives iff the union of any $k$ of them has at least $k$ elements.

**König's theorem.** In a bipartite graph, the size of a maximum matching equals the size of a minimum vertex cover.

## **3.3 Trees: binary and strictly binary trees, traversals**

A **rooted tree** has a distinguished vertex, the **root**. Terms: parent, child, sibling, leaf (no children), internal vertex (has children), **level** of a vertex (distance to the root), **height** (maximum level).

- **Binary tree** *(árbol binario)*: every vertex has at most 2 children, each labelled **left** or **right**.
- **Strictly (full) binary tree** *(estrictamente binario)*: every vertex has 0 or 2 children.

### **Theorem 3.8**

For a strictly binary tree with $i$ internal vertices, $\ell$ leaves and $n$ vertices:

$$
\ell = i + 1,\qquad n = 2i + 1 = 2\ell - 1 \quad (\text{so } n \text{ is odd}).
$$

**Proof.** Every vertex except the root is a child, and each internal vertex has 2 children: $n - 1 = 2i$. Then $\ell = n - i = i + 1$. ∎

A binary tree of height $h$ has at most $2^h$ leaves and at most $2^{h+1} - 1$ vertices; hence a binary tree with $\ell$ leaves has height $h \ge \lceil \log_2 \ell \rceil$.

### **Traversals** *(recorridos)*

| Traversal | Order | Use |
|---|---|---|
| **Preorder** *(preorden)* | root, left, right | prefix (Polish) notation |
| **Inorder** *(inorden, simétrico)* | left, root, right | infix notation; sorted output of a binary search tree |
| **Postorder** *(postorden)* | left, right, root | postfix (reverse Polish) notation |

**Reconstruction.** Preorder + inorder (or postorder + inorder) determine a binary tree: the first element of the preorder is the root; it splits the inorder into the left and right subtrees; recurse. Preorder + postorder alone do not determine it in general.

### **Example 3.3.1**

Expression tree of $(a + b) * c$: root $*$, left child $+$ (children $a$, $b$), right child $c$.

- Preorder: $*\,+\,a\,b\,c$
- Inorder: $a + b * c$ (needs parentheses)
- Postorder: $a\,b\,+\,c\,*$

### **Example 3.3.2 (reconstruction from preorder and inorder)**

Preorder $A\,B\,D\,E\,C\,F$, inorder $D\,B\,E\,A\,F\,C$.

1. First in preorder: **$A$ is the root**. In the inorder, $A$ splits $D\,B\,E$ (left subtree) from $F\,C$ (right subtree).
2. Left subtree: its preorder is the next 3 letters, $B\,D\,E$ → root $B$; inorder $D\,B\,E$ → $D$ left of $B$, $E$ right of $B$.
3. Right subtree: preorder $C\,F$ → root $C$; inorder $F\,C$ → $F$ is the **left** child of $C$.

```
        A
      /   \
     B     C
    / \   /
   D   E F
```

Postorder (left, right, root): $D\,E\,B\,F\,C\,A$. Not strictly binary ($C$ has one child).

### **Example 3.3.3 (counting in strictly binary trees)**

A strictly binary tree has 8 leaves. By Theorem 3.8: $i = \ell - 1 = 7$ internal vertices, $n = 2\ell - 1 = 15$ vertices, $n - 1 = 14$ edges. Minimum height: $h \ge \lceil\log_2 8\rceil = 3$ (reached by the complete tree with levels of 1, 2, 4, 8 vertices). A strictly binary tree with 20 vertices does not exist: $n$ must be odd.

## **3.4 Kruskal's algorithm (and Menger's theorem)**

A **spanning tree** *(árbol generador)* of a connected graph is a spanning subgraph that is a tree. In a weighted graph, a **minimum spanning tree** (MST) has the least total weight.

### **Algorithm 3.10 (Kruskal)**

1. Sort the edges by non-decreasing weight.
2. Start with all $n$ vertices and no edges.
3. Take the next edge in the list; **add it if it does not form a cycle** with the edges already chosen (i.e. if its ends are in different components); otherwise discard it.
4. Stop when $n - 1$ edges have been chosen.

**Theorem.** Kruskal's algorithm produces a minimum spanning tree. If all weights are distinct the MST is unique.

**Prim's algorithm** (alternative): grow one tree from a starting vertex, always adding the cheapest edge that leaves the current tree.

**Cayley's formula.** $K_n$ has $n^{n-2}$ spanning trees.

**Link with Menger's theorem (3.5).** Both measure how robust a network is: the MST is the cheapest way to keep it connected (it is only 1-edge-connected: every edge is a bridge), while Menger tells how many independent routes exist between two nodes, i.e. how many failures the network tolerates.

### **Example 3.4.1 (Kruskal, with a tie)**

Nodes $P, Q, R, S, T$; edges $PQ\,(3)$, $PR\,(1)$, $QR\,(3)$, $QS\,(6)$, $RS\,(5)$, $RT\,(4)$, $ST\,(2)$. We need $n - 1 = 4$ edges.

| Step | Edge (weight) | Components before | Decision |
|---|---|---|---|
| 1 | $PR$ (1) | $\{P\},\{Q\},\{R\},\{S\},\{T\}$ | accept |
| 2 | $ST$ (2) | $\{P,R\},\{Q\},\{S\},\{T\}$ | accept |
| 3 | $PQ$ (3) | $\{P,R\},\{Q\},\{S,T\}$ | accept |
| 4 | $QR$ (3) | $\{P,Q,R\},\{S,T\}$ | **reject**: $Q, R$ already connected (cycle $P,Q,R$) |
| 5 | $RT$ (4) | $\{P,Q,R\},\{S,T\}$ | accept: 4 edges, stop |

MST $= \{PR, ST, PQ, RT\}$, total weight $1 + 2 + 3 + 4 = 10$. $RS$ and $QS$ are never examined.

**Ties:** $PQ$ and $QR$ both weigh 3. Taking $QR$ first gives $\{PR, ST, QR, RT\}$, also of weight 10: with repeated weights the MST may not be unique, but its weight is.

**Prim from $P$:** $PR$ (1); cheapest edge leaving $\{P, R\}$: $PQ$ or $QR$ (3) → $PQ$; leaving $\{P,Q,R\}$: $RT$ (4); leaving $\{P,Q,R,T\}$: $TS$ (2). Same tree.

## **3.5 Ordering of graphs**

A **topological ordering** *(ordenamiento topológico)* of a digraph lists the vertices so that every arc goes from an earlier to a later vertex.

**Theorem 3.11.** A digraph has a topological ordering iff it is **acyclic** (a DAG). Every DAG has at least one **source** (in-degree 0) and one sink.

### **Algorithm 3.12 (Kahn)**

1. Compute all in-degrees.
2. Choose a vertex of in-degree 0, output it, delete it together with its outgoing arcs.
3. Repeat. If no vertex of in-degree 0 remains while vertices are left, the digraph has a directed cycle.

With adjacency matrices: the vertices of a DAG can be numbered so that $A$ is **strictly upper triangular**; equivalently $A^n = 0$ (nilpotent).

Related orderings of the vertices of any graph: **BFS** (breadth-first, by levels; gives shortest distances) and **DFS** (depth-first; used to find bridges, cut vertices and strong components).

### **Example 3.5.1 (Kahn)**

Course prerequisites: $C_1 \to C_2$, $C_1 \to LA$, $C_2 \to ODE$, $LA \to ODE$, $Prog \to NA$, $ODE \to NA$ (Calculus 1 and 2, Linear Algebra, ODE, Programming, Numerical Analysis).

| Step | In-degrees ($C_1, C_2, LA, ODE, Prog, NA$) | Sources | Output |
|---|---|---|---|
| 0 | 0, 1, 1, 2, 0, 2 | $C_1$, $Prog$ | $C_1$ |
| 1 | –, 0, 0, 2, 0, 2 | $C_2$, $LA$, $Prog$ | $C_2$ |
| 2 | –, –, 0, 1, 0, 2 | $LA$, $Prog$ | $LA$ |
| 3 | –, –, –, 0, 0, 2 | $ODE$, $Prog$ | $ODE$ |
| 4 | –, –, –, –, 0, 1 | $Prog$ | $Prog$ |
| 5 | –, –, –, –, –, 0 | $NA$ | $NA$ |

Topological order: $C_1, C_2, LA, ODE, Prog, NA$. Whenever there were several sources we could pick any of them, so there are other valid orders (e.g. $Prog$ first).

*With a cycle:* add $NA \to C_1$. Now $C_1$ has in-degree 1; after outputting $Prog$ (the only source), $NA$ still has in-degree 1 and **no vertex has in-degree 0**: the digraph has a directed cycle ($C_1 \to C_2 \to ODE \to NA \to C_1$), so no topological order exists.

## **3.6 Network concepts**

### **3.6.1 Communication**

A **communication network** is a digraph: an arc $P_i \to P_j$ means $P_i$ can send a message directly to $P_j$. Its adjacency matrix $C$ is the **communication matrix**.

- $(C^k)_{ij}$ = number of ways $P_i$ can reach $P_j$ in exactly $k$ stages.
- $(C + C^2 + \cdots + C^k)_{ij}$ = number of channels using at most $k$ stages. A zero means no communication within $k$ stages.
- The accessibility matrix (2.3) tells who can eventually reach whom.

### **3.6.2 Dominance**

A **dominance digraph** *(digráfica de dominancia)*, or **tournament**, has exactly one arc between every pair of vertices: $P_i \to P_j$ means $P_i$ dominates (beats) $P_j$. Its matrix satisfies $a_{ij} + a_{ji} = 1$ for $i \ne j$.

- Row sum of $A$: number of direct (one-stage) dominances.
- Row sum of $A^2$: number of two-stage dominances ($P_i$ beats someone who beats $P_j$).
- **Power** of $P_i$: the $i$-th row sum of $A + A^2$. It is used to rank the vertices and break ties.

### **Example 3.6.1 (dominance)**

Four players: $P_1$ beats $P_2, P_3$; $P_2$ beats $P_3, P_4$; $P_3$ beats $P_4$; $P_4$ beats $P_1$.

$$
A = \begin{pmatrix} 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \end{pmatrix},\qquad
A^2 = \begin{pmatrix} 0 & 0 & 1 & 2 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \end{pmatrix}.
$$

(Check: $a_{ij} + a_{ji} = 1$ off the diagonal. $(A^2)_{14} = 2$: $P_1$ dominates $P_4$ in two stages in two ways, through $P_2$ and through $P_3$.)

| Player | Direct wins (row of $A$) | Two-stage (row of $A^2$) | Power (row of $A + A^2$) |
|---|---|---|---|
| $P_1$ | 2 | 3 | **5** |
| $P_2$ | 2 | 2 | 4 |
| $P_3$ | 1 | 1 | 2 |
| $P_4$ | 1 | 2 | 3 |

Ranking: $P_1, P_2, P_4, P_3$. $P_1$ and $P_2$ tie in direct wins; the two-stage dominances break the tie. $P_4$ is above $P_3$ even with the same number of wins, because it beat the strongest player.

**Theorem 3.13.** Every tournament has a vertex that reaches every other vertex in at most two stages (a "king"), and every tournament has a directed Hamiltonian path.

## **3.7 Applications with software**

```python
import networkx as nx

G = nx.Graph([(1,2),(2,3),(3,1),(3,4),(4,5),(5,6),(6,4)])
list(nx.connected_components(G))
list(nx.bridges(G))                       # cut edges
list(nx.articulation_points(G))           # cut vertices
list(nx.biconnected_components(G))        # blocks
nx.node_connectivity(G), nx.edge_connectivity(G)
list(nx.node_disjoint_paths(G, 1, 5))     # Menger

W = nx.Graph(); W.add_weighted_edges_from([("A","B",4), ("A","C",2), ("B","C",1)])
nx.minimum_spanning_tree(W, algorithm="kruskal").edges(data="weight")

D = nx.DiGraph([(1,2),(1,3),(2,4),(3,4)])
list(nx.topological_sort(D))

B = nx.Graph([("a",1),("a",2),("b",2)])
nx.bipartite.maximum_matching(B, top_nodes=["a","b"])   # Hall
```

---

# **Unit 4 — Special Graphs**

---

## **4.1 Eulerian and unicursal graphs and digraphs**

- **Euler circuit** *(circuito euleriano)*: a closed trail that uses **every edge exactly once**. A graph that has one is **Eulerian** *(euleriana)*.
- **Euler trail / unicursal line**: an **open** trail using every edge exactly once. A graph that has one is **unicursal** (also called semi-Eulerian).

### **Theorem 4.1 (Euler)**

A connected graph is Eulerian **iff** every vertex has even degree.

### **Theorem 4.2 (Unicursal graphs)**

A connected graph is unicursal **iff** it has **exactly two** vertices of odd degree. Every Euler trail starts at one of them and ends at the other.

### **Theorem 4.3**

A connected graph with exactly $2k$ odd vertices ($k \ge 1$) can be decomposed into $k$ open trails that together use every edge once, and no fewer.

### **Theorem 4.4 (Digraphs)**

A weakly connected digraph is Eulerian iff $d^+(v) = d^-(v)$ for every vertex. It has an open directed Euler trail iff exactly one vertex has $d^+ - d^- = 1$ (start), exactly one has $d^- - d^+ = 1$ (end), and all others are balanced.

### **Finding an Euler circuit**

**Fleury's algorithm.** Start anywhere; at each step traverse an unused edge and erase it, choosing a bridge of the remaining graph **only if there is no alternative**.

**Hierholzer's algorithm.** Build any closed trail; while unused edges remain, start a new closed trail from a vertex of the current one that still has unused edges and splice it in.

### **Example 4.1.1 (unicursal: the house graph)**

Degrees: $d(1) = d(2) = 3$, $d(3) = d(4) = d(5) = 2$. Exactly **two odd vertices** (1 and 2): not Eulerian, but **unicursal**, and every Euler trail runs from 1 to 2 (or 2 to 1).

*Fleury from 1:* go $1 \to 4$ (edge $e_4$; it is not a bridge), $4 \to 3$, $3 \to 2$, $2 \to 1$ (now edge $15$ is a bridge of what remains, but it is the only edge left at 1), $1 \to 5$, $5 \to 2$.

$$\text{Euler trail: } 1, 4, 3, 2, 1, 5, 2\quad(e_4, e_3, e_2, e_1, e_5, e_6) \;✓\ \text{all 6 edges once}.$$

### **Example 4.1.2 (Hierholzer on $K_5$)**

All degrees are 4 (even): Eulerian.
1. Start with any closed trail: the outer cycle $1, 2, 3, 4, 5, 1$.
2. Vertex 1 still has unused edges ($13, 14$). From 1 build another closed trail with unused edges: $1, 3, 5, 2, 4, 1$.
3. Splice it in at vertex 1:
$$1, 3, 5, 2, 4, 1, 2, 3, 4, 5, 1\qquad(10 \text{ edges} = e(K_5)\ ✓).$$

### **Example 4.1.3 (digraph)**

Arcs $(1,2), (2,3), (3,1), (2,4), (4,2)$. In/out degrees: vertex 1: 1/1; vertex 2: in from 1 and 4, out to 3 and 4 → 2/2; vertex 3: 1/1; vertex 4: 1/1. All balanced and weakly connected → **Eulerian**: $1 \to 2 \to 4 \to 2 \to 3 \to 1$.

| Family | Eulerian iff |
|---|---|
| $K_n$ | $n$ odd |
| $K_{m,n}$ | $m$ and $n$ both even |
| $C_n$ | always |
| $Q_k$ | $k$ even |

## **4.2 Arbitrarily traceable graphs**

An Eulerian graph is **arbitrarily traceable from $v$** *(trazable arbitrariamente)* if every trail that starts at $v$ and is continued at random, never repeating an edge, until it cannot continue, is an Euler circuit. (You cannot get stuck.)

### **Theorem 4.5 (Ore)**

An Eulerian graph is arbitrarily traceable from $v$ **iff** every cycle of $G$ passes through $v$.

**Why.** The walk can only stop at $v$. If a cycle avoids $v$, the walk may return to $v$ and exhaust its edges while that cycle is still unused.

- $C_n$ is arbitrarily traceable from every vertex.
- The "bow-tie" (two triangles sharing a vertex) is arbitrarily traceable only from the shared vertex.
- Two vertices joined by four internally disjoint paths: arbitrarily traceable from those two vertices only.
- Apart from cycles, an Eulerian graph is arbitrarily traceable from at most two vertices.

### **Example 4.2.1**

$G$: two squares sharing vertex $v$: $v, a, b, c, v$ and $v, p, q, r, v$. Degrees: $d(v) = 4$, all others 2 → Eulerian. Its only cycles are the two squares, and both pass through $v$.

- **From $v$:** arbitrarily traceable (Ore). Whatever you do, you can only get stuck back at $v$, and by then both squares are used.
- **From $a$:** not arbitrarily traceable. The trail $a, b, c, v, a$ is legal and gets stuck at $a$ (both its edges used), with the square $v, p, q, r$ unused. The cycle $v, p, q, r, v$ avoids $a$, as the theorem predicts.

## **4.3 Hamiltonian graphs**

- **Hamiltonian path** *(trayectoria hamiltoniana)*: a path that visits **every vertex exactly once**.
- **Hamiltonian circuit** *(circuito hamiltoniano)*: a cycle through every vertex. A graph that has one is **Hamiltonian**.

Euler is about edges and has a simple characterization; Hamilton is about vertices and has none (the decision problem is NP-complete). There are only necessary conditions and sufficient conditions.

### **Necessary conditions** (to prove a graph is **not** Hamiltonian)

1. $G$ must be connected with $\delta \ge 2$ and have no cut vertex or bridge.
2. **Component test:** for every nonempty $S \subset V$, $G - S$ has at most $|S|$ components.
3. A bipartite Hamiltonian graph has $|X| = |Y|$ (for a Hamiltonian path: $\big||X| - |Y|\big| \le 1$).
4. Edges at a vertex of degree 2 are forced into any Hamiltonian circuit.

### **Sufficient conditions** ($G$ simple, $n \ge 3$)

**Theorem 4.6 (Dirac).** If $\delta(G) \ge \dfrac{n}{2}$, then $G$ is Hamiltonian.

**Theorem 4.7 (Ore).** If $d(u) + d(v) \ge n$ for every pair of non-adjacent vertices, then $G$ is Hamiltonian.

They are **not** necessary: $C_n$ is Hamiltonian with $\delta = 2$.

### **Example 4.3.1 (not Hamiltonian: the component test)**

$G$: vertices $a, b, 1, 2, 3$; edges $ab$ and $a1, a2, a3, b1, b2, b3$ ($K_{2,3}$ plus the edge $ab$). Take $S = \{a, b\}$: $G - S$ is the three isolated vertices $1, 2, 3$, i.e. **3 components > $\lvert S\rvert = 2$** → not Hamiltonian. (Intuition: a Hamiltonian circuit must leave each of 1, 2, 3 through $a$ or $b$, and 3 "visits" cannot be separated by only 2 vertices.)

It does have a Hamiltonian **path**: $1, a, 2, b, 3$.

### **Example 4.3.2 (Ore works where Dirac fails)**

$G$: $K_4$ on $\{1, 2, 3, 4\}$ plus vertex 5 adjacent to 1 and 2. $n = 5$, $\delta = d(5) = 2 < \tfrac52$: **Dirac does not apply**. Ore: the non-adjacent pairs are $\{5, 3\}$ and $\{5, 4\}$, with $d(5) + d(3) = 2 + 3 = 5 \ge n$ and the same for $\{5,4\}$ ✓ → **Hamiltonian**. A circuit: $5, 1, 3, 4, 2, 5$.

### **4.3.2 Number of Hamiltonian circuits in a complete graph**

### **Theorem 4.8**

$K_n$ ($n \ge 3$) has

$$
\frac{(n-1)!}{2}
$$

distinct Hamiltonian circuits.

**Proof.** Fix the starting vertex; the remaining $n - 1$ vertices can be ordered in $(n-1)!$ ways; each circuit is counted twice (two directions). ∎

### **Theorem 4.9 (Edge-disjoint Hamiltonian circuits)**

For odd $n \ge 3$, $K_n$ has $\dfrac{n-1}{2}$ **edge-disjoint** Hamiltonian circuits, and they use all the edges. (For even $n$: $\frac{n-2}{2}$ edge-disjoint Hamiltonian circuits plus a perfect matching.)

*Check:* $\frac{n-1}{2}$ circuits with $n$ edges each give $\frac{n(n-1)}{2} = e(K_n)$.

**Classic application (round table).** $n$ people ($n$ odd) can be seated around a table on $\frac{n-1}{2}$ occasions so that nobody has the same neighbour twice.

## **4.4 Number of circuits**

| Count | Formula |
|---|---|
| Hamiltonian circuits in $K_n$ | $\dfrac{(n-1)!}{2}$ |
| Hamiltonian circuits in $K_{n,n}$ | $\dfrac{n!\,(n-1)!}{2}$ |
| Cycles of length $k$ in $K_n$ | $\dbinom{n}{k}\dfrac{(k-1)!}{2}$ |
| All cycles in $K_n$ | $\displaystyle\sum_{k=3}^{n}\binom{n}{k}\frac{(k-1)!}{2}$ |
| Fundamental (independent) circuits of a connected graph | $\mu = e - n + 1$ |

A Hamiltonian graph with $n$ vertices and $e$ edges has $e - n$ chords with respect to a Hamiltonian circuit $H$; taking a Hamiltonian path of $H$ as spanning tree gives $\mu = e - n + 1$ fundamental circuits, one of which is $H$ itself.

### **Example 4.4.1 (cycles of $K_6$)**

Using $\binom{n}{k}\frac{(k-1)!}{2}$ with $n = 6$:

| Length $k$ | $\binom6k$ | $\frac{(k-1)!}{2}$ | Cycles |
|---|---|---|---|
| 3 | 20 | 1 | 20 |
| 4 | 15 | 3 | 45 |
| 5 | 6 | 12 | 72 |
| 6 | 1 | 60 | 60 (Hamiltonian) |
| **total** | | | **197** |

Fundamental circuits of $K_6$: $\mu = 15 - 6 + 1 = 10$.

## **4.5 Applications**

- **Euler:** route inspection (Chinese postman): traverse every street at least once with minimum total length. If the graph is Eulerian, the Euler circuit is optimal; otherwise duplicate the cheapest set of paths pairing up the odd vertices. Also: drawing a figure without lifting the pencil, DNA fragment assembly, garbage/snow-plough routes.
- **Hamilton:** travelling salesman problem (TSP): minimum-weight Hamiltonian circuit in a weighted $K_n$. Exhaustive search examines $\frac{(n-1)!}{2}$ circuits; the **nearest-neighbour** heuristic is fast but not always optimal. Also: Gray codes (Hamiltonian circuit of $Q_k$), knight's tour, seating problems.

### **Example 4.5.1 (TSP: exhaustive vs. nearest neighbour)**

Cities $W, X, Y, Z$ with $WX = 5$, $WY = 8$, $WZ = 3$, $XY = 4$, $XZ = 6$, $YZ = 7$. $K_4$ has $\frac{3!}{2} = 3$ Hamiltonian circuits:

| Circuit | Length |
|---|---|
| $W, X, Y, Z, W$ | $5 + 4 + 7 + 3 = \mathbf{19}$ |
| $W, X, Z, Y, W$ | $5 + 6 + 7 + 8 = 26$ |
| $W, Y, X, Z, W$ | $8 + 4 + 6 + 3 = 21$ |

Optimal tour: $W, X, Y, Z, W$ with length 19.

*Nearest neighbour from $W$:* nearest is $Z$ (3); from $Z$: $X$ (6) beats $Y$ (7); from $X$: $Y$ (4); back to $W$ (8). Tour $W, Z, X, Y, W$ = 21: fast but **not optimal**.

---

# **Unit 5 — Line Graphs, Total Graphs and Factorization**

---

## **5.1 Line graph**

### **Definition 5.1**

The **line graph** *(gráfica lineal, gráfica de líneas)* $L(G)$ has one vertex for each **edge** of $G$; two vertices of $L(G)$ are adjacent iff the corresponding edges of $G$ are adjacent (share an end).

### **Properties**

Let $G$ be simple with degrees $d_1, \dots, d_n$ and $e$ edges.

1. $|V(L(G))| = e$.
2. $|E(L(G))| = \displaystyle\sum_{i=1}^{n}\binom{d_i}{2} = \frac{1}{2}\sum_{i=1}^{n}d_i^2 - e$.
3. The vertex of $L(G)$ corresponding to the edge $uv$ has degree $d(u) + d(v) - 2$.
4. If $G$ is $k$-regular, $L(G)$ is $(2k - 2)$-regular.
5. If $G$ is connected (with at least one edge), so is $L(G)$.
6. The edges at a vertex of degree $d$ of $G$ form a complete subgraph $K_d$ in $L(G)$.
7. With $M$ the incidence matrix of $G$: $A(L(G)) = M^{T}M - 2I$.

| $G$ | $L(G)$ |
|---|---|
| $P_n$ | $P_{n-1}$ |
| $C_n$ | $C_n$ |
| $K_{1,n}$ (star) | $K_n$ |
| $K_3$ | $K_3$ |
| $K_4$ | octahedron $K_{2,2,2}$ |
| $K_5$ | complement of the Petersen graph |
| $K_n$ | $\binom{n}{2}$ vertices, $(2n-4)$-regular |
| $K_{m,n}$ | $mn$ vertices, $(m+n-2)$-regular (rook's graph) |

### **Example 5.1.1 (constructing a line graph)**

$G$ = the "paw": triangle $1, 2, 3$ plus pendant vertex 4 joined to 3. Edges $a = 12$, $b = 23$, $c = 13$, $d = 34$; degrees $d(1) = 2$, $d(2) = 2$, $d(3) = 3$, $d(4) = 1$.

1. **Vertices of $L(G)$:** $a, b, c, d$.
2. **Edges of $L(G)$:** one for each pair of edges of $G$ sharing an end. At vertex 1: $a, c$ → $ac$. At vertex 2: $a, b$ → $ab$. At vertex 3: $b, c, d$ → $bc, bd, cd$. At vertex 4: only $d$, nothing.
$$E(L(G)) = \{ab, ac, bc, bd, cd\}.$$
3. **Check the formulas:** number of edges $\sum\binom{d_i}{2} = 1 + 1 + 3 + 0 = 5$ ✓. Degree of the vertex $uv$ is $d(u) + d(v) - 2$: $a = 12$: $2 + 2 - 2 = 2$; $b = 23$: $3$; $c = 13$: $3$; $d = 34$: $3 + 1 - 2 = 2$. Sum $10 = 2 \cdot 5$ ✓.
4. **What is it?** The triangle $a, b, c$ plus $d$ joined to $b$ and $c$: $K_4$ minus the edge $ad$ (the "diamond"). The 3 edges at vertex 3 became the triangle $b, c, d$ (property 6).

### **Characterizations** *(características)*

**Theorem 5.2 (Whitney).** If $G$ and $H$ are connected and $L(G) \cong L(H)$, then $G \cong H$, with the single exception $\{K_3, K_{1,3}\}$ (both have line graph $K_3$).

**Theorem 5.3.** A connected graph satisfies $G \cong L(G)$ iff $G$ is a cycle.

**Theorem 5.4 (Krausz).** $H$ is a line graph iff its edges can be partitioned into complete subgraphs so that every vertex of $H$ lies in at most two of them.

**Theorem 5.5 (Beineke).** $H$ is a line graph iff it contains none of nine forbidden induced subgraphs. The simplest is the **claw** $K_{1,3}$: no line graph has an induced $K_{1,3}$.

**Theorem 5.6 (Euler and Hamilton).**

- If $G$ is Eulerian, then $L(G)$ is both Eulerian and Hamiltonian.
- If $G$ is Hamiltonian, then $L(G)$ is Hamiltonian.
- $L(G)$ is Eulerian iff $G$ is connected and all its vertices have degrees of the **same parity**.

The converses fail: $L(K_4)$ is Eulerian but $K_4$ is not.

**Why it matters.** $L(G)$ turns edge problems of $G$ into vertex problems: a matching of $G$ is an independent set of $L(G)$, and an edge coloring of $G$ is a vertex coloring of $L(G)$, so $\chi'(G) = \chi(L(G))$.

### **Example 5.1.2 (recognizing a line graph)**

Is the claw $K_{1,3}$ a line graph? If $K_{1,3} = L(G)$, the centre would be an edge $e$ of $G$ adjacent to three edges that are pairwise **non**-adjacent. But the three edges meet $e$ at only two ends, so two of them share an end (pigeonhole) and would be adjacent. Contradiction: **no**. This is why the claw is the first forbidden subgraph of Beineke's theorem.

## **5.2 Total graphs**

### **Definition 5.7**

The **total graph** *(gráfica total)* $T(G)$ has vertex set $V(G) \cup E(G)$. Two of its vertices are adjacent iff the corresponding elements of $G$ are

- two adjacent vertices, or
- two adjacent edges, or
- a vertex and an edge incident with it.

### **Properties**

1. $|V(T(G))| = n + e$.
2. $|E(T(G))| = e + \left(\dfrac{1}{2}\sum d_i^2 - e\right) + 2e = 2e + \dfrac{1}{2}\displaystyle\sum_{i=1}^{n}d_i^2$.
3. Degrees: a vertex $v$ of $G$ has degree $2d(v)$ in $T(G)$; an edge $uv$ has degree $d(u) + d(v)$.
4. If $G$ is $k$-regular, $T(G)$ is $2k$-regular.
5. $T(G)$ contains $G$ and $L(G)$ as disjoint induced subgraphs.

### **Example 5.2.1 ($T(P_4)$)**

$P_4$: vertices $1, 2, 3, 4$, edges $a = 12$, $b = 23$, $c = 34$; degrees $1, 2, 2, 1$; $n = 4$, $e = 3$.

- **Vertices of $T$:** $1, 2, 3, 4, a, b, c$ → $n + e = 7$.
- **Edges of $T$**, by type:
  - vertex–vertex (edges of $G$): $12, 23, 34$ (3);
  - edge–edge (edges of $L(G)$): $ab, bc$ (2);
  - vertex–edge (incidences): $1a, 2a, 2b, 3b, 3c, 4c$ (6).
  - Total 11. Formula: $2e + \frac12\sum d_i^2 = 6 + \frac12(1 + 4 + 4 + 1) = 11$ ✓.
- **Degrees:** vertices $2d(v)$: $2, 4, 4, 2$; edges $d(u) + d(v)$: $a$: 3, $b$: 4, $c$: 3. Sum $12 + 10 = 22 = 2 \cdot 11$ ✓.
- $T(P_4)$ is not Eulerian ($a$ and $c$ have odd degree), consistent with Theorem 5.10: $P_4$ has degrees of both parities.

### **Characterizations**

**Theorem 5.8 (Behzad).** $T(G) \cong \left(S(G)\right)^2$: the square of the **subdivision graph** $S(G)$ (insert a new vertex in every edge of $G$; in the square, join vertices at distance $\le 2$).

**Theorem 5.9.** $T(K_n) \cong L(K_{n+1})$.

**Theorem 5.10.** $T(G)$ is Eulerian iff $G$ is connected and all its degrees have the same parity (a vertex has degree $2d(v)$, always even; an edge $uv$ has degree $d(u) + d(v)$). If $G$ is Hamiltonian, so is $T(G)$; if $G$ is Eulerian, $T(G)$ is both Eulerian and Hamiltonian. Not every connected $G$ has a Hamiltonian total graph: $T(K_{1,3})$ is not Hamiltonian.

**Total coloring.** A vertex coloring of $T(G)$ colors vertices and edges of $G$ so that adjacent or incident elements differ. The **total chromatic number** is $\chi''(G) = \chi(T(G)) \ge \Delta + 1$; the total coloring conjecture (Behzad, Vizing) states $\chi''(G) \le \Delta + 2$.

## **5.3 Factorization**

### **Definitions**

- **Factor** *(factor)*: a spanning subgraph of $G$.
- **$n$-factor** *(n-factor)*: a spanning subgraph that is **$n$-regular**.
    - **1-factor** = perfect matching *(apareamiento perfecto)*.
    - **2-factor** = spanning union of disjoint cycles (a Hamiltonian circuit is a connected 2-factor).
- **Factorization** *(factorización)*: a partition of $E(G)$ into edge-disjoint factors $G = F_1 \oplus \cdots \oplus F_r$.
- **$n$-factorization**: a factorization in which every factor is an $n$-factor. $G$ is then **$n$-factorable**.

### **Necessary conditions**

- A graph with a 1-factor has an even number of vertices.
- An $n$-factorable graph is regular, of degree a multiple of $n$: a $k$-regular $n$-factorable graph has $k/n$ factors.
- A 1-factorable $k$-regular graph has $\chi' = k$ (each 1-factor is a color class).

### **Theorems**

**Theorem 5.11 (Tutte).** $G$ has a 1-factor iff for every $S \subseteq V$ the number of components of $G - S$ with an odd number of vertices is at most $|S|$.

**Theorem 5.12 (Petersen).** (a) Every bridgeless 3-regular graph has a 1-factor. (b) Every $2k$-regular graph is 2-factorable.

**Theorem 5.13 (König).** Every $k$-regular bipartite graph is 1-factorable.

The **Petersen graph** has a 1-factor and a 2-factor (two 5-cycles) but is **not** 1-factorable ($\chi' = 4$) and not Hamiltonian.

### **Example 5.3.1 (no 1-factor although $n$ is even)**

$K_{1,3}$ has 4 vertices. Take $S = \{\text{centre}\}$: $G - S$ has 3 odd components (three isolated vertices) $> \lvert S\rvert = 1$, so by Tutte there is **no 1-factor**. Directly: every edge uses the centre, so a matching has at most 1 edge.

### **5.3.5 Factorization of complete graphs**

### **Theorem 5.14**

$K_{2n}$ is 1-factorable: its edges split into $2n - 1$ perfect matchings.

**Construction (circle method).** Label the vertices $\infty, 0, 1, \dots, 2n - 2$ and work mod $2n - 1$. For $i = 0, \dots, 2n - 2$:

$$
F_i = \{\infty\, i\} \cup \{(i + j)(i - j) : j = 1, \dots, n - 1\}.
$$

### **Theorem 5.15**

$K_{2n+1}$ is 2-factorable: its edges split into $n$ Hamiltonian circuits.

**Construction (Walecki).** Label the vertices $\infty, 0, 1, \dots, 2n - 1$ and work mod $2n$. The zig-zag circuit

$$
H_0 = \infty,\; 0,\; 1,\; 2n - 1,\; 2,\; 2n - 2,\; 3,\; \dots,\; n,\; \infty
$$

and its rotations $H_i = H_0 + i$, $i = 0, \dots, n - 1$, are edge-disjoint.

### **Example 5.3.2 (1-factorization of $K_4$ and 2-factorization of $K_5$)**

**$K_4$** ($2n = 4$): vertices $\infty, 0, 1, 2$, work mod 3. $F_i = \{\infty i\} \cup \{(i+1)(i-1)\}$:
$$F_0 = \{\infty 0,\ 12\},\quad F_1 = \{\infty 1,\ 20\},\quad F_2 = \{\infty 2,\ 01\}.$$
Three disjoint perfect matchings with $2 \cdot 3 = 6 = e(K_4)$ edges ✓: an edge coloring of $K_4$ with 3 colors, i.e. a round-robin schedule for 4 teams in 3 rounds.

**$K_5$** ($2n + 1 = 5$, $n = 2$): vertices $\infty, 0, 1, 2, 3$, work mod 4. Walecki zig-zag:
$$H_0 = \infty, 0, 1, 3, 2, \infty\qquad\text{edges } \infty0,\ 01,\ 13,\ 32,\ 2\infty,$$
$$H_1 = H_0 + 1 = \infty, 1, 2, 0, 3, \infty\qquad\text{edges } \infty1,\ 12,\ 20,\ 03,\ 3\infty.$$
The two lists share no edge and together contain all $\binom52 = 10$ edges: a factorization of $K_5$ into 2 Hamiltonian circuits ✓.

**Other facts**

- $K_{2n}$ has $(2n - 1)!! = 1 \cdot 3 \cdot 5 \cdots (2n - 1)$ different 1-factors; $K_{n,n}$ has $n!$.
- $K_{2n}$ factors into $n$ Hamiltonian **paths**; $K_{2n}$ also factors into $n - 1$ Hamiltonian circuits and one 1-factor.
- $K_{n,n}$ is 1-factorable into $n$ perfect matchings (a Latin square of order $n$).

## **5.4 Applications**

- **Round-robin tournaments.** A 1-factorization of $K_{2n}$ is a schedule for $2n$ teams in $2n - 1$ rounds, every team playing once per round. With an odd number of teams, add a dummy team ("bye").
- **Timetabling.** Teachers vs. classes form a bipartite graph; an edge coloring (a factorization into matchings) is a timetable, with $\chi' = \Delta$ periods needed.
- **Line graphs** in network design: converting link-failure problems into node-failure problems, and edge-coloring problems into vertex-coloring ones.

---

# **Unit 6 — Planar Graphs and Coloring**

---

## **6.1 – 6.2 Plane and planar graphs**

- A graph is **planar** *(planar, aplanable)* if it **can** be drawn in the plane with no two edges crossing.
- A **plane graph** *(gráfica plana)* is a specific crossing-free drawing (an embedding) of a planar graph.

A plane graph divides the plane into **faces** *(caras, regiones)*, one of which is unbounded (the outer face). The **degree** of a face is the number of edges on its boundary, a bridge counting twice.

### **Theorem 6.1 (Face handshaking)**

$$
\sum_{\text{faces}} \deg(f) = 2e.
$$

## **6.3 Euler's formula**

### **Theorem 6.2 (Euler)**

For a **connected** plane graph with $n$ vertices, $e$ edges and $f$ faces:

$$
n - e + f = 2.
$$

With $k$ components: $n - e + f = 1 + k$.

**Proof (induction on $e$).** A tree has $e = n - 1$ and $f = 1$: $n - (n - 1) + 1 = 2$. If $G$ is not a tree, delete an edge of a cycle: $e$ and $f$ each drop by 1 and the graph stays connected. ∎

### **Example 6.3.1 (house graph)**

The house graph drawn as usual has $n = 5$, $e = 6$, so $f = 2 - n + e = 3$ faces: the square $1, 2, 3, 4$ (degree 4), the triangle $1, 2, 5$ (degree 3) and the outer face, bounded by $1, 5, 2, 3, 4, 1$ (degree 5). Face handshaking: $4 + 3 + 5 = 12 = 2e$ ✓.

*With components:* a plane graph with 2 components, 8 vertices and 9 edges has $f = 1 + k - n + e = 1 + 2 - 8 + 9 = 4$ faces.

### **Corollary 6.3 (Edge bounds)**

For a simple connected planar graph with $n \ge 3$:

$$
e \le 3n - 6.
$$

If, in addition, it has no triangles (e.g. bipartite):

$$
e \le 2n - 4.
$$

In general, with girth $g$: $e \le \dfrac{g}{g - 2}(n - 2)$.

**Proof.** Every face has degree $\ge 3$, so $2e \ge 3f$; substitute $f = 2 - n + e$. For girth $g$ use $2e \ge gf$. ∎

### **Corollary 6.4**

Every simple planar graph has a vertex of degree at most 5.

### **Corollary 6.5**

$K_5$ and $K_{3,3}$ are **not planar**.

- $K_5$: $n = 5$, $e = 10 > 3(5) - 6 = 9$.
- $K_{3,3}$: bipartite, $n = 6$, $e = 9 > 2(6) - 4 = 8$.

> The bounds are **necessary, not sufficient**: a graph that satisfies $e \le 3n - 6$ may still be non-planar (the Petersen graph: $15 \le 24$).

### **Example 6.3.2 (using the bounds)**

1. *Is there a simple planar graph with 7 vertices and 16 edges?* $3n - 6 = 15 < 16$: **no**.
2. *A simple graph with 8 vertices, 12 edges and no triangles: can it be planar?* $2n - 4 = 12 \ge 12$: the bound allows it, so it **may** be planar (the cube $Q_3$ is such a graph, and it is planar). The bound alone does not prove planarity.
3. *Minimum degree:* a simple planar graph with 12 vertices cannot have all degrees $\ge 6$: that would need $e \ge \frac{6 \cdot 12}{2} = 36 > 3(12) - 6 = 30$ (Corollary 6.4).

## **6.4 Kuratowski's theorem**

A **subdivision** of a graph is obtained by inserting vertices of degree 2 in its edges (replacing edges by paths). Two graphs are **homeomorphic** if both are subdivisions of the same graph.

### **Theorem 6.6 (Kuratowski)**

A graph is planar **iff** it contains no subgraph that is a subdivision of $K_5$ or of $K_{3,3}$.

**Wagner's version:** planar iff neither $K_5$ nor $K_{3,3}$ is a minor (obtainable by deleting and **contracting** edges).

**Strategy in exercises**

- *To prove planar:* give a crossing-free drawing.
- *To prove non-planar:* first try the edge bounds; if they do not decide, find a subdivision of $K_{3,3}$ or $K_5$ (look for $K_{3,3}$ first: a $K_5$ subdivision needs five vertices of degree $\ge 4$).

### **Example 6.4.1 (non-planar via bipartite bound and $K_{3,3}$)**

$G$: the hexagon $1, 2, 3, 4, 5, 6$ plus the three long diagonals $14$, $25$, $36$. $n = 6$, $e = 9$.

- General bound: $9 \le 3(6) - 6 = 12$: undecided.
- Every edge joins an odd vertex to an even one ($12, 23, \dots, 61, 14, 25, 36$), so $G$ is **bipartite** with parts $\{1, 3, 5\}$ and $\{2, 4, 6\}$: then $e \le 2n - 4 = 8 < 9$ → **non-planar**.
- In fact each of $1, 3, 5$ is adjacent to each of $2, 4, 6$ (1: 2, 6, 4; 3: 2, 4, 6; 5: 4, 6, 2), so $G = K_{3,3}$ itself, drawn as a hexagon.

*A planar one by drawing:* the triangular prism (two triangles $1,2,3$ and $4,5,6$ with edges $14, 25, 36$) is planar: draw $4, 5, 6$ as a small triangle inside $1, 2, 3$ and join corresponding corners. It has $f = 2 - 6 + 9 = 5$ faces (2 triangles, 3 quadrilaterals).

## **6.5 Chromatic number and chromatic index**

### **Vertex coloring**

A **proper coloring** assigns colors to vertices so that adjacent vertices differ. The **chromatic number** *(número cromático)* $\chi(G)$ is the least number of colors needed.

- $\chi(G) = 1$ iff $G$ has no edges; $\chi(G) = 2$ iff $G$ is bipartite with at least one edge.
- $\chi(G) \ge \omega(G)$ (size of the largest complete subgraph) and $\chi(G) \ge \dfrac{n}{\alpha(G)}$ ($\alpha$: largest independent set).
- **Greedy bound:** $\chi(G) \le \Delta(G) + 1$.

**Theorem 6.7 (Brooks).** If $G$ is connected and is neither a complete graph nor an odd cycle, then $\chi(G) \le \Delta(G)$.

| $G$ | $\chi(G)$ |
|---|---|
| $K_n$ | $n$ |
| $C_n$ | 2 ($n$ even), 3 ($n$ odd) |
| tree, $K_{m,n}$, $Q_k$ | 2 |
| wheel $W_n$ (hub + $C_n$) | 3 ($n$ even), 4 ($n$ odd) |
| Petersen | 3 |

**How to prove $\chi(G) = k$:** show a coloring with $k$ colors (upper bound) **and** argue that $k - 1$ are not enough (lower bound: a $K_k$, an odd cycle, etc.).

### **Edge coloring**

A proper edge coloring gives different colors to adjacent edges. The **chromatic index** *(índice cromático)* $\chi'(G)$ is the least number of colors. Each color class is a matching, and $\chi'(G) = \chi(L(G))$.

**Theorem 6.8 (Vizing).** For a simple graph, $\Delta \le \chi'(G) \le \Delta + 1$. (*Class 1* if $\chi' = \Delta$; *class 2* if $\chi' = \Delta + 1$.)

**Theorem 6.9 (König).** If $G$ is bipartite, $\chi'(G) = \Delta$.

| $G$ | $\chi'(G)$ |
|---|---|
| $K_n$, $n$ even | $n - 1$ |
| $K_n$, $n$ odd | $n$ |
| $C_n$ | 2 ($n$ even), 3 ($n$ odd) |
| $K_{m,n}$ | $\max(m, n)$ |
| Petersen | 4 |

A regular graph with an **odd** number of vertices is always class 2 (a color class has at most $\frac{n-1}{2}$ edges).

### **Example 6.5.1 ($\chi$ and $\chi'$ of the house graph)**

**Vertex coloring.** The triangle $1, 2, 5$ needs 3 colors, so $\chi \ge 3$. A 3-coloring: $1 = $ red, $2 = $ blue, $5 = $ green, $3 = $ red, $4 = $ blue (check $23$: blue–red, $34$: red–blue, $41$: blue–red ✓). **$\chi = 3$.** (Brooks gives only $\chi \le \Delta = 3$, which here is attained.)

**Edge coloring.** $\Delta = 3$, so $\chi' \in \{3, 4\}$ (Vizing). Color greedily, starting at the vertices of degree 3: at vertex 1, $e_1 = 12$: $a$, $e_5 = 15$: $b$, $e_4 = 41$: $c$. At vertex 2, $e_1 = a$ is used, so $e_6 = 25$: $c$ and $e_2 = 23$: $b$. At vertex 3, $e_2 = b$, so $e_3 = 34$: $a$ (not $c$, which is already at 4 via $e_4$). Check every vertex: 1: $a, b, c$; 2: $a, c, b$; 3: $b, a$; 4: $c, a$; 5: $b, c$ — all different ✓. **$\chi' = 3 = \Delta$** (class 1).

## **6.5 (bis) The four color theorem**

### **Theorem 6.10 (Appel–Haken, 1976)**

Every planar graph satisfies $\chi(G) \le 4$. Equivalently, the regions of every plane map can be colored with four colors so that regions sharing a border receive different colors.

- It was the *four color conjecture* (Guthrie, 1852) until proved with computer assistance.
- **Five color theorem** (Heawood): $\chi \le 5$ for planar graphs; provable by hand using Corollary 6.4 and Kempe chains.
- **Six colors** follow at once from Corollary 6.4 by induction.
- Four colors may be necessary: $K_4$ is planar.
- **Tait:** the theorem is equivalent to "every bridgeless 3-regular planar graph has $\chi' = 3$".

## **6.6 Dual graphs**

### **Definition 6.11**

The **(geometric) dual** *(gráfica dual)* $G^*$ of a plane graph $G$ has one vertex inside each face of $G$; for each edge $e$ of $G$ there is an edge $e^*$ joining the vertices of the two faces on either side of $e$.

**Properties**

- $n^* = f$, $e^* = e$, $f^* = n$ (for connected $G$).
- $\deg_{G^*}(f^*) = \deg(f)$.
- A bridge of $G$ becomes a loop of $G^*$ and vice versa; edges in series become parallel edges and vice versa.
- Cycles of $G$ correspond to cut sets of $G^*$.
- If $G$ is connected, $(G^*)^* \cong G$.
- The dual depends on the embedding: different drawings of the same planar graph may have non-isomorphic duals.
- **Whitney:** a graph is planar iff it has a (combinatorial) dual.

| $G$ | $G^*$ |
|---|---|
| tetrahedron $K_4$ | $K_4$ (self-dual) |
| cube $Q_3$ | octahedron |
| dodecahedron | icosahedron |
| wheel $W_n$ | $W_n$ (self-dual) |
| $C_n$ | two vertices joined by $n$ parallel edges |

### **Example 6.6.1 (dual of the house graph)**

Faces (Example 6.3.1): $S$ (square), $T$ (triangle), $O$ (outer). Each edge of $G$ becomes an edge between the two faces on its sides:

| Edge of $G$ | Faces on its sides | Edge of $G^*$ |
|---|---|---|
| $e_1 = 12$ | $S$, $T$ | $ST$ |
| $e_2 = 23$, $e_3 = 34$, $e_4 = 41$ | $S$, $O$ | three parallel $SO$ |
| $e_5 = 15$, $e_6 = 25$ | $T$, $O$ | two parallel $TO$ |

$G^*$: 3 vertices, 6 edges; degrees $S$: 4, $T$: 3, $O$: 5, equal to the face degrees ✓. Euler: $f^* = 2 - 3 + 6 = 5 = n$ ✓. The edges in series of $G$ ($e_2, e_3, e_4$ through the degree-2 vertices 3, 4; $e_5, e_6$ through 5) became **parallel** edges in $G^*$, as the properties predict.

**Map coloring.** Coloring the faces of $G$ is coloring the vertices of $G^*$; this is how the map version of the four color theorem becomes a statement about $\chi$.

## **6.7 Applications with software**

```python
import networkx as nx

G = nx.petersen_graph()
ok, cert = nx.check_planarity(G, counterexample=True)   # cert: a Kuratowski subgraph if not planar

nx.greedy_color(G, strategy="largest_first")            # a proper coloring (upper bound for chi)
nx.greedy_color(nx.line_graph(G))                       # an edge coloring (upper bound for chi')

L = nx.line_graph(nx.complete_graph(4))                 # line graph
nx.is_isomorphic(L, nx.octahedral_graph())
```

Applications: printed circuit boards (planarity), exam and frequency scheduling (vertex coloring of a conflict graph), timetables and round-robin leagues (edge coloring), map coloring (duals).

---

# **Quick reference**

| Question | Tool |
|---|---|
| Is a sequence graphical? | sum even, $d_1 \le n - 1$, Havel–Hakimi |
| Are $G$, $H$ isomorphic? | invariants to refute; explicit bijection to prove |
| Walks of length $k$? | $(A^k)_{ij}$ |
| Connected? | $(I + A)^{n-1}$ has no zeros |
| Bridge? | edge on no cycle |
| Matching saturating $X$? | Hall: $\lvert N(S)\rvert \ge \lvert S\rvert$ |
| Minimum spanning tree? | Kruskal: cheapest edge that makes no cycle |
| Eulerian? | connected, all degrees even |
| Unicursal? | connected, exactly two odd vertices |
| Hamiltonian? | Dirac/Ore to prove; component or bipartite test to refute |
| Hamiltonian circuits of $K_n$? | $\frac{(n-1)!}{2}$; edge-disjoint: $\frac{n-1}{2}$ ($n$ odd) |
| Edges of $L(G)$? | $\frac{1}{2}\sum d_i^2 - e$ |
| Edges of $T(G)$? | $2e + \frac{1}{2}\sum d_i^2$ |
| Planar? | $n - e + f = 2$; $e \le 3n - 6$; $e \le 2n - 4$; Kuratowski |
| $\chi$, $\chi'$? | Brooks; Vizing, König; four color theorem |

---

# **Glossary English–Spanish**

| English | Spanish (syllabus) |
|---|---|
| graph / digraph | gráfica / digráfica |
| vertex, edge | vértice (punto), línea (arista) |
| loop, parallel edges, edges in series | bucle, líneas paralelas, líneas en serie |
| degree | grado |
| handshaking lemma | lema del apretón de manos |
| walk, path, circuit | paseo, trayectoria, circuito |
| adjacency / incidence matrix | matriz de adyacencia / de incidencia |
| accessibility (reachability) matrix | matriz de accesibilidad |
| circuit matrix, path matrix | matriz circuito, matriz trayectoria |
| bridge (cut edge) | línea de corte |
| cut vertex (articulation point) | punto de articulación |
| block, component | bloque, componente |
| matching | apareamiento |
| spanning tree | árbol generador |
| topological ordering | ordenamiento topológico |
| dominance digraph (tournament) | digráfica de dominancia (torneo) |
| arbitrarily traceable | trazable arbitrariamente |
| line graph, total graph | gráfica lineal, gráfica total |
| factor, factorization | factor, factorización |
| plane / planar graph | gráfica plana / planar |
| chromatic number / index | número / índice cromático |
| dual graph | gráfica dual |

---