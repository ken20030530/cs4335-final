# CS4335 全 12 課・全 Case「考場手寫滿分英文範本 ＋ 中文白話詳解」

> [!IMPORTANT]
> **這份專為你「真正在考場手寫」重新改寫**：
> - **✍️ Exam Answer（考場直接照抄版）**：全部刪掉課本長篇大論，只留助教給滿分真正要看的那 **3–6 行超短自然英文** 與 **考卷精簡版表格**，照著寫 2 小時一定寫得完！
> - **💡 中文白話解釋**：每題底下用大白話拆解「為什麼這樣算」、「每格怎麼來」、「防錯地雷」。

---

## Lecture 1 — Euler Circuit（全 3 種 Case）

![Lecture 1 Euler Circuit All 3 Cases](../assets/model_l1_euler.png)

### Question 1 (All 3 Cases: Merging, Odd Degrees, Disconnected Map)
- **(a)** Construct an Euler circuit for Graph **(A)** by circuit merging.
- **(b)** Find the minimum edges to add to Graph **(B)** to get an Euler circuit, and prove fewer edges cannot work.
- **(c)** Does Graph **(C)** have an Euler circuit? For a country map, design an algorithm to check if an Euler tour across all borders exists (formulation, conditions, running time).

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Graph (A) is connected and all degrees are even:
    deg(1)=deg(3)=deg(4)=deg(5)=2, deg(2)=4. So Euler circuit exists.
    C1 = 1 -> 2 -> 3 -> 1
    C2 = 2 -> 4 -> 5 -> 2  (unused edges from vertex 2)
    Merge C2 into C1 at 2:  1 -> 2 -> 4 -> 5 -> 2 -> 3 -> 1.

(b) Odd vertices: B, C, D, E (4 odd vertices). Min edges to add = 2 (e.g., (B,C) and (D,E)).
    Proof:
    - Adding 1 edge increases degree of 2 vertices by 1 (changes parity of at most 2 vertices).
    - If we add <= 1 edge, at most 2 vertices change, leaving >= 2 odd vertices.
    - So at least 4 / 2 = 2 edges are needed.

(c) Graph (C): NO, because it is disconnected (2 separate components).
    Map algorithm:
    - Formulation: each country = vertex in V; each shared border = edge in E.
    - Check 2 conditions:
      (1) G is connected (using BFS/DFS).
      (2) Every vertex has even degree.
    - Time: O(|V| + |E|) (using adjacency list).
```

### 💡 中文白話解釋
- **(a)** 考合圈法：先隨便繞一圈回到起點 `C1`，再從 `C1` 上還有剩餘邊的點 `2` 繞出小圈 `C2`，把 `C1` 裡的 `2` 替換成整條 `C2` 就收工！
- **(b)** 考補邊下界：記得寫 **`edge`**（千萬別寫成 `degree`！），公式就是 **`奇數點個數 ÷ 2`**，並順手寫一句「少於 `k` 條邊最多改 `2(k-1)` 個點，一定還會留奇數點」。
- **(c)** 考連通陷阱：就算每個點度數都是偶數 `2`，只要圖斷成兩塊就**沒有** Euler circuit！設計演算法一定寫滿 3 件事：**點邊定義**＋**連通**＋**全偶數度**＋**`O(|V|+|E|)`**。

---

## Lecture 2 — Interval Scheduling & Interval Partitioning（全 Case）

### Question 2.1 (Interval Scheduling — Unsorted, Touching Endpoints, Counterexample)
- **(a)** Jobs `(start, finish)`: `(0, 8), (3, 4), (1, 5), (4, 5), (5, 7), (4, 9)`. Find max compatible subset + running time.
- **(b)** Give a counterexample proving **Shortest Interval First** fails.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Sort by finish time: (3,4), (1,5), (4,5), (5,7), (0,8), (4,9).
    - Pick (3,4), last_f = 4
    - Reject (1,5)  [1 < 4]
    - Pick (4,5), last_f = 5  [4 >= 4]
    - Pick (5,7), last_f = 7  [5 >= 5]
    - Reject (0,8)  [0 < 7]
    - Reject (4,9)  [4 < 7]
    Answer: {(3,4), (4,5), (5,7)}, size = 3.
    Time: O(n log n) total; O(n) after sorting.

(b) Counterexample: [1,5], [4,6], [5,10].
    - Shortest First picks [4,6] (len 2) -> blocks both -> 1 job.
    - Optimal picks [1,5] and [5,10] -> 2 jobs.
```

### 💡 中文白話解釋
- 按**結束時間 `f` 由小到大排**，只要 `新開始 ≥ 舊結束` 就選（端點剛好碰在一起如 `4 ≥ 4` 算相容！）。
- 注意題目有沒有問**排序後時間（`O(n)`）**還是**總時間（`O(n log n)`）**，兩個都寫最安全！

---

### Question 2.2 (Interval Partitioning — Min-Heap Trace & `k ≤ depth` Proof)
Lectures: `(0, 3), (0, 2), (2, 5), (3, 6), (4, 6)`.
- **(a)** Run greedy Interval Partitioning (state Min-Heap key, assignment, time).
- **(b)** Prove $k \le \text{depth}$ if lecture $j$ opens new classroom $k$.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Min-Heap key = finish time of each room's last lecture.
    Sort by start time: (0,2), (0,3), (2,5), (3,6), (4,6).
    - (0,2): open Room 1 (key=2)
    - (0,3): min_f=2 > 0 -> open Room 2 (key=3)
    - (2,5): min_f=2 <= 2 -> Room 1 (key: 2 -> 5)
    - (3,6): min_f=3 <= 3 -> Room 2 (key: 3 -> 6)
    - (4,6): min_f=5 > 4 -> open Room 3 (key=6)
    Rooms = 3.  R1: (0,2),(2,5) | R2: (0,3),(3,6) | R3: (4,6).
    Time: O(n log n).

(b) Proof (k <= depth):
    Suppose lecture j opens new room k:
    1. Sorted by start time  =>  s_i <= s_j  (for last lecture i in rooms 1..k-1).
    2. j cannot fit in rooms 1..k-1  =>  f_i > s_j.
    3. Thus s_i <= s_j < f_i for all k-1 lectures + j itself.
    4. So k lectures overlap at time s_j  =>  k <= depth.
