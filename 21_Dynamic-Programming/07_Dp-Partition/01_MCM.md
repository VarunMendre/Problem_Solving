# Matrix Chain Multiplication (MCM)

## Problem Statement

Given a sequence of matrices, find the most efficient way to multiply these matrices together. The efficient way is the one that involves the least number of multiplications.

The dimensions of the matrices are given in an array `arr[]` of size $N$ (such that $N \ge 2$), where the $i^{\text{th}}$ matrix $A_i$ has dimensions:

$$
\text{Dimension of } A_i = \text{arr}[i - 1] \times \text{arr}[i] \quad (\text{for } 1 \le i \le N - 1)
$$

Return the **minimum number of multiplications** needed to multiply the chain of $N - 1$ matrices.

### Example

**Input:** `N = 4`, `arr = [10, 20, 30, 40]`

* Matrix $A_1$: $10 \times 20$
* Matrix $A_2$: $20 \times 30$
* Matrix $A_3$: $30 \times 40$

**Possible Ways to Multiply:**

1. $((A_1 \times A_2) \times A_3)$:
   * Multiply $A_1 (10 \times 20)$ and $A_2 (20 \times 30)$: $10 \times 20 \times 30 = 6,000$ operations. Resulting matrix is $10 \times 30$.
   * Multiply result $(10 \times 30)$ and $A_3 (30 \times 40)$: $10 \times 30 \times 40 = 12,000$ operations.
   * **Total** = $6,000 + 12,000 = 18,000$ operations.

2. $(A_1 \times (A_2 \times A_3))$:
   * Multiply $A_2 (20 \times 30)$ and $A_3 (30 \times 40)$: $20 \times 30 \times 40 = 24,000$ operations. Resulting matrix is $20 \times 40$.
   * Multiply $A_1 (10 \times 20)$ and result $(20 \times 40)$: $10 \times 20 \times 40 = 8,000$ operations.
   * **Total** = $24,000 + 8,000 = 32,000$ operations.

**Output:** `18000`

---

## Deep Dive: Understanding Partition DP & Recurrence Rules

### 1. What is the Partition DP Pattern?
Whenever we need to solve a problem where the answer depends on **the order in which we group or split elements** (like placing parentheses in different ways), we use **Partition Dynamic Programming**. 
Instead of making a binary decision (take/not-take) at a single index, we consider an entire subarray/block $[i \dots j]$ and try splitting it at every possible intermediate point $k$ into two independent subproblems: $[i \dots k]$ and $[k+1 \dots j]$.

### 2. Number of Operations on Two Matrices
Suppose we have two matrices:
* Matrix $X$ of dimension $p \times q$
* Matrix $Y$ of dimension $q \times r$

To multiply $X$ and $Y$:
* They are compatible because the columns of $X$ ($q$) equal the rows of $Y$ ($q$).
* The resulting matrix will have dimensions $p \times r$.
* **Total scalar multiplications required:** $p \times q \times r$.

### 3. How to Formulate the Recurrence for $N$ Dimensions
When given an array `arr` of size $N$, there are $N - 1$ matrices. To find the minimum cost to multiply them, we follow three standard Partition DP rules:

1. **Start with the entire block `f(i, j)`:**
   Define `f(i, j)` as the minimum number of operations needed to multiply matrices from $A_i$ to $A_j$.
2. **Try out all possible partitions:**
   Run a loop for a partition index $k$ from $i$ to $j - 1$. Splitting at $k$ divides the chain into two sub-chains:
   * Left block: $(A_i \dots A_k)$ $\rightarrow$ solved by `f(i, k)`
   * Right block: $(A_{k+1} \dots A_j)$ $\rightarrow$ solved by `f(k + 1, j)`
3. **Return the best of all partitions:**
   Once the left block is multiplied, its resulting matrix has dimensions $\text{arr}[i-1] \times \text{arr}[k]$.
   Once the right block is multiplied, its resulting matrix has dimensions $\text{arr}[k] \times \text{arr}[j]$.
   Multiplying these two resulting matrices together costs:
   $$\text{Cost} = \text{arr}[i - 1] \times \text{arr}[k] \times \text{arr}[j]$$
   Total operations for partition $k$:
   $$\text{steps} = (\text{arr}[i - 1] \times \text{arr}[k] \times \text{arr}[j]) + f(i, k) + f(k + 1, j)$$
   We take the minimum across all $k$.

