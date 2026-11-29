# Number of Longest Increasing Subsequences

Problem link: [LeetCode 673: Number of Longest Increasing Subsequence](https://leetcode.com/problems/number-of-longest-increasing-subsequence/)

---

## 1. Problem Statement

Given an integer array `nums`, return the **number of longest strictly increasing subsequences**.

Two subsequences are different if they use **different index positions**, even when the values are the same.

```
nums = [1, 3, 5, 4, 7]

The LIS length is 4, and there are two such subsequences:
  [1, 3, 5, 7]   (indices 0, 1, 2, 4)
  [1, 3, 4, 7]   (indices 0, 1, 3, 4)

Answer: 2
```

```
nums = [2, 2, 2, 2, 2]

The LIS length is 1, and every single element is its own LIS (5 different index positions).

Answer: 5
```

---

## 2. The Idea: LIS DP With a Counting Array

The LIS `dp[i]` from the earlier notes gives the **length** of the longest increasing subsequence ending at `i`. To count the **number** of longest ones, keep a second array alongside it:

```
dp[i]  = length of the longest increasing subsequence ending at index i
cnt[i] = NUMBER of increasing subsequences of that maximum length (dp[i]) ending at index i
```

Both are initialized to `1`: the element alone is one subsequence of length `1` ending at `i`.

```cpp
vector<int> dp(n, 1);
vector<int> cnt(n, 1);
```

### The answer

The LIS can end at **any** index, and we want all subsequences whose length equals the global maximum:

```
answer = sum of cnt[i]   over all i with dp[i] == maxi        (maxi = max over dp)
```

---

## 3. The Transition: Three Cases per `(i, prev)`

For every `prev < i` with `nums[prev] < nums[i]` (so `nums[i]` can extend a subsequence ending at `prev`), the candidate length through `prev` is `dp[prev] + 1`. Compare it with the best length found so far for `i`:

### Case 1: `dp[prev] + 1 > dp[i]` → a strictly **longer** subsequence found

```cpp
dp[i]  = dp[prev] + 1;
cnt[i] = cnt[prev];          // RESET, not add
```

All the subsequences counted in `cnt[i]` so far were **shorter** than this new best, so they no longer count as "longest ending at `i`". We throw them away and start over. The new count is exactly the number of ways to reach `prev` at its best length, `cnt[prev]`, each extended by `nums[i]`.

### Case 2: `dp[prev] + 1 == dp[i]` → **another way** to reach the same best length

```cpp
cnt[i] += cnt[prev];         // ADD
```

These are additional subsequences of the same maximum length ending at `i`, going through a different second-to-last element. Add them.

### Case 3: `dp[prev] + 1 < dp[i]` → shorter

Ignore it. It cannot produce a longest subsequence ending at `i`.

### Code form

```cpp
if (nums[i] > nums[prev] && dp[prev] + 1 > dp[i]) {
    dp[i]  = dp[prev] + 1;
    cnt[i] = cnt[prev];                     // longer found → reset
} else if (nums[i] > nums[prev] && dp[prev] + 1 == dp[i]) {
    cnt[i] += cnt[prev];                    // same length → add
}
```

---

## 4. Why Adding Is Correct (No Double Counting)

Take any longest increasing subsequence ending at `i` (of length `dp[i]`). It has a **unique second-to-last element**, at some index `prev`. The part before `i` must be a longest increasing subsequence ending at `prev` (of length `dp[i] - 1 = dp[prev]`), otherwise the whole thing would not be longest.

So:

```
cnt[i] = Σ cnt[prev]   over all prev < i with nums[prev] < nums[i] and dp[prev] + 1 == dp[i]
```

Different `prev` values give **different** subsequences (their second-to-last index differs), so the groups are **disjoint**, and adding them never double counts. Equal values at different indices are different subsequences, which is why `[2, 2, 2, 2, 2]` gives `5`.

This is the same "reset on strictly better, add on equal" pattern used in **Number of Ways to Arrive at Destination** (Dijkstra with a `ways[]` array):

| | Dijkstra ways | Number of LIS |
|---|---|---|
| Quantity | shortest distance | longest length |
| Strictly better | `ways[v] = ways[u]` | `cnt[i] = cnt[prev]` |
| Equal | `ways[v] += ways[u]` | `cnt[i] += cnt[prev]` |
| Worse | ignore | ignore |

---

## 5. Code

```cpp
class Solution {
public:
    int findNumberOfLIS(vector<int>& nums) {
        int n = nums.size();

        vector<int> dp(n, 1);          // LIS length ending at i
        vector<int> cnt(n, 1);         // number of LIS (of length dp[i]) ending at i

        int maxi = 1;

        for (int i = 0; i < n; i++) {
            for (int prev = 0; prev < i; prev++) {
                if (nums[i] > nums[prev] && dp[prev] + 1 > dp[i]) {
                    dp[i] = dp[prev] + 1;
                    cnt[i] = cnt[prev];                 // strictly longer → reset the count
                } else if (nums[i] > nums[prev] && dp[prev] + 1 == dp[i]) {
                    cnt[i] += cnt[prev];                // same length → add the ways
                }
            }

            maxi = max(maxi, dp[i]);
        }

        int nos = 0;

        for (int i = 0; i < n; i++) {
            if (dp[i] == maxi)                          // every index where an LIS can end
                nos += cnt[i];
        }

        return nos;
    }
};
```

---

## 6. Dry Run: `nums = [1, 3, 5, 4, 7]`

```
i=0 (1):  no prev                                              dp=1  cnt=1

i=1 (3):  prev=0 (1<3): dp[0]+1 = 2 > 1  → longer
              dp=2, cnt = cnt[0] = 1                           dp=2  cnt=1

i=2 (5):  prev=0 (1<5): 2 > 1 → dp=2, cnt = cnt[0] = 1
          prev=1 (3<5): dp[1]+1 = 3 > 2 → longer
              dp=3, cnt = cnt[1] = 1                           dp=3  cnt=1

i=3 (4):  prev=0 (1<4): 2 > 1 → dp=2, cnt=1
          prev=1 (3<4): 3 > 2 → dp=3, cnt = cnt[1] = 1
          prev=2 (5<4)? no                                     dp=3  cnt=1

i=4 (7):  prev=0 (1<7): 2 > 1 → dp=2, cnt=1
          prev=1 (3<7): 3 > 2 → dp=3, cnt = cnt[1] = 1
          prev=2 (5<7): dp[2]+1 = 4 > 3 → longer
              dp=4, cnt = cnt[2] = 1                           (reset)
          prev=3 (4<7): dp[3]+1 = 4 == 4 → same length
              cnt += cnt[3] → 1 + 1 = 2                        (add)
                                                               dp=4  cnt=2
```

```
idx     0   1   2   3   4
nums    1   3   5   4   7
dp      1   2   3   3   4
cnt     1   1   1   1   2

maxi = 4
Sum cnt[i] where dp[i] == 4  →  cnt[4] = 2   ✅
```

The two paths into index 4:

```
via prev=2 (value 5):  [1, 3, 5, 7]     cnt[2] = 1 way to reach 5 with length 3
via prev=3 (value 4):  [1, 3, 4, 7]     cnt[3] = 1 way to reach 4 with length 3
```

### The LIS can end at several indices: `[1, 2, 4, 3]`

Several indices can end an LIS of the maximum length. The final loop adds up `cnt[i]` for **all** of them:

```
idx     0   1   2   3
nums    1   2   4   3
dp      1   2   3   3
cnt     1   1   1   1

maxi = 3, and BOTH index 2 and index 3 have dp = 3
answer = cnt[2] + cnt[3] = 1 + 1 = 2        ([1, 2, 4] and [1, 2, 3])
```

This is why the answer is a **sum over all `i` with `dp[i] == maxi`**, not just `cnt[n-1]`.

### Reset and add together: `[1, 2, 4, 3, 5, 4, 7, 2]`

```
idx     0   1   2   3   4   5   6   7
nums    1   2   4   3   5   4   7   2
dp      1   2   3   3   4   4   5   2
cnt     1   1   1   1   2   1   3   1

maxi = 5, only index 6 has dp = 5  →  answer = cnt[6] = 3
```

How `cnt[6]` (value 7) is built, scanning `prev` from left to right:

```
prev=0 (1): dp 1+1 = 2 > 1            → dp=2, cnt = cnt[0] = 1     (reset)
prev=1 (2): dp 2+1 = 3 > 2            → dp=3, cnt = cnt[1] = 1     (reset)
prev=2 (4): dp 3+1 = 4 > 3            → dp=4, cnt = cnt[2] = 1     (reset)
prev=3 (3): dp 3+1 = 4 == 4           → cnt += cnt[3] → 2          (add)
prev=4 (5): dp 4+1 = 5 > 4            → dp=5, cnt = cnt[4] = 2     (reset: earlier length-4 ways are discarded)
prev=5 (4): dp 4+1 = 5 == 5           → cnt += cnt[5] → 3          (add)
(prev only runs up to 5, so the scan for index 6 ends here)
```

The three longest subsequences are `[1,2,4,5,7]` and `[1,2,3,5,7]` (both reach 7 through `5`, so `cnt[4] = 2`), plus `[1,2,3,4,7]` (through the `4` at index 5, `cnt[5] = 1`).

### Equal values: `[2, 2, 2, 2, 2]`

```
No pair satisfies nums[i] > nums[prev] (strictly), so every dp[i] = 1 and cnt[i] = 1.
maxi = 1, and every index has dp = 1 → nos = 1 + 1 + 1 + 1 + 1 = 5 ✅
```

---

## 7. Common Mistakes

| Mistake | What goes wrong |
|---|---|
| `cnt[i] += cnt[prev]` in the "longer" case (instead of assigning) | Counts shorter subsequences that are no longer longest |
| Returning `cnt[n-1]` | The LIS may end at any index, so sum over all `i` with `dp[i] == maxi` |
| Initializing `cnt` to `0` | The base (a single element) must count as 1 way |
| Forgetting to handle equal values separately | `nums[i] > nums[prev]` must be strict; equal values never extend a subsequence |
| Adding when `dp[prev] + 1 < dp[i]` | Includes shorter subsequences in the count |

### A note on integer size

The problem guarantees that the **final answer** fits in a 32-bit signed integer, so `int` is fine for LeetCode. Intermediate `cnt[i]` values for non-maximal `i` are not covered by that guarantee in theory; if you want to be defensive, use `long long` for `cnt`.

---

## 8. Complexity Analysis

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n²)` | Two nested loops over `(i, prev)` |
| **Space** | `O(n)` | `dp` and `cnt` arrays |

An `O(n log n)` solution exists (binary search over lengths with prefix sums of counts, or a segment tree / Fenwick tree), but the `O(n²)` DP is the standard and sufficient approach for `n ≤ 2000`.

---

## 9. The LIS Family: Updated

| Problem | Extra arrays on top of `dp[i]` | Combination |
|---|---|---|
| LIS (length) | none | `max(dp)` |
| Print LIS | `hash[i]` = parent | walk parents backwards |
| Longest Bitonic Subsequence | `dp2[i]` from the right | `dp1[i] + dp2[i] - 1` |
| Longest String Chain | none (sort first) | `max(dp)` |
| **Number of LIS** | **`cnt[i]` = number of ways** | **sum `cnt[i]` over `i` with `dp[i] == max`** |

Every variant keeps the same `dp[i]` skeleton and adds one more array that tracks what the problem additionally asks for: a parent, a mirrored `dp`, or a count.
