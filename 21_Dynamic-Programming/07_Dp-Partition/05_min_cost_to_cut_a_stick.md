# Minimum Cost to Cut a Stick

Problem link: [LeetCode 1547: Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)

---

## 1. Problem Statement

You have a wooden stick of length `n`, marked at positions `0` to `n`. You are given an array `cuts`, where `cuts[i]` is a position where you must cut the stick.

You may perform the cuts **in any order**. The **cost of one cut is the length of the stick piece being cut** at that moment. Return the **minimum total cost** of making all the cuts.

```
n = 7, cuts = [1, 3, 4, 5]

Order [1, 3, 4, 5]:
   cut at 1 on [0,7] → cost 7
   cut at 3 on [1,7] → cost 6
   cut at 4 on [3,7] → cost 4
   cut at 5 on [4,7] → cost 3
   Total = 20

Order [3, 5, 1, 4]:
   cut at 3 on [0,7] → cost 7
   cut at 5 on [3,7] → cost 4
   cut at 1 on [0,3] → cost 3
   cut at 4 on [3,5] → cost 2
   Total = 16   ✅ (the minimum)

Answer: 16
```

The **order matters**, so we have to search over orders cleverly.

---

## 2. Preparing the Array: Sort and Pad

```cpp
sort(cuts.begin(), cuts.end());
cuts.insert(cuts.begin(), 0);        // left end of the stick
cuts.push_back(n);                   // right end of the stick
int m = cuts.size();
```

```
n = 7, cuts = [1, 3, 4, 5]
padded & sorted:   [0, 1, 3, 4, 5, 7]
index:              0  1  2  3  4  5          (m = 6)
```

- Index `0` and index `m-1` are the **ends of the stick** (never "cut", just boundaries).
- The **real cuts** live at indices `1 .. m-2`.

**Why sort?** The problem lets us cut in any order, so the input order of `cuts` carries no meaning. Sorting makes "all cuts that lie inside a piece" a **contiguous range** of the array, so a piece can be described by a simple range `(i, j)`.

---

## 3. Thinking: Pick the FIRST Cut on a Piece

### The state

A piece of the stick is always the part between two **existing ends**. In the sorted array, a piece whose real cuts are `i .. j` has its two ends at `arr[i-1]` and `arr[j+1]`:

```
 arr[i-1]   arr[i] ... arr[j]   arr[j+1]
    |         cuts inside          |
    └────────── piece ─────────────┘
```

```
f(i, j) = minimum cost to make ALL the cuts i..j
          on the piece that runs from arr[i-1] to arr[j+1]
```

### The choice

Choose which cut `ind` (`i ≤ ind ≤ j`) is made **first on this piece**:

1. **Its cost is known right now:** the piece has not been cut yet, so its length is `arr[j+1] - arr[i-1]`.
2. **It splits the piece into two independent pieces:**

```
 arr[i-1] ... arr[ind-1]  |  arr[ind]  |  arr[ind+1] ... arr[j+1]
 └─ left piece ──────────┘             └─ right piece ──────────┘
   cuts i .. ind-1                        cuts ind+1 .. j
   ends: arr[i-1], arr[ind]               ends: arr[ind], arr[j+1]
```

Once the stick is cut at `arr[ind]`, the two halves never touch again. The cost of cutting inside the left half depends only on the left half, and likewise for the right half. So they are independent subproblems of exactly the same form.

### The recurrence

```
f(i, j) = min over ind in [i .. j] of
              ( arr[j+1] - arr[i-1] )      // length of the piece being cut now
            + f(i, ind-1)                  // left piece
            + f(ind+1, j)                  // right piece

f(i, j) = 0   if i > j                     // no cuts left in this piece
```

The answer is `f(1, m-2)`: all cuts on the whole stick.

### Contrast with Burst Balloons

Both problems use the same code shape, but the **meaning of `ind` is different**, because the operations behave differently:

| | Burst Balloons | Cut a Stick |
|---|---|---|
| **What an operation does to neighbors** | Bursting a balloon **merges** its two sides (they become adjacent), so the sides become **coupled** | Cutting a stick **separates** it into two pieces that never interact |
| **Which `ind` do we choose?** | the **LAST** balloon burst in the range | the **FIRST** cut made on the piece |
| **Why that choice** | a last balloon keeps the two sides apart as a wall while they are processed | a first cut splits the piece into two independent pieces immediately |
| **Cost of the chosen operation** | `nums[i-1] * nums[ind] * nums[j+1]` | `arr[j+1] - arr[i-1]` |
| **Combine** | `max` | `min` |
| **Padding** | `1` and `1` | `0` and `n` (after sorting) |

Choosing the **last cut** here would **not** work: a cut made earlier on the piece would cost the length of a piece that still extends past `ind`, so the two sides would not be independent. The lesson: **pick the operation whose choice cleanly decouples the two sides.**

---

## 4. Approach 1: Recursion

```cpp
class Solution {
private:
    int solve(int i, int j, vector<int>& arr) {
        if (i > j)
            return 0;

        int minCost = INT_MAX;
        for (int ind = i; ind <= j; ind++) {
            int cost = (arr[j + 1] - arr[i - 1])        // length of the current piece
                     + solve(i, ind - 1, arr)           // left piece
                     + solve(ind + 1, j, arr);          // right piece

            minCost = min(minCost, cost);
        }

        return minCost;
    }

public:
    int minCost(int n, vector<int>& cuts) {
        sort(cuts.begin(), cuts.end());

        cuts.insert(cuts.begin(), 0);
        cuts.push_back(n);

        int m = cuts.size();
        return solve(1, m - 2, cuts);
    }
};
```

### Walkthrough for `n = 7`, `cuts = [1, 3, 4, 5]` (padded `[0, 1, 3, 4, 5, 7]`)

The best decision chain found by `solve(1, 4)`:

```
piece [0, 7]  (cuts idx 1..4, length 7):  first cut = position 3 (idx 2)   cost 7
   left piece  [0, 3]  (cut idx 1):       first cut = position 1           cost 3
   right piece [3, 7]  (cuts idx 3..4, length 4):
                                          first cut = position 5 (idx 4)   cost 4
      left piece [3, 5] (cut idx 3):      first cut = position 4           cost 2
      right piece [5, 7]: no cuts                                           0

Total = 7 + 3 + 4 + 2 = 16 ✅
```

This corresponds to the cut order `3, 1, 5, 4` (or `3, 5, 1, 4`, as the pieces are independent).

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(3ᶜ)` where `c` = number of cuts | `T(c) = 2·(T(0) + ... + T(c-1)) + c`, the same recurrence as Burst Balloons |
| **Space** | `O(c)` | Recursion depth ≤ `c + 1` |

---

## 5. Approach 2: Memoization

The state `(i, j)` repeats across branches, so cache it.

### ⚠️ A bug in the submitted memoization: `dp` is passed by value

The submitted memoized function has this signature:

```cpp
int solve(int i, int j, vector<int>& arr, vector<vector<int>> dp)     // ← no &
```

`dp` is a **copy** of the table in every call. Consequences:

1. Each recursive call **copies the entire `m × m` table** (slow).
2. Every `dp[i][j] = minCost` writes into the **local copy** and is thrown away when the function returns.
3. So **nothing is ever cached**: the `dp[i][j] != -1` check can never succeed, and the solution is effectively the plain exponential recursion (plus the copying cost).

It still produces the right answer on small inputs, which hides the problem, but it can exceed the time limit on larger ones.

**Fix: pass by reference.**

```cpp
int solve(int i, int j, vector<int>& arr, vector<vector<int>>& dp)    // ← note the &
```

### Correct code

```cpp
class Solution {
private:
    int solve(int i, int j, vector<int>& arr, vector<vector<int>>& dp) {
        if (i > j)
            return 0;

        if (dp[i][j] != -1)
            return dp[i][j];

        int minCost = INT_MAX;
        for (int ind = i; ind <= j; ind++) {
            int cost = (arr[j + 1] - arr[i - 1])
                     + solve(i, ind - 1, arr, dp)
                     + solve(ind + 1, j, arr, dp);

            minCost = min(minCost, cost);
        }

        return dp[i][j] = minCost;
    }

public:
    int minCost(int n, vector<int>& cuts) {
        sort(cuts.begin(), cuts.end());

        cuts.insert(cuts.begin(), 0);
        cuts.push_back(n);

        int m = cuts.size();

        vector<vector<int>> dp(m, vector<int>(m, -1));
        return solve(1, m - 2, cuts, dp);
    }
};
```

### About the table size

Memoization only reads `dp[i][j]` when `i ≤ j`, with `1 ≤ i ≤ j ≤ m-2`, so a table of size `m - 1` would be enough. Using `m × m` is one larger than necessary, which is harmless (and matches the tabulation size).

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(c³)` | `O(c²)` states × `O(c)` loop over `ind` |
| **Space** | `O(c²) + O(c)` | dp table + recursion stack |

---

## 6. Approach 3: Tabulation

```cpp
class Solution {
public:
    int minCost(int n, vector<int>& cuts) {
        sort(cuts.begin(), cuts.end());

        cuts.insert(cuts.begin(), 0);
        cuts.push_back(n);

        int m = cuts.size();

        vector<vector<int>> dp(m, vector<int>(m, 0));

        for (int i = m - 2; i >= 1; i--) {
            for (int j = i; j <= m - 2; j++) {
                int minCost = INT_MAX;
                for (int ind = i; ind <= j; ind++) {
                    int cost = (cuts[j + 1] - cuts[i - 1])
                             + dp[i][ind - 1]
                             + dp[ind + 1][j];

                    minCost = min(minCost, cost);
                }

                dp[i][j] = minCost;
            }
        }

        return dp[1][m - 2];
    }
};
```

### Why the table is `m × m`

In the recursion, empty ranges returned `0` through an `if`. In tabulation they are real cells that are **read directly**:

```
dp[i][ind - 1]   with ind = i   → dp[i][i-1]      (empty left piece)   smallest column index: 0
dp[ind + 1][j]   with ind = j   → dp[j+1][j]      (empty right piece)  largest row index: m-1
```

Indices `0 .. m-1` need size **`m`** (here `m = c + 2`, the same as `n + 2` in Burst Balloons, where `n` was the number of real balloons). These empty cells must hold `0`, and the zero initialization stores that base case.

### Loop control

```
dp[i][j] depends on:
   dp[i][ind - 1]   → same row, smaller column   (left piece, fewer cuts)
   dp[ind + 1][j]   → LARGER row, same column    (right piece, fewer cuts)
```

- Cells **below** (larger `i`) must be ready → `i` goes from `m-2` **down** to `1`.
- Cells to the **left** in the same row (smaller `j`) must be ready → `j` goes **up** from `i` to `m-2`.

### Why no `if (i > j) continue` is needed here

Burst Balloons looped `j` from `1`, so it visited cells with `i > j` and needed a `continue` to keep them at `0`. Here the inner loop starts at **`j = i`**, so the lower triangle is never touched and stays `0` automatically. The effect is the same, with no extra check.

### Table for `n = 7`, `cuts = [1, 3, 4, 5]` (padded `[0, 1, 3, 4, 5, 7]`)

Piece length for `(i, j)` is `arr[j+1] - arr[i-1]`:

```
        j=1    j=2    j=3    j=4
i=1      3      7     10     16      ← answer dp[1][4] = 16
i=2      ·      3      6     12
i=3      ·      ·      2      6
i=4      ·      ·      ·      3

(· = i > j, empty range, stays 0)
```

Single cuts (`dp[i][i]` = length of the piece):

```
dp[1][1] = arr[2] - arr[0] = 3 - 0 = 3
dp[2][2] = arr[3] - arr[1] = 4 - 1 = 3
dp[3][3] = arr[4] - arr[2] = 5 - 3 = 2
dp[4][4] = arr[5] - arr[3] = 7 - 4 = 3
```

Some two-cut cells:

```
dp[3][4]: piece length = arr[5] - arr[2] = 7 - 3 = 4
          ind=3: 4 + dp[3][2]=0 + dp[4][4]=3 = 7
          ind=4: 4 + dp[3][3]=2 + dp[5][4]=0 = 6        ← min → 6
```

The answer cell `dp[1][4]` (piece length `arr[5] - arr[0] = 7`):

```
ind=1 (cut at 1 first):  7 + dp[1][0]=0  + dp[2][4]=12 = 19
ind=2 (cut at 3 first):  7 + dp[1][1]=3  + dp[3][4]=6  = 16    ← min
ind=3 (cut at 4 first):  7 + dp[1][2]=7  + dp[4][4]=3  = 17
ind=4 (cut at 5 first):  7 + dp[1][3]=10 + dp[5][4]=0  = 17

dp[1][4] = 16 ✅
```

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(c³)` | `O(c²)` cells, an `O(c)` loop in each |
| **Space** | `O(c²)` | `m × m` table |

With `c ≤ 100`, this is about `10⁶` operations.

---

## 7. Story Points

---

**Story Point 1: "Sort, then pad with `0` and `n`"**

Sorting makes the cuts inside any piece a contiguous range. Padding supplies the two stick ends, so the piece for range `(i, j)` is always `[arr[i-1], arr[j+1]]`.

---

**Story Point 2: "The cost of a cut is the length of its piece, i.e. a boundary difference"**

The cost `arr[j+1] - arr[i-1]` does not depend on which cut we choose first. The choice only changes **how the piece is split**, i.e. which subproblems appear.

---

**Story Point 3: "Choose the FIRST cut here (the LAST balloon in Burst Balloons)"**

Cutting decouples the two halves immediately; bursting couples them. The pivot is chosen so that both sides become independent subproblems with fixed boundaries.

---

**Story Point 4: "By-value `dp` silently disables memoization"**

`vector<vector<int>> dp` as a parameter copies the table on every call and discards every write. Always take the memo table by reference.

---

**Story Point 5: "Starting the inner loop at `j = i` removes the need for `continue`"**

The empty-range cells (`i > j`) are never visited, so they stay `0`.

---

**Story Point 6: "`int` is safe"**

`n ≤ 10⁶` and at most `100` cuts, so the total cost is at most about `10⁸`.

---

## 8. Complexity Summary

| Approach | Time | Space |
|---|---|---|
| Recursion | `O(3ᶜ)` | `O(c)` |
| Memoization (by reference) | `O(c³)` | `O(c²)` + stack |
| Tabulation | `O(c³)` | `O(c²)` |

(`c` = number of cuts; the padded array has `m = c + 2` elements.)

---

## 9. Interval DP Family

| Problem | State | Pivot choice | Cost of the pivot | Combine |
|---|---|---|---|---|
| Burst Balloons | balloons `i..j` | **last** balloon burst | `nums[i-1]·nums[k]·nums[j+1]` | `max` |
| **Min Cost to Cut a Stick** | cuts `i..j` | **first** cut on the piece | `arr[j+1] − arr[i-1]` | `min` |
| Matrix Chain Multiplication | matrices `i..j` | **last** multiplication (split `k`) | `p[i-1]·p[k]·p[j]` | `min` |

All of them: **range state `(i, j)`, try every pivot `k` in the range, add the pivot's own cost to the two independent sub-ranges.** The only thing that changes is which operation you treat as the pivot, and the answer is whichever choice decouples the two sides.
