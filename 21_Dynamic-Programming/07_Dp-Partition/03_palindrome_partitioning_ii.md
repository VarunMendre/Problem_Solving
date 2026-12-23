# Palindrome Partitioning II

Problem link: [LeetCode 132: Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/)

---

## 1. Problem Statement

Given a string `s`, partition it so that **every substring of the partition is a palindrome**. Return the **minimum number of cuts** needed.

```
s = "aab"

Partition: "aa" | "b"          → 1 cut
(Other partitions: "a" | "a" | "b" → 2 cuts)

Answer: 1
```

```
s = "a"        → 0   (already a palindrome)
s = "ab"       → 1   ("a" | "b")
s = "abacd"    → 2   ("aba" | "c" | "d")
```

---

## 2. Intuition: Partition From the Front

This is a **front partition** DP. Stand at index `i` and decide **where the first part of the remaining string `s[i..n-1]` ends**.

```
s = a  b  a  c  d
    ↑
    i = 0: the first part could be "a", "ab", "aba", "abac", "abacd"
```

Try **every possible end `j`** (`i ≤ j < n`) for the first part `s[i..j]`:

- Only palindromic parts are allowed: if `s[i..j]` is **not** a palindrome, skip it.
- If it is, we have used up one part, and the rest of the string `s[j+1..]` is a smaller problem of the same kind.

```
f(i) = minimum number of palindromic PARTS needed for the suffix s[i .. n-1]

f(i) = min over j in [i .. n-1] with s[i..j] a palindrome of
           1 + f(j + 1)
              ↑ this part     ↑ the rest

f(n) = 0        // nothing left → no more parts
```

### Why the answer is `f(0) - 1`

`f(0)` counts the **number of parts**, but the question asks for **cuts**. `k` parts need only `k - 1` cuts (there is no cut after the last part):

```
"aa" | "b"       → 2 parts, 1 cut

answer = f(0) - 1
```

(Equivalent alternative: make the base case `f(n) = -1`, so the last part contributes `1 + (-1) = 0` and `f(0)` is already the number of cuts.)

### Can the minimum ever be "impossible"?

No. A single character is always a palindrome, so for every `i < n` the choice `j = i` is valid. `minCost` therefore always gets replaced from `INT_MAX` by a real value, and `1 + solve(j+1)` never adds to `INT_MAX`.

---

## 3. Approach 1: Recursion

```cpp
class Solution {
private:
    bool isPalindrome(string s) {
        int i = 0, j = s.size() - 1;

        while (i < j) {
            if (s[i] != s[j])
                return false;
            i++;
            j--;
        }

        return true;
    }

    int solve(int i, string& s) {
        if (i == s.size())
            return 0;

        string temp;
        int minCost = INT_MAX;

        for (int j = i; j < s.size(); j++) {
            temp += s[j];                              // temp = s[i..j]
            if (isPalindrome(temp)) {
                int cost = 1 + solve(j + 1, s);        // one part + the rest
                minCost = min(minCost, cost);
            }
        }

        return minCost;
    }

public:
    int minCut(string s) { return solve(0, s) - 1; }
};
```

Here the first part `s[i..j]` is built character by character in `temp`. (`isPalindrome(string s)` takes its argument **by value**, so every check also copies the string.)

### Recursion tree for `"aab"` (shows the overlap)

```
solve(0)
├── j=0 "a"  ✓ palindrome  → 1 + solve(1)
│      solve(1)
│      ├── j=1 "a"  ✓      → 1 + solve(2)
│      │      solve(2)
│      │      └── j=2 "b" ✓ → 1 + solve(3) = 1 + 0 = 1
│      │      = 1
│      │      → 1 + 1 = 2
│      └── j=2 "ab" ✗ (not a palindrome)
│      solve(1) = 2          → 1 + 2 = 3
├── j=1 "aa" ✓ palindrome  → 1 + solve(2)      ← solve(2) AGAIN
│                              = 1 + 1 = 2
└── j=2 "aab" ✗

solve(0) = min(3, 2) = 2   →   answer = 2 − 1 = 1 ✅
```

`solve(2)` is computed twice. On longer strings this repetition becomes exponential.

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(2ⁿ · n)` | A string has up to `2^(n-1)` partitions; each check costs up to `O(n)` |
| **Space** | `O(n)` | Recursion depth and `temp` |

---

## 4. Approach 2: Memoization

The state is **only `i`** (the start of the remaining suffix), so one 1D array is enough:

```cpp
class Solution {
private:
    bool isPalindrome(int i, int j, string& s) {      // check in place, no string copies
        while (i < j) {
            if (s[i] != s[j])
                return false;
            i++;
            j--;
        }

        return true;
    }

    int solve(int i, string& s, vector<int>& dp) {
        if (i == s.size())
            return 0;

        if (dp[i] != -1)
            return dp[i];

        int minCost = INT_MAX;

        for (int j = i; j < s.size(); j++) {
            if (isPalindrome(i, j, s)) {
                int cost = 1 + solve(j + 1, s, dp);
                minCost = min(minCost, cost);
            }
        }

        return dp[i] = minCost;
    }

public:
    int minCut(string s) {
        vector<int> dp(s.size(), -1);

        return solve(0, s, dp) - 1;
    }
};
```

### What improved

- `isPalindrome(i, j, s)` works with **indices**, so no substring is built or copied.
- `dp[i]` caches the answer for the suffix starting at `i`, so each suffix is solved once.

### Why `dp` has size `n` (not `n + 1`)

The base case `i == n` returns `0` **before** `dp[i]` is touched, so the table is only ever accessed at indices `0 .. n-1`.

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n³)` | `n` states × `n` choices of `j` × `O(n)` palindrome check |
| **Space** | `O(n) + O(n)` | dp array + recursion stack |

---

## 5. Approach 3: Tabulation

`f(i)` depends on `f(j + 1)` with `j + 1 > i`, so fill from the **end of the string toward the front**.

```cpp
class Solution {
private:
    bool isPalindrome(int i, int j, string& s) {
        while (i < j) {
            if (s[i] != s[j])
                return false;
            i++;
            j--;
        }

        return true;
    }

public:
    int minCut(string s) {
        int n = s.size();
        vector<int> dp(n + 1, 0);          // dp[n] = 0 is the base case

        for (int i = n - 1; i >= 0; i--) {
            int minCost = INT_MAX;

            for (int j = i; j < s.size(); j++) {
                if (isPalindrome(i, j, s)) {
                    int cost = 1 + dp[j + 1];
                    minCost = min(minCost, cost);
                }
            }

            dp[i] = minCost;
        }

        return dp[0] - 1;
    }
};
```

### Why `dp` has size `n + 1` here

In the recursion, `i == n` was handled by an `if` before any table access. In tabulation, `dp[j + 1]` is read **directly**, and `j + 1` reaches `n` (when `j = n - 1`). So the table needs index `n`, and that cell `dp[n] = 0` **is** the base case, stored by the zero initialization.

### Dry run: `s = "abacd"`

Palindromic substrings: each single letter, and `"aba"` (indices 0..2).

```
dp[5] = 0                                           (base)

i=4 'd':  j=4 "d" ✓            → 1 + dp[5] = 1                       dp[4] = 1
i=3 'c':  j=3 "c" ✓            → 1 + dp[4] = 2
          j=4 "cd" ✗                                                 dp[3] = 2
i=2 'a':  j=2 "a" ✓            → 1 + dp[3] = 3
          j=3 "ac" ✗, j=4 "acd" ✗                                    dp[2] = 3
i=1 'b':  j=1 "b" ✓            → 1 + dp[2] = 4
          j=2 "ba" ✗, j=3 "bac" ✗, j=4 "bacd" ✗                      dp[1] = 4
i=0 'a':  j=0 "a" ✓            → 1 + dp[1] = 5
          j=1 "ab" ✗
          j=2 "aba" ✓          → 1 + dp[3] = 3        ← best
          j=3 "abac" ✗, j=4 "abacd" ✗                                dp[0] = 3
```

```
index   0   1   2   3   4   5
s[i]    a   b   a   c   d   -
dp      3   4   3   2   1   0

answer = dp[0] − 1 = 3 − 1 = 2   ✅      ("aba" | "c" | "d")
```

### Second dry run: `s = "aab"`

