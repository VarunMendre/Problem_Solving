# Burst Balloons

Problem link: [LeetCode 312: Burst Balloons](https://leetcode.com/problems/burst-balloons/)

---

## 1. Problem Statement

You are given `n` balloons, indexed `0` to `n-1`, where balloon `i` is painted with the number `nums[i]`. You burst **all** the balloons. Bursting balloon `i` earns:

```
nums[left] * nums[i] * nums[right]
```

where `left` and `right` are the **current adjacent balloons** (after earlier bursts). If a neighbor is out of bounds, treat it as a balloon with value `1`.

Return the **maximum coins** you can collect.

```
nums = [3, 1, 5, 8]

Burst order and coins:
  burst 1 → 3*1*5 = 15      [3, 5, 8]
  burst 5 → 3*5*8 = 120     [3, 8]
  burst 3 → 1*3*8 = 24      [8]
  burst 8 → 1*8*1 = 8       []
Total = 15 + 120 + 24 + 8 = 167

Answer: 167
```

```
nums = [1, 5]   → 10    (burst 1: 1*1*5 = 5, then burst 5: 1*5*1 = 5)
```

---

## 2. Padding With 1s

Both ends behave as balloons with value `1`. To avoid special cases, add real `1`s at both ends:

```cpp
nums.push_back(1);
nums.insert(nums.begin(), 1);
```

```
original:  [3, 1, 5, 8]          (n = 4)
padded:    [1, 3, 1, 5, 8, 1]    (size n + 2)
index:      0  1  2  3  4  5
```

- The **real balloons** live at indices `1 .. n`.
- Indices `0` and `n+1` are **permanent walls** that are never burst, and they multiply as `1`.

---

## 3. Why "Bursting First" Doesn't Work

The natural idea: try every balloon as the **first** one to burst, then solve what remains.

Suppose we burst balloon `1` first in `[3, 1, 5, 8]`:

```
coins = 3 * 1 * 5 = 15       remaining: [3, 5, 8]
```

Now the remaining balloons split into a left part `[3]` and a right part `[5, 8]`. It looks like two subproblems, but they are **not independent**.

### The left part depends on the right part

When we later burst `3`, its right neighbor is the **leftmost survivor of the right part**:

```
if 5 is still alive when we burst 3:   1 * 3 * 5 = 15
if 5 was burst before 3:               1 * 3 * 8 = 24
```

So the value of the left part depends on **the order in which the right part is burst** (and the right part depends on the left in the same way). A subproblem can no longer be described by a plain range `(i, j)` with fixed neighbors. We would have to remember **which balloons are still alive**, i.e. a **subset** of balloons, which means `2ⁿ` states.

Even worse, bursting a balloon changes who is adjacent to whom, so every earlier decision rewires the neighbors used by later decisions. The subproblems are tangled together, and there is no clean way to break the problem apart.

---

## 4. Thinking Backwards: Choose the LAST Balloon

Flip the question. In a range of balloons `[i .. j]`, ask:

> **Which balloon is burst LAST in this range?**

Call it `ind` (`i ≤ ind ≤ j`).

### What does that give us?

**1. The last balloon's neighbors are known.**
When `ind` is finally burst, every other balloon in `[i..j]` is already gone. The only things left next to it are the **boundaries of the range**: `nums[i-1]` on the left and `nums[j+1]` on the right. So its coins are a fixed number:

```
nums[i-1] * nums[ind] * nums[j+1]
```

**2. The two sides become independent subproblems.**
While the balloons on each side are being burst, `ind` is **still standing**. It acts as a wall:

```
 i-1 | i ... ind-1 | ind | ind+1 ... j | j+1
     └─ left range ─┘      └─ right range ─┘
      boundaries:           boundaries:
      (i-1, ind)            (ind, j+1)
```

- Left range `[i .. ind-1]` has walls `nums[i-1]` and `nums[ind]`.
- Right range `[ind+1 .. j]` has walls `nums[ind]` and `nums[j+1]`.

Each side is a problem **of exactly the same form** as the original: "burst every balloon in a range whose two boundary balloons stay alive". Neither side can affect the other, because the wall `ind` separates them.

### The state and the recurrence

```
f(i, j) = maximum coins from bursting ALL balloons in i..j,
          given that balloons i-1 and j+1 stay alive throughout

f(i, j) = max over ind in [i..j] of
              nums[i-1] * nums[ind] * nums[j+1]      // ind is the last one burst
            + f(i, ind-1)                            // left side
            + f(ind+1, j)                            // right side

f(i, j) = 0   if i > j                               // empty range
```

The answer is `f(1, n)` on the padded array.

> **The actual burst order is the reverse of this decision tree.** We "decide the last balloon first", and the real process bursts the deepest decisions first (see the walkthrough below).

---

## 5. Approach 1: Recursion

```cpp
class Solution {
private:
    int solve(int i, int j, vector<int>& nums) {
        if (i > j)
            return 0;

        int maxi = INT_MIN;

        for (int ind = i; ind <= j; ind++) {                       // try every balloon as the LAST one
            int cost = (nums[i - 1] * nums[ind] * nums[j + 1])     // last balloon: boundary neighbors
                     + solve(i, ind - 1, nums)                     // left side
                     + solve(ind + 1, j, nums);                    // right side

            maxi = max(maxi, cost);
        }

        return maxi;
    }

public:
    int maxCoins(vector<int>& nums) {
        int n = nums.size();

        nums.push_back(1);
        nums.insert(nums.begin(), 1);

        return solve(1, n, nums);
    }
};
```

### Walkthrough for `[3, 1, 5, 8]` (padded `[1, 3, 1, 5, 8, 1]`)

The best decision chain found for `solve(1, 4)`:

```
range [1..4], walls (idx0 = 1, idx5 = 1):
   last = idx 4 (balloon 8):   1 * 8 * 1 = 8
   left range [1..3], walls (idx0 = 1, idx4 = 8):
      last = idx 1 (balloon 3):   1 * 3 * 8 = 24
      right range [2..3], walls (idx1 = 3, idx4 = 8):
         last = idx 3 (balloon 5):   3 * 5 * 8 = 120
         left range [2..2], walls (idx1 = 3, idx3 = 5):
            last = idx 2 (balloon 1):   3 * 1 * 5 = 15

Total = 8 + 24 + 120 + 15 = 167 ✅
```

Reading it from the deepest level up gives the real burst order:

```
burst 1 (15)  →  burst 5 (120)  →  burst 3 (24)  →  burst 8 (8)
```

which matches the example in section 1.

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(3ⁿ)` | `T(n) = 2·(T(0) + ... + T(n-1)) + n`, which solves to about `3ⁿ` calls |
| **Space** | `O(n)` | Each call shrinks the range, so recursion depth ≤ `n + 1` |

---

## 6. Approach 2: Memoization

The state is just `(i, j)`, and the same ranges are solved many times, so cache them.

```cpp
class Solution {
private:
    int solve(int i, int j, vector<int>& nums, vector<vector<int>>& dp) {
        if (i > j)
            return 0;

        if (dp[i][j] != -1)
            return dp[i][j];

        int maxi = INT_MIN;

        for (int ind = i; ind <= j; ind++) {
            int cost = (nums[i - 1] * nums[ind] * nums[j + 1])
                     + solve(i, ind - 1, nums, dp)
                     + solve(ind + 1, j, nums, dp);

            maxi = max(maxi, cost);
        }

        return dp[i][j] = maxi;
    }

public:
    int maxCoins(vector<int>& nums) {
        int n = nums.size();

        nums.push_back(1);
        nums.insert(nums.begin(), 1);

        vector<vector<int>> dp(n + 1, vector<int>(n + 1, -1));
        return solve(1, n, nums, dp);
    }
};
```

### Why `dp` is `[n+1][n+1]`

Look at which cells the memoized code can actually **touch**:

- The `if (i > j) return 0;` check happens **before** any `dp` access, so empty ranges never read the table.
- For every cell that is accessed we have `i ≤ j`, and the real balloons are `1 .. n`, so `1 ≤ i ≤ j ≤ n`.

The largest index used is `n`. Arrays are 0-based, so an index `n` needs a size of `n + 1`. Index `0` is simply unused (the problem is 1-based after padding).

(`nums` is different: it is read at `i - 1 ≥ 0` and `j + 1 ≤ n + 1`, which is why the **padded** `nums` has size `n + 2`.)

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n³)` | `O(n²)` states, each with an `O(n)` loop over `ind` |
| **Space** | `O(n²) + O(n)` | dp table + recursion stack |

---

## 7. Approach 3: Tabulation

```cpp
class Solution {
public:
    int maxCoins(vector<int>& nums) {
        int n = nums.size();

        nums.push_back(1);
        nums.insert(nums.begin(), 1);

        vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));

        for (int i = n; i >= 1; i--) {
            for (int j = 1; j <= n; j++) {
                if (i > j)
                    continue;

                int maxi = INT_MIN;

                for (int ind = i; ind <= j; ind++) {
                    int cost = (nums[i - 1] * nums[ind] * nums[j + 1]) +
                               dp[i][ind - 1] + dp[ind + 1][j];

                    maxi = max(maxi, cost);
                }

                dp[i][j] = maxi;
            }
        }

        return dp[1][n];
    }
};
```

### Why `dp` is `[n+2][n+2]`

In the recursion, the empty-range case was handled by an `if (i > j) return 0;` check **before** touching the table. In tabulation we read the table directly:

```
dp[i][ind - 1]     → when ind = i, this is dp[i][i-1]       (empty left side)
dp[ind + 1][j]     → when ind = j, this is dp[j+1][j]       (empty right side)
```

These "empty range" cells are real table cells that must exist, and they must hold `0`:

- the smallest index read is `0` (for `i = 1`: `dp[1][0]`)
- the largest index read is `n + 1` (for `j = n`: `dp[n+1][n]`)

Indices `0 .. n+1` need a size of **`n + 2`**. (Memoization only needed `n + 1` because it never reads those empty cells; it returns `0` before touching them.)

The `0` initialization of the whole table is what stores the base case `f(i, j) = 0` for `i > j`.

### Why `if (i > j) continue;`

The loops visit **every** pair `(i, j)` with `i` from `n` down to `1` and `j` from `1` to `n`, including the lower triangle where `i > j`. Those cells are the **empty ranges** whose value must stay `0`.

Without the `continue`, the inner `ind` loop (`ind = i .. j`) does not run at all for `i > j`, so `maxi` keeps its initial value `INT_MIN`, and the code then executes:

```cpp
dp[i][j] = maxi;      // writes INT_MIN into an "empty range" cell!
```

Later, cells such as `dp[i][i-1]` and `dp[j+1][j]` are read as part of `cost`, and `cost` would become `something + INT_MIN`: garbage (and signed overflow). The `continue` protects the zeros that represent the base case.

(An equivalent way to avoid it is to start the inner loop at `j = i`: `for (int j = i; j <= n; j++)`.)

### Loop control: why `i` goes down and `j` goes up

`dp[i][j]` depends on two kinds of cells:

```
dp[i][ind - 1]   → same row i, smaller column     (range [i .. ind-1], shorter)
dp[ind + 1][j]   → LARGER row, same column j      (range [ind+1 .. j], shorter)
```

```
         j  →
   i   ┌─────────────────────────┐
   ↓   │   . . . .               │
       │   . ← ← ← (i, j)        │   needs cells to the LEFT in the same row
       │         ↓               │   needs cells BELOW in the same column
       │         ↓               │
       └─────────────────────────┘
```

- Cells **below** (larger `i`) must be done first → process rows from the **bottom up**: `i = n, n-1, ..., 1`.
- Cells to the **left** (smaller `j`) in the same row must be done first → process columns **left to right**: `j = 1, 2, ..., n`.

With `i` descending and `j` ascending, every dependency is already computed when we need it. The answer is `dp[1][n]` (the whole padded range).

### Table for `[3, 1, 5, 8]`

```
        j=1    j=2    j=3    j=4
i=1      3     30    159    167      ← answer dp[1][4] = 167
i=2      ·     15    135    159
i=3      ·      ·     40     48
i=4      ·      ·      ·     40

(· = i > j, empty range, stays 0)
```

Computing the answer cell `dp[1][4]` (walls `nums[0] = 1` and `nums[5] = 1`):

```
ind=1 (balloon 3 last):  1*3*1 = 3   + dp[1][0] = 0   + dp[2][4] = 159   = 162
ind=2 (balloon 1 last):  1*1*1 = 1   + dp[1][1] = 3   + dp[3][4] =  48   =  52
ind=3 (balloon 5 last):  1*5*1 = 5   + dp[1][2] = 30  + dp[4][4] =  40   =  75
ind=4 (balloon 8 last):  1*8*1 = 8   + dp[1][3] = 159 + dp[5][4] =   0   = 167   ← max

dp[1][4] = 167 ✅
```

A few of the smaller cells:

```
dp[2][2] = nums[1]*nums[2]*nums[3] = 3*1*5 = 15        (burst 1 between 3 and 5)
dp[2][3]: walls (3, 8):  ind=2 → 3*1*8 + 0 + dp[3][3] = 24 + 40 = 64
                         ind=3 → 3*5*8 + dp[2][2] + 0 = 120 + 15 = 135   ← max
```

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n³)` | `n²` cells, an `O(n)` loop in each |
| **Space** | `O(n²)` | `(n+2) × (n+2)` table |

---

## 8. Story Points

---

**Story Point 1: "First" creates tangled subproblems; "last" creates independent ones**

If a balloon is burst first, the survivors on either side suddenly become neighbors, so each side's coins depend on what happens on the other side. If a balloon is burst **last** in its range, it stands as a wall while both sides are processed, and its own neighbors are the fixed range boundaries.

---

**Story Point 2: "The range `[i, j]` always has two living boundaries `i-1` and `j+1`"**

This invariant is what makes the state `(i, j)` complete. Every subproblem is defined as "burst everything strictly between two balloons that stay alive".

---

**Story Point 3: "The padded 1s are the permanent outer walls"**

The outermost call `f(1, n)` needs walls at index `0` and `n+1`. They carry value `1`, so they never change a product, exactly as the problem says for out-of-bounds neighbors.

---

**Story Point 4: "Memoization needs `n+1`, tabulation needs `n+2`"**

Memoization returns `0` for empty ranges before touching the table. Tabulation reads the empty-range cells directly (`dp[i][i-1]`, `dp[j+1][j]`), so the table needs the extra row and column, and those cells must stay `0`.

---

**Story Point 5: "`continue` guards the zero cells"**

The lower triangle (`i > j`) of the table is the base case. Skipping it keeps those cells at `0` instead of `INT_MIN`.

---

**Story Point 6: "`i` descending, `j` ascending, because of the two dependency directions"**

`dp[i][j]` reads cells to its left (same row) and below it (same column).

---

## 9. Interval DP: The Same Pattern in Other Problems

Burst Balloons is a classic **interval (partition) DP**: define the state on a range `(i, j)`, and try **every split point as the LAST operation** so the two sides become independent.

| Problem | State | "Last" operation |
|---|---|---|
| **Burst Balloons** | balloons in `(i..j)` | last balloon burst |
| Matrix Chain Multiplication | matrices `i..j` | last multiplication (split point `k`) |
| Minimum Cost to Cut a Stick | stick segment `(i, j)` | last cut |
| Boolean Parenthesization | expression `i..j` | last (outermost) operator evaluated |

In every case, thinking about what happens **last** pins down the boundaries and splits the problem into independent halves.
