# Partition Array for Maximum Sum

Problem link: [LeetCode 1043: Partition Array for Maximum Sum](https://leetcode.com/problems/partition-array-for-maximum-sum/)

---

## 1. Problem Statement

Given an integer array `arr` and an integer `k`, partition `arr` into **contiguous subarrays of length at most `k`**. After partitioning, **every element of a subarray is replaced by the maximum value of that subarray**. Return the **largest possible sum** of the array after partitioning.

```
arr = [1, 15, 7, 9, 2, 5, 10], k = 3

Partition: [1, 15, 7] | [9] | [2, 5, 10]
After:     [15, 15, 15] [9]   [10, 10, 10]
Sum = 45 + 9 + 30 = 84

Answer: 84
```

```
arr = [1, 4, 1, 5, 7, 3, 6, 1, 9, 9, 3], k = 4   → 83
arr = [1], k = 1                                  → 1
```

---

## 2. Intuition: Partition From the Front, With a Length Limit

This is the same **front partition** idea as Palindrome Partitioning II. Stand at index `ind` and decide **how long the first block is**.

```
arr = [1, 15, 7, 9, 2, 5, 10]        k = 3
       ↑
       ind = 0: the first block can have length 1, 2 or 3
                [1]  |  [1,15]  |  [1,15,7]
```

For a block `arr[ind..j]`:

```
value of the block = (maximum element in arr[ind..j]) × (length of the block)
```

because every element is raised to the block maximum. After choosing this block, the rest of the array `arr[j+1..]` is a smaller problem of the same kind:

```
f(ind) = maximum sum obtainable from the suffix arr[ind .. n-1]

f(ind) = max over j in [ind .. min(n, ind + k) - 1] of
             ( max(arr[ind..j]) × (j - ind + 1) )  +  f(j + 1)

f(n) = 0                       // empty suffix
```

The answer is `f(0)`.

### Why the loop runs `j < min(n, ind + k)`

- `ind + k` caps the block length at `k`.
- `n` stops the block from running past the end of the array.

### The running maximum

As `j` moves right, the block grows by one element, so its maximum can be updated in `O(1)`:

```cpp
maxEl = max(maxEl, arr[j]);        // new maximum of arr[ind..j]
```

There is no need to rescan the block each time.

### Why not just take the longest block every time?

A longer block raises small elements up to its maximum, but it can also **swallow a big element that deserved a block of its own**, or lock a small element into a block with the wrong maximum.

```
arr = [9, 1, 1, 10], k = 3

Longest-first:  [9, 1, 1] | [10]   →  27 + 10 = 37
Better:         [9] | [1, 1, 10]   →   9 + 30 = 39   ✅
```

Local greediness fails, so we try **every** block length and let the subproblem decide.

---

## 3. Approach 1: Recursion

```cpp
class Solution {
private:
    int solve(int ind, int k, int n, vector<int>& arr) {
        if (ind == n)
            return 0;

        int maxCost = INT_MIN, maxEl = INT_MIN;

        for (int j = ind; j < min(n, ind + k); j++) {
            int len = j - ind + 1;
            maxEl = max(maxEl, arr[j]);                          // max of arr[ind..j]

            int cost = (maxEl * len) + solve(j + 1, k, n, arr);  // this block + the rest
            maxCost = max(maxCost, cost);
        }

        return maxCost;
    }

public:
    int maxSumAfterPartitioning(vector<int>& arr, int k) {
        return solve(0, k, arr.size(), arr);
    }
};
```

### Recursion tree for `arr = [9, 1, 1, 10]`, `k = 3`

```
solve(0):  j=0 → 9*1 + solve(1)
           j=1 → 9*2 + solve(2)
           j=2 → 9*3 + solve(3)

solve(1):  j=1 → 1*1  + solve(2)
           j=2 → 1*2  + solve(3)
           j=3 → 10*3 + solve(4)          (block [1,1,10], max 10)

solve(2):  j=2 → 1*1  + solve(3)
           j=3 → 10*2 + solve(4)

solve(3):  j=3 → 10*1 + solve(4) = 10
solve(4) = 0
```

`solve(2)` and `solve(3)` are each reached from several parents, which is the overlap that memoization removes.

```
solve(3) = 10
solve(2) = max(1 + 10, 20)            = 20
solve(1) = max(1 + 20, 2 + 10, 30)    = 30
solve(0) = max(9 + 30, 18 + 20, 27 + 10) = max(39, 38, 37) = 39 ✅
```

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | exponential (up to `2ⁿ⁻¹`) | Number of ways to cut the array into blocks of length ≤ `k` |
| **Space** | `O(n)` | Recursion depth |

---

## 4. Approach 2: Memoization

The state is just `ind` (everything before it is already settled), so a 1D array is enough.

```cpp
class Solution {
private:
    int solve(int ind, int k, int n, vector<int>& arr, vector<int>& dp) {
        if (ind == n)
            return 0;

        if (dp[ind] != -1)
            return dp[ind];

        int maxCost = INT_MIN, maxEl = INT_MIN;

        for (int j = ind; j < min(n, ind + k); j++) {
            int len = j - ind + 1;
            maxEl = max(maxEl, arr[j]);

            int cost = (maxEl * len) + solve(j + 1, k, n, arr, dp);
            maxCost = max(maxCost, cost);
        }

        return dp[ind] = maxCost;
    }

public:
    int maxSumAfterPartitioning(vector<int>& arr, int k) {
        int n = arr.size();
        vector<int> dp(n, -1);
        return solve(0, k, n, arr, dp);
    }
};
```

### Why `dp` has size `n`

The base case `ind == n` returns `0` **before** the table is touched, so `dp` is only accessed at indices `0 .. n-1`.

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n · k)` | `n` states, each tries at most `k` block lengths |
| **Space** | `O(n) + O(n)` | dp array + recursion stack |

---

## 5. Approach 3: Tabulation

`f(ind)` depends on `f(j + 1)` with `j + 1 > ind`, so fill from the **end** of the array toward the front.

```cpp
class Solution {
public:
    int maxSumAfterPartitioning(vector<int>& arr, int k) {
        int n = arr.size();
        vector<int> dp(n + 1, 0);                 // dp[n] = 0 is the base case

        for (int ind = n - 1; ind >= 0; ind--) {
            int maxCost = INT_MIN, maxEl = INT_MIN;

            for (int j = ind; j < min(n, ind + k); j++) {
                int len = j - ind + 1;
                maxEl = max(maxEl, arr[j]);

                int cost = (maxEl * len) + dp[j + 1];
                maxCost = max(maxCost, cost);
            }

            dp[ind] = maxCost;
        }

        return dp[0];
    }
};
```

### Why `dp` has size `n + 1`

`dp[j + 1]` is read directly, and `j + 1` reaches `n` when the block ends at the last element. So the table needs index `n`, and `dp[n] = 0` **is** the base case, stored by the zero initialization. (Memoization avoided this by returning `0` before reading the table.)

### Dry run: `arr = [1, 15, 7, 9, 2, 5, 10]`, `k = 3`

```
dp[7] = 0                                                      (base)

ind=6 (10):  j=6: 10*1 + dp[7] = 10                             dp[6] = 10

ind=5 (5):   j=5: 5*1  + dp[6] = 15
             j=6: max=10, len 2 → 20 + dp[7] = 20               dp[5] = 20

ind=4 (2):   j=4: 2*1  + dp[5] = 22
             j=5: max=5,  len 2 → 10 + dp[6] = 20
             j=6: max=10, len 3 → 30 + dp[7] = 30               dp[4] = 30

ind=3 (9):   j=3: 9*1  + dp[4] = 39
             j=4: max=9,  len 2 → 18 + dp[5] = 38
             j=5: max=9,  len 3 → 27 + dp[6] = 37               dp[3] = 39

ind=2 (7):   j=2: 7*1  + dp[3] = 46
             j=3: max=9,  len 2 → 18 + dp[4] = 48
             j=4: max=9,  len 3 → 27 + dp[5] = 47               dp[2] = 48

ind=1 (15):  j=1: 15*1 + dp[2] = 63
             j=2: max=15, len 2 → 30 + dp[3] = 69
             j=3: max=15, len 3 → 45 + dp[4] = 75               dp[1] = 75

ind=0 (1):   j=0: 1*1  + dp[1] = 76
             j=1: max=15, len 2 → 30 + dp[2] = 78
             j=2: max=15, len 3 → 45 + dp[3] = 84               dp[0] = 84
```

```
index   0    1    2    3    4    5    6    7
arr     1   15    7    9    2    5   10    -
dp     84   75   48   39   30   20   10    0

Answer = dp[0] = 84 ✅
```

The winning choices at each step: at `ind=0` take length 3 (`[1,15,7]`), jump to `ind=3`; there take length 1 (`[9]`, value 39 = 9 + dp[4]); jump to `ind=4`; take length 3 (`[2,5,10]` = 30). That is exactly `[1,15,7] | [9] | [2,5,10]`.

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n · k)` | `n` positions × up to `k` block lengths |
| **Space** | `O(n)` | One dp array of size `n + 1` |

---

## 6. Optional: Space Optimization to `O(k)`

`dp[ind]` only reads `dp[ind + 1 .. ind + k]`, so a circular buffer of size `k + 1` is enough:

```cpp
class Solution {
public:
    int maxSumAfterPartitioning(vector<int>& arr, int k) {
        int n = arr.size();
        vector<int> dp(k + 1, 0);                       // dp[i % (k+1)] holds f(i)

        for (int ind = n - 1; ind >= 0; ind--) {
            int maxCost = INT_MIN, maxEl = INT_MIN;

            for (int j = ind; j < min(n, ind + k); j++) {
                int len = j - ind + 1;
                maxEl = max(maxEl, arr[j]);
                maxCost = max(maxCost, maxEl * len + dp[(j + 1) % (k + 1)]);
            }

            dp[ind % (k + 1)] = maxCost;                // overwrites f(ind + k + 1): no longer needed
        }

        return dp[0];
    }
};
```

The slot written for `ind` previously held `f(ind + k + 1)`, which no later iteration reads (the farthest index read from `ind` is `ind + k`). Trace on `[9, 1, 1, 10]`, `k = 3` gives `dp = [39, 30, 20, 10]` at the end, so the answer is `39` ✅.

| | Complexity |
|---|---|
| **Time** | `O(n · k)` |
| **Space** | `O(k)` |

---

## 7. Story Points

---

**Story Point 1: "The state is only the start index"**

Everything to the left of `ind` has already been partitioned and cannot affect the future. That is why the table is 1D.

---

**Story Point 2: "A block is worth `max × length`"**

Replacing every element by the block maximum turns the block's contribution into a single product. Extending the block by one element updates the maximum incrementally (`maxEl = max(maxEl, arr[j])`).

---

**Story Point 3: "The constraint `length ≤ k` is just the loop bound"**

Compared with Palindrome Partitioning II (where a block had to be a palindrome), here a block is valid as long as its length is at most `k`, which is `j < min(n, ind + k)`.

---

**Story Point 4: "Larger blocks are not always better"**

A long block lifts small elements but can bury a large element inside a block with an unhelpful maximum. Only trying all lengths guarantees the optimum (see `[9, 1, 1, 10]`).

---

**Story Point 5: "Table sizes"**

Memoization uses size `n` (the base case returns before touching the table). Tabulation uses size `n + 1` (it reads `dp[n]` directly).

---

**Story Point 6: "`int` is enough"**

The problem guarantees the answer fits in a 32-bit integer. Every candidate cost is the value of some valid partition of the suffix, and all values are non-negative, so no candidate exceeds the final answer.

---

## 8. Complexity Summary

| Approach | Time | Space |
|---|---|---|
| Recursion | exponential | `O(n)` |
| Memoization | `O(n · k)` | `O(n)` + stack |
| Tabulation | `O(n · k)` | `O(n)` |
| Circular buffer | `O(n · k)` | `O(k)` |

---

## 9. Front Partition DP: Comparison

| Problem | What makes a block valid | Value of a block | Combine |
|---|---|---|---|
| Palindrome Partitioning II | the block is a palindrome | `1` (one part) | `min` |
| **Partition Array for Max Sum** | **length ≤ `k`** | **`max(block) × length`** | **`max`** |
| Word Break | the block is in the dictionary | `true/false` | `OR` |

All three share the same skeleton: **at index `i`, try every end `j` of the first block, check validity, add the block's value to `f(j + 1)`, and combine across the choices.** Only the validity rule, the block value and the combining operator change.