### 4. Key Boundary Questions Explained
* **Why do we start from `f(1, N - 1)`?**
  Because `arr` is 0-indexed of size $N$, representing $N - 1$ matrices:
  * Matrix $A_1$ uses `arr[0]` and `arr[1]`.
  * Matrix $A_{N-1}$ uses `arr[N-2]` and `arr[N-1]`.
  If we started at $i = 0$, accessing `arr[i - 1]` (`arr[-1]`) would cause an out-of-bounds error! Thus, valid matrices are indexed from $1$ to $N - 1$.
* **Why does the loop run till `k <= j - 1` (or `k < j`)?**
  Because we are splitting $[i \dots j]$ into $[i \dots k]$ and $[k + 1 \dots j]$. If $k$ were allowed to equal $j$, the right partition would become $[j + 1 \dots j]$, which is invalid/empty. Stopping at $k = j - 1$ ensures the right partition has at least one matrix ($A_j$).
* **Base Case (`if (i == j) return 0`):**
  When $i == j$, there is only a single matrix $A_i$. You cannot multiply a single matrix by anything, so the cost of operations is $0$.

---

A detailed breakdown of three approaches to solve **Matrix Chain Multiplication**:

1. Pure Recursion
2. Top-Down Dynamic Programming (Memoization)
3. Bottom-Up Dynamic Programming (Tabulation)

---

## 1. Recursion

### 1. Approach / Intuition
We represent the entire chain of matrices by boundaries `(i, j)`. We try placing a partition bracket after every matrix $k$ from $i$ to $j-1$, recursively compute the minimum multiplications for the left half and right half, add the cost of multiplying the two resulting matrices, and pick the minimum total cost.

### 2. Why We Think About This
Matrix multiplication is associative—$(AB)C = A(BC)$—meaning the final product is the same regardless of parenthesization, though the operation count varies drastically. Recursion naturally explores every possible valid parenthesization tree.

### 3. Dry-Run
**Input:** `arr = [10, 20, 30, 40]`, $N = 4$. Call `f(1, 3)`:
* `i = 1, j = 3` ($i \neq j$):
  * **Partition $k = 1$:** Split into `(1, 1)` and `(2, 3)`
    * `f(1, 1)` $\rightarrow$ returns `0` (Base case)
    * `f(2, 3)` $\rightarrow$ only partition is $k = 2$:
      * Cost = $\text{arr}[1] \times \text{arr}[2] \times \text{arr}[3] + f(2,2) + f(3,3) = 20 \times 30 \times 40 + 0 + 0 = 24,000$.
    * Combine cost for $k = 1$: $\text{arr}[0] \times \text{arr}[1] \times \text{arr}[3] = 10 \times 20 \times 40 = 8,000$.
    * Total for $k = 1$: $8,000 + 0 + 24,000 = 32,000$.
  * **Partition $k = 2$:** Split into `(1, 2)` and `(3, 3)`
    * `f(1, 2)` $\rightarrow$ only partition is $k = 1$:
      * Cost = $\text{arr}[0] \times \text{arr}[1] \times \text{arr}[2] + f(1,1) + f(2,2) = 10 \times 20 \times 30 + 0 + 0 = 6,000$.
    * `f(3, 3)` $\rightarrow$ returns `0` (Base case)
    * Combine cost for $k = 2$: $\text{arr}[0] \times \text{arr}[2] \times \text{arr}[3] = 10 \times 30 \times 40 = 12,000$.
    * Total for $k = 2$: $12,000 + 6,000 + 0 = 18,000$.
* **Minimum:** $\min(32000, 18000) = 18000$.