```

### 💡 中文白話解釋
- 分教室改按 **開始時間 `s`** 排；Min-Heap 存每間教室**最早幾點下課 (`finish time`)**。
- 證明記住這 **4 行口訣**（千萬別再寫反成 `s_j > f_i`！）：① 排了 start 所以前面都已經開始 `s_i ≤ s_j`；② 塞不進去所以前面都**還沒下課 `f_i > s_j`**；③ 夾起來 `s_i ≤ s_j < f_i`；④ 代表同時有 `k` 堂課撞在一起 ➔ `k ≤ depth`！

---

## Lecture 3 — MST：Kruskal、Prim、數幾棵 MST、兩大證明（全 Case）

![Lecture 3 Undirected Weighted Graph with Negative Edge and Ties](../assets/model_l3_mst.png)

### Question 3.1 (Kruskal, Prim, Negative Edge, MST Count, Complexities)
- **(a)** Run Kruskal on $G$ above (exact order, total weight, cycle-check condition, distinct MST count).
- **(b)** Run Prim starting from $A$ (`key/π` table) + running times of Kruskal, Prim (Binary Heap), Prim (Fibonacci Heap).

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Cycle check in Kruskal:  if FIND_SET(u) != FIND_SET(v)
    Sorted edges: (A,B,-2), (B,C,2), (C,D,2), (B,D,2), (D,E,3), (D,F,4), (E,F,4), (A,C,5), (C,E,6)
    1. (A,B) = -2  -> Pick
    2. (B,C) =  2  -> Pick
    3. (C,D) =  2  -> Pick
    4. (B,D) =  2  -> Reject (cycle B-C-D-B)
    5. (D,E) =  3  -> Pick
    6. (D,F) =  4  -> Pick  (5 edges = n - 1, Done!)
    Total weight = -2 + 2 + 2 + 3 + 4 = 9.

    Distinct MSTs = 3 x 2 = 6.
    - Weight 2 triangle {B,C,D}: choose any 2 of 3 edges -> C(3,2) = 3 ways.
    - Weight 4 to connect F: choose (D,F) or (E,F) -> 2 ways.
```

**(b) Prim's Table (Start = `A`):**

| Pick | `A` | `B` | `C` | `D` | `E` | `F` |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Init | `0/-` | `∞` | `∞` | `∞` | `∞` | `∞` |
| `A` | `0/-` | `-2/A` | `5/A` | `∞` | `∞` | `∞` |
| `B` | `0/-` | `-2/A` | `2/B` | `2/B` | `∞` | `∞` |
| `C` | `0/-` | `-2/A` | `2/B` | `2/B` | `6/C` | `∞` |
| `D` | `0/-` | `-2/A` | `2/B` | `2/B` | `3/D` | `4/D` |
| `E` | `0/-` | `-2/A` | `2/B` | `2/B` | `3/D` | `4/D` |
| `F` | `0/-` | `-2/A` | `2/B` | `2/B` | `3/D` | `4/D` |

```text
    MST edges: (A,B)=-2, (B,C)=2, (B,D)=2, (D,E)=3, (D,F)=4. Total weight = 9.
    Running times:
    - Kruskal:                O(|E| log |V|)
    - Prim (Binary Heap):     O(|E| log |V|)
    - Prim (Fibonacci Heap):  O(|E| + |V| log |V|)
```

### 💡 中文白話解釋
- **負權邊 `-2` 對 MST 完全沒影響**，照樣由小到大排第一個選進來！
- **兩個必防地雷**：① 總重一定要把選中的 `n - 1 = 5` 條邊全加起來；② 複雜度是 **`O(|E| log |V|)`（相乘，沒有加號！）**，只有 Fibonacci Heap 中間有加號 `O(|E| + |V| log |V|)`！
- **Prim 跟 Dijkstra 的差別**：Prim 表格看的是**「單條邊權重 `w(u, v)`」**（例如從 `B` 更新 `C` 寫 `2/B`，不是 `-2 + 2 = 0`！）。

---

### Question 3.2 (Max Spanning Tree Proof & Cut Property Proof)
- **(a)** Prove Kruskal in decreasing order gives a Maximum Spanning Tree.
- **(b)** In Cut Property (`T' = T ∪ {ℓ} \ {ℓ'}`), prove why `ℓ' ∉ A` and why `T'` is an MST.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Max Spanning Tree Proof:
    Let w'(e) = -w(e) for every edge e.
    For any tree T:  w'(T) = -w(T).
    So MST under w'  <=>  Max Spanning Tree under w.
    Sorting w decreasing  <=>  sorting w' increasing.
    Since Kruskal works with negative weights, it returns a Max Spanning Tree.

(b) Cut Property Proof (when l not in T):
    - Adding l to T forms a cycle C. Since l crosses (S, V-S), another edge l' in T on C must also cross (S, V-S).
    - Why l' not in A: By assumption, NO edge in A crosses (S, V-S). Since l' crosses it, l' not in A.
    - Let T' = T U {l} \ {l'}. Then T' is a spanning tree and A U {l} subset T'.
    - Since l is lightest crossing (S, V-S), w(l) <= w(l') => w(T') <= w(T), so T' is an MST.
```

### 💡 中文白話解釋
- **(a)** 千萬不要寫「從大挑到小就會最大」（那會拿 0 分！），直接背這 **5 行負號歸約法**（就像把紅包貼負號變找最小）。
- **(b)** 為什麼 `ℓ' ∉ A`？只有一句話：**前提說好了 `A` 裡面沒有任何邊跨過這條河（cut），`ℓ'` 跨過了河，所以 `ℓ'` 絕對不在 `A` 裡！**

---

## Lecture 4 — Dijkstra ＆ Boat Rescue（全 Case）

![Lecture 4 Dijkstra vs MST and Negative-Edge Counterexample](../assets/model_l4_dijkstra.png)

### Question 4.1 (Dijkstra Table, `T_SP` vs MST, Dense Graph, Negative-Edge Counterexample)
- **(a)** Run Dijkstra from `1` on Graph **(A)** and backtrack shortest path `1 → 6`.
- **(b)** Is $T_{\text{SP}}$ an MST for Graph **(A)**? Justify with exact weights.
- **(c)** Compare Array vs. Binary Heap Dijkstra when $|E| = \Theta(|V|^2)$. Trace why Dijkstra fails on Graph **(B)**.

### ✍️ Exam Answer（考場直接這樣寫）

**(a) Dijkstra Table (Source = `1`):**

| `S` | `1` | `2` | `3` | `4` | `5` | `6` |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| `{}` | `0/-` | `∞` | `∞` | `∞` | `∞` | `∞` |
| `{1}` | `0/-` | `4/1` | `8/1` | `∞` | `∞` | `∞` |
| `{1,2}` | `0/-` | `4/1` | `8/1` | `14/2` | `∞` | `∞` |
| `{1,2,3}` | `0/-` | `4/1` | `8/1` | `11/3` | `15/3` | `∞` |
| `{1,2,3,4}` | `0/-` | `4/1` | `8/1` | `11/3` | `15/3` | `15/4` |
| `{1,2,3,4,5,6}` | `0/-` | `4/1` | `8/1` | `11/3` | `15/3` | `15/4` |

```text
    Backtracking: 6 <- 4 <- 3 <- 1.
    Shortest path: 1 -> 3 -> 4 -> 6, total length = 15.

(b) NO.
    - T_SP edges (5 edges): (1,2)=4, (1,3)=8, (3,4)=3, (3,5)=7, (4,6)=4 -> weight = 26.
    - True MST   (5 edges): (1,2)=4, (2,3)=5, (3,4)=3, (4,6)=4, (5,6)=2 -> weight = 18.
    Since 26 > 18, T_SP is NOT an MST.

(c) Dense graph (|E| = |V|^2):
    - Array:       O(|V|^2)
    - Binary Heap: O(|E| log |V|) = O(|V|^2 log |V|)
    => Array is faster.

    Negative-edge failure on Graph (B) (source = a):
    - From a: d[b]=3, d[c]=2.
    - Dijkstra picks min c (d[c]=2) and locks c forever.
    - Misses shorter path a -> b -> c = 3 + (-5) = -2.
```

### 💡 中文白話解釋
- **(b) 必檢查**：6 個點一定要數滿 **`5` 條邊**，而且 **`T_SP` 的總重（26）** 跟 **真 MST 總重（18）** 兩個數字都要寫出來比大小，才拿滿分！
- **(c)** 稠密圖直接把 `|E| = |V|²` 代進 Binary Heap 變 `O(|V|² log |V|)`，馬上看出 Array `O(|V|²)` 贏！

---

### Question 4.2 (Boat Rescue — Both Pairing & Solo Cases)
Weights `[85, 50, 20, 60, 45, 55]`, max 2 people/boat, capacity $W = 100$. Find min boats + time.

### ✍️ Exam Answer（考場直接這樣寫）
```text
Sort ascending: [20, 45, 50, 55, 60, 85].
- 20 + 85 = 105 > 100 -> Boat 1: {85}
- 20 + 60 =  80 <= 100 -> Boat 2: {20, 60}
- 45 + 55 = 100 <= 100 -> Boat 3: {45, 55}
- 50 left alone        -> Boat 4: {50}
Min boats = 4.  Time: O(n log n).
```

### 💡 中文白話解釋
- 排序後「最輕配最重」：塞不下就最重自己坐一船，塞得下兩人合坐一船。排序 `O(n log n)` ＋ 掃描 `O(n)` = **`O(n log n)`**。

---

## Lecture 5 — Fractional Knapsack、EDF、SJF、打工配對（全 Case）

### Question 5.1 (Fractional Knapsack & 0-1 Counterexample)
- **(a)** $W = 10$, divisible items `(w, v)`: `A(4,24), B(5,25), C(3,21)`. Find max value + time.
- **(b)** 3-item counterexample where unit-price greedy fails on **0-1 Knapsack**.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Unit price v/w:  C = 21/3 = 7,  A = 24/4 = 6,  B = 25/5 = 5.
    Take full C (3 kg, val 21) -> full A (4 kg, val 24) -> 3/5 of B (3 kg, val 15).
    Max value = 21 + 24 + 15 = 60.  Time: O(n log n).

(b) Counterexample for 0-1 Knapsack (W = 3):
    Items (w, v):  1:(1, 8) [v/w=8],  2:(2, 4) [v/w=2],  3:(3, 21) [v/w=7].
    - Greedy by v/w picks Item 1 + Item 2 -> value = 8 + 4 = 12.
    - Optimal picks Item 3 alone -> value = 21 > 12.
```

### 💡 中文白話解釋
- **(b)** 記得標出每個物品的單價 **`[v/w = 8, 2, 7]`**（寫給助教看你確實是按「單價」而不是按「總價」在貪心！）。

---

### Question 5.2 (EDF Table, Adjacent Swap Proof, SJF, Student-Job Pairing)
- **(a)** Jobs `(t_j, d_j)`: `J1(4,7), J2(2,4), J3(3,10), J4(3,5)`. Run EDF and find Max Lateness $L$.
- **(b)** Prove swapping adjacent inversion `i -> j` ($d_i > d_j$) does not increase max lateness.
- **(c)** SJF on processing times `[5, 1, 3]`, plus greedy algorithm & time for pairing $m$ students ($h_i$) with $n$ unordered jobs ($p_j$).

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Sort by deadline d_j:  J2(2,4), J4(3,5), J1(4,7), J3(3,10).
    - J2: f =  2,  l = max(0,  2 -  4) = 0
    - J4: f =  5,  l = max(0,  5 -  5) = 0
    - J1: f =  9,  l = max(0,  9 -  7) = 2
    - J3: f = 12,  l = max(0, 12 - 10) = 2
    Maximum Lateness L = max(0, 0, 2, 2) = 2.

(b) Proof (adjacent swap i -> j to j -> i, where d_i > d_j, shared finish time f):
    - Before swap: l_j  = max(0, f - d_j).
    - After  swap: l'_i = max(0, f - d_i).
    - Since d_i > d_j  =>  f - d_i < f - d_j  =>  l'_i <= l_j.
    - Also j finishes earlier (l'_j <= l_j), and all other jobs do not move.
    - Therefore, maximum lateness does not increase.

(c) SJF: sort [1, 3, 5]. Waiting times = 0, 1, 1+3=4 -> Avg = 5/3.  Time: O(n log n).
    Student-Job Pairing:
    1. Sort n job rates p_j descending: O(n log n).
    2. Sort m student hours h_i descending: O(m log m).
    3. Match largest h_i with largest p_j (1-to-1) until one list ends.
    Total time: O(n log n + m log m).
```

### 💡 中文白話解釋
- **(a)** 完工時間 `f` 每次要加清楚（`2 -> 5 -> 9 -> 12`），最後問的是 **`Max Lateness`**，取最大值 **`2`**，不是總和 `4`！
- **(b)** 這 **5 行證明**直接背起來！只要看清楚：**`d` 是死線、`f` 是兩人完工時間**（千萬別把 `d` 抄成 `t`！），`d_i > d_j` 所以 `f - d_i < f - d_j`，秒殺！

---

## Lecture 6 — Divide & Conquer（全 4 種遞迴、沒排序算 Inversions、MinMax、Sorted Min-Diff、`k`-way Merge）

### Question 6.1 (Iteration Method — All 4 Recurrences)
Solve via Iteration Method ($T(1) = c$): **(a)** $T(n) = 2T(n/2) + 3n$; **(b)** $T(n) = 4T(n/2) + n$; **(c)** Bounds for $T(n/2)+c$ and $2T(n/2)+c$.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) T(n) = 2T(n/2) + 3n
         = 2(2T(n/4) + 3n/2) + 3n      = 2^2 T(n/4) + 2(3n)
         = 2^2(2T(n/8) + 3n/4) + 2(3n) = 2^3 T(n/8) + 3(3n)
         = ... = 2^k T(n / 2^k) + 3kn
    Set n / 2^k = 1  =>  2^k = n,  k = log2(n):
    T(n) = n * c + 3n * log2(n) = O(n log n).

(b) T(n) = 4T(n/2) + n
         = 4(4T(n/4) + n/2) + n         = 4^2 T(n/4) + 2n + n
         = 4^2(4T(n/8) + n/4) + 2n + n  = 4^3 T(n/8) + 4n + 2n + n
         = ... = 4^k T(n / 2^k) + n(1 + 2 + ... + 2^(k-1))
               = 4^k T(n / 2^k) + n(2^k - 1)
    Set n / 2^k = 1  =>  2^k = n,  4^k = n^2:
    T(n) = n^2 * c + n(n - 1) = (c + 1)n^2 - n = O(n^2).

(c) T(n) = T(n/2) + c => O(log n).   T(n) = 2T(n/2) + c => O(n).
```

### 💡 中文白話解釋
- 永遠盯死那一行：**`2^k = n` 推出 `k = log_2 n`（不是 `k = n`！）**；第 2 題的 `4^2 * (n/4) = 4n`，所以是等比級數 `n(1 + 2 + 4 + ... + 2^(k-1)) = n(2^k - 1)`，不是 `2kn`！

---

### Question 6.2 (Unsorted Inversions, `MinMax`, Sorted Min-Diff, `k`-Way Merge)
- **(a)** Count inversions in $A = [5, 3, 6, 1, 4, 2]$ via Sort-and-Count.
- **(b)** Write $O(n)$ `MinMax(A, low, high)` without copying + explain copying cost.
- **(c)** Sorted min absolute difference: counterexample for $n/2$ + $O(n)$ code.
- **(d)** Merge $k$ sorted arrays of length $m$ in $O(k \cdot m \cdot \log k)$.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Sort-and-Count on A = [5, 3, 6, 1, 4, 2]:
    - Left  [5, 3, 6] -> sort to L = [3, 5, 6],  r_A = 1  [(5,3)]
    - Right [1, 4, 2] -> sort to R = [1, 2, 4],  r_B = 1  [(4,2)]
    - Merge L = [3, 5, 6] and R = [1, 2, 4]:
        3 > 1 -> pick 1  (+3 left in L)
        3 > 2 -> pick 2  (+3 left in L)
        3 <= 4 -> pick 3 (+0)
        5 > 4 -> pick 4  (+2 left in L)
        pick 5, 6        (+0)
      r_cross = 3 + 3 + 2 = 8.
    Total inversions = r_A + r_B + r_cross = 1 + 1 + 8 = 10.

(b) Function MinMax(A, low, high):
        if low == high: return (A[low], A[low])
        mid = floor((low + high) / 2)
        (min1, max1) = MinMax(A, low, mid)
        (min2, max2) = MinMax(A, mid + 1, high)
        return (min(min1, min2), max(max1, max2))
    // Call (mn, mx) = MinMax(A, 0, n-1); answer = mx - mn.
    Without copy: T(n) = 2T(n/2) + O(1) = O(n).
    With copy:    T(n) = 2T(n/2) + O(n) = O(n log n).

(c) Counterexample against n/2: A = [1, 2, 100, 200, 300] (min diff is 2-1=1 at start, not middle).
    Algorithm (O(n)):
        best = A[1] - A[0]
        for i = 0 to n - 2:
            if A[i+1] - A[i] < best:
                best = A[i+1] - A[i]
        return best

(d) Pairwise 2-way merge the k arrays: k -> k/2 -> k/4 -> ... -> 1.
    There are log2(k) levels; each level merges all k*m elements in O(km) time.
    Total time = O(k * m * log k).
```

### 💡 中文白話解釋
- **(a)** 沒排序怎麼算？左右兩半先各別遞迴排好序順便算出 `r_A = 1`、`r_B = 1`，最後合併**已經排好的 `[3,5,6]` 與 `[1,2,4]`**，只要「左 > 右」拿右邊並加上**左邊還剩幾個數**！
- **(b)(c)** 記牢三點：`MinMax` 回傳的是 **`A[low]`** 不是 `low`；不複製是 **`O(n)`**（不是 `log n`！）；排序相鄰掃描迴圈停在 **`n - 2`** 防止 `A[i+1]` 越界！

---

## Lecture 7 — Weighted Interval、Manhattan Tourist、Ordered DP（全 Case）

![Lecture 7 Manhattan Tourist Weighted Grid](../assets/model_l7_manhattan.png)

### Question 7.1 (Weighted Interval Scheduling — Unsorted `(v, s, f)` & `B[m]=0` Trap)
Jobs `(v, s, f)`: `A(4,3,8), B(7,8,10), C(6,1,4), D(3,0,2), E(5,2,6)`. Find optimal subset, max value, and time.

### ✍️ Exam Answer（考場直接這樣寫）
```text
Sort by finish time f:
  1: D(3,0,2),  2: C(6,1,4),  3: E(5,2,6),  4: A(4,3,8),  5: B(7,8,10)
```

| `j` | `0` | `1 (D)` | `2 (C)` | `3 (E)` | `4 (A)` | `5 (B)` |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `p[j]` | — | `0` | `0` | `1` | `1` | `4` |
| `M[j]` | `0` | `3` | `6` | `8` | `8` | `15` |
| `B[j]` | — | `1` | `1` | `1` | `0` | `1` |

```text
Backtracking (start m = 5):
  m=5: B[5]=1 -> pick B, m = p[5] = 4
  m=4: B[4]=0 -> skip A, m = 4 - 1 = 3
  m=3: B[3]=1 -> pick E, m = p[3] = 1
  m=1: B[1]=1 -> pick D, m = p[1] = 0 -> stop.
Selected = {D, E, B}, Max value = 3 + 5 + 7 = 15.  Time: O(n log n).
```

### 💡 中文白話解釋
- **三個防錯檢查**：① 先按 `f` 排序；② `p[4]` 找 `f_i ≤ s_4 (3)`，因為 `C` 結束在 `4 > 3` 不能選，只能選 `1 (D)`；③ **`M[4] = max(M[3]=8, 4+3=7) = 8`**（取 `max` 填 `8` 且 `B[4]=0`，千萬別填輸掉的 `7`！）；④ 回溯碰到 **`B[4]=0` 一定要退 `m = m - 1 = 3`**！

---

### Question 7.2 (Manhattan Tourist + Ordered Student-Job DP)
- **(a)** Solve Manhattan Tourist on the grid above (fill `3×3` table with arrows, backtrack path, time).
- **(b)** Ordered non-crossing Student-Job DP (`n` students $h_i$, `m` jobs $p_j$): write `OPT[i, j]` recurrence, time, and solve $h = [1, 6]$, $p = [10, 7, 2]$.

### ✍️ Exam Answer（考場直接這樣寫）

**(a) Manhattan Tourist `S[i, j]` (`max(up + down_w, left + right_w)`):**

| `i \ j` | `0` | `1` | `2` |
| :-: | :-: | :-: | :-: |
| `0` | `0` | `3←` | `1←` |
| `1` | `2↑` | `7↑` | `12←` |
| `2` | `5↑` | `6←` | **`14↑`** |

```text
Backtrack: (2,2) ↑ (1,2) ← (1,1) ↑ (0,1) ← (0,0)
Path: Right -> Down -> Right -> Down.  Max score = 14.  Time: O(nm).
```

**(b) Ordered Student-Job DP:**
```text
OPT[i, j] = max earning using first i students and first j jobs (non-crossing).
Base case:  OPT[0, j] = 0,  OPT[i, 0] = 0.
Recurrence: OPT[i, j] = max( OPT[i-1, j],  OPT[i, j-1],  h_i * p_j + OPT[i-1, j-1] ).
Time: O(nm).
```

| `i \ j` | `0` | `1 (p=10)` | `2 (p=7)` | `3 (p=2)` |
| :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `0` | `0` | `0` |
| `1 (h=1)` | `0` | `10` | `10` | `10` |
| `2 (h=6)` | `0` | `60` | `60` | **`60`** |

```text
Optimal: skip S1, assign S2 -> J1.  Max earning = 60.
```

### 💡 中文白話解釋
- **(a)** 曼哈頓遊客起點 `0`，最上排往右加、最左欄往下加，裡面每格比 `max(上面+往下邊, 左邊+往右邊)`，記箭頭 `↑ / ←`，最後從右下倒走回左上（負邊照算沒問題！）。
- **(b)** 新題 DP 只要想最後一對 `(S_i, J_j)` 只有 3 種選擇：`S_i` 輪空（`OPT[i-1,j]`）、`J_j` 輪空（`OPT[i,j-1]`）、兩人配對（`h_i*p_j + OPT[i-1,j-1]`），取 `max` 就寫完啦！

---

## Lecture 8 — LCS、SCS（完整虛擬碼）、0-1 Knapsack（全 Case）

### Question 8.1 (LCS Table + SCS Table + Full SCS Pseudocode)
Let $X = \text{"ABCB"}$ and $Y = \text{"BDCB"}$. Compute **(a)** LCS table + backtracking, and **(b)** SCS table + full SCS pseudocode (table + backtracking).

### ✍️ Exam Answer（考場直接這樣寫）

**(a) LCS Table (`↖` = 1, `↑` = 2, `←` = 3):**

| `X \ Y` | `0` | `1(B)` | `2(D)` | `3(C)` | `4(B)` |
| :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `0` | `0` | `0` | `0` |
| `1(A)` | `0` | `0↑` | `0↑` | `0↑` | `0↑` |
| `2(B)` | `0` | `1↖` | `1←` | `1←` | `1↖` |
| `3(C)` | `0` | `1↑` | `1↑` | `2↖` | `2←` |
| `4(B)` | `0` | `1↖` | `1↑` | `2↑` | **`3↖`** |

```text
Backtrack (print only on ↖): (4,4)[B] ↖ (3,3)[C] ↖ (2,2) ← (2,1)[B] ↖ (1,0) -> LCS = "BCB" (len 3).
```

**(b) SCS Table (`0,1,2,3,4` boundary; ALWAYS `+1`):**

| `X \ Y` | `0` | `1(B)` | `2(D)` | `3(C)` | `4(B)` |
| :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `1←` | `2←` | `3←` | `4←` |
| `1(A)` | `1↑` | `2↑` | `3↑` | `4↑` | `5↑` |
| `2(B)` | `2↑` | `2↖` | `3←` | `4←` | `5↖` |
| `3(C)` | `3↑` | `3↑` | `4↑` | `4↖` | `5←` |
| `4(B)` | `4↑` | `4↖` | `5↑` | `5↑` | **`5↖`** |

```text
SCS Pseudocode (Time O(mn)):
for i = 0 to m:  c[i,0] = i;  b[i,0] = 2
for j = 0 to n:  c[0,j] = j;  b[0,j] = 3
for i = 1 to m:
    for j = 1 to n:
        if X[i] == Y[j]:
            c[i,j] = c[i-1,j-1] + 1;  b[i,j] = 1
        else if c[i-1,j] <= c[i,j-1]:
            c[i,j] = c[i-1,j] + 1;    b[i,j] = 2
        else:
            c[i,j] = c[i,j-1] + 1;    b[i,j] = 3

// Backtracking (prints in reverse):
p = m; q = n
while p != 0 or q != 0:
    if b[p,q] == 1:      print X[p]; p--; q--
    else if b[p,q] == 2: print X[p]; p--
    else:                print Y[q]; q--
```

### 💡 中文白話解釋
- **LCS vs SCS 最大差別**：LCS 邊界全 `0`、不同不加 1、回溯**只印 `↖`**；SCS 邊界 `0,1,2...`、**永遠 `+1`**、回溯**三種箭頭全部印字**（`b=1` 印 `X[p]`, `b=2` 印 `X[p]`, `b=3` 印 `Y[q]`）！看題目如果寫 `pseudocode` 就寫上面這段短短 16 行，滿分 10 分直接到手！

---

### Question 8.2 (0-1 Knapsack Table, Backtracking & Pseudo-Polynomial)
$W = 6$, items `(v, w)`: `1:(3,2), 2:(4,3), 3:(5,4), 4:(6,5)`. Fill `OPT[i, w]`, backtrack, state time & why pseudo-polynomial.

### ✍️ Exam Answer（考場直接這樣寫）

| Item `(v,w)` \ `w` | `0` | `1` | `2` | `3` | `4` | `5` | `6` |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `0` | `0` | `0` | `0` | `0` | `0` |
| `1 (3,2)` | `0` | `0` | `3` | `3` | `3` | `3` | `3` |
| `2 (4,3)` | `0` | `0` | `3` | `4` | `4` | `7` | `7` |
| `3 (5,4)` | `0` | `0` | `3` | `4` | `5` | `7` | **`8`** |
| `4 (6,5)` | `0` | `0` | `3` | `4` | `5` | `7` | **`8`** |

```text
Backtrack from (4,6)=8:
  (4,6)=8 == (3,6)=8 -> skip Item 4
  (3,6)=8 >  (2,6)=7 -> take Item 3 (w=4), go to (2, 6-4) = (2,2)
  (2,2)=3 == (1,2)=3 -> skip Item 2
  (1,2)=3 >  (0,2)=0 -> take Item 1 (w=2), go to (0,0) -> stop.
Selected = {Item 1, Item 3}, Max value = 8.

Time: O(nW).
Why pseudo-polynomial: W takes log2(W) bits to store in input,
so W = 2^(log2 W) is exponential in the input bit-length.
```

### 💡 中文白話解釋
- 裝不下（`w_i > w`）抄正上方；裝得下比 `max(正上方, v_i + 上排[w - w_i])`。**檢查防呆：每一欄由上往下絕對不會變小！**
- 回溯超簡單：從右下角往上比正上方——**一樣＝沒拿（往上走），變大＝有拿（往上再往左跳 `w_i` 格）**！

---

## Lecture 9 — Bellman-Ford（有／無負環雙 Case）＆ 迴文 DP 三兄弟（全 Case）

![Lecture 9 Bellman-Ford Both Cases](../assets/model_l9_bellman.png)

### Question 9.1 (Bellman-Ford — Case 1: No Neg Cycle vs. Case 2: Neg Cycle)
Run Bellman-Ford from `A` for `i = 0..4` on Graph **(A)** and Graph **(B)** above. State negative-cycle verdict, early termination rule, and running time.

### ✍️ Exam Answer（考場直接這樣寫）

**Case 1 — Graph (A) ($w(D, B) = +1$):**

| `i` | `A` | `B` | `C` | `D` |
| :-: | :-: | :-: | :-: | :-: |
| `0` | `0/-` | `∞` | `∞` | `∞` |
| `1` | `0/-` | `4/A` | `10/A` | `∞` |
| `2` | `0/-` | `4/A` | `2/B` | `13/C` |
| `3` | `0/-` | `4/A` | `2/B` | `5/C` |
| `4` | `0/-` | `4/A` | `2/B` | `5/C` |

**Case 2 — Graph (B) ($w(D, B) = -3$):**

| `i` | `A` | `B` | `C` | `D` |
| :-: | :-: | :-: | :-: | :-: |
| `0` | `0/-` | `∞` | `∞` | `∞` |
| `1` | `0/-` | `4/A` | `10/A` | `∞` |
| `2` | `0/-` | `4/A` | `2/B` | `13/C` |
| `3` | `0/-` | `4/A` | `2/B` | `5/C` |
| `4` | `0/-` | **`2/D`** | `2/B` | `5/C` |

```text
- Graph (A): Row i=4 == Row i=3 -> NO negative cycle. Shortest distances = row 3.
- Graph (B): At i=4 (|V|), B drops 4 -> 2 -> Negative cycle exists: B -> C -> D -> B (weight -2+3-3 = -2 < 0).
- Early termination: If row i == row i-1, stop immediately; distances will never change again and no reachable negative cycle exists.
- Time: O(|V| * |E|).
```

### 💡 中文白話解釋
- 4 個點一定要跑到 **`i = 4`（第 `|V|` 輪抓鬼）**！而且算第 `i` 排時**一律只看上一排 `i - 1` 的數字**！
- 第 `|V|` 輪沒變 ➔ 沒負環；第 `|V|` 輪有變小 ➔ 有負環（順手點出繞一圈總和 `< 0` 的環！）。

---

### Question 9.2 (All 3 Palindrome DP Tables — Contrasting `s1 = "abca"` vs. `s2 = "babad"`)
- **(a)** For $s_1 = \text{"abca"}$, compute LPS, Min Insertions, and Palindromic Substring (`T/F`) tables.
- **(b)** For $s_2 = \text{"babad"}$, compute Palindromic Substring (`T/F`) table + running time.

### ✍️ Exam Answer（考場直接這樣寫）

**(a) `s1 = "abca"` — 1. LPS (diag `1`, same `↙+2`, diff `max(↓,←)`):**

| `i \ j` | `0(a)` | `1(b)` | `2(c)` | `3(a)` |
| :-: | :-: | :-: | :-: | :-: |
| `0(a)` | `1` | `1` | `1` | **`3`** |
| `1(b)` | `0` | `1` | `1` | `1` |
| `2(c)` | `0` | `0` | `1` | `1` |
| `3(a)` | `0` | `0` | `0` | `1` |

**(a) `s1 = "abca"` — 2. Min Insertions (diag `0`, same `↙+0`, diff `1+min(↓,←)`):**

| `i \ j` | `0(a)` | `1(b)` | `2(c)` | `3(a)` |
| :-: | :-: | :-: | :-: | :-: |
| `0(a)` | `0` | `1` | `2` | **`1`** |
| `1(b)` | `0` | `0` | `1` | `2` |
| `2(c)` | `0` | `0` | `0` | `1` |
| `3(a)` | `0` | `0` | `0` | `0` |

**(a) `s1 = "abca"` — 3. Substring (`T/F`, `s[i]==s[j] AND ↙==T`):**

| `i \ j` | `0(a)` | `1(b)` | `2(c)` | `3(a)` |
| :-: | :-: | :-: | :-: | :-: |
| `0(a)` | `T` | `F` | `F` | **`F`** |
| `1(b)` | `-` | `T` | `F` | `F` |
| `2(c)` | `-` | `-` | `T` | `F` |
| `3(a)` | `-` | `-` | `-` | `T` |

```text
For "abca":  LPS = 3 ("aba").  Min Insertions = 1 (check: 4 - 3 = 1).
Longest Palindromic Substring = 1 ("aa" is NOT contiguous; skipping "bc" makes a subsequence, not a substring).
```

**(b) `s2 = "babad"` — Substring (`T/F`):**

| `i \ j` | `0(b)` | `1(a)` | `2(b)` | `3(a)` | `4(d)` |
| :-: | :-: | :-: | :-: | :-: | :-: |
| `0(b)` | `T` | `F` | **`T`** | `F` | `F` |
| `1(a)` | `-` | `T` | `F` | **`T`** | `F` |
| `2(b)` | `-` | `-` | `T` | `F` | `F` |
| `3(a)` | `-` | `-` | `-` | `T` | `F` |
| `4(d)` | `-` | `-` | `-` | `-` | `T` |

```text
For "babad": Longest Palindromic Substring = "bab" or "aba", length = 3.  Time (all 3): O(n^2).
```

### 💡 中文白話解釋
- **頭尾一樣 (`s[i]==s[j]`) 時，三張表全部往 **`↙ 左下角 [i+1, j-1]`** 看（千萬別看左邊或下面！）**：
  1. `LPS`：`↙ + 2`（`1 + 2 = 3`）；
  2. `Min Insertions`：**直接抄 `↙`**（`[1,2] = 1`，不要抄旁邊的 `2`！）；
  3. `Substring`：看 **`↙` 是不是 `T`**（`"abca"` 的 `↙` 是 `F` 所以 `[0,3] = F`；`"babad"` 的 `↙` 是對角線 `T` 所以 `[0,2] = T`！）。

---

## Lecture 10 — KMP（全 4 種建表 Case ＆ 全 3 種掃描 Case）

### Question 10
- **(a)** Compute $f(1..9)$ for $P = \text{"abacabaad"}$ (1-indexed), trace all comparisons for $f(8)$ and $f(9)$, and give comparison counts.
- **(b)** Run KMP Scan for $P' = \text{"abaca"}$ ($f = [0,0,1,0,1]$) on $T = \text{"cababaca"}$.
- **(c)** Prove Scan makes at most $2|T|$ comparisons + total KMP time.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) q:    1  2  3  4  5  6  7  8  9
    P[q]: a  b  a  c  a  b  a  a  d
    f(q): 0  0  1  0  1  2  3  1  0

    Trace f(8) [P[8]='a', start k = f(7) = 3]:
      1. P[8]('a') != P[3+1]=P[4]('c')  -> k = f(3) = 1
      2. P[8]('a') != P[1+1]=P[2]('b')  -> k = f(1) = 0
      3. P[8]('a') == P[0+1]=P[1]('a')  -> f(8) = 0 + 1 = 1
      => f(8) requires 3 comparisons.

    Trace f(9) [P[9]='d', start k = f(8) = 1]:
      1. P[9]('d') != P[1+1]=P[2]('b')  -> k = f(1) = 0
      2. P[9]('d') != P[0+1]=P[1]('a')  -> f(9) = 0
      => f(9) requires 2 comparisons.
```

**(b) KMP Scan (`P'="abaca"`, `T="cababaca"`):**

| Step | `i` | `q` | Compare `T[i]` vs `P'[q+1]` | Action |
| :-: | :-: | :-: | :---: | :--- |
| 1 | `1` | `0` | `T[1]('c') != P'[1]('a')` | `q=0` mismatch $\to$ `i=2` |
| 2 | `2` | `0` | `T[2]('a') == P'[1]('a')` | match $\to$ `i=3, q=1` |
| 3 | `3` | `1` | `T[3]('b') == P'[2]('b')` | match $\to$ `i=4, q=2` |
| 4 | `4` | `2` | `T[4]('a') == P'[3]('a')` | match $\to$ `i=5, q=3` |
| 5 | `5` | `3` | `T[5]('b') != P'[4]('c')` | **`q>0` mismatch $\to$ `i=5` stays, `q=f(3)=1`** |
| 6 | `5` | `1` | `T[5]('b') == P'[2]('b')` | match $\to$ `i=6, q=2` |
| 7 | `6` | `2` | `T[6]('a') == P'[3]('a')` | match $\to$ `i=7, q=3` |
| 8 | `7` | `3` | `T[7]('c') == P'[4]('c')` | match $\to$ `i=8, q=4` |
| 9 | `8` | `4` | `T[8]('a') == P'[5]('a')` | match $\to$ `i=9, q=5` **Found at `9-5=4`!** |

```text
(c) Proof (<= 2|T| comparisons):
    After every comparison:
    - Match or mismatch (q = 0): text pointer i moves right by 1.
    - Mismatch (q > 0): i stays, q = f(q) < q, so pattern head (i - q) moves right by >= 1.
    Both i and (i - q) move right at most |T| times.
    Total comparisons <= 2|T| = O(|T|).
    Total KMP time = O(|P| + |T|).
```

### 💡 中文白話解釋
- **(a)** 每次永遠比 **`P[k + 1]`**，輸了退 **`k = f(k)`**（看清楚自己表格裡 `f(k)` 的數字，別看錯行！），退到 `k = 0` 一定還要比最後一次 **`P[1]`**，最後記得寫出 **`3 comparisons`** / **`2 comparisons`**！
- **(b)** 掃描 `q > 0` 失敗時 **`i` 不動、`q = f(q)`**，下一步比 `T[i]` vs `P[f(q) + 1]`。
- **(c)** 背那短短 **4 行**：不是 `i` 往右，就是排頭 `i - q` 往右，各最多 `|T|` 次 ➔ 最多 `2|T|`！

---

## Lecture 11 — Max Flow（含反向退水邊）、Cut、鑽石圖、二分圖配對（全 Case）

![Lecture 11 Flow Network with Backward Residual Edge and Worst-Case Diamond Graph](../assets/model_l11_flow.png)

### Question 11.1 (Edmonds-Karp with Backward Edge, Cut Capacity, FF vs. EK Diamond)
- **(a)** Find max flow on Network **(A)** using Edmonds-Karp (list each BFS path & bottleneck).
- **(b)** Find $|cut(\{s,A,C\}, \{B,D,t\})|$ on Network **(A)**.
- **(c)** On Diamond **(B)**, state worst-case iterations & running times of Ford-Fulkerson vs. Edmonds-Karp.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) Edmonds-Karp on Network (A):
    1. Path s -> A -> B -> t (3 edges): c_f = min(5, 5, 5) = 5.
       (s->A, A->B, B->t become 0; backward residual edge B -> A opens with cap 5.)
    2. Path s -> C -> D -> t (3 edges): c_f = min(4, 3, 6) = 3.
       (C->D becomes 0; s->C left 1, D->t left 3.)
    3. Path s -> C -> B -> A -> D -> t (5 edges, uses backward edge B -> A):
       c_f = min(1, 4, 5, 6, 3) = 1.
       (s->C becomes 0; flow on A->B cancels 5 -> 4.)
    No more s -> t path in residual graph (s->A and s->C are both full: min-cut = 5 + 4 = 9).
    Maximum Flow = 5 + 3 + 1 = 9.

(b) Cut V1 = {s, A, C}, V2 = {B, D, t}:
    Forward edges (V1 -> V2): A->B(5), A->D(6), C->B(4), C->D(3).
    (Ignore reverse edge D->C(7) from V2 to V1.)
    |cut(V1, V2)| = 5 + 6 + 4 + 3 = 18.

(c) Diamond Graph (B):
    - Ford-Fulkerson: Time O(|E| * |f*|);  worst-case = 2 * 10^9 iterations (+1 per step via bridge 1).
    - Edmonds-Karp:   Time O(|V| * |E|^2); worst-case = 2 iterations (BFS takes s->u->t, s->v->t).
```

### 💡 中文白話解釋
- **(a)** 這題特別演示了**什麼時候會用到反向退水管**：第 1 輪 `A → B` 推了 `5` 之後，系統開出一條反向箭頭 **`B → A (5)`**；第 3 輪從 `s → C` 還剩 `1` 噸水，走 `s → C → B → A（退掉 1 噸）→ D → t`，把 `A` 原本往 `B` 走的 1 噸水改道去 `D → t`，總流量就從 8 變 **9**！
- **(b)** 算 Cut 一定對左群 `{s, A, C}` **逐點點名**，只加左射右（5+6+4+3=18），紅色的右射左 `D → C (7)` 當沒看到！

---

### Question 11.2 (Maximum Bipartite Matching Reduction)
![Lecture 11 Maximum Bipartite Matching Reduction](../assets/model_l11_bipartite.png)

Reduce Maximum Bipartite Matching on $G$ (Panel A) to Max Flow on $G'$ (Panel B), and give the max matching.

### ✍️ Exam Answer（考場直接這樣寫）
```text
4-step reduction (G -> G'):
1. Add source s and edges s -> u for all u in L.
2. Direct all original edges from L to R.
3. Add sink t and edges v -> t for all v in R.
4. Set capacity = 1 for ALL edges in G'.

Run Max Flow on G':
  Paths: s->u1->v2->t (1), s->u2->v1->t (1), s->u3->v3->t (1).
  Max flow = 3 => Max matching size = 3: {(u1,v2), (u2,v1), (u3,v3)}.
```

### 💡 中文白話解釋
- 考卷問二分圖配對就背這 **4 行建圖公式**，全部容量都設 **`1`**，最大流數字就是最大配對數！

---

## Lecture 12 — `P`、`NP`、`NP-Complete` ＆ `HC ≤_p LSP`（全 Case）

### Question 12
- **(a)** Define $\text{P}$, $\text{NP}$, $\text{NP-Complete}$, name 4 NPC problems, and explain why *"Hamilton Circuit is in NP"* is insufficient vs. Euler Circuit ($\in P$).
- **(b)** $2^n$ solves $k=30$ in 1 hr; what size with a **1024× faster** computer?
- **(c)** To prove $Z \in \text{NP}$ is NPC using `3-SAT`, state reduction direction & reason.
- **(d)** Prove `Hamilton Circuit (HC) ≤_p Longest Simple Path (LSP)`.

### ✍️ Exam Answer（考場直接這樣寫）
```text
(a) - P:           solvable in polynomial time O(n^k).
    - NP:          verifiable in polynomial time (P subset NP).
    - NP-Complete: in NP AND every Y in NP satisfies Y <=_p X.
    4 NPC problems: SAT, 3-SAT, Hamilton Circuit, Longest Simple Path
                    (also Vertex Cover, 0-1 Knapsack decision version).
    Why "in NP" is not enough: Since P subset NP, Euler Circuit (in P) is ALSO in NP.
    We must call Hamilton Circuit "NP-Complete" to show it is among the hardest in NP.

(b) 1024 = 2^10  =>  1024 * 2^30 = 2^(30+10) = 2^40  =>  New size = 40.

(c) Must prove:  3-SAT <=_p Z.
    Reason: Since 3-SAT is NPC, if Z is poly-time solvable, then 3-SAT (and all of NP)
    is also poly-time solvable. Thus Z is also NP-Complete.

(d) Proof of HC <=_p LSP (given G = (V, E) with n vertices):
    1. Set every edge length in G = 1.
    2. For each edge (u, v) in E:
         run LSP to find a longest simple u-v path P.
         if length(P) == n - 1:
             add (u, v) to get Hamilton Circuit; print and stop.
    3. If no edge works, print "No Hamilton Circuit".
    Since |E| calls is polynomial and HC is NPC, LSP is also NP-Complete.
```

### 💡 中文白話解釋
- 這 4 小題全部都是考場**逐字背下來直接默寫**的送分題，唯一三個地雷記死：① 寫 **`NP-Complete`** 別只寫 `NP`；② 歸約方向永遠是 **`已知大魔王 ≤_p 新問題`**；③ `HC ≤_p LSP` 的路徑長度是 **`n - 1`**（不是 `n`！）。
