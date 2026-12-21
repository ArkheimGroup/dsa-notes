# Data Structures & Algorithms

---

## Session 01: Data Structures & Algorithms

### Overview of Problem Formulations in Algorithm Theory
- Simple examples of Search and Sorting problems
- Pseudocode conventions
- Algorithm complexity: Time and Space costs
- Best-case and Worst-case analysis

### What is an Algorithm?
An **algorithm** is a systematic, terminating step-by-step method for solving a computational problem. In algorithm theory, computational problems are formalized into distinct categories:

#### 1. Decision / Satisfaction Problem
Let $P(x)$ be a predicate in standard two-valued logic ($\text{True} / \text{False}$).
- **Question:** Does there exist an $x$ such that $P(x) = \text{True}$? (Or does a given input $x$ satisfy $P(x) = \text{True}$?)
- A solver outputs either $\text{True}$ or $\text{False}$.

**Examples:**
- Is $2$ a prime number? ($x = 2$, $P(x)$: "$x$ is prime")
- Given an integer $n$, is $n$ prime?
- Given a graph $G = (V, E)$ and two vertices $s, t \in V$, does there exist a path from $s$ to $t$?

#### 2. Search / Root-Finding Problem
Find an $x$, if one exists, such that:
$$P(x) = \text{True}$$

**Examples:**
- Given a graph $G = (V, E)$ and vertices $s, t \in V$, find a path $P = \langle v_1, v_2, \dots, v_k \rangle$ such that $v_1 = s$, $v_k = t$, and $(v_i, v_{i+1}) \in E$ for all $1 \le i < k$.
- Given a set $A$ of $n$ numbers, find an element $m \in A$ such that $m \ge y$ for all $y \in A$ (Maximum element finding problem).
- Given coefficients $a, b, c$, find $x$ such that $ax^2 + bx + c = 0$.

#### 3. Enumeration Problem
Find **all** instances of $x$ such that:

$$P(x) = \text{True}$$

**Example:**
- In an array $A = \langle 2, 4, 5, 3, 5, 1, 5, 3 \rangle$, find the positions/indices of all maximum elements (indices $3, 5, 7$).

> **Definition (Reduction):** Problem $P_1$ is said to be **reducible** to problem $P_2$ ($P_1 \le P_2$) if an algorithm for solving $P_2$ can be used as a subroutine to solve $P_1$.

#### 4. Optimization Problem
Given an objective function $f: S \to \mathbb{R}$ and a feasibility condition $P(x)$, find an $x \in S$ that maximizes or minimizes $f(x)$ subject to $P(x) = \text{True}$.

- **Maximization Form:** $\max f(x) \quad \text{subject to} \quad P(x) = \text{True}$
- **Minimization Form:** $\min f(x) \quad \text{subject to} \quad P(x) = \text{True}$
- Here, $f$ is the **objective function** and $P(x)$ represents the **constraint(s)**.

**Example: Shortest Path Problem**
- Given a graph $G = (V, E)$ and an edge-weight function $w: E \to \mathbb{R}$, find a path from $s$ to $t$ with minimal total weight.
- **Search Space ($S$):** The set of all valid paths in $G$ from $s$ to $t$.
- **Objective Function:**
  $$f(x) = \sum_{i=1}^{k-1} w(v_i, v_{i+1})$$
  where $x = \langle v_1, v_2, \dots, v_k \rangle$ with $v_1 = s$, $v_k = t$, and $(v_i, v_{i+1}) \in E$.

### Comparison via Graph Vertex Coloring
Given a graph $G = (V, E)$, a proper $k$-coloring assigns each vertex one of $k$ colors such that no two adjacent vertices share the same color.

1. **Satisfaction Problem:** Given $G$ and an integer $k$, is $G$ $k$-colorable?
2. **Root-Finding Problem:** Find a valid assignment of $k$ colors to the vertices of $G$, if one exists.
3. **Enumeration Problem:** Find all valid $k$-colorings for $G$.
4. **Optimization Problem:** Find the chromatic number $\chi(G)$ (the minimum $k$ such that $G$ is $k$-colorable).

---

## Session 02: Sorting & Elementary Analysis

### The Sorting Problem
Given an input sequence of $n$ numbers:
$$A = \langle a_1, a_2, \dots, a_n \rangle$$
reorder the sequence into a permutation $A' = \langle a'_1, a'_2, \dots, a'_n \rangle$ such that:
$$a'_1 \le a'_2 \le \dots \le a'_n$$

#### Formulation as a Search Problem
Find a permutation $\sigma \in S_n$ (the symmetric group over $\{1, 2, \dots, n\}$) such that:
$$a_{\sigma(i)} \le a_{\sigma(i+1)} \quad \forall i \in \{1, \dots, n-1\}$$

#### Note on Slide 16 (Optimization Formulation)
Consider the optimization formulation:
$$\min_{\sigma \in S_n} \sum_{i=1}^{n-1} |a_{\sigma(i+1)} - a_{\sigma(i)}|$$

*Flagged Question in Notes:* Can you find a counterexample where a permutation minimizes the total difference between adjacent elements, but is neither sorted in ascending nor descending order?

> ### Proof: Minimizing Total Adjacent Variation in Permutations
>
> #### Proof of the Impossibility of a Counterexample
>
> **Claim:** Any permutation $\sigma \in S_n$ that minimizes the objective function
> $$f(\sigma) = \sum_{i=1}^{n-1} |a_{\sigma(i+1)} - a_{\sigma(i)}|$$
> must arrange the sequence in strictly monotonic order (either entirely non-decreasing or entirely non-increasing). Therefore, no counterexample exists.
>
> ---
>
> #### 1. Lower Bound via the Triangle Inequality
> Let $x_{\min} = \min(A)$ and $x_{\max} = \max(A)$. For any permutation, let $y_i = a_{\sigma(i)}$, so the sequence is $\langle y_1, y_2, \dots, y_n \rangle$.
>
> Let $y_j = x_{\min}$ and $y_k = x_{\max}$. Without loss of generality, assume $j < k$ (the minimum occurs before the maximum). We partition the sum into three parts:
> $$f(\sigma) = \sum_{i=1}^{j-1} |y_{i+1} - y_i| + \sum_{i=j}^{k-1} |y_{i+1} - y_i| + \sum_{i=k}^{n-1} |y_{i+1} - y_i|$$
>
> By the generalized triangle inequality:
> $$\sum_{i=j}^{k-1} |y_{i+1} - y_i| \ge \left| \sum_{i=j}^{k-1} (y_{i+1} - y_i) \right| = |y_k - y_j| = x_{\max} - x_{\min}$$
>
> Because the terms in the outer sums are absolute values, they must be non-negative:
> $$\sum_{i=1}^{j-1} |y_{i+1} - y_i| \ge 0, \qquad \sum_{i=k}^{n-1} |y_{i+1} - y_i| \ge 0$$
>
> Adding these inequalities gives a global lower bound on the objective value:
> $$f(\sigma) \ge 0 + (x_{\max} - x_{\min}) + 0 = x_{\max} - x_{\min}$$
>
> ---
>
> #### 2. Conditions for Equality (Monotonicity Requirement)
> A sorted sequence (in ascending order) achieves exactly $f(\sigma) = x_{\max} - x_{\min}$ via telescoping:
> $$\sum_{i=1}^{n-1} (y_{i+1} - y_i) = y_n - y_1 = x_{\max} - x_{\min}$$
>
> For an arbitrary permutation to achieve this minimal value $x_{\max} - x_{\min}$, all inequalities in the lower-bound derivation must hold with strict equality:
>
> 1. **The endpoints must contain the extremes:**
>    $$\sum_{i=1}^{j-1} |y_{i+1} - y_i| = 0 \implies j = 1 \quad (y_1 = x_{\min})$$
>    $$\sum_{i=k}^{n-1} |y_{i+1} - y_i| = 0 \implies k = n \quad (y_n = x_{\max})$$
>
> 2. **No changes of direction are permitted:**
>    $$\sum_{i=1}^{n-1} |y_{i+1} - y_i| = \sum_{i=1}^{n-1} (y_{i+1} - y_i) = y_n - y_1$$
>    Subtracting the right-hand side from the left gives:
>    $$\sum_{i=1}^{n-1} \Big( |y_{i+1} - y_i| - (y_{i+1} - y_i) \Big) = 0$$
>    Since $|d| - d \ge 0$ for all real numbers $d$, every single term in the sum must be zero:
>    $$|y_{i+1} - y_i| = y_{i+1} - y_i \implies y_{i+1} \ge y_i \quad \forall i \in \{1, \dots, n-1\}$$
>
> This forces the sequence to be entirely non-decreasing:
> $$y_1 \le y_2 \le \dots \le y_n$$
>
> *(By symmetry, if $j > k$ where the maximum appears before the minimum, the identical steps force $y_{i+1} \le y_i$ for all $i$, making the sequence entirely non-increasing).*
>
> ---
>
> #### Conclusion
> No permutation can minimize the sum without being sorted in either ascending or descending order. The optimization formulation is mathematically equivalent to the sorting problem.

### Sorting Algorithms Taxonomy

| Algorithm | Worst-Case Time Complexity | Notes |
| :--- | :--- | :--- |
| **Bubble Sort** | $O(n^2)$ | Best case $O(n)$ with early exit |
| **Selection Sort** | $O(n^2)$ | — |
| **Insertion Sort** | $O(n^2)$ | Best case $O(n)$ |
| **Merge Sort** | $O(n \lg n)$ | $\Theta(n \lg n)$ in every case |
| **Quick Sort** | $O(n^2)$ | Average case $\Theta(n \lg n)$ |
| **Heap Sort** | $O(n \lg n)$ | $\Theta(n \lg n)$ in every case |

### Pseudocode Conventions
1. Omit variable type declarations.
2. Omit input validation and range checking.
3. Formatting and presentation details are secondary.
4. High-level standard operations/subroutines are assumed to be available.
5. The sole focus is clear representation of the underlying algorithmic logic.

---

## Session 03: Bubble Sort, Insertion Sort & Algorithm Analysis Foundations

### Problem vs. Algorithm
- **Problem:** Computational taxonomy based on theoretical formulation:
  1. Satisfaction / Decision problems
  2. Search / Root-finding problems
  3. Enumeration problems
  4. Optimization problems
- **Algorithm:** A terminating, step-by-step procedure to solve a problem.
- **Pseudocode:** A high-level representation focusing on algorithmic logic rather than language syntax.
- **Complexity Evaluation:** Best-Case Analysis and Worst-Case Analysis.

### The Sorting Problem Formulations
Given an array $A$ of $n$ elements and an order relation $\le$, reorder $A$ such that:
$$A[i] \le A[i+1] \quad \forall i \in \{1, \dots, n-1\}$$

#### Classification as a Search / Root-Finding Problem
Given an array $A$ of size $n$, find a permutation $\sigma \in S_n$ (the symmetric group over $\{1, \dots, n\}$) such that:
$$A[\sigma_1] \le A[\sigma_2] \le \dots \le A[\sigma_n]$$

**Example:**
- Let $n = 7$, $A = \langle 4, 3, 1, 7, 5, 2, 6 \rangle$.
- Target sorted array: $A' = \langle 1, 2, 3, 4, 5, 6, 7 \rangle$.
- Corresponding permutation $\sigma$:
  $$\sigma = \langle 3, 6, 2, 1, 5, 7, 4 \rangle$$
  *(Indices mapping original positions to ascending values: $A[3]=1, A[6]=2, A[2]=3, A[1]=4, A[5]=5, A[7]=6, A[4]=7$).*

### Bubble Sort

#### Step-by-Step Example
Given $A = \langle 4, 3, 7, 1, 6, 2, 5 \rangle$:
1. **Pass 1:** $\langle 3, 4, 1, 6, 2, 5, \mathbf{7} \rangle$ *(maximum element $7$ bubbles to the end)*
2. **Pass 2:** $\langle 3, 1, 4, 2, 5, \mathbf{6}, \mathbf{7} \rangle$
3. **Pass 3:** $\langle 1, 3, 2, 4, \mathbf{5}, \mathbf{6}, \mathbf{7} \rangle$
4. **Pass 4:** $\langle 1, 2, 3, \mathbf{4}, \mathbf{5}, \mathbf{6}, \mathbf{7} \rangle$

**General Rule:** For an array of length $n$, executing the bubbling pass $n - 1$ times guarantees the array is sorted in ascending order.

#### Bubble Sort Implementations

##### Version 1: Naive Nested Loops
```text
BubbleSort(A):
    n = length(A)
    for r = 1 to n - 1:
        for i = 1 to n - 1:
            if A[i + 1] < A[i]:
                swap(A[i], A[i + 1])
```

*(Alternative $i = 2 \dots n$ indexing variant)*:
```text
BubbleSort(A):
    for r = 1 to A.length - 1:
        for i = 2 to A.length:
            if A[i] < A[i - 1]:
                exchange(A[i], A[i - 1])
```

##### Version 2: Reduced Inner Loop Bound
```text
BubbleSort(A):
    n = length(A)
    for r = 1 to n - 1:
        for i = 1 to n - r:
            if A[i + 1] < A[i]:
                swap(A[i], A[i + 1])
```

##### Version 3: Early Exit with Boolean Flag
```text
BubbleSort(A):
    n = length(A)
    for r = 1 to n - 1:
        isSorted = True
        for i = 1 to n - r:          // or: for i = 2 to A.length - r + 1
            if A[i + 1] < A[i]:      //     if A[i] < A[i - 1]
                swap(A[i], A[i + 1])
                isSorted = False
        if isSorted:
            break
```
- **Worst Case:** $O(n^2)$
- **Best Case:** $O(n)$ (detects sortedness on the first pass and breaks).

> **Definition (In-Place Algorithm):** A sorting algorithm is termed **in-place** if it sorts the elements of the array without requiring an auxiliary array or significant extra memory beyond a few variables ($O(1)$ auxiliary memory).

#### Correctness Proof of Bubble Sort via Loop Invariant & Induction
```text
1  for r = 1 to A.length - 1:
2      for i = 2 to A.length:
3          if A[i] < A[i - 1]:
4              exchange(A[i], A[i - 1])
```
- **Loop Invariant:** A statement about the state of the computation that is always true immediately after executing a specific line of the algorithm.
- **Mathematical Induction Claim:** Immediately after the termination of outer loop iteration $r$, the subarray $A[n - r + 1 \dots n]$ contains the $r$ largest elements of $A$ in fully sorted order:
  $$A[n - r + 1] \le A[n - r + 2] \le \dots \le A[n]$$

#### Criteria for Analyzing Algorithms
1. **Correctness:** Verifying that the algorithm produces the required output for every valid input instance.
2. **Efficiency:** Determining the execution time $T(n)$ and space consumption $S(n)$ as functions of input size $n$.

#### Simplified Line-by-Line Cost Model (Versions 1 & 2)

| Line | Cost | Executions / Time |
| :--- | :---: | :---: |
| `n = length(A)` | $c_1$ | $1$ |
| `for r = 1 to n - 1:` | $c_2$ | $n - 1$ |
| `    for i = 1 to n - 1:` | $c_2$ | $(n - 1)^2$ |
| `        if A[i + 1] < A[i]:` | $c_3$ | $(n - 1)^2$ |
| `            swap(A[i], A[i + 1])` | $c_4$ | $t_1$ |

*(Note: In rigorous line-by-line RAM analysis, a `for` loop header executes one extra time for the terminating test condition—e.g., $n$ times for a loop running $1$ to $n-1$. Here, loop body iterations are counted directly.)*

- **Best-Case Analysis (Version 1):** Input is already sorted ($A[i+1] \ge A[i]$ always holds), so $t_1 = 0$:
  $$T(n) = c_1 + c_2(n - 1) + (c_2 + c_3)(n - 1)^2 = O(n^2)$$
- **Worst-Case Analysis (Version 1):** Input is reverse-sorted, so $t_1 = (n - 1)^2$:
  $$T(n) = c_1 + c_2(n - 1) + (c_2 + c_3 + c_4)(n - 1)^2 = O(n^2)$$
- **Worst-Case Analysis (Version 2 — Inner loop bound $n - r$):** The number of comparisons and swaps is:
  $$\sum_{r=1}^{n-1} (n - r) = (n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2} \implies T(n) = O(n^2)$$

#### Rigorous Line-by-Line RAM Cost Model (Standard Unoptimized Bubble Sort)
Let $n = A.\text{length}$:

| Line | Time Cost | Executions |
| :--- | :---: | :---: |
| `for r = 1 to A.length - 1:` | $c_1$ | $n$ |
| `[loop setup]` | $c_2 + c_3$ | $n - 1$ |
| `    for i = 2 to A.length:` | $c_4$ | $(n - 1) \cdot n$ |
| `    [loop setup]` | $c_5 + c_6$ | $(n - 1)^2$ |
| `        if A[i] < A[i - 1]:` | $c_7$ | $(n - 1)^2$ |
| `            exchange(A[i], A[i - 1])` | $c_8$ | $t_1$ |

- **Worst-Case Time Analysis:** Input is reverse-sorted:
  $$A = \langle n, n - 1, \dots, 2, 1 \rangle \quad (\text{e.g., for } n = 10: \langle 10, 9, 8, 7, 6, 5, 4, 3, 2, 1 \rangle)$$
  The test $A[i] < A[i - 1]$ evaluates to `true` every time, yielding $t_1 = (n - 1)^2$:
  $$T(n) = c'_1 n^2 + c'_2 n + c'_3 = O(n^2)$$
- **Best-Case Time Analysis (Unoptimized):** Input is already sorted ($t_1 = 0$), yet the nested loops execute entirely:
  $$T(n) = c''_1 n^2 + c''_2 n + c''_3 = O(n^2)$$
- **Space Complexity Analysis:** Memory consumption measures peak RAM usage. Disregarding constant factors, only the input array of size $n$ and $O(1)$ loop variables are kept:
  $$S(n) = O(n) \quad \text{in every case}$$
- **Summary (Unoptimized):** Every-case time $T(n) = O(n^2)$; every-case space $S(n) = O(n)$.

### Insertion Sort Mechanism & Trace

#### Core Concept
The array is conceptually divided into two parts:
1. A sorted subarray $A[1 \dots j-1]$.
2. An unsorted subarray $A[j \dots n]$.

At step $j$, the element $A[j]$ is taken as the `key` and inserted into its correct position within the sorted sequence $A[1 \dots j-1]$.

#### Step-by-Step Trace on $A = \langle 5, 2, 4, 6, 1, 3 \rangle$ ($n = 6$)
1. **Initial:** $\langle 5, 2, 4, 6, 1, 3 \rangle$
2. **Insert $A[2] = 2$:** $\langle \mathbf{2, 5}, 4, 6, 1, 3 \rangle$
3. **Insert $A[3] = 4$:** $\langle \mathbf{2, 4, 5}, 6, 1, 3 \rangle$
4. **Insert $A[4] = 6$:** $\langle \mathbf{2, 4, 5, 6}, 1, 3 \rangle$
5. **Insert $A[5] = 1$:** $\langle \mathbf{1, 2, 4, 5, 6}, 3 \rangle$
6. **Insert $A[6] = 3$:** $\langle \mathbf{1, 2, 3, 4, 5, 6} \rangle$

#### Pseudocode & Design Conventions
```text
InsertionSort(A):
    for j = 2 to A.length:
        key = A[j]
        // Insert A[j] into the sorted sequence A[1 .. j - 1]
        i = j - 1
        while i > 0 and A[i] > key:
            A[i + 1] = A[i]
            i = i - 1
        A[i + 1] = key
```

1. **Algorithms as Functions:** Parameters correspond to input assumptions/givens.
2. **Omission of Data Types:** Variable data types are omitted for conciseness.
3. **Comments:** Explain higher-level intent.
4. **Logic Over Syntax:** Pseudocode avoids language-specific quirks.
5. **Block Scoping:** Scope blocks are specified by indentation (or explicit brackets).
6. **Loop Roles:**
   - Outer `for` loop ($j = 2 \dots n$): Controls the current element (`key`) to insert.
   - Inner `while` loop ($i$ decreasing): Shifts elements greater than `key` one position right to clear space for insertion at $A[i + 1]$.

---

## Session 04: Insertion Sort — Rigorous Complexity Analysis

### Fundamental Definitions
- **Best Case:** The problem instance of size $n$ requiring the minimal computation time/steps. *(For Insertion Sort: an array already sorted in ascending order.)*
- **Worst Case:** The problem instance of size $n$ requiring the maximum computation time/steps. *(For Insertion Sort: an array sorted in strictly descending order.)*
- **$T(n)$:** Running time as a function of input size $n$.
- **$S(n)$:** Auxiliary memory cost as a function of input size $n$.
- **Input Size ($n$):** The amount of machine storage needed to represent the input.

#### Why Prioritize Worst-Case Analysis?
1. For fixed $n$, different input distributions yield vastly different runtimes.
2. The worst-case bound provides an absolute performance guarantee.
3. *Example:* An algorithm with worst-case $O(n)$ is strictly superior in guarantee to an algorithm with worst-case $O(n^2)$.

### Rigorous Line-by-Line Cost Model (RAM Model)

| Line | Cost | Times Executed |
| :--- | :---: | :---: |
| `1  for j = 2 to A.length` | $c_1$ | $n$ |
| `2      key = A[j]` | $c_2$ | $n - 1$ |
| `3      // Insert A[j] into sorted sequence` | $0$ | $n - 1$ |
| `4      i = j - 1` | $c_4$ | $n - 1$ |
| `5      while i > 0 and A[i] > key` | $c_5$ | $\displaystyle\sum_{j=2}^{n} t_j$ |
| `6          A[i + 1] = A[i]` | $c_6$ | $\displaystyle\sum_{j=2}^{n} (t_j - 1)$ |
| `7          i = i - 1` | $c_7$ | $\displaystyle\sum_{j=2}^{n} (t_j - 1)$ |
| `8      A[i + 1] = key` | $c_8$ | $n - 1$ |

- **Definition of $t_j$:** The number of times the `while` loop condition is tested for index $j$:
  $$t_j = 1 + (\text{number of elements in } A[1 \dots j-1] \text{ strictly greater than } \text{key})$$

#### General Total Cost Equation
$$T(n) = c_1 n + c_2(n - 1) + c_4(n - 1) + c_5 \sum_{j=2}^n t_j + c_6 \sum_{j=2}^n (t_j - 1) + c_7 \sum_{j=2}^n (t_j - 1) + c_8(n - 1)$$

### Best-Case Analysis Derivation
- **Condition:** Array is already sorted ascending ($A[i] \le \text{key}$ on the first test), so:
  $$t_j = 1 \quad \text{and} \quad t_j - 1 = 0 \quad \forall j \in \{2, \dots, n\}$$
- **Summations:**
  $$\sum_{j=2}^n t_j = \sum_{j=2}^n 1 = n - 1, \qquad \sum_{j=2}^n (t_j - 1) = 0$$
- **Substitution into $T(n)$:**
  $$T(n) = c_1 n + c_2(n - 1) + c_4(n - 1) + c_5(n - 1) + c_8(n - 1)$$
  $$T(n) = (c_1 + c_2 + c_4 + c_5 + c_8)n - (c_2 + c_4 + c_5 + c_8) = O(n)$$

### Worst-Case Analysis Derivation
- **Condition:** Array is sorted strictly descending ($A[1 \dots j-1] > \text{key}$ always). For each $j$, the `while` loop checks all $j - 1$ elements plus the boundary test $i = 0$:
  $$t_j = j \quad \text{and} \quad t_j - 1 = j - 1 \quad \forall j \in \{2, \dots, n\}$$
- **Summations:**
  $$\sum_{j=2}^n t_j = \sum_{j=2}^n j = \left( \sum_{j=1}^n j \right) - 1 = \frac{n(n + 1)}{2} - 1$$
  $$\sum_{j=2}^n (t_j - 1) = \sum_{j=2}^n (j - 1) = 1 + 2 + \dots + (n - 1) = \frac{n(n - 1)}{2}$$
- **Substitution into $T(n)$:**
  $$T(n) = c_1 n + c_2(n - 1) + c_4(n - 1) + c_5\left(\frac{n(n + 1)}{2} - 1\right) + c_6\left(\frac{n(n - 1)}{2}\right) + c_7\left(\frac{n(n - 1)}{2}\right) + c_8(n - 1)$$
- **Grouping by powers of $n$:**
  $$T(n) = \left(\frac{c_5 + c_6 + c_7}{2}\right) n^2 + \left(c_1 + c_2 + c_4 + \frac{c_5}{2} - \frac{c_6}{2} - \frac{c_7}{2} + c_8\right) n - (c_2 + c_4 + c_5 + c_8) = O(n^2)$$

---

## Session 05: Asymptotic Analysis

### Part 1: Introduction & Asymptotic Notations

#### Technical Requirements for Fair Algorithm Evaluation
1. **Dependence on Input Size ($n$):**
   - **Problem ($P$):** General specification.
   - **Problem Instance:** A specific input (e.g., sorting $A = \langle 4, 3, 1, 7, 2, 6 \rangle$).
   - **Input Size ($n$):** Length or storage needed to represent the instance.
   - Running time is expressed as a function $T(n)$ of input size $n$, specified alongside the input case (Best Case or Worst Case).
2. **Eliminating Measurement Units and Scales:**
   - **(a) Scale of Input Size (Byte, KB, MB, Number Base):**
     - Example: Representing integer $x = 53$ in decimal vs. binary ($110101_2$).
     - In base $d$ ($d \ge 2$), the number of digits of integer $x$ is $\lfloor \log_d(x) \rfloor + 1$.
     - Changing from base $d$ to base $d'$:
       $$n = \log_d(x), \qquad n' = \log_{d'}(x) = \frac{\log_d(x)}{\log_d(d')} = \frac{n}{\text{constant}}$$
     - *Conclusion:* Changing the numerical representation base only changes input length by a constant linear factor.
   - **(b) Scale of Time Units ($\text{s}, \text{ms}, \mu\text{s}$):** Time measurement units are linearly proportional to one another by a constant factor.
3. **Eliminating the Execution Platform:**
   - Factors: Operating system, parallel processing, hardware (CPU, RAM), programming language ($\text{C/C++}$ vs. Python).
   - To compare algorithms $A$ and $B$ fairly, we conceptually fix the language, hardware, input size, and input case.
   - Changing the execution platform only scales $T(n)$ by a constant multiplicative factor (e.g., $T(n) = 4n^2$ vs. $T(n) = 0.5n^2$).
4. **Asymptotic Growth for Large Inputs:**
   - Computers are primarily used for large, computationally heavy inputs; therefore, we evaluate performance as $n \to \infty$.
   - *Example:* Even if $T_A(1000) < T_B(1000)$, if $T_A(1{,}000{,}000) > T_B(1{,}000{,}000)$, Algorithm $B$ is superior for large inputs.

#### Asymptotic Notations

##### 1. Big-$O$ Notation: $O(g(n))$
- **Informally:** The set of all functions whose growth rate does not exceed the growth rate of $g(n)$ for sufficiently large $n$.
- **Formal Definition:**
  $$O(g(n)) = \{ f : \mathbb{Z}^+ \to \mathbb{R} \mid \exists c > 0,\; \exists n_0 \in \mathbb{N},\; \forall n \ge n_0 : 0 \le f(n) \le c \cdot g(n) \}$$
- **Convention:** Writing $f(n) = O(g(n))$ means $f(n) \in O(g(n))$.

**Examples and Theorems:**
- Show $f(n) = n^2 - 4n + 5 \in O(n^2)$: Choose $c = 1$ and $n_0 = 5$. For all $n \ge 5$, $0 \le n^2 - 4n + 5 \le 1 \cdot n^2$ (also holds for $c = 10, n_0 = 10$).
- **Theorem:** Every polynomial of degree $k$ is in $O(n^k)$. Let $f(n) = a_k n^k + a_{k-1} n^{k-1} + \dots + a_1 n + a_0$ ($a_k > 0$). For $n \ge 1$, choose $c = \sum_{i=0}^k |a_i|$ and $n_0 = 1$.
  - *Example:* $f(n) = 4n^2 + 7n + 10 \le 4n^2 + 7n^2 + 10n^2 = 21n^2$ ($c = 21, n_0 = 1$).
- **Corollary:** Any polynomial of degree at most $k$ is in $O(n^k)$. In general, $n^a \in O(n^b) \iff a \le b$ (e.g., $n \in O(n^2)$, $n^3 \in O(n^4)$).

##### 2. Big-Omega Notation: $\Omega(g(n))$
- **Informally:** The set of all functions whose growth rate is greater than or equal to $g(n)$ for sufficiently large $n$.
- **Formal Definition:**
  $$\Omega(g(n)) = \{ f : \mathbb{Z}^+ \to \mathbb{R} \mid \exists c > 0,\; \exists n_0 \in \mathbb{N},\; \forall n \ge n_0 : 0 \le c \cdot g(n) \le f(n) \}$$
- **Transpose Symmetry Proposition:** $f(n) \in \Omega(g(n)) \iff g(n) \in O(f(n))$.
  - *Proof:* $0 \le c \cdot g(n) \le f(n) \iff 0 \le g(n) \le \frac{1}{c} \cdot f(n)$, with $c' = \frac{1}{c}$ and $n'_0 = n_0$.

##### 3. Big-Theta Notation: $\Theta(g(n))$ (Tight Bound)
- **Formal Definition:**
  $$\Theta(g(n)) = \{ f : \mathbb{Z}^+ \to \mathbb{R} \mid \exists c_1, c_2 > 0,\; \exists n_0 \in \mathbb{N},\; \forall n \ge n_0 : 0 \le c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n) \}$$
- **Examples:**
  - $2n^2 + 4n - 3 \in \Theta(n^2)$.
  - $-3n^2 + 10n + 100 \notin \Theta(n^2)$ (negative leading coefficient).
  - $10n + 5 = O(n^2)$, but $10n + 5 \notin \Theta(n^2)$.
- **Theorem:** $f(n) \in \Theta(g(n)) \iff f(n) \in O(g(n)) \text{ AND } f(n) \in \Omega(g(n))$. That is,
  $$\Theta(g(n)) = O(g(n)) \cap \Omega(g(n))$$
  valid for all $n \ge \max(n_{0,1}, n_{0,2})$.
- **Corollary:** $f(n) \in \Theta(g(n)) \iff f(n) = O(g(n)) \text{ and } g(n) = O(f(n))$.

---

### Part 2: Asymptotic Analysis in Practice

#### Applying Asymptotic Bounds to Best and Worst Cases
Asymptotic definitions do not inherently restrict to best or worst case:
- For Best-Case runtime $B(n)$, we can state $B(n) = O(g(n))$, $\Omega(g(n))$, or $\Theta(g(n))$.
- For Worst-Case runtime $W(n)$, we can state $W(n) = O(g(n))$, $\Omega(g(n))$, or $\Theta(g(n))$.

**Practical Logic:**
- Analyzing worst-case $W(n)$ via $\Omega$ is generally uninformative. To prove an algorithm is **efficient**, show $W(n) = O(g(n))$ or $\Theta(g(n))$.
- Analyzing best-case $B(n)$ via $O$ is generally uninformative. To prove an algorithm is **inefficient**, show $B(n) = \Omega(g(n))$ (e.g., $B(n) = \Omega(n^2)$).

#### Properties and Lemmas for Asymptotic Analysis

1. **Lower Bound via Big-$O$:** To prove $g(n) = \Omega(f(n))$, prove $f(n) = O(g(n))$.
2. **Tight Equivalence:** To prove $\Theta(f(n)) = \Theta(g(n))$, prove $f(n) = O(g(n))$ and $g(n) = O(f(n))$.
3. **Polynomials:** If $f(n) = a_k n^k + \dots + a_0$ with $a_k > 0$, then $f(n) = \Theta(n^k)$.
4. **Power & Exponential Hierarchy:**
   - For real $0 \le a \le b$: $O(n^a) \subseteq O(n^b)$ (e.g., $O(n^{1.2}) \subseteq O(n^2)$).
   - For real $1 < a \le b$: $O(a^n) \subseteq O(b^n)$ (e.g., $O(2^n) \subseteq O(3^n)$).
5. **Logarithmic Base Invariance:**
   - For any real $a > 1$ and $b > 1$: $\log_a(n) = \Theta(\log_b(n))$.
   - Therefore, the logarithm base is omitted in Big-$O$: $T(n) = O(\log n)$, where $\lg n := \log_2(n)$.
6. **Little-$o$ Notation: $o(g(n))$**
   - **Definition:**
     $$o(g(n)) = \{ f : \mathbb{Z}^+ \to \mathbb{R} \mid \forall c > 0,\; \exists n_0 \in \mathbb{Z}^+,\; \forall n \ge n_0 : 0 \le f(n) < c \cdot g(n) \}$$
   - Note: $f(n) \in o(g(n)) \implies f(n) \in O(g(n))$.
   - **Limit Characterization:** Assuming $g(n) \neq 0$, if $\lim_{n \to \infty} \frac{f(n)}{g(n)} = 0$, then $f(n) = o(g(n))$ (and consequently $f(n) = O(g(n))$).

#### Growth Hierarchy Lemmas
- **Lemma 9:** For any $k > 0$ and $a > 1$: $n^k = o(a^n) \implies n^k = O(a^n)$ *(every polynomial grows strictly slower than every exponential, e.g., $n^{100} = O(1.1^n)$)*.
- **Lemma 10:** For any $k > 0$ and $a > 1$: $\log_a(n) = o(n^k) \implies \log_a(n) = O(n^k)$ *(e.g., $\lg n = O(\sqrt{n})$, $\lg n = O(n)$)*.
- **Lemma 11 (Sum Rule):** If $f_1(n) = O(g_1(n))$ and $f_2(n) = O(g_2(n))$, then:
  $$f_1(n) + f_2(n) = O(\max(g_1(n), g_2(n)))$$
  *(For sequential blocks $A \in O(n)$ and $B \in O(n^2)$, total time is $O(n^2)$.)*
- **Lemma 12 (Power Sum):** $\displaystyle\sum_{i=1}^n i^k = \Theta(n^{k+1})$.
- **Lemma 13 (Stirling's Approximation):** $\displaystyle\sum_{i=1}^n \lg(i) = \lg(n!) = \Theta(n \lg n)$.
- **Lemma 14 (Factorial Bounds):** $n! = O(n^n)$, $n! \neq \Theta(n^n)$, and $\log(n!) = \Theta(n \lg n)$.
- **Lemma 15:** For every $a > 1$: $a^n = O(n!)$.

---

## Session 06: Merge Sort and Recurrence Relations

### Divide and Conquer Paradigm
Divide and Conquer is a meta-algorithmic design strategy:
1. **Divide:** Partition problem $P$ into smaller subproblems $P_1, P_2, \dots, P_k$.
2. **Conquer:** Solve each subproblem $P_i$ directly (ad-hoc) if sufficiently small; otherwise, solve recursively.
3. **Combine:** Merge the solutions of subproblems to construct the solution to $P$.

**Merge Sort Recursion Tree Example** ($A = \langle 5, 2, 4, 7, 1, 3, 2, 6 \rangle$):
- Split down to singletons: $[5] \; [2] \; [4] \; [7] \; [1] \; [3] \; [2] \; [6]$
- Merge pairs: $[2, 5] \; [4, 7] \; [1, 3] \; [2, 6]$
- Merge quads: $[2, 4, 5, 7] \; [1, 2, 3, 6]$
- Final merge: $[1, 2, 2, 3, 4, 5, 6, 7]$

### Pseudocode
Initial call for the entire array: `MERGE-SORT(A, 1, n)`.

```text
MERGE-SORT(A, p, r)
1  if p < r
2      q = floor((p + r) / 2)
3      MERGE-SORT(A, p, q)
4      MERGE-SORT(A, q + 1, r)
5      MERGE(A, p, q, r)
```

```text
MERGE(A, p, q, r)
1   n1 = q - p + 1
2   n2 = r - q
3   let L[1..n1 + 1] and R[1..n2 + 1] be new arrays
4   for i = 1 to n1
5       L[i] = A[p + i - 1]
6   for j = 1 to n2
7       R[j] = A[q + j]
8   L[n1 + 1] = infinity
9   R[n2 + 1] = infinity
10  i = 1
11  j = 1
12  for k = p to r
13      if L[i] <= R[j]
14          A[k] = L[i]
15          i = i + 1
16      else
17          A[k] = R[j]
18          j = j + 1
```

### Time Complexity of `MERGE`
Let $n = r - p + 1$.
- **Lines 1–3, 8–11:** $\Theta(1)$
- **Lines 4–5:** $\Theta(n_1)$
- **Lines 6–7:** $\Theta(n_2)$
- **Lines 12–18:** The loop runs $n$ times, each taking $\Theta(1)$ time $\implies \Theta(n)$

**Total time for `MERGE`:**
$$T_{\text{merge}}(n) = \Theta(n)$$

> **Note on $\Theta(1)$:**
> $$\Theta(1) = \{ f : \mathbb{Z}^+ \to \mathbb{R} \mid \exists c_1, c_2 > 0,\; \exists n_0,\; \forall n \ge n_0 : 0 < c_1 \le f(n) \le c_2 \}$$
> An algorithm in $\Theta(1)$ runs in time independent of the input size $n$, bounded by a constant.

### Recurrence Relation & Solution for `MERGE-SORT`
$$T(n) = \begin{cases} \Theta(1) & \text{if } n = 1 \\ 2T(n / 2) + \Theta(n) & \text{if } n > 1 \end{cases}$$

*Common approaches for solving recurrences: (1) Substitution / Guess & Induction, (2) Recursion Tree, and (3) Master Theorem.*

#### Method 1: Substitution / Domain Restriction (Assuming $n = 2^s$)
Let $T(2^s) = 2T(2^{s-1}) + c_2 \cdot 2^s$, and define $f(s) := T(2^s)$:
$$\begin{aligned}
f(s) &= 2f(s - 1) + c_2 \cdot 2^s \\
     &= 2\left(2f(s - 2) + c_2 \cdot 2^{s-1}\right) + c_2 \cdot 2^s \\
     &= 4f(s - 2) + 2c_2 \cdot 2^s \\
     &\;\vdots \\
     &= 2^i f(s - i) + i \cdot c_2 \cdot 2^s
\end{aligned}$$
Setting $i = s$:
$$f(s) = 2^s f(0) + s \cdot c_2 \cdot 2^s$$
Since $n = 2^s \implies s = \lg n$ and $f(0) = T(1) = c_1$:
$$T(n) = c_1 n + c_2 n \lg n = \Theta(n \lg n)$$

#### Method 2: Proof by Strong Induction (General $n$)
- **Claim:** $T(n) \le c \cdot n \lg n$ for some constant $c > 0$ and all $n \ge n_0$.
- **Inductive Hypothesis:** Assume $T(k) \le c \cdot k \lg k$ for all $k < n$.

For $k = n / 2$:
$$T(n / 2) \le c \left(\frac{n}{2}\right) \lg\left(\frac{n}{2}\right)$$
Substitute into $T(n) \le 2T(n / 2) + c_1 n$:
$$\begin{aligned}
T(n) &\le 2c \left(\frac{n}{2}\right) \lg\left(\frac{n}{2}\right) + c_1 n \\
     &= cn (\lg n - 1) + c_1 n \\
     &= cn \lg n - cn + c_1 n
\end{aligned}$$
Choose $c \ge c_1$ so that $(-cn + c_1 n) \le 0$:
$$T(n) \le c n \lg n \implies T(n) = O(n \lg n)$$

---

## Session 07: Quicksort

### Overview
- **Paradigm:** Divide and Conquer sorting algorithm
- **Space:** In-place ($O(\lg n)$ auxiliary stack space)
- **Worst-Case Runtime:** $O(n^2)$
- **Average-Case Runtime:** $\Theta(n \lg n)$

#### Algorithm Steps
1. **Divide:** Partition $A[p..r]$ around a pivot element $x$ into $A[p..q-1]$ (elements $\le x$) and $A[q+1..r]$ (elements $> x$).
2. **Conquer:** Recursively sort $A[p..q-1]$ and $A[q+1..r]$.
3. **Combine:** Trivial (the array is sorted in-place).

### Pseudocode (CLRS / Lomuto Scheme)

```text
QUICKSORT(A, p, r)
1  if p < r
2      q = PARTITION(A, p, r)
3      QUICKSORT(A, p, q - 1)
4      QUICKSORT(A, q + 1, r)
```

```text
PARTITION(A, p, r)
1  x = A[r]
2  i = p - 1
3  for j = p to r - 1
4      if A[j] <= x
5          i = i + 1
6          exchange A[i] with A[j]
7  exchange A[i + 1] with A[r]
8  return i + 1
```

#### Partition Verification Helper
```text
PartitioningVerify(A, p, q, r)
1  for i = p to q
2      for j = q + 1 to r
3          if A[i] > A[j]
4              return False
5  return True
```

### Trace of `PARTITION`
**Input:** $A = \langle 2, 8, 7, 1, 3, 5, 6, 4 \rangle$ with $p = 1$, $r = 8$, and pivot $x = A[8] = 4$ (1-indexed).

**Loop Invariant Regions:**
- $A[p..i] \le x$
- $A[i+1..j-1] > x$
- $A[j..r-1]$ unrestricted

| $j$ | Comparison | $i$ | Action | Array State |
| :-: | :--- | :-: | :--- | :--- |
| $1$ | $2 \le 4$ (True) | $1$ | Swap $A[1], A[1]$ | $\langle 2, 8, 7, 1, 3, 5, 6, 4 \rangle$ |
| $2$ | $8 > 4$ (False) | $1$ | — | $\langle 2, 8, 7, 1, 3, 5, 6, 4 \rangle$ |
| $3$ | $7 > 4$ (False) | $1$ | — | $\langle 2, 8, 7, 1, 3, 5, 6, 4 \rangle$ |
| $4$ | $1 \le 4$ (True) | $2$ | Swap $A[2], A[4]$ | $\langle 2, 1, 7, 8, 3, 5, 6, 4 \rangle$ |
| $5$ | $3 \le 4$ (True) | $3$ | Swap $A[3], A[5]$ | $\langle 2, 1, 3, 8, 7, 5, 6, 4 \rangle$ |
| $6$ | $5 > 4$ (False) | $3$ | — | $\langle 2, 1, 3, 8, 7, 5, 6, 4 \rangle$ |
| $7$ | $6 > 4$ (False) | $3$ | — | $\langle 2, 1, 3, 8, 7, 5, 6, 4 \rangle$ |

- **End of loop:** Swap $A[i+1]$ ($A[4]$) with $A[r]$ ($A[8]$) $\to \langle 2, 1, 3, 4, 7, 5, 6, 8 \rangle$.
- **Return:** $q = 4$.

#### Runtime of `PARTITION`
Let $n = r - p + 1$.
- **Best Case / Worst Case / Every Case:** $\Theta(n)$

### Complexity Analysis of Quicksort
1. **Worst-Case Analysis:**
   - **When it occurs:** The input array is already sorted in **ascending** or **descending** order.
   - **Behavior:** The pivot is always the minimum or maximum element, producing maximally unbalanced partitions of sizes $0$ and $n - 1$.
   - **Recurrence:**
     $$T(n) = T(n - 1) + T(0) + \Theta(n) = T(n - 1) + \Theta(n) \implies T(n) = \Theta(n^2)$$
2. **Best-Case Analysis:**
   - **When it occurs:** `PARTITION` divides the array into two equal halves at every step *(not an already sorted array)*.
   - **Recurrence:**
     $$T(n) = 2T(n / 2) + \Theta(n) \implies T(n) = \Theta(n \lg n)$$
3. **Average-Case & Randomized Quicksort:**
   - On random permutations, Quicksort runs in $\Theta(n \lg n)$ on average.
   - To avoid worst-case inputs, randomly shuffle the array beforehand or use **Randomized Pivot Selection**:

```text
RANDOMIZED-PARTITION(A, p, r)
1  i = RANDOM(p, r)
2  exchange A[r] with A[i]
3  return PARTITION(A, p, r)
```

```text
RANDOMIZED-QUICKSORT(A, p, r)
1  if p < r
2      q = RANDOMIZED-PARTITION(A, p, r)
3      RANDOMIZED-QUICKSORT(A, p, q - 1)
4      RANDOMIZED-QUICKSORT(A, q + 1, r)
```

---

## Session 08–09: Heap Data Structure and Heapsort

### Heap Properties and Array Representation
- **Heapsort Overview:** Runs in $O(n \lg n)$ time in **every** case and sorts **in-place**.
- **Heap Structure:** A nearly complete binary tree—all levels are completely filled except possibly the lowest level, which is filled from left to right.
- **Implicit Array Mapping** (1-indexed array `A`):
  - `PARENT(i)`: $\lfloor i / 2 \rfloor$
  - `LEFT(i)`: $2i$
  - `RIGHT(i)`: $2i + 1$
- **Heap Order Property:**
  - **Max-Heap:** $A[i] \le A[\lfloor i / 2 \rfloor]$ for all $i > 1$ (root holds the maximum element).
  - **Min-Heap:** $A[i] \ge A[\lfloor i / 2 \rfloor]$ for all $i > 1$ (root holds the minimum element).
  - *Convention:* Unless specified otherwise, "heap" refers to a **max-heap**.

#### Height and Node Count Relation
- **Minimum nodes for height $h$:** $n = 2^h \implies h = \lg n$
- **Maximum nodes for height $h$** (full binary tree): $n = 2^{h+1} - 1 \implies h + 1 = \lg(n + 1)$
- **General formula:** $h = \lfloor \lg n \rfloor$

### Heap Operations

#### 1. Maintaining the Heap Property: `MAX-HEAPIFY` (Sift-Down)
Assumes the binary trees rooted at `LEFT(i)` and `RIGHT(i)` are already max-heaps, but `A[i]` might be smaller than its children.

```text
MAX-HEAPIFY(A, i)
 1  l = LEFT(i)
 2  r = RIGHT(i)
 3  if l <= A.heap-size and A[l] > A[i]
 4      largest = l
 5  else largest = i
 6  if r <= A.heap-size and A[r] > A[largest]
 7      largest = r
 8  if largest != i
 9      exchange A[i] with A[largest]
10      MAX-HEAPIFY(A, largest)
```
- **Time Complexity:** $O(h) = O(\lg n)$

#### 2. Building a Heap: `BUILD-MAX-HEAP`
Elements $A[\lfloor n/2 \rfloor + 1 \dots n]$ are all leaves of the tree (each is trivially a 1-element max-heap).

```text
BUILD-MAX-HEAP(A)
 1  A.heap-size = A.length
 2  for i = floor(A.length / 2) downto 1
 3      MAX-HEAPIFY(A, i)
```
- **Naive upper bound:** $O(n \lg n)$
- **Tight bound:**
  $$\text{Build Heap Cost} = \sum_{i=1}^{h} 2^{h-i} \cdot i = \Theta(n)$$
  - $2^{h-i}$: Number of nodes at level $(h - i)$ (from root to leaves, levels contain $1, 2, 4, \dots, 2^{h-1}, 2^h$ nodes).
  - $i$: Maximum number of swaps required for a node to move from level $(h - i)$ down to level $h$.
- *Note:* Building a heap via top-down insertion (bubble-up / sift-up) takes $O(n \lg n)$ in the worst case.

#### 3. `HEAPSORT`
```text
HEAPSORT(A)
 1  BUILD-MAX-HEAP(A)                   // Theta(n)
 2  for i = A.length downto 2           // n - 1 iterations
 3      exchange A[1] with A[i]         // O(1)
 4      A.heap-size = A.heap-size - 1   // O(1)
 5      MAX-HEAPIFY(A, 1)               // O(lg n)
```
- **Total Time Complexity:** $\Theta(n) + (n - 1) \cdot O(\lg n) = \Theta(n \lg n)$

---

## Session 10: Priority Queues

### Abstract Definition
A dynamic set data structure where each element has an associated key (priority).

**Min-Priority Queue Operations:**
- `getMin()`: Returns the element with the smallest key.
- `insert(x)`: Inserts element `x` into the queue.
- `extractMin()`: Removes and returns the element with the smallest key.

### Implementation Comparison

| Implementation | `getMin` | `insert` | `extractMin` |
| :--- | :---: | :---: | :---: |
| **Sorted Array** | $O(1)$ | $O(n)$ | $O(n)$ |
| **Sorted List** | $O(1)$ | $O(n)^*$ | $O(1)$ |
| **Min-Heap** | $O(1)$ | $O(\lg n)$ | $O(\lg n)$ |

*\*Cost of finding the insertion spot.*

### Max-Priority Queue Algorithms (Using Max-Heap)

#### `MAX-HEAP-MAXIMUM(A)`
```text
1  if A.heap-size < 1
2      error "heap underflow"
3  return A[1]
```

#### `MAX-HEAP-EXTRACT-MAX(A)`
```text
1  max = MAX-HEAP-MAXIMUM(A)
2  A[1] = A[A.heap-size]
3  A.heap-size = A.heap-size - 1
4  MAX-HEAPIFY(A, 1)
5  return max
```

#### `MAX-HEAP-INCREASE-KEY(A, x, k)`
```text
1  if k < x.key
2      error "new key is smaller than current key"
3  x.key = k
4  find index i in array A where object x occurs
5  while i > 1 and A[PARENT(i)].key < A[i].key
6      exchange A[i] with A[PARENT(i)], updating object-to-index map
7      i = PARENT(i)
```

#### `MAX-HEAP-INSERT(A, x, n)`
```text
1  if A.heap-size == n
2      error "heap overflow"
3  A.heap-size = A.heap-size + 1
4  k = x.key
5  x.key = -infinity
6  A[A.heap-size] = x    // map x to index heap-size
7  MAX-HEAP-INCREASE-KEY(A, x, k)
```

---

## Session 11: Linear-Time Sorting (Counting, Bucket, Radix)

### Decision Tree Lower Bound for Comparison Sorts
- **Theorem:** Any comparison-based sorting algorithm requires $\Omega(n \lg n)$ comparisons in the worst case.
- **Proof Sketch:**
  - A binary decision tree for sorting $n$ distinct elements must have at least $n!$ reachable leaves (one for each possible permutation).
  - A binary tree of height $h$ has at most $2^h$ leaves.
  - Therefore:
    $$n! \le 2^h \implies h \ge \lg(n!) = \Theta(n \lg n) \implies h = \Omega(n \lg n)$$
- To sort in $O(n)$ linear time, we must use **non-comparison-based** sorting algorithms that exploit assumptions about the input values.

### 1. Counting Sort
**Assumption:** Input elements are integers in the range $\{0, 1, \dots, k\}$.

```text
COUNTING-SORT(A, B, k)
1  let C[0..k] be a new array
2  for i = 0 to k
3      C[i] = 0
4  for j = 1 to A.length
5      C[A[j]] = C[A[j]] + 1        // C[i] = number of elements equal to i
6  for i = 1 to k
7      C[i] = C[i] + C[i - 1]       // C[i] = number of elements <= i
8  for j = A.length downto 1
9      B[C[A[j]]] = A[j]
10     C[A[j]] = C[A[j]] - 1
```
- **Time Complexity:** $\Theta(n + k)$ in all cases. When $k = O(n)$, the runtime is $\Theta(n)$.
- **Stability:** Counting Sort is **stable**—it preserves the relative order of duplicate keys because the final placement loop iterates backward from `A.length` down to `1`.

### 2. Bucket Sort
**Assumption:** Input consists of $n$ real numbers uniformly distributed over $[0, 1)$.

#### Algorithm
1. Partition $[0, 1)$ into $m$ equal-sized buckets $B[0..m-1]$.
2. Distribute elements into buckets:
   ```text
   for i = 1 to n
       B[floor(m * A[i])].append(A[i])
   ```
   *(For an arbitrary range $[\min, \max]$, normalize each element first via $\tilde{x} = \frac{x - \min}{\max - \min + \varepsilon}$.)*
3. Sort each bucket using **Insertion Sort**, then concatenate $B[0], B[1], \dots, B[m-1]$.

#### Complexity Analysis
- **Average Case:** Let $\alpha = n / m$ be the average load factor per bucket. Sorting each bucket takes $O(\alpha^2)$, giving a total time of $O(n + m \cdot \alpha^2)$. Setting $m = \Theta(n)$ (constant $\alpha$) yields $O(n)$.
- **Worst Case:** $O(n^2)$ — occurs when all elements fall into a single bucket (e.g., clustered around $0.5 + \varepsilon$), degrading to Insertion Sort on the entire input.
- **Best Case:** $O(n)$ — occurs when at most $1$ element lands in each bucket.

### 3. Radix Sort
Sorts numbers (or fixed-length strings) digit-by-digit from the **least significant digit** (digit $1$) to the **most significant digit** (digit $d$), using a **stable** sorting algorithm (such as Counting Sort) as a subroutine.

```text
RADIX-SORT(A, d)
1  for i = 1 to d
2      use a stable sort (e.g., Counting Sort) to sort array A on digit i
```

#### Complexity Analysis
- **General:** For $n$ numbers of $d$ digits in base $b$:
  $$T(n) = O(d(n + b)) = O(nd + bd)$$
- **Bounded Integer Range:** When $b$ is constant and numbers are in $\{0, \dots, n^c - 1\}$, the number of digits is $d = \lfloor \log_b(n^c - 1) \rfloor + 1 = \Theta(\log_b n)$, giving $O(n \log_b n)$ (or $O(nd)$). *(Choosing base $b = \Theta(n)$ for constant $c$ reduces $d$ to $O(1)$ and yields $O(n)$ time.)*
- **Sorting Strings Lexicographically:**
  - Alphabet size $b = 256$ (ASCII).
  - **Equal-length strings** of length $d$: $O(nd)$.
  - **Variable-length strings:** Pad shorter strings on the right with a blank/null character (strictly smaller than all alphabet characters). Runtime is $O(\text{sum of string lengths})$.

---

## Session 12: Elementary Data Structures (Stack & Queue)

### Dynamic Sets
Operations on a dynamic set $S$: `Search(S, k)`, `Insert(S, x)`, `Delete(S, x)`. Each element `x` has a `key` field and satellite data.

### 1. Stack (LIFO: Last In, First Out)
- A restricted dynamic set where insertion (`Push`) and deletion (`Pop`) occur only at one end, called the **top**.
- **Operations:** `Push(S, x)`, `Pop(S)`, `Top(S)`, `IsEmpty(S)`.

#### Array Implementation
*1-indexed, where `S.top` tracks the topmost element.*

```text
STACK-EMPTY(S)
1  if S.top == 0
2      return TRUE
3  else return FALSE

PUSH(S, x)
1  S.top = S.top + 1
2  S[S.top] = x        // Note: Check S.top == S.length for stack overflow

POP(S)
1  if STACK-EMPTY(S)
2      error "underflow"
3  else
4      S.top = S.top - 1
5      return S[S.top + 1]
```

### 2. Queue (FIFO: First In, First Out)
- Insertion happens at the rear (**Tail**) via `Enqueue(Q, x)`, and deletion happens at the front (**Head**) via `Dequeue(Q)`.
- `Q.head` points to the first element; `Q.tail` points to the next empty slot after the last element.

#### Circular Array Implementation
*1-indexed, size `Q.length`.*

```text
ENQUEUE(Q, x)
1  Q[Q.tail] = x
2  if Q.tail == Q.length
3      Q.tail = 1
4  else Q.tail = Q.tail + 1

DEQUEUE(Q)
1  x = Q[Q.head]
2  if Q.head == Q.length
3      Q.head = 1
4  else Q.head = Q.head + 1
5  return x
```

#### Distinguishing Empty vs. Full (Overflow) in Circular Queues
- **Problem:** Without care, both an empty queue and a completely full queue satisfy `Q.head == Q.tail`.
- **Solution 1 (Explicit Length Counter):** Maintain an extra field `Len`.
  - **Empty:** `Len == 0`
  - **Full (Overflow):** `Len == A.length`
- **Solution 2 (Sentinel Empty Slot):** Sacrifice one array slot so the queue holds at most `length - 1` items.
  - **Empty:** `head == tail`
  - **Full (Overflow):** `head == (tail + 1) % A.length` *(for a 0-indexed array)*

---

## Session 13 & 13B: Linked Lists, Sentinels, and Cursor Arrays

### Linked List Concepts
- Elements are arranged linearly via pointers (`next`, `prev`) rather than contiguous memory indices.
- **No Random Access:** $O(1)$ direct indexing is not possible; accessing an element requires sequential traversal from `head` or `tail`.
- **Common Programming Error:** Declaring `node L[n]` allocates a contiguous array, **not** a dynamic pointer-based linked list.
- **Structural Variants:**
  1. Singly Linked List (Open)
  2. Doubly Linked List (Open)
  3. Circular Singly Linked List
  4. Circular Doubly Linked List

### Doubly Linked List Operations

#### 1. Print & Reverse Print
```text
Print(L):
    P = L.head
    while P != NIL:
        Print(P.data)
        P = P.next
```

```text
ReversePrint(L):
    P = L.tail
    while P != NIL:
        Print(P.data)
        P = P.prev
```

#### 2. Aggregation Traversal (`Walk`)
*Time Complexity:* $\Theta(n \cdot \text{cost}(f))$

```text
Walk(L, f):
    s = NIL
    P = L.head
    while P != NIL:
        s = f(s, P.data)
        P = P.next
    return s
```

#### 3. Search
*Time Complexity:* Best case $\Theta(1)$, Worst/Unsuccessful case $\Theta(n)$

```text
LIST-SEARCH(L, k):
    x = L.head
    while x != NIL and x.key != k:
        x = x.next
    return x
```

#### 4. Insert at Head
*Time Complexity:* $O(1)$

```text
LIST-INSERT(L, x):
    x.next = L.head
    if L.head != NIL:
        L.head.prev = x
    L.head = x
    x.prev = NIL
```

#### 5. Delete Node `x`
*Time Complexity:* $O(1)$ (assumes pointer `x` is already given; does not free memory)

```text
LIST-DELETE(L, x):
    if x.prev != NIL:
        x.prev.next = x.next
    else:
        L.head = x.next

    if x.next != NIL:
        x.next.prev = x.prev
    else:
        L.tail = x.prev
```

Deletion in a Circular Doubly Linked List:
```text
LIST-DELETE(L, x):
    x.prev.next = x.next
    x.next.prev = x.prev
```
**Problem:** Nothing gets deleted in a 1-node list.

### Sentinel Node Technique (Circular Doubly Linked List)
- **Problem:** Standard deletion requires boundary checks for edge cases (deleting the head, tail, or the sole element in a 1-node list).
- **Solution:** Introduce a dummy sentinel node `L.nil` placed between the tail and the head.
  - **Empty List Initialization:**
    ```cpp
    nil = new node;
    nil->prev = nil->next = nil;
    ```
  - `head()` returns `nil->next`
  - `isEmpty()` returns `nil->next == nil`

#### Simplified Operations (No Boundary Conditionals)
```text
Print(L):
    x = L.head()
    while x != L.nil:
        Print(x.data)
        x = x.next
```

```text
Delete(L, x):
    x.prev.next = x.next
    x.next.prev = x.prev
```

### Cursor Implementation (Linked Lists Using Arrays)
- Used when explicit pointers are unavailable or when managing memory manually within a static pool (`static node mem[MemSize]`).
- Nodes store integer array indices (`int prev, next`) instead of pointers, with `-1` representing `NIL`.

```text
Print(L):
    x = L.head
    while x != -1:
        Print(mem[x].data)
        x = mem[x].next
```

#### Manual Memory Management
*Maintains a free list via an integer cursor `free`.*

```text
InitializeMem():
    for i = 1 to MemSize - 1:
        mem[i - 1].next = i
    mem[MemSize - 1].next = -1
    free = 0

Allocate():
    if free == -1:
        throw exception("out of mem")
    x = free
    free = mem[free].next
    return x

Free(x):
    mem[x].next = free
    free = x
```

---

## Session 14–15: Hash Tables

### Overview
A **Hash Table** is a (semi-)dynamic data structure for storing and accessing elements via a key field. It uses random-access memory (like an array) and a hash function to determine which slot/address stores each element.

#### Average-Case Operation Costs

| Data Structure | `Search(T, k)` | `Insert(T, x)` | `Delete(T, x)` |
| :--- | :---: | :---: | :---: |
| **Array** | $O(n)$ | $O(1)$ | $O(1)$ |
| **Sorted Array** | $O(\lg n)$ | $O(n)$ | $O(n)$ |
| **Linked List** | $O(n)$ | $O(1)$ | $O(1)$ |
| **Hash Table** | $O(1)^*$ | $O(1)^*$ | $O(1)^*$ |

*\*On average.*

#### Motivating Examples
1. **Caller ID / Phonebook (Key-Value Dictionary / Map):** Given an incoming phone number (key), display the contact's name (data).
2. **Word Frequency Counting:** Count the occurrences of each word in a text of $n$ words.

### Direct Addressing
Allocate an array $T$ indexed by every possible key in the universe $U$:

```text
DIRECT-ADDRESS-SEARCH(T, k)
1  return T[k]

DIRECT-ADDRESS-INSERT(T, x)
1  T[x.key] = x

DIRECT-ADDRESS-DELETE(T, x)
1  T[x.key] = NIL
```
- **Problem:** Requires impractically huge memory. For example, 10-digit phone numbers require an array of $10$ billion slots, even if a contact book only holds $\sim 1{,}000$ entries.

### Hash Table Variants

#### 1. Chained Hash Table (Chain Table)
An array $T[0 \dots m - 1]$ of linked lists, where each slot holds a head pointer to a linked list.
- **Hash Function:** $h: U \to \{0, 1, \dots, m - 1\}$ maps keys from universe $U$ to slot indices (many-to-one).
- **Collision:** Occurs when $k \neq k'$ and $h(k) = h(k')$.

```text
CHAINED-HASH-INSERT(T, x)
1  insert x at the head of list T[h(x.key)]   // O(1)

CHAINED-HASH-SEARCH(T, k)
1  search for an element with key k in list T[h(k)]

CHAINED-HASH-DELETE(T, x)
1  delete x from the list T[h(x.key)]        // O(1)
```
- **Search Complexity:** Best case $O(1)$; Worst case $O(n)$; Average case $O(1 + \alpha)$, where $\alpha = n / m$.
- **Load Factor:**
  $$\alpha = \frac{n}{m}$$
  where $n$ is the total number of elements and $m$ is the number of slots/lists. Under **simple uniform hashing** (each key is equally likely to hash to any slot), if $m$ is linearly proportional to $n$, then $\alpha = O(1)$ and the average search time is $O(1)$.

##### Hash Function Design
- **Simple Uniformity Property:** For all $j, j' \in \{0, \dots, m - 1\}$, $|h^{-1}(j)| = |h^{-1}(j')|$.
- **For integer keys:**
  1. **Division Method:**
     $$h(k) = k \bmod m$$
     *Best when $m$ is a prime number not close to a power of $2$.*
  2. **Multiplication Method:**
     $$h(k) = \lfloor m \cdot (k \cdot A \bmod 1) \rfloor$$
     *Where $A$ is an irrational constant (e.g., $\pi$, $\sqrt{2}$, or $\frac{\sqrt{5} - 1}{2}$), and "$k \cdot A \bmod 1$" denotes the fractional part of $k \cdot A$.*
- **For non-integer keys (floats, strings, binary files):** Convert the data to an integer (e.g., `uint32` or `uint64`), then apply a hash function $\bmod m$.

#### 2. Open Addressing
Stores all elements directly inside a single array $T[0 \dots m - 1]$ (no linked lists). Thus, $m \ge n$ and the load factor satisfies $\alpha = n / m \le 1$.
- **Probe-Dependent Hash Function:** $h: U \times \{0, 1, \dots, m - 1\} \to \{0, 1, \dots, m - 1\}$, where $i$ is the probe number.
- **Required Property:** For every fixed $k$, the probe sequence $\langle h(k, 0), h(k, 1), \dots, h(k, m - 1) \rangle$ must be a permutation of $\{0, 1, \dots, m - 1\}$.
- **Uniform Hashing:** Every permutation in $S_m$ is equally likely across keys in $U$.

```text
HASH-INSERT(T, k)
1  i = 0
2  repeat
3      j = h(k, i)
4      if T[j] == NIL
5          T[j] = k
6          return j
7      else i = i + 1
8  until i == m
9  error "hash table overflow"

HASH-SEARCH(T, k)
1  i = 0
2  repeat
3      j = h(k, i)
4      if T[j] == k
5          return j
6      i = i + 1
7  until T[j] == NIL or i == m
8  return NIL
```

##### Time Complexity (assuming $h$ takes $O(1)$)
- **Worst case:** $O(n)$ (table full, unsuccessful search).
- **Average unsuccessful search (and average insert):**
  $$O\left(\frac{1}{1 - \alpha}\right) = O\left(\frac{m}{m - n}\right)$$
- **Average successful search:**
  $$O\left(\frac{1}{\alpha} \ln\left(\frac{1}{1 - \alpha}\right)\right)$$
  *Example:* If $n = 1{,}000{,}000$ and $m = 1{,}100{,}000$, an average unsuccessful search takes $\sim 11$ probes, and an average successful search takes $< 3$ probes.

##### Probing Schemes
1. **Linear Probing:**
   $$h(k, i) = (h'(k) + i) \bmod m$$
2. **Quadratic Probing:**
   $$h(k, i) = (h'(k) + c_1 \cdot i + c_2 \cdot i^2) \bmod m$$
3. **Double Hashing:**
   $$h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod m$$
   - $h_1(k)$ determines the initial probe ($i = 0$).
   - $h_2(k)$ determines the step size between consecutive probes.
   - **Requirement:** $\gcd(h_2(k), m) = 1$ for all $k$.
   - **Ways to guarantee this:**
     - **(a)** Choose $m$ to be a prime number.
     - **(b)** Choose $m = 2^s$ (a power of $2$) and $h_2(k) = (2 \cdot h'(k) + 1) \bmod m$ (always odd).

##### Deletion in Open Addressing
- **Method 1:** Set `T[j] = NIL`.
  - *Drawback:* Breaks probe chains, causing `HASH-SEARCH` to stop prematurely and miss keys that exist further down the probe sequence.
- **Method 2:** Mark the slot with a special sentinel value outside $U$, e.g., `T[j] = DELETED`.
  - Does not break `HASH-SEARCH`.
  - Modify the `HASH-INSERT` condition to: `if T[j] == NIL or T[j] == DELETED`.
  - *Drawback:* Deletion does not decrease $n$ in terms of probe chain lengths (unsuccessful search remains $O\left(\frac{m}{m - n}\right)$).

---

## Session 16: Binary Search Tree (BST)

### Overview and Operations
A **Binary Search Tree (BST)** is a dynamic data structure supporting:
- `Search(S, k)`, `Insert(S, x)`, `Delete(S, x)`
- Additional operations: `Maximum(S)`, `Minimum(S)`, `Successor(S, x)`, `Predecessor(S, x)`

Average-case time complexity is $O(\lg n)$; in the worst case (or with balanced trees like Red-Black trees), operations depend on the tree height $h$.

### BST Property and Definition
- A dynamic data structure for storing and retrieving data accessible by a key value, with a total order relation (such as $<$) defined on the keys.
- **BST Property:** The key stored in each node is greater than all keys in its left subtree and less than all keys in its right subtree.
- **Definition:** A Binary Search Tree is a rooted binary tree in which each node holds a key value and the BST property holds throughout the tree.

### Implementation (Dynamic Memory)
```cpp
class node {
    Type Data;
    KeyType key;
    node *left;
    node *right;
    node *parent;
};

class BST {
    node *root;
};
```
> **Common Programming Mistake:** Using array indexing loops (e.g., `for i = 1 to n { node[i].left ... }` or `print(node[i].key)`) to traverse or access a pointer-based Binary Search Tree is incorrect.

### Binary Tree Traversal (Tree Walk)
A **tree walk** visits every node in the tree exactly once and performs a simple operation (such as printing) on its key.

#### 1. Preorder Walk
```text
PreorderWalk(x)
if x != NIL
    Print(x.key)
    PreorderWalk(x.left)
    PreorderWalk(x.right)
```

#### 2. Inorder Walk
```text
INORDER-TREE-WALK(x)
1  if x != NIL
2      INORDER-TREE-WALK(x.left)
3      print x.key
4      INORDER-TREE-WALK(x.right)
```
- **Initial call:** `InorderWalk(T.root)`
- If the tree is drawn so that every vertical line intersects at most one node, the inorder walk corresponds to the vertical projection and prints all keys in sorted (ascending) order.

#### 3. Postorder Walk
```text
PostorderWalk(x)
if x != NIL
    PostorderWalk(x.left)
    PostorderWalk(x.right)
    Print(x.key)
```

#### Time Complexity of Traversal
For a tree with $n$ nodes ($n = n_{\text{left}} + n_{\text{right}} + 1$):
$$T(n) = T(n_{\text{left}}) + T(n_{\text{right}}) + O(1) \implies T(n) = \Theta(n)$$

#### Examples
- **Traversal Example (tree rooted at `15`):**
  - **Preorder:** `15, 6, 3, 2, 4, 7, 13, 9, 18, 17, 20`
  - **Inorder:** `2, 3, 4, 6, 7, 9, 13, 15, 17, 18, 20`
  - **Postorder:** `2, 4, 3, 9, 13, 7, 6, 17, 20, 18, 15`
- **Expression Tree Example:**
  - Mathematical expression `((2 * x) + 1) * (y - (2 * z))` corresponds to Postfix notation: `2 x * 1 + y 2 z * - *`

### Searching in a BST
```text
TREE-SEARCH(x, k)
1  if x == NIL or k == x.key
2      return x
3  if k < x.key
4      return TREE-SEARCH(x.left, k)
5  else return TREE-SEARCH(x.right, k)
```
- **Initial call:** `TreeSearch(T.root, k)`
- **Worst-case time complexity:** $T(n) = O(h)$, where $h$ is the height of the tree.

### Height Considerations
The height $h$ of a BST can range from $O(\lg n)$ to $O(n)$:
- **Complete / balanced binary tree:** $n = 2^{h+1} - 1 \implies h = O(\lg n)$
- **Path graph (completely unbalanced tree):** $n = h + 1 \implies h = O(n)$

---

## Session 17: Binary Search Tree — Delete

### Transplant Helper
Replaces the subtree rooted at node `u` with the subtree rooted at node `v`.
> **Note:** Before calling `Transplant`, node `v` must be disconnected from its parent.

```text
TRANSPLANT(T, u, v)
1  if u.p == NIL
2      T.root = v
3  elseif u == u.p.left
4      u.p.left = v
5  else u.p.right = v
6  if v != NIL
7      v.p = u.p
```
*(In the explanatory slide, lines 4–5 also illustrate explicitly severing the link between `u.p` and `u`.)*

### Cases for `Delete(T, z)`
1. **`z` is a leaf (no children):** Simply remove `z`.
2. **`z` is an internal node with only one child (left or right):** Replace `z` with its single child via `Transplant`.
3. **`z` has two children:** Replace `z` with its Successor (or Predecessor); below, `y = Successor(z) = TREE-MINIMUM(z.right)`.

### `Tree-Delete` Implementation
```text
TREE-DELETE(T, z)
1   if z.left == NIL
2       TRANSPLANT(T, z, z.right)
3   elseif z.right == NIL
4       TRANSPLANT(T, z, z.left)
5   else y = TREE-MINIMUM(z.right)
6       if y.p != z
7           TRANSPLANT(T, y, y.right)
8           y.right = z.right
9           y.right.p = y
10      TRANSPLANT(T, z, y)
11      y.left = z.left
12      y.left.p = y
```

Equivalent form:
```text
Tree-Delete(T, z)
l = z.left
r = z.right
if l == NIL
    Transplant(T, z, r)
elseif r == NIL
    Transplant(T, z, l)
else
    y = TreeSuccessor(z)
    x = y.right
    if y.p != z
        Transplant(T, y, x)
        y.right = r
        r.p = y
    Transplant(T, z, y)
    y.left = l
    l.p = y
```

---

## Session 18: Balanced Binary Search Trees & Red-Black Trees

### Balanced Binary Search Trees
In a standard BST, **Search**, **Insert**, and **Delete** run in $O(h)$ time in the worst case. Since $\lg n \le h < n$, a tree with $h = O(n)$ makes operations expensive. A balanced BST always guarantees $h = O(\lg n)$.

#### Examples of Balanced BSTs
- **Complete binary tree:** $n = 2^{h+1} - 1 \implies h = O(\lg n)$, though a balanced tree does not necessarily have to be complete.
- **AVL tree:** For every node, the height difference between its left and right subtrees is at most $1$ ($n > \text{fib}(h) \implies h = O(\lg n)$).
- **Red-Black tree:** Guarantees balance using a node-coloring rule.
- **2-3 tree, 2-3-4 tree, B-tree:** Multi-way balanced trees (a Red-Black tree is another representation of a 2-3-4 tree).

### Red-Black Tree (RB-Tree)

#### Class Structure
```cpp
class RBnode extends BSTnode {
    color: (Red, Black)
};

class RBtree extends BST {
    // ...
};
```

#### Five Red-Black Tree Properties
1. Every node is either red or black.
2. The root is black.
3. Every leaf (`NIL`) is black.
4. If a node is red, then both its children are black.
5. For each node, all simple paths from the node to descendant leaves contain the same number of black nodes (called the **black-height**, $\text{bh}$).

#### Height Bound
$$h \le 2 \lg n \implies h = O(\lg n)$$
If all nodes on a path are black, the path length is $\text{bh}$; alternating black and red nodes can at most double the path length to $2 \cdot \text{bh}$.

#### Sentinel `T.nil` Node Convention
Each `RBtree` object allocates a single sentinel node `nil` of type `RBnode` with color `BLACK` (its key and parent pointers are never used). For simplicity, `T.nil` is omitted in diagrams.

```cpp
class RBtree {
    RBnode *root;
    RBnode *nil;

    RBtree() {
        nil = new RBnode;
        nil->left = nil->right = nil->p = nil;
        nil->color = BLACK;
        root = nil;
    }
};
```

### Rotations
A rotation is a local restructuring operation that changes subtree heights while preserving the BST property in $O(1)$ time. (`RIGHT-ROTATE(T, y)` is symmetric.)

```text
LEFT-ROTATE(T, x)
 1  y = x.right
 2  x.right = y.left
 3  if y.left != T.nil
 4      y.left.p = x
 5  y.p = x.p
 6  if x.p == T.nil
 7      T.root = y
 8  elseif x == x.p.left
 9      x.p.left = y
10  else
11      x.p.right = y
12  y.left = x
13  x.p = y
```

### Insertion in a Red-Black Tree
```text
RB-INSERT(T, z)
 1  y = T.nil
 2  x = T.root
 3  while x != T.nil
 4      y = x
 5      if z.key < x.key
 6          x = x.left
 7      else
 8          x = x.right
 9  z.p = y
10  if y == T.nil
11      T.root = z
12  elseif z.key < y.key
13      y.left = z
14  else
15      y.right = z
16  z.left = T.nil
17  z.right = T.nil
18  z.color = RED
19  RB-INSERT-FIXUP(T, z)
```

#### `RB-INSERT-FIXUP(T, z)`
Handles 3 cases (and 3 symmetric cases, for 6 total):
- **Case 1 (`y.color == RED`):** Recolor parent `z.p` and uncle `y` to `BLACK`, recolor grandparent `z.p.p` to `RED`, move `z` up to `z.p.p`, and continue the loop.
- **Case 2 (`y.color == BLACK` and `z` is a right child):** Move `z = z.p` and perform `LEFT-ROTATE(T, z)` to convert to Case 3.
- **Case 3 (`y.color == BLACK` and `z` is a left child):** Set `z.p.color = BLACK`, `z.p.p.color = RED`, and perform `RIGHT-ROTATE(T, z.p.p)`.

```text
RB-INSERT-FIXUP(T, z)
 1  while z.p.color == RED
 2      if z.p == z.p.p.left
 3          y = z.p.p.right
 4          if y.color == RED              // Case 1
 5              z.p.color = BLACK          // Case 1
 6              y.color = BLACK            // Case 1
 7              z.p.p.color = RED          // Case 1
 8              z = z.p.p                  // Case 1
 9          else
10              if z == z.p.right          // Case 2
11                  z = z.p                // Case 2
12                  LEFT-ROTATE(T, z)      // Case 2
13              z.p.color = BLACK          // Case 3
14              z.p.p.color = RED          // Case 3
15              RIGHT-ROTATE(T, z.p.p)     // Case 3
16      else
17          (same as then clause with "right" and "left" exchanged)
18  T.root.color = BLACK
```
In the worst case, `RB-INSERT-FIXUP` performs at most $2$ rotations.

---

## Session 19: Augmenting Data Structures — Order Statistics Tree

### Order Statistics Tree
An augmented Red-Black tree supporting:
- `Select(T, i)`: Find the $i$-th smallest element (order statistic) in the tree.
- `Rank(T, x)`: Determine the rank (position in sorted order) of node `x` in the tree.

Each node stores an extra `size` field giving the number of nodes in the subtree rooted at `x`:
$$x.\text{size} = x.\text{left.size} + x.\text{right.size} + 1$$

#### `OS-SELECT(x, i)`
Finds the node with rank `i` in the subtree rooted at `x`:
```text
OS-SELECT(x, i)
 1  r = x.left.size + 1    // rank of x within the subtree rooted at x
 2  if i == r
 3      return x
 4  elseif i < r
 5      return OS-SELECT(x.left, i)
 6  else
 7      return OS-SELECT(x.right, i - r)
```
- **Worst-case time complexity:** $O(h)$ in a general BST; $O(\lg n)$ in an RB-tree.

#### `OS-RANK(T, x)`
Returns the rank of node `x` in tree `T`:
```text
OS-RANK(T, x)
 1  r = x.left.size + 1               // rank of x within the subtree rooted at x
 2  y = x                             // root of subtree being examined
 3  while y != T.root
 4      if y == y.p.right             // if root of a right subtree...
 5          r = r + y.p.left.size + 1 // ...add in parent and its left subtree
 6      y = y.p                       // move y toward the root
 7  return r
```

#### Maintaining `size` During Rotations
During `Insert` and `Delete` on a BST and RB-tree, `size` must be updated across rotations. In `LEFT-ROTATE(T, x)` (with `y = x.right`):
```text
y.size = x.size
x.size = x.left.size + x.right.size + 1
```
(`RIGHT-ROTATE(T, y)` updates `size` symmetrically.)

---

## Session 20: Augmenting Data Structures — Interval Tree

### Interval Tree
A dynamic data structure for storing and retrieving closed intervals $[a, b]$ (or open intervals $(a, b)$), supporting:
- `Insert(T, [a, b])`
- `Delete(T, [a, b])`
- `Search(T, [a, b])`: Queries whether an overlapping interval exists (returns *Found* or *Not found*).

#### Key Representation
- **`key` field:** `a` (`low`)
- **Satellite data:** `b` (`high`)

*(Alternatively parameterized by center $m = \frac{a + b}{2}$ and width $w = b - a$.)*

#### Checking Interval Overlap
For two closed intervals $i = [a, b]$ and $i' = [c, d]$:
- **Overlap ($i \cap i' \neq \emptyset$):** If and only if
  $$\max(a, c) \le \min(b, d)$$
  (equivalently, $c \le b \land a \le d$).
- **No overlap:** If $b < c$ or $d < a$ (i.e., $a \le b < c \le d$ or $c \le d < a \le b$).

#### Augmentation Field (`max`)
Each node `x` stores an extra field `x.max`, representing the maximum upper endpoint among all intervals in the subtree rooted at `x`.

#### `INTERVAL-SEARCH(T, i)`
```text
INTERVAL-SEARCH(T, i)
 1  x = T.root
 2  while x != T.nil and i does not overlap x.int
 3      if x.left != T.nil and x.left.max >= i.low
 4          x = x.left    // overlap in left subtree or no overlap in right subtree
 5      else
 6          x = x.right   // no overlap in left subtree
 7  return x
```
- **Time complexity:** Runs in $O(h) = O(\lg n)$ time on a balanced RB-tree.