### 4. Story Points
* **Start Full:** Begin with `f(1, N - 1)`.
* **Single Matrix Base:** If `i == j`, cost is `0`.
* **Try All Splits:** Loop $k$ from $i$ to $j - 1$, splitting into `f(i, k)` and `f(k + 1, j)`.
* **Merge Cost:** Add `arr[i - 1] * arr[k] * arr[j]` to combine the two halves.

### 5. Code
```cpp
#include <bits/stdc++.h> 

int f(int i, int j, vector<int>& arr) {
    // Base Case: Single matrix requires 0 multiplications
    if(i == j) return 0;
    
    int mini = INT_MAX;
    
    // Try every possible partition point k between i and j - 1
    for(int k = i; k < j; k++) {
        // Cost to multiply the two resulting sub-matrices + cost of left & right subproblems
        int steps = (arr[i-1] * arr[k] * arr[j]) 
                    + f(i, k, arr) 
                    + f(k+1, j, arr);

        mini = min(mini, steps);
    }

    return mini;
}

int matrixMultiplication(vector<int> &arr, int N)
{
    // Start with the entire chain of matrices from index 1 to N - 1
    return f(1, N - 1, arr);
}
```

### 6. Time & Space Complexity
* **Time Complexity:** Exponential $\mathcal{O}(2^N)$ (specifically bounded by Catalan numbers $\mathcal{O}(\frac{4^N}{N^{3/2}})$) — We explore every possible parenthesization way.
* **Space Complexity:** $\mathcal{O}(N)$ — Auxiliary recursion stack depth reaches at most $N$.

---

## 2. Memoization (Top-Down DP)

### 1. Approach / Intuition
In the recursive approach, subproblems like `f(2, 3)` or `f(1, 2)` are solved repeatedly across different partition branches. By storing the result of every `(i, j)` pair in a 2D `dp` table of size $N \times N$, we compute each state at most once.

### 2. Why We Think About This
The problem exhibits **overlapping subproblems** (for example, `(1, 4)` splitting at $k=1$ and `(1, 5)` splitting at $k=1$ both require `(2, 4)`). Memoization caches these intermediate sub-chain answers in $\mathcal{O}(1)$ lookup time.

### 3. Dry-Run
1. Create a 2D vector `dp[N][N]` initialized to `-1`.
2. When `f(2, 3)` is computed for the first time, its result `24000` is saved in `dp[2][3]`.
3. Later, when another branch calls `f(2, 3)`, `dp[2][3] != -1` triggers immediately and returns `24000` without entering the `for` loop.

### 4. Story Points
* **2D State Table:** Allocate `dp[N][N]` initialized with `-1`.
* **Check Cache:** Before running the partition loop, verify if `dp[i][j] != -1`.
* **Save Before Return:** Store `dp[i][j] = mini`.

### 5. Code
```cpp
#include <bits/stdc++.h> 

int f(int i, int j, vector<int>& arr, vector<vector<int>>& dp) {
    // Base Case: Single matrix requires 0 operations
    if(i == j) return 0;

    // Return cached result if this sub-chain (i..j) was already solved
    if(dp[i][j] != -1)
        return dp[i][j];
        
    int mini = INT_MAX;
    
    // Try all partitions k from i to j - 1
    for(int k = i; k < j; k++) {
        int steps = (arr[i-1] * arr[k] * arr[j]) 
                    + f(i, k, arr, dp) 
                    + f(k+1, j, arr, dp);

        mini = min(mini, steps);
    }

    // Memoize and return the minimum cost
    return dp[i][j] = mini;
}

int matrixMultiplication(vector<int> &arr, int N)
{
    vector<vector<int>> dp(N, vector<int>(N, -1));
    return f(1, N - 1, arr, dp);
}
```

### 6. Time & Space Complexity
* **Time Complexity:** $\mathcal{O}(N^3)$ — There are $\mathcal{O}(N^2)$ states `(i, j)`, and each state runs a loop of size $\mathcal{O}(N)$ for $k$.
* **Space Complexity:** $\mathcal{O}(N^2) + \mathcal{O}(N) = \mathcal{O}(N^2)$ — $\mathcal{O}(N^2)$ for the 2D `dp` table plus $\mathcal{O}(N)$ recursion stack space.

