# CS4335 Complete Step-by-Step Exam Playbook (Lectures 1–12)

> [!IMPORTANT]
> Every algorithm and topic from **Lecture 1 to Lecture 12** is structured as: **1. Goal → 2. Exact Step-by-Step Procedure (zero skipped steps) → 3. Complete Worked Mini-Example → 4. Running Time & Exam-Ready Proof / Pitfalls**. You can memorize the proof templates verbatim for the closed-book final exam.

---

## Lecture 1: Graph Representations & Euler Circuits

### 1.1 Graph Representations (`Adjacency List` vs. `Adjacency Matrix`)
- **Adjacency List**: Each vertex stores a linked list of its neighbors. Space: **`O(|V| + |E|)`**. Traversing the whole graph (BFS / DFS): **`O(|V| + |E|)`**. Best for sparse graphs.
- **Adjacency Matrix**: A `|V| × |V|` matrix where `M[u][v] = 1` iff `(u, v) ∈ E`. Checking whether an edge `(u, v)` exists takes **`O(1)`**, but space and full traversal take **`O(|V|²)`**.

### 1.2 Euler Circuit (Traverse Every Edge Exactly Once and Return to Start)
- **Goal**: Given an undirected graph `G = (V, E)` (or a country-border map), decide whether a closed tour can traverse **every edge exactly once**, and construct one if it exists.
- **Step-by-Step Procedure**:
  1. **Formulation (for map problems)**: Each country is a vertex `v ∈ V`; each shared border between two countries is an edge `e ∈ E`.
  2. **Existence Check (Euler's Theorem — BOTH conditions are mandatory!)**:
     - Condition 1: **`G` must be connected** (verify via BFS/DFS).
     - Condition 2: **Every vertex `v ∈ V` must have even degree (`deg(v)` is even)**.
  3. **Construction (Circuit Merging)**:
     - Start at any vertex and walk along unused edges until returning to the starting vertex, forming a circuit `C_1`.
     - If unused edges remain, pick a vertex `v` on `C_1` that is incident to an unused edge. Walk unused edges from `v` until returning to `v`, forming a circuit `C_2`.
     - **Splice `C_2` into `C_1` at vertex `v`**, and repeat until all edges are covered.
- **Worked Mini-Example (Merging)**:
  - Main circuit: `C_1 = 1 → 2 → 3 → 1`. Unused sub-circuit at vertex `2`: `C_2 = 2 → 4 → 5 → 2`.
  - Replace `2` in `C_1` with `C_2` ⇒ **`1 → [2 → 4 → 5 → 2] → 3 → 1`**.
- **Minimum Edges to Add (Exam Proof Template)**:
  - Suppose a connected undirected graph has **`2k` odd-degree vertices**.
  - Adding **one edge** increases the degree of its two endpoints by `1` each, changing the parity of at most **2 vertices**.
  - Adding `< k` edges (at most `k - 1` edges) can change the parity of at most `2(k - 1) = 2k - 2` vertices, leaving at least `2` odd-degree vertices. Pairing the `2k` odd vertices into `k` pairs and adding **`k` edges** makes all degrees even. (Example: `8` odd vertices ⇒ minimum **`4` edges**.)
- **Running Time**: **`O(|V| + |E|)`** using adjacency lists.

---

## Lecture 2: Greedy Interval Scheduling & Partitioning

### 2.1 Interval Scheduling (Maximum Number of Compatible Jobs)
- **Goal**: Given `n` jobs `[s_i, f_i)` for a single resource, select the **maximum-cardinality** subset of mutually compatible (non-overlapping) jobs.
- **Step-by-Step Procedure**:
  1. **Sort** all jobs in **increasing order of finish time `f_i`** (`O(n log n)`).
  2. Select the first job; record its finish time `last_f`.
  3. Scan remaining jobs in order: if **`s_i ≥ last_f`** (compatible; touching endpoints like `4 ≥ 4` are compatible), select job `i` and update `last_f = f_i`; otherwise reject it (`O(n)` scan).
- **Worked Mini-Example**: `(1,5), (3,4), (4,5), (5,6)`.
  - Sorted by `f`: `(3,4), (1,5), (4,5), (5,6)`.
  - Pick `(3,4)` (`last_f = 4`) → Reject `(1,5)` (`1 < 4`) → Pick `(4,5)` (`4 ≥ 4`, `last_f = 5`) → Pick `(5,6)` (`5 ≥ 5`) ⇒ **3 jobs**.
- **Must-Know Counterexample (Why Shortest Interval First Fails)**:
  - **`[1, 5], [4, 6], [5, 10]`** (durations `4, 2, 5`). Shortest-First picks `[4, 6]` (blocks both neighbors → `1` job); Earliest Finish picks `[1, 5]` and `[5, 10]` (`2` jobs).
- **Running Time**: **`O(n log n)`** total (**`O(n)`** after sorting).

### 2.2 Interval Partitioning (Minimum Number of Classrooms)
- **Goal**: Schedule **all** `n` lectures using the **minimum number of classrooms** (no overlapping lectures in the same room).
- **Step-by-Step Procedure**:
  1. **Sort** all lectures in **increasing order of start time `s_1 ≤ s_2 ≤ ... ≤ s_n`**.
  2. Maintain a **Min-Heap** of allocated classrooms, where each classroom's **`key` = finish time of its last scheduled lecture**.
  3. For each lecture `j = [s_j, f_j)`, inspect the minimum key `min_f` in the Min-Heap:
     - If **`min_f ≤ s_j`**: assign `j` to that classroom and update its key to `f_j` (`O(log n)`).
     - If **`min_f > s_j`**: allocate a **new classroom** and insert key `f_j` into the Min-Heap (`O(log n)`).
- **Exam-Ready Proof Template (`k ≤ depth`)**:
  > Suppose processing lecture `j` requires opening a new classroom `k` (so `k` classrooms are open).
  > 1. Since lectures are **sorted by start time**, the last lecture `i` in each of the `k - 1` earlier classrooms satisfies **`s_i ≤ s_j`**.
  > 2. Since lecture `j` could not fit into any of those `k - 1` classrooms, every such lecture `i` satisfies **`f_i > s_j`**.
  > 3. Combining both inequalities gives **`s_i ≤ s_j < f_i`**, meaning all `k - 1` earlier lectures plus lecture `j` itself are active at time `s_j`. Hence **`k` lectures overlap simultaneously at `s_j`**, so **`k ≤ depth`** (and since `depth ≤ OPT ≤ k`, `k = OPT = depth`).
- **Running Time**: **`O(n log n)`**.

---

## Lecture 3: Minimum Spanning Tree (MST)

> [!NOTE]
> Any spanning tree of a connected undirected graph on `n` vertices has **exact edge count `n - 1`**, is connected, and is acyclic.

### 3.1 Kruskal's Algorithm & Counting Distinct MSTs
- **Goal**: Find a spanning tree of minimum total edge weight.
- **Step-by-Step Procedure**:
  1. Sort all edges in **increasing order of weight**.
  2. For each edge `(u, v)` in sorted order: check **`if FIND_SET(u) != FIND_SET(v)`** (Disjoint-Set acyclicity test). If true, add `(u, v)` to the MST and call `UNION(u, v)`; otherwise discard `(u, v)`.
  3. Stop once **`n - 1` edges** are selected.
- **How to Count Distinct MSTs**:
  - Group edges by tied weights in increasing order and multiply the number of valid cycle-free choices per tie group:
  - Example: `A-B(1)`; tie group ① triangle `B-C(2), C-D(2), B-D(2)`; tie group ② `C-E(3), D-E(3)`; `E-F(4)`.
  - `A-B(1)`: `1` choice.
  - Tie group ①: Need `2` edges to connect `{B, C, D}` without a cycle → any `2` of the `3` triangle edges work ⇒ **`C(3, 2) = 3` choices** (`{BC,BD}`, `{BC,CD}`, `{BD,CD}`).
  - Tie group ②: `{B, C, D}` is already one component; to connect `E`, either `C-E(3)` or `D-E(3)` works ⇒ **`2` choices**.
  - `E-F(4)`: `1` choice.
  - Total distinct MSTs = `1 × 3 × 2 × 1 =` **`6`**.
- **Running Time**: **`O(|E| log |E|) = O(|E| log |V|)`**.

### 3.2 Prim's Algorithm
- **Goal**: Grow an MST from a single root vertex by repeatedly adding the lightest single edge leaving the current tree.
- **Step-by-Step Procedure**:
  1. Set `key[start] = 0`, `key[v] = ∞` for all other vertices, `π[v] = NIL`, `Q = V`.
  2. Extract vertex `u ∈ Q` with **minimum `key[u]`**.
  3. For every neighbor `v ∈ Q` of `u`: if **`w(u, v) < key[v]`** (⚠️ single edge weight `w(u, v)` only — NOT cumulative `d[u] + w(u, v)`!), set `key[v] = w(u, v)` and `π[v] = u`.
- **Worked Mini-Example**: `V = {A, B, C, D}`, edges `A-B(2), A-C(5), B-C(1), B-D(4), C-D(3)`, start at `A`:
  | Step | Extracted | `A` | `B` | `C` | `D` |
  | :---: | :---: | :---: | :---: | :---: | :---: |
  | Init | — | `0/NIL` | `∞` | `∞` | `∞` |
  | 1 | **`A`** | `0/NIL` | **`2/A`** | `5/A` | `∞` |
  | 2 | **`B`** *(key 2)* | — | `2/A` | **`1/B`** *(1 < 5)* | `4/B` |
  | 3 | **`C`** *(key 1)* | — | — | `1/B` | **`3/C`** *(3 < 4)* |
  | 4 | **`D`** *(key 3)* | — | — | — | `3/C` |
  Selected edges: `A-B(2), B-C(1), C-D(3)` ⇒ Total MST weight = **`6`**.
- **Running Time**: Binary Heap **`O(|E| log |V|)`**; Fibonacci Heap **`O(|E| + |V| log |V|)`**.

### 3.3 Lecture 3 Exam-Ready Proof Templates
1. **Maximum Spanning Tree (`w'(e) = -w(e)` Reduction)**:
   > Define transformed edge weights `w'(e) = -w(e)`. For any spanning tree `T`, `w'(T) = -w(T)`, so finding a minimum spanning tree under `w'` is equivalent to finding a maximum spanning tree under `w`. Sorting edges in decreasing order of `w` is identical to sorting in increasing order of `w' = -w`. Since Kruskal's algorithm is correct even with negative weights, it returns a Maximum Spanning Tree.
2. **Cut Property — Why `ℓ' ∉ A`?**:
   > By the Cut Property hypothesis, **`A` respects the cut `(S, V - S)`** — meaning **no edge in `A` crosses `(S, V - S)`**. Since `ℓ'` crosses `(S, V - S)`, we are guaranteed that **`ℓ' ∉ A`**, so removing `ℓ'` from `T` preserves `A ⊆ T'`.

---

## Lecture 4: Dijkstra's Shortest Path & Boat Rescue

### 4.1 Dijkstra's Algorithm (Non-Negative Edge Weights Only!)
- **Goal**: Find the shortest-path distances from a single source `s` to all vertices in a graph with `w(u, v) ≥ 0`.
- **Step-by-Step Procedure**:
  1. Initialize `d[s] = 0, π[s] = NIL`; `d[v] = ∞, π[v] = NIL` for `v ≠ s`; finalized set `S = ∅`.
  2. Repeatedly extract `u ∈ V \ S` with **minimum `d[u]`** and add `u` to `S`.
  3. Relax every edge `(u, v)` to `v ∈ V \ S`: if **`d[u] + w(u, v) < d[v]`**, update `d[v] = d[u] + w(u, v)` and `π[v] = u`.
  4. **Backtracking**: Follow `π[v]` backwards from target `t` to `s` and reverse the sequence.
- **Checking Whether `T_SP` Is an MST for the Given Graph**:
  1. Sum the weights of all `n - 1` edges `(π[v], v)` in `T_SP` to get `weight(T_SP)`.
  2. Compute the true MST (`n - 1` edges!) of the given graph to get `weight(MST)`.
  3. Compare both numbers explicitly (e.g., `weight(T_SP) = 25 > weight(MST) = 20 ⇒ NO`).
- **Must-Know Negative-Edge Counterexample (3 vertices)**:
  - Directed edges `a → c (2)`, `a → b (3)`, `b → c (-5)`. Dijkstra extracts `c` first and finalizes `d[c] = 2`, missing the shorter path `a → b → c` of length `3 + (-5) = -2`.
- **Running Time & Dense-Graph Comparison**:
  - **Array**: **`O(|V|²)`**.
  - **Binary Heap**: **`O(|E| log |V|)`**.
  - For a complete / dense graph (`|E| = Θ(|V|²)`), Binary Heap becomes **`O(|V|² log |V|)`**, so **Array (`O(|V|²)`) is faster**.

### 4.2 Boat Rescue (Two-Pointer Greedy)
- **Goal**: Minimize boats needed for `n` people with weights `w_i`, where each boat holds at most **2 people** with combined weight `≤ W`.
- **Step-by-Step Procedure**:
  1. Sort weights ascending; set left pointer `l = 1` (lightest) and right pointer `r = n` (heaviest).
  2. If **`w[l] + w[r] ≤ W`**: pair them on one boat (`l++`, `r--`, `boats++`).
  3. Else (`w[l] + w[r] > W`): the heaviest person goes alone (`r--`, `boats++`). Repeat until `l > r`.
- **Worked Mini-Example**: `[20, 45, 50, 55, 60, 85]`, `W = 100` → `85` alone (`85+20 > 100`), `(60, 20)`, `(55, 45)`, `50` alone ⇒ **`4` boats**.
- **Running Time**: **`O(n log n)`** (sorting dominates `O(n)` scan).

---

## Lecture 5: Advanced Greedy & Adjacent Exchange Proofs

### 5.1 Fractional Knapsack vs. 0-1 Knapsack Counterexample
- **Fractional Knapsack Procedure**: Compute unit price **`v_i / w_i`** for each item; sort in decreasing order of `v_i / w_i`; take full items until capacity `W` cannot fit the next full item, then take the exact remaining fraction (`O(n log n)`).
- **Must-Know 0-1 Knapsack Counterexample**: Capacity `W = 3`, items `(weight, value)`: `Item 1 = (1, 8)` (`v/w = 8`), `Item 2 = (2, 4)` (`v/w = 2`), `Item 3 = (3, 21)` (`v/w = 7`).
  - Greedy by `v_i / w_i` takes `Item 1` then `Item 2` ⇒ value `8 + 4 = 12`. Optimal takes `Item 3` ⇒ value **`21`**.

### 5.2 Minimizing Maximum Lateness (EDF)
- **Goal**: Schedule all jobs `(processing time t_j, deadline d_j)` sequentially without idle time on one machine to minimize `L = max_j ℓ_j`, where **`ℓ_j = max(0, f_j - d_j)`**.
- **Step-by-Step Procedure**:
  1. Sort jobs in **increasing order of deadline `d_j`** (Earliest Deadline First).
  2. Accumulate completion times `f_j = f_{prev} + t_j` starting from `t = 0`.
  3. Compute `ℓ_j = max(0, f_j - d_j)` for each job, and take **`max_j ℓ_j`** (NOT the sum!).
- **Worked Mini-Example**: `J1=(3, 6), J2=(2, 3), J3=(4, 9), J4=(2, 4)`.
  - Sorted by `d`: `J2(2,3) → f=2, ℓ=0`; `J4(2,4) → f=4, ℓ=0`; `J1(3,6) → f=7, ℓ=1`; `J3(4,9) → f=7+4=11, ℓ=2` ⇒ **Maximum Lateness `L = 2`**.
- **Exam-Ready Adjacent-Inversion Exchange Proof**:
  > Suppose adjacent job `i` immediately precedes job `j` with `d_i > d_j` (an inversion). Let `f` be the finish time of the later job in the pair (before swap: `f_j = f`; after swapping to `j → i`: `f'_i = f`).
  > - Before swap: `ℓ_j = max(0, f - d_j)`. After swap: `ℓ'_i = max(0, f - d_i)`.
  > - Since `d_i > d_j`, we have **`f - d_i < f - d_j`**, hence **`ℓ'_i ≤ ℓ_j`** (strictly `<` if `f > d_j`).
  > - Meanwhile `j` finishes earlier (`ℓ'_j ≤ ℓ_j`) and all other jobs' finish times are unchanged, so swapping does not increase the overall maximum lateness.

### 5.3 Shortest Job First (SJF) & Unordered Student-Job Pairing
- **SJF (Min Avg Waiting Time)**: Sort jobs by **processing time `t_j` ascending**. Example `[5, 1, 3]` → sorted `[1, 3, 5]`; waiting times are `0, 1, 4` → average = `5 / 3`. (`O(n log n)`.)
- **Unordered Student-Job Pairing**: Sort `n` job pay rates descending (`O(n log n)`) and `m` student hours descending (`O(m log m)`), then pair rank 1 with rank 1, rank 2 with rank 2, etc. Total time: **`O(n log n + m log m)`**.

---

## Lecture 6: Divide and Conquer

### 6.1 Iteration Method (Solving Recurrences Step by Step)
- **4-Step Recipe**:
  1. Substitute `T(n/2)` into `T(n)`, then substitute `T(n/4)`, simplifying every coefficient carefully.
  2. Write the general expression after `k` iterations (Watch for geometric progressions!).
  3. Set the base case: **`n / 2^k = 1 ⇒ 2^k = n ⇒ k = log_2 n`** (⚠️ NEVER substitute `k = n`!).
  4. Substitute `2^k = n` and `k = log_2 n` back to get the tight Big-O bound.
- **Two Essential Worked Unrollings (`T(1) = c`)**:
  - **Case 1: `T(n) = 2T(n/2) + n`**
    - Iteration 2: `2[2T(n/4) + n/2] + n = 2² T(n/4) + 2n`
    - Iteration `k`: **`2^k T(n / 2^k) + k · n`**
    - With `2^k = n` and `k = log_2 n`: `c·n + n log_2 n =` **`O(n log n)`**.
  - **Case 2: `T(n) = 4T(n/2) + n`**
    - Iteration 2: `4[4T(n/4) + n/2] + n = 4² T(n/4) + 2n + n`
    - Iteration 3: `4²[4T(n/8) + n/4] + 2n + n = 4³ T(n/8) + 4n + 2n + n`
    - Iteration `k`: **`4^k T(n / 2^k) + n(1 + 2 + 4 + ... + 2^{k-1}) = 4^k T(n / 2^k) + n(2^k - 1)`**
    - With `2^k = n ⇒ 4^k = (2^k)² = n²`: `c·n² + n(n - 1) = (c + 1)n² - n =` **`O(n²)`**.
  - Also know: `T(n) = T(n/2) + c ⇒ O(log n)`; `T(n) = 2T(n/2) + c ⇒ O(n)`.

### 6.2 Sort-and-Count Inversions (How It Works Starting from an Unsorted Array!)
- **Goal**: Count all inverted pairs `(i, j)` with `i < j` and `A[i] > A[j]` in `O(n log n)` time.
- **How are left/right inversions computed if the input is NOT sorted?**
  - **Key Insight**: We **piggyback counting on top of Merge Sort**! Recursively split the unsorted array in half all the way down to **single-element arrays** (1 element is already sorted with `0` inversions). Then merge bottom-up: at every level, the two halves `L` and `R` returned by the recursive calls are **guaranteed to be sorted**!
- **Two Rules for `Merge-and-Count(L, R)`** (pointers `i` on sorted `L`, `j` on sorted `R`):
  - If **`L[i] ≤ R[j]`**: append `L[i]` to output, add **`+ 0`**, increment `i`.
  - If **`L[i] > R[j]`**: since `L` is sorted, **every remaining element from `L[i]` to the end of `L` is greater than `R[j]`!** Append `R[j]` to output, add **`(number of remaining elements in L)`**, increment `j`.
- **Complete Worked Example from Unsorted `A = [4, 2, 5, 1, 3, 6]`**:
  1. **Split down to size 1**: Left `[4, 2, 5]` splits to `[4]` and `[2, 5]` (`[2]`, `[5]`). Right `[1, 3, 6]` splits to `[1]` and `[3, 6]` (`[3]`, `[6]`).
  2. **Bottom-up on Left `[4, 2, 5]` (computes `r_A` AND sorts Left)**:
     - Merge `[2]` & `[5]`: `2 ≤ 5` take `2` (`+0`), then `5` ⇒ `[2, 5]`, count `0`.
     - Merge `[4]` & `[2, 5]`:
       - `4 > 2`: take `2`, `1` element left in `[4]` ⇒ **`+1`**.
       - `4 ≤ 5`: take `4` (`+0`), then `5`.
       - Returns sorted **`L = [2, 4, 5]`** and **`r_A = 1`**.
  3. **Bottom-up on Right `[1, 3, 6]` (computes `r_B` AND sorts Right)**:
     - Merge `[3]` & `[6]` → `[3, 6]` (`0`); Merge `[1]` & `[3, 6]` → sorted **`R = [1, 3, 6]`** and **`r_B = 0`**.
  4. **Top-Level `Merge-and-Count` on sorted `L = [2, 4, 5]` & `R = [1, 3, 6]` (computes `r_cross`)**:
     - `2 > 1`: take `1`, remaining in `L` = `{2, 4, 5}` (3 elements) ⇒ **`+3`**.
     - `2 ≤ 3`: take `2` (`+0`). *(Remaining `L = {4, 5}`.)*
     - `4 > 3`: take `3`, remaining in `L` = `{4, 5}` (2 elements) ⇒ **`+2`**.
     - `4 ≤ 6`: take `4` (`+0`); `5 ≤ 6`: take `5` (`+0`); take `6`.
     - **`r_cross = 3 + 2 = 5`**, sorted list `[1, 2, 3, 4, 5, 6]`.
  5. **Total Inversions**: `r_A + r_B + r_cross = 1 + 0 + 5 =` **`6`**.
- **Running Time**: `T(n) = 2T(n/2) + O(n) =` **`O(n log n)`**.

### 6.3 `MinMax`, Sorted Minimum Difference, & `k`-Way Merge
- **`MinMax(A, low, high)` in `O(n)` without copying subarrays**:
  ```text
  Function MinMax(A, low, high):
      if low == high:
          return (A[low], A[low])          // Return array VALUES A[low], NOT indices low/high!
      mid = floor((low + high) / 2)
      (min1, max1) = MinMax(A, low, mid)
      (min2, max2) = MinMax(A, mid + 1, high)
      return (min(min1, min2), max(max1, max2))
  // Top level: (mn, mx) = MinMax(A, 1, n); return mx - mn.
  ```
  - Without copying: `2T(n/2) + O(1) =` **`O(n)`**. Copying subarrays costs `O(n)` per level ⇒ `2T(n/2) + O(n) =` **`O(n log n)`**.
- **Sorted Minimum Absolute Difference (`O(n)`)**:
  - Counterexample against checking only `n/2`: `A = [1, 2, 100, 200, 300]` (minimum difference is `2 - 1 = 1` at the start, not the middle!).
  - Algorithm: `best = A[1] - A[0]`; `for i = 0 to size - 2`: `if A[i+1] - A[i] < best: best = A[i+1] - A[i]` (stop at `size - 2` to prevent out-of-bounds!).
- **Merging `k` Sorted Arrays of Size `m` in `O(k · m · log k)`**:
  - Pairwise 2-way merge (`k → k/2 → ... → 1`): there are **`log_2 k` levels**, and each level processes all **`k · m`** elements once ⇒ **`O(k · m · log k)`**.

---

## Lecture 7: Basic Dynamic Programming

### 7.1 Weighted Interval Scheduling
- **Goal**: Given `n` jobs `(value v, start s, finish f)`, select mutually compatible jobs maximizing total value.
- **Step-by-Step Procedure**:
  1. **Sort** jobs by **finish time `f` ascending** and re-index `1..n`.
  2. Compute predecessor **`p[j]`**: largest index `i < j` such that **`f_i ≤ s_j`** (or `0` if none exists).
  3. Set `M[0] = 0`. For `j = 1..n`:
     - **`M[j] = max(M[j - 1], v_j + M[p[j]])`**.
     - Set **`B[j] = 1`** if `v_j + M[p[j]] > M[j - 1]`, else **`B[j] = 0`**.
  4. **Backtracking (`m = n; while m != 0`)**:
     - If **`B[m] == 1`**: select job `m` and jump to **`m = p[m]`**.
     - If **`B[m] == 0`**: **DO NOT select `m` and DO NOT jump to `p[m]`** — step back **`m = m - 1`**!
- **Worked Mini-Example**: Sorted `1:J2(v=4,0,3), 2:J5(v=5,1,4), 3:J6(v=4,3,6), 4:J4(v=6,5,8), 5:J1(v=6,3,9), 6:J3(v=7,9,12)`.
  - `p = [0, 0, 1, 2, 1, 5]` *(Note `p[3] = 1` because `f_2 = 4 > s_3 = 3`, while `f_1 = 3 ≤ 3`!)*
  - `M[1]=4 (B=1)`, `M[2]=5 (B=1)`, `M[3]=max(5, 4+4)=8 (B=1)`, `M[4]=max(8, 6+5)=11 (B=1)`, **`M[5]=max(11, 6+4)=11 (B=0!)`**, `M[6]=max(11, 7+11)=18 (B=1)`.
  - Backtrack: `m=6 (B=1) → take J3, jump p[6]=5` → `m=5 (B=0!) → step to m=4` → `m=4 (B=1) → take J4, jump p[4]=2` → `m=2 (B=1) → take J5, jump 0` ⇒ **`{J3, J4, J5}` = `18`**.
- **Running Time**: **`O(n log n)`** (sorting `O(n log n)`, DP & backtracking `O(n)`).

### 7.2 Manhattan Tourist Problem (Weighted Grid Longest Path)
- **Goal**: Walk from top-left `source (0, 0)` to bottom-right `sink (n, m)` in a weighted grid (edge weights may be **negative**), moving **only right (`→`) or down (`↓`)**, to maximize total edge weight.
- **Step-by-Step Procedure**:
  1. Set `S[0, 0] = 0`.
  2. Fill **Row `0`** left-to-right: `S[0, j] = S[0, j - 1] + right(0, j - 1)` (record arrow `←`).
  3. Fill **Column `0`** top-to-bottom: `S[i, 0] = S[i - 1, 0] + down(i - 1, 0)` (record arrow `↑`).
  4. Fill every interior vertex `(i, j)` top-to-bottom, left-to-right:
     $$S[i, j] = \max\big(S[i - 1, j] + \text{down}(i - 1, j),\ S[i, j - 1] + \text{right}(i, j - 1)\big)$$
     Record `↑` if coming from above is larger, else `←`.
  5. **Backtracking**: Start at `(n, m)` and follow recorded arrows back to `(0, 0)`.
- **Worked Mini-Example (`2×2` blocks = `3×3` grid `(0,0)` to `(2,2)`)**:
  ```text
  (0,0) --(+3)--> (0,1) --(-2)--> (0,2)
    |               |               |
  (+2)            (+4)            (+8)
    v               v               v
  (1,0) --(+4)--> (1,1) --(+5)--> (1,2)
    |               |               |
  (+3)            (-3)            (+2)
    v               v               v
  (2,0) --(+1)--> (2,1) --(+6)--> (2,2)
  ```
  - Boundaries: Row `0` = `0, 3←, 1←`; Col `0` = `0, 2↑, 5↑`.
  - Interior:
    - `S[1,1] = max(3 + 4, 2 + 4) = 7↑`
    - `S[1,2] = max(1 + 8, 7 + 5) = 12←`
    - `S[2,1] = max(7 + (-3), 5 + 1) = 6←`
    - `S[2,2] = max(12 + 2, 6 + 6) = 14↑`
  - Backtrack: `(2,2) ↑ (1,2) ← (1,1) ↑ (0,1) ← (0,0)` ⇒ Path **`Right → Down → Right → Down`**, total **`14`**.
- **Running Time**: **`O(nm)`**.

### 7.3 Ordered Student-Job Pairing DP (Non-Crossing Assignment)
- **State**: `OPT[i, j]` = maximum total earning using ordered students `S_1..S_i` and ordered jobs `J_1..J_j`.
- **Base Cases**: `OPT[0, j] = 0`, `OPT[i, 0] = 0`.
- **Recurrence** (3 mutually exclusive choices for `(S_i, J_j)`):
  $$\text{OPT}[i, j] = \max\big(\underbrace{\text{OPT}[i-1, j]}_{\text{skip } S_i},\ \underbrace{\text{OPT}[i, j-1]}_{\text{skip } J_j},\ \underbrace{h_i p_j + \text{OPT}[i-1, j-1]}_{\text{pair } S_i \text{ with } J_j}\big)$$
- **Worked Mini-Example (`h = [1, 6]`, `p = [10, 7, 2]`)**:
  | `i \ j` | `0` | `J1 (10)` | `J2 (7)` | `J3 (2)` |
  | :---: | :---: | :---: | :---: | :---: |
  | **`0`** | `0` | `0` | `0` | `0` |
  | **`S1 (1)`** | `0` | `10` | `10` | `10` |
  | **`S2 (6)`** | `0` | **`60`** | **`60`** | **`60`** |
  - Key cell `OPT[2, 2] = max(↑10, ←60, ↖10 + 6×7 = 52) = 60`: pairing both (`52`) loses to skipping `S_1` and assigning `S_2 → J_1` (`60`).
  - Contrast (`h = [4, 6]`, `p = [10, 7]`): `OPT[2, 2] = max(↑40, ←60, ↖40 + 6×7) = 82`, where pairing both beats `60`. Time: **`O(nm)`**.

---

## Lecture 8: Classic 2D DP (`LCS`, `SCS`, `0-1 Knapsack`)

### 8.1 Longest Common Subsequence (`LCS`)
- **Step-by-Step Procedure**:
  1. Set `c[i, 0] = 0` and `c[0, j] = 0`.
  2. Fill top-to-bottom, left-to-right:
     - If **`x[i] == y[j]`**: `c[i, j] = c[i-1, j-1] + 1` (`b = 1`, `↖`).
     - If **`x[i] != y[j]`**: `c[i, j] = max(c[i-1, j], c[i, j-1])` (**`+ 0`!** `b = 2 (↑)` if top ≥ left, else `b = 3 (←)`).
  3. **Backtracking**: Start at `(m, n)`, stop when `p == 0 OR q == 0`. **Print `x[p]` ONLY when `b[p, q] == 1 (↖)`** (`p--, q--`). For `b == 2`, only `p--`; for `b == 3`, only `q--`.
- **Worked Mini-Example**: `X = "ab"`, `Y = "ac"` ⇒ `c[1,1]=1↖, c[1,2]=1←, c[2,1]=1↑, c[2,2]=1↑` → LCS = **`"a"`**. Time: **`O(mn)`**.

### 8.2 Shortest Common Supersequence (`SCS`)
- **Goal**: Find the shortest sequence `Z` containing both `X` and `Y` as subsequences.
- **Step-by-Step Procedure**:
  1. **Boundaries**: **`c[i, 0] = i`** (`0, 1, ..., m`) and **`c[0, j] = j`** (`0, 1, ..., n`).
  2. Fill top-to-bottom, left-to-right (**SCS ALWAYS adds `+ 1`!**):
     - If **`x[i] == y[j]`**: `c[i, j] = c[i-1, j-1] + 1` (`b = 1`, `↖`).
     - If **`x[i] != y[j]`**: `c[i, j] = min(c[i-1, j], c[i, j-1]) + 1` (`b = 2 (↑)` if top ≤ left, else `b = 3 (←)`).
  3. **Backtracking (Prints on EVERY step; stops only when `p == 0 AND q == 0`)**:
     ```text
     p = m; q = n
     while p != 0 or q != 0:
         if p == 0:            print y[q]; q = q - 1
         else if q == 0:       print x[p]; p = p - 1
         else if b[p, q] == 1: print x[p]; p = p - 1; q = q - 1
         else if b[p, q] == 2: print x[p]; p = p - 1
         else:                 print y[q]; q = q - 1
     ```
     - **Why `if p == 0` / `else if q == 0`?** `p == 0` means `X` is completely exhausted, while `Y` still has unprinted prefix characters `Y[1..q]` that MUST be output for a valid supersequence (e.g., `X="b", Y="ab"` matches `'b'` to reach `p=0, q=1`, then `if p == 0` prints `'a'` → `"ab"`).
- **Worked Mini-Example**: `X = "ab"`, `Y = "ac"` ⇒ `c[1,1]=1↖, c[1,2]=2←, c[2,1]=2↑, c[2,2]=3↑` → SCS = **`"acb"`** (or `"abc"`, length `3`). Time: **`O(mn)`**.

### 8.3 0-1 Knapsack
- **Step-by-Step Procedure**:
  1. Rows `i = 0..n`, columns `w = 0..W`. Set row `0` and column `0` to **`0`**.
  2. Fill row by row:
     - If **`w_i > w`** (too heavy): copy directly above: `OPT[i, w] = OPT[i - 1, w]`.
     - If **`w_i ≤ w`**: **`OPT[i, w] = max(OPT[i - 1, w], v_i + OPT[i - 1, w - w_i])`**.
     - *(Sanity Check: Values going down any column NEVER decrease!)*
  3. **Backtracking**: Start at `(n, W)`:
     - If `OPT[i, w] == OPT[i - 1, w]`: item `i` was NOT taken → `i = i - 1`.
     - If `OPT[i, w] > OPT[i - 1, w]`: **take item `i`** → `w = w - w_i`, `i = i - 1`.
- **Worked Mini-Example**: `W = 5`, items `(v, w)`: `1:(3,2), 2:(4,3), 3:(5,4)`:
  - Row `0`: `0, 0, 0, 0, 0, 0`
  - Row `1 (3,2)`: `0, 0, 3, 3, 3, 3`
  - Row `2 (4,3)`: `0, 0, 3, 4, 4, 7` *(at `w=5`: `4 + OPT[1, 2] = 4 + 3 = 7`)*
  - Row `3 (5,4)`: `0, 0, 3, 4, 5, 7` *(at `w=5`: `max(7, 5 + OPT[2, 1]) = 7`)*
  - Backtrack `(3,5)=7 == (2,5)` skip 3 → `(2,5)=7 > (1,5)=3` take **Item 2**, jump `(1,2)=3 > (0,2)=0` take **Item 1** ⇒ `{1, 2}` = **`7`**.
- **Running Time & Pseudo-Polynomial Explanation**:
  - Running time: **`O(nW)`**. It is **pseudo-polynomial** (not polynomial) because capacity `W` takes only **`log_2 W` bits** to represent in input, so `W = 2^(log_2 W)` is **exponential** in the input bit-length.

---

## Lecture 9: Bellman-Ford & Palindrome DP Variants

### 9.1 Bellman-Ford Algorithm (Handles Negative Edges & Detects Negative Cycles)
- **Step-by-Step Procedure** (`|V|` vertices, source `s`):
  1. `i = 0`: `d[s] = 0/NIL`, all other `d[v] = ∞/NIL`.
  2. For `i = 1, 2, ..., |V| - 1` AND detection round **`i = |V|`**:
     - Compute every cell in row `i` using **ONLY values from row `i - 1`**:
       `d_i[v] = min(d_{i-1}[v], min_{(u,v) ∈ E} (d_{i-1}[u] + w(u, v)))`.
  3. **Negative-Cycle Test**: If any vertex satisfies **`d_{|V|}[v] < d_{|V|-1}[v]`**, a reachable **negative-weight cycle exists**.
  4. **Early Termination**: If row `i` is **identical** to row `i - 1`, stop immediately — distances will never change again, and no reachable negative cycle exists.
- **Worked Mini-Example**: `V = {A, B, C, D}`, source `A`, edges `A→B(4), A→C(10), B→C(-2), C→D(3), D→B(-3)`:
  - `i=0`: `A:0, B:∞, C:∞, D:∞`
  - `i=1`: `A:0, B:4/A, C:10/A, D:∞`
  - `i=2`: `A:0, B:4/A, C:2/B, D:13/C`
  - `i=3`: `A:0, B:4/A, C:2/B, D:5/C`
  - `i=4`: **`B` drops to `2/D`** (`< 4`) ⇒ negative cycle **`B → C(-2) → D(3) → B(-3)`**, weight **`-2 < 0`**.
- **Running Time**: **`O(|V| · |E|)`**.

### 9.2 The Three Single-String Palindrome DP Tables (`s[0..n-1]`, Upper-Right Triangle, Fill Bottom-Up `i = n-1 → 0`)

> [!IMPORTANT]
> A **palindrome** reads the same forwards and backwards (e.g., `"aba"`, `"bb"`). Peeling off outer ends `s[i]` and `s[j]` leaves inner substring `[i + 1 .. j - 1]`, which is cell **`↙` (bottom-left)**! All three palindrome tables look at **`↙` (`i+1, j-1`), `↓` (`i+1, j`), `←` (`i, j-1`)**.

1. **Longest Palindromic Subsequence (`LPS` — characters need NOT be contiguous)**:
   - Base cases: Diagonal `DP[i, i] = 1`; below diagonal (`i > j`) `= 0`.
   - Match (`s[i] == s[j]`): **`DP[i, j] = DP[i+1, j-1] + 2`** (*both ends add `2` chars!*).
   - Mismatch (`s[i] != s[j]`): **`DP[i, j] = max(DP[i+1, j], DP[i, j-1])`** (`+ 0`).
   - Example `s = "abca"`: diagonal `1`, `[0,1]=[1,2]=[2,3]=[0,2]=[1,3]=1`, **`[0,3] = ↙[1,2] + 2 = 1 + 2 = 3`** (`"aba"` or `"aca"`).
2. **Minimum Insertions to Form a Palindrome**:
   - Base cases: Diagonal `DP[i, i] = 0` (*a single char needs `0` insertions!*); `i > j` `= 0`.
   - Match (`s[i] == s[j]`): **`DP[i, j] = DP[i+1, j-1]`** (*`+ 0`, free copy!*).
   - Mismatch (`s[i] != s[j]`): **`DP[i, j] = 1 + min(DP[i+1, j], DP[i, j-1])`** (*`+ 1` insertion*).
   - Example `s = "abca"`: diagonal `0`, len-2 `[0,1]=[1,2]=[2,3]=1`, len-3 `[0,2]=[1,3]=2`, **`[0,3] = ↙[1,2] = 1`** (check: `n - LPS = 4 - 3 = 1`).
3. **Longest Palindromic Substring (MUST be contiguous — NO skipping!)**:
   - Stores **Boolean `T / F`** (no arithmetic!).
   - Base cases: `DP[i, i] = T`; `DP[i, i+1] = (s[i] == s[i+1])`.
   - General (`j ≥ i + 2`): **`DP[i, j] = (s[i] == s[j]) AND DP[i+1, j-1]`** (`↙` must be `T`!).
   - Example `s = "babad"`: `DP[0,2] = T` (`"bab"`), `DP[1,3] = T` (`"aba"`) ⇒ max length **`3`**.
- **Running Time** (all three): **`O(n²)`**.

---

## Lecture 10: KMP String Matching

> [!WARNING]
> **All KMP indices in this course are `1-based`: `P[1..m]` and `T[1..n]`.**

### 10.1 Linear-Time Failure Function `f(q)` & Comparison Counting
- **Meaning**: `f(q)` is the largest `r < q` such that prefix `P[1..r]` equals suffix `P[q-r+1..q]`.
- **Step-by-Step Procedure** (each test `P[q]` vs. `P[k+1]` counts as **1 comparison**):
  1. Set **`f(1) = 0`**.
  2. To compute `f(q)`, start with **`k = f(q - 1)`**.
  3. Compare **`P[q]`** with **`P[k + 1]`** (ALWAYS `+ 1`!):
     - **Match (`P[q] == P[k + 1]`)**: set **`f(q) = k + 1`** and stop.
     - **Mismatch (`P[q] != P[k + 1]`)**:
       - If **`k > 0`**: fall back **`k = f(k)`** (NEVER `f(k + 1)`!) and return to Step 3.
       - If **`k == 0`**: after comparing against `P[1]` and failing, set **`f(q) = 0`** and stop.
- **Worked Mini-Example (`P = "abacabaad"`)**:
  - `f(1..7) = [0, 0, 1, 0, 1, 2, 3]`.
  - **`f(8)` (`P[8] = 'a'`, start `k = f(7) = 3`)**:
    1. `P[8]('a')` vs. `P[3+1] = P[4]('c')` (mismatch) → `k = f(3) = 1`.
    2. `P[8]('a')` vs. `P[1+1] = P[2]('b')` (mismatch) → `k = f(1) = 0`.
    3. `P[8]('a')` vs. `P[0+1] = P[1]('a')` (**match!**) → **`f(8) = 0 + 1 = 1`** (**`3` comparisons**).
  - **`f(9)` (`P[9] = 'd'`, start `k = f(8) = 1`)**:
    1. `P[9]('d')` vs. `P[2]('b')` (mismatch) → `k = f(1) = 0`.
    2. `P[9]('d')` vs. `P[1]('a')` (mismatch) → **`f(9) = 0`** (**`2` comparisons**).

### 10.2 KMP Scan Algorithm & `2|T|` Amortized Proof
- **Step-by-Step Procedure**: Start `i = 1, q = 0`. Each step compares **`T[i]`** with **`P[q + 1]`**:
  1. **Match**: `i++`, `q++`. If `q == |P|`, report match at `i - |P|` and set `q = f(q)`.
  2. **Mismatch & `q > 0`**: **`i` stays fixed!** Update **`q = f(q)`** and compare the same `T[i]` against the new `P[q + 1]`.
  3. **Mismatch & `q == 0`**: advance **`i++`**.
- **Worked Scan Trace (`T = "cababaca"`, `P = "abaca"`, `f = [0, 0, 1, 0, 1]`)**:
  - Step 1: `i=1, q=0`, `'c' != 'a'` (`q=0` mismatch) → `i=2`.
  - Steps 2–4: match `'a','b','a'` → `i=5, q=3` (head `i-q = 2`).
  - **Step 5 (`q > 0` mismatch)**: `T[5]('b') != P[4]('c')` → **`i=5` stays fixed**, **`q = f(3) = 1`** (pattern head shifts `2 → 4`).
  - Steps 6–9: `T[5]('b') == P[2]('b')`, then `'a','c','a'` match → **`q = 5 == |P|` (found at index 4!)** in 9 total comparisons (`≤ 2×8 = 16`).
- **Exam-Ready Proof (`≤ 2|T|` Comparisons)**:
  > After every character comparison, at least one of two monotonic positions advances to the right:
  > 1. Either the **text pointer `i`** advances by `1` (on a match, or a mismatch with `q = 0`);
  > 2. Or `i` stays fixed while `q` drops to `f(q) < q`, shifting the **head of the pattern (`i - q`)** forward by at least `1`.
  > Since each of `i` and `i - q` can advance at most `|T|` times, Scan performs at most **`2|T|`** comparisons (`O(|T|)`). Combined with `O(|P|)` failure-function construction, total KMP time is **`O(|P| + |T|)`** (vs. brute-force `O(|T||P|)`).

---

## Lecture 11: Maximum Flow & Maximum Bipartite Matching

### 11.1 Ford-Fulkerson vs. Edmonds-Karp
- **Step-by-Step Procedure (Edmonds-Karp)**:
  1. Initialize all flows to `0`; residual capacity `c_f(u, v) = c(u, v)`.
  2. Use **BFS** in the residual network `G_f` to find an `s → t` augmenting path `p` with the **fewest edges**.
  3. Compute bottleneck capacity **`c_f(p) = min_{(u, v) ∈ p} c_f(u, v)`**.
  4. Update every edge `(u, v)` on `p`:
     - **Forward residual capacity**: `c_f(u, v) -= c_f(p)` (when `0`, edge disappears).
     - **Backward residual capacity**: `c_f(v, u) += c_f(p)` (allows canceling/rerouting flow later).
  5. Add `c_f(p)` to total flow and repeat from Step 2 until no `s → t` path exists in `G_f`.
- **Worked Mini-Example**: `s→A(6), A→t(4), s→B(3), B→t(7), A→B(5)`.
  1. `s → A → t` (2 edges): `min(6,4) = 4` (`s→A` left `2`, `A→t` left `0`).
  2. `s → B → t` (2 edges): `min(3,7) = 3` (`s→B` left `0`, `B→t` left `4`).
  3. `s → A → B → t` (3 edges): `min(2,5,4) = 2` (`s→A` left `0`).
  4. No outgoing capacity from `s` ⇒ Maximum Flow = `4 + 3 + 2 =` **`9`**.
- **Ford-Fulkerson vs. Edmonds-Karp (`10^9` Diamond Graph)**:
  - **Ford-Fulkerson** (arbitrary path): **`O(|E| · |f*|)`** (not polynomial!). On the diamond graph (`s→u, u→t, s→v, v→t` all `10^9`, middle bridge `u → v = 1`), alternating `s→u→v→t (+1)` and `s→v→u→t (+1)` via the reverse residual edge takes **`2 × 10^9` iterations**.
  - **Edmonds-Karp** (BFS shortest-edge path): **`O(|V| · |E|²)`** (each edge can be critical at most `O(|V|)` times ⇒ `O(|V|·|E|)` augmentations × `O(|E|)` BFS). On the diamond graph, BFS takes `s → u → t` then `s → v → t` in just **`2` iterations**.

### 11.2 Cut Capacity, Max-Flow Min-Cut Theorem & Maximum Bipartite Matching
- **Cut Capacity `|cut(V_1, V_2)|`** (`s ∈ V_1, t ∈ V_2`):
  - Check **every vertex in `V_1` one by one** and sum `c(u, v)` for all directed edges `(u, v)` with **`u ∈ V_1` and `v ∈ V_2`**.
  - **Ignore** all backward edges from `V_2` to `V_1` (do NOT add and do NOT subtract!).
- **Max-Flow Min-Cut Theorem (`max |f| = min |cut|`) & Finding Min-Cut from `G_f`**:

![Max-Flow Min-Cut Theorem & Residual Graph Cut Diagram](../assets/maxflow_mincut_diagram.png)

  - Run BFS/DFS from `s` in the **final residual graph `G_f`** using ONLY edges with residual capacity `> 0`: reachable vertices form **`V_1`**, unreachable vertices form **`V_2`**.
  - Notice why `s → A` still having residual `4 > 0` is completely valid: it pulls `A` into `V_1 = {s, A}` (so `s → A` is an **internal edge**, not in the cut), while every outgoing edge from `V_1` to `V_2` (`s→B, A→B, A→t`) is 100% saturated (`4 + 2 + 4 = 10 = max |f|`), and reverse edge `B → A` (`0/7`) is ignored.
- **Maximum Bipartite Matching Reduction (`G = (L ∪ R, E)` → `G'`)**:
  1. Add source `s` and directed edges `(s, u)` for all `u ∈ L`.
  2. Orient all original edges in `E` from `L` to `R`.
  3. Add sink `t` and directed edges `(v, t)` for all `v ∈ R`.
  4. Assign **capacity `1`** to **every edge** in `G'`. The maximum flow value in `G'` equals the maximum matching size `|M|` in `G`.

---

## Lecture 12: `P`, `NP`, `NP-Complete` & Reductions

### 12.1 Core Definitions
- **`P`**: Problems **solvable** in polynomial time `O(n^k)` (e.g., `Euler Circuit`, `Shortest Path`, MST, KMP, Edmonds-Karp).
- **`NP`**: Problems whose candidate solutions are **verifiable** in polynomial time (NOT "Not Polynomial"! Note **`P ⊆ NP`**).
- **`NP-Complete (NPC)`**: A problem `X` is `NP-Complete` iff (1) `X ∈ NP`, and (2) every problem `Y ∈ NP` is polynomial-time reducible to `X` (`Y ≤_p X`).
- **Exponential Hardware Bound**: For a `2^n` algorithm, a computer **`1024` (`2^{10}`) times faster** increases the solvable instance size only from `k` to **`k + 10`** (`1024 × 2^k = 2^{k+10}`).

### 12.2 Proving NP-Completeness & `HC ≤_p LSP`
- **Reduction Direction**: To prove a new problem `Z ∈ NP` is `NP-Complete`, pick a **known `NP-Complete` problem `B`** (e.g., `SAT`, `3-SAT`, `Vertex Cover`, `Hamilton Circuit`) and prove **`B ≤_p Z`** (so if `Z` were solvable in polynomial time, `B` would also be solvable in polynomial time, making `Z` at least as hard as `B`).
- **Exam-Ready 3-Step Proof of `Hamilton Circuit (HC) ≤_p Longest Simple Path (LSP)`**:
  1. Set the length of **every edge** in the `n`-vertex graph `G = (V, E)` to **`1`**.
  2. For each edge `(u, v) ∈ E`: use the `LSP` algorithm to find a longest simple `u–v` path `P` in `G`. If `P` has length **`n - 1`**, add `(u, v)` to form a Hamilton circuit, print it, and stop.
  3. If no edge `(u, v)` yields a simple path of length `n - 1`, output that no Hamilton circuit exists.
- **Must-Know NP-Complete Problem Names**: `SAT` (first NPC problem, Cook 1971), `3-SAT`, `Hamilton Circuit`, `Longest Simple Path`, `Vertex Cover`, `Maximum Clique`, `Independent Set`, `0-1 Knapsack (decision version)`.