```
dp[3] = 0
i=2: "b" ✓ → 1 + dp[3] = 1                         dp[2] = 1
i=1: "a" ✓ → 1 + dp[2] = 2;  "ab" ✗                dp[1] = 2
i=0: "a" ✓ → 1 + dp[1] = 3;  "aa" ✓ → 1 + dp[2] = 2;  "aab" ✗     dp[0] = 2

answer = 2 − 1 = 1 ✅
```

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n³)` | `n × n` pairs `(i, j)`, `O(n)` palindrome check each |
| **Space** | `O(n)` | One dp array of size `n + 1` |

---

## 6. The Bottleneck: Repeated Palindrome Checks

The DP itself has only `O(n²)` work (`n` states × `n` choices). The extra factor of `n` comes from calling `isPalindrome(i, j, s)` for **every** pair, and the same substring is re-checked many times.

The worst case is a string of identical letters such as `"aaaa...a"` (`n = 2000`): every check runs to the end without an early exit, about `n³ / 6` steps in total. This can be too slow at the maximum input size.

### Fix: precompute a palindrome table

```
pal[i][j] = true  if s[i..j] is a palindrome

pal[i][j] = (s[i] == s[j])  &&  (j - i < 2  ||  pal[i+1][j-1])
```

A substring is a palindrome if its two ends match and the inside (if any) is a palindrome. Filling the table costs `O(n²)`, and each lookup is `O(1)`.

```cpp
class Solution {
public:
    int minCut(string s) {
        int n = s.size();

        // pal[i][j] : is s[i..j] a palindrome?
        vector<vector<bool>> pal(n, vector<bool>(n, false));
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i; j < n; j++) {
                if (s[i] == s[j] && (j - i < 2 || pal[i + 1][j - 1]))
                    pal[i][j] = true;
            }
        }

        vector<int> dp(n + 1, 0);              // dp[i] = min parts for s[i..n-1]
        for (int i = n - 1; i >= 0; i--) {
            int minCost = INT_MAX;
            for (int j = i; j < n; j++) {
                if (pal[i][j])
                    minCost = min(minCost, 1 + dp[j + 1]);
            }
            dp[i] = minCost;
        }

        return dp[0] - 1;
    }
};
```

Why the fill order works: `pal[i][j]` reads `pal[i+1][j-1]`, which is in row `i + 1`. Looping `i` from `n-1` **down** to `0` guarantees row `i + 1` is already complete.

| | Plain version | With palindrome table |
|---|---|---|
| **Time** | `O(n³)` | **`O(n²)`** |
| **Space** | `O(n)` | `O(n²)` |

---

## 7. Story Points

---

**Story Point 1: "Decide where the first part ends"**

The state is only the start index `i`, because everything before `i` has already been settled. This is why a 1D `dp` suffices, in contrast to **interval DP** (Burst Balloons), where both ends of a range are needed.

---

**Story Point 2: "Only palindromic first parts are valid choices"**

The palindrome check is the filter on the choices. It does not change the recurrence shape (`1 + f(j+1)`), only which `j` values are allowed.

---

**Story Point 3: "Parts versus cuts"**

`f` counts parts. Cuts are `parts - 1`, so subtract 1 once at the very end (or set `f(n) = -1`).

---

**Story Point 4: "Single characters guarantee a solution"**

Every string can be cut into single letters, so `minCost` is always replaced and there is no overflow from `INT_MAX + 1`.

---

**Story Point 5: "Memo size `n`, tab size `n + 1`"**

Memoization returns the base case before touching the table. Tabulation reads `dp[n]` directly, so it needs the extra cell.

---

## 8. Complexity Summary

| Approach | Time | Space |
|---|---|---|
| Recursion | `O(2ⁿ · n)` | `O(n)` |
| Memoization | `O(n³)` | `O(n)` + stack |
| Tabulation | `O(n³)` | `O(n)` |
| **Tabulation + palindrome table** | **`O(n²)`** | `O(n²)` |

---

## 9. Where This Fits: Partition DP

| Type | State | Used in |
|---|---|---|
| **Front partition** (1D) | `f(i)`: best for the suffix starting at `i`; try every end `j` of the first part | **Palindrome Partitioning II**, Word Break, Partition Array for Maximum Sum |
| **Interval DP** (2D) | `f(i, j)`: best for the range `i..j`; try every split / last element `k` | Burst Balloons, Matrix Chain Multiplication, Cut a Stick |

Both are "partition DP": choose a split point, and combine the answers of the two sides. In the front-partition version the left side is a fixed, valid piece (a palindrome here), so only the right side remains as a subproblem.