---

## 3. Tabulation (Bottom-Up DP)

### 1. Approach / Intuition
To convert Memoization into Tabulation, we reverse the flow of the changing parameters `i` and `j`:
* In Memoization, `i` went from $1 \to N-1$ and `j` went from $N-1 \to 1$.
* In Tabulation, `i` runs backwards from $N - 1$ down to $1$, and `j` runs forwards from $i + 1$ to $N - 1$.
* Notice `j` starts at `i + 1` because when `j < i` the state is invalid, and when `j == i`, `dp[i][i]` is already initialized to `0` (base case).

### 2. Why We Think About This
Tabulation eliminates recursion call stack overhead and guarantees that when computing `dp[i][j]`, both `dp[i][k]` (same row, smaller column $k < j$) and `dp[k+1][j]` (larger row $k+1 > i$, same column) are already computed!

### 3. Dry-Run
**Input:** `arr = [10, 20, 30, 40]`, $N = 4$.
Initialize `dp[4][4]` with `0` (diagonal `dp[1][1] = dp[2][2] = dp[3][3] = 0`).

1. **`i = 3`:** Loop `j` from `4` to `3` $\rightarrow$ doesn't run.
2. **`i = 2`:** Loop `j = 3`:
   * `k = 2`: `steps = (arr[1]*arr[2]*arr[3]) + dp[2][2] + dp[3][3] = (20*30*40) + 0 + 0 = 24000`.
   * `dp[2][3] = 24000`.
3. **`i = 1`:**
   * **`j = 2`:**
     * `k = 1`: `steps = (arr[0]*arr[1]*arr[2]) + dp[1][1] + dp[2][2] = (10*20*30) + 0 + 0 = 6000`.
     * `dp[1][2] = 6000`.
   * **`j = 3`:**
     * `k = 1`: `steps = (10*20*40) + dp[1][1] + dp[2][3] = 8000 + 0 + 24000 = 32000`.
     * `k = 2`: `steps = (10*30*40) + dp[1][2] + dp[3][3] = 12000 + 6000 + 0 = 18000`.
     * `dp[1][3] = min(32000, 18000) = 18000`.
4. **Final Result:** Return `dp[1][N - 1] = dp[1][3] = 18000`.

### 4. Story Points
* **Diagonal Base Case:** Pre-fill `dp[N][N]` with `0` so all `dp[i][i] = 0`.
* **Reverse `i`, Forward `j`:** Iterate `i` from $N - 1$ down to $1$, and `j` from $i + 1$ to $N - 1$.
* **Partition Loop:** Compute `mini` across $k \in [i, j - 1]$ using pre-filled table entries.
* **Top-Right Answer:** Return `dp[1][N - 1]`.

### 5. Code
```cpp
#include <bits/stdc++.h> 

int matrixMultiplication(vector<int> &arr, int N)
{   
    // Initialize DP table with 0 (implicitly sets base case dp[i][i] = 0)
    vector<vector<int>> dp(N, vector<int>(N, 0));

    // Iterate i backwards from N-1 down to 1
    for(int i = N - 1; i >= 1; i--) {
        // Iterate j forwards from i+1 to N-1 (since i == j is base case 0)
        for(int j = i + 1; j < N; j++) {
            int mini = INT_MAX;

            // Try all possible partitions k between i and j - 1
            for(int k = i; k <= j - 1; k++) {
                int steps = (arr[i-1] * arr[k] * arr[j]) 
                            + dp[i][k] 
                            + dp[k+1][j];
                mini = min(mini, steps); 
            }

            dp[i][j] = mini;
        }
    }

    // Minimum cost for multiplying the entire chain from matrix 1 to N-1
    return dp[1][N - 1];
}
```

### 6. Time & Space Complexity
* **Time Complexity:** $\mathcal{O}(N^3)$ — Three nested loops (`i`, `j`, and `k`), each bounded by $N$.
* **Space Complexity:** $\mathcal{O}(N^2)$ — To store the 2D `dp` table of size $N \times N$ (no recursion stack overhead).