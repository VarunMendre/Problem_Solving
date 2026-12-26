# Boolean Evaluation (Boolean Parenthesization)

---

## 1. Problem Statement

You are given a boolean expression made of the operands `T` (true) and `F` (false) and the operators `&` (AND), `|` (OR), `^` (XOR), alternating:

```
operand  operator  operand  operator  ...  operand
```

Count the number of ways to **parenthesize** the expression so that it evaluates to **`True`**. Return the answer modulo `1 000 000 007`.

```
exp = "T|T&F^T"

Parenthesizations that evaluate to True:
  1)  T | ( T & ( F ^ T ) )       = T | (T & T) = T
  2)  T | ( ( T & F ) ^ T )       = T | (F ^ T) = T
  3)  ( T | T ) & ( F ^ T )       = T & T       = T
  4)  ( ( T | T ) & F ) ^ T       = F ^ T       = T

(The 5th way, (T | (T & F)) ^ T = (T | F) ^ T = T ^ T, is False.)

Answer: 4
```

Two things to notice:

- The characters alternate: operands sit at **even** indices (`0, 2, 4, ...`), operators at **odd** indices.
- An expression with `k` operators has a Catalan-number count of parenthesizations (`5` for 3 operators), which grows very fast, hence the modulus.

---

## 2. The Thought Process

### Every parenthesization has a unique "last operator"

When a parenthesized expression is evaluated, there is one operator that is applied **last**. That operator is the **root** of the expression tree, and it combines two sub-expressions:

```
  T | T & F ^ T          choose the operator at index 3 ( & ) as the LAST one evaluated

  ( T | T )   &   ( F ^ T )
   └ left ┘    ↑    └ right ┘
              root
```

So a parenthesization is determined by:

1. **which operator is last** (the root), and
2. **how the left part is parenthesized**, and
3. **how the right part is parenthesized**.

The two sides are parenthesized **independently** of each other. This is the same "choose the last operation, then the two sides decouple" idea as Burst Balloons and Matrix Chain Multiplication.

### No double counting

Different choices of the root operator give **different** parenthesizations, and each parenthesization has **exactly one** root. So we can simply **add up** the counts over all possible roots.

### Why we need both "true ways" and "false ways"

A result of `True` can come from different combinations of the left and right values, and a `False` left or right part can still be useful:

| Left | Right | `&` | `\|` | `^` |
|---|---|---|---|---|
| T | T | **T** | **T** | F |
| T | F | F | **T** | **T** |
| F | T | F | **T** | **T** |
| F | F | F | F | F |

For example, to count ways to get `True` with `^`, we need "left true and right false" **and** "left false and right true". So every subproblem must report both counts:

```
f(i, j, True)   = number of ways s[i..j] evaluates to True
f(i, j, False)  = number of ways s[i..j] evaluates to False
```

### The product rule

If the left part can evaluate to a given value in `a` ways and the right part to a given value in `b` ways, then there are `a × b` ways to get that combination (any left parenthesization pairs with any right one). Adding the rows of the truth table that produce the wanted result gives the count for that root.

---

## 3. State and Recurrence

```
f(i, j, isTrue) = number of ways to parenthesize s[i..j] so that it evaluates to isTrue
                  (i and j are always OPERAND positions)

f(i, j, ·) = Σ over every operator position ind in [i+1, i+3, ..., j-1] of
                 combine( LT, LF, RT, RF, s[ind], isTrue )

   where   LT = f(i, ind-1, True)      LF = f(i, ind-1, False)
           RT = f(ind+1, j, True)      RF = f(ind+1, j, False)

Base cases:
   i == j :   f = 1 if s[i] matches isTrue, else 0
   i > j  :   f = 0
```

The answer is `f(0, n-1, True)`.

`combine` uses the truth table above:

| Operator | Wanted `True` | Wanted `False` |
|---|---|---|
| `&` | `LT·RT` | `LF·RF + LT·RF + LF·RT` |
| `\|` | `LT·RT + LT·RF + LF·RT` | `LF·RF` |
| `^` | `LT·RF + LF·RT` | `LF·RF + LT·RT` |

Sanity check: for every operator, (true terms) + (false terms) = `(LT + LF) · (RT + RF)`, i.e., all combinations are accounted for exactly once.

---

## 4. Approach 1: Recursion (line by line)

```cpp
const int MOD = 1000000007;                              // (1)
long long f(int i, int j, int isTrue, string& s) {      // (2)
    if(i > j)                                            // (3)
        return 0;

    if(i == j) {                                         // (4)
        if(isTrue)
            return s[i] == 'T';
        else
            return s[i] == 'F';
    }

    long long ways  = 0;                                 // (5)

    for(int ind = i+1; ind <= j-1; ind+=2) {             // (6)
        long long LT = f(i, ind-1, 1, s);                // (7)
        long long LF = f(i, ind-1, 0, s);
        long long RT = f(ind+1, j, 1, s);
        long long RF = f(ind+1, j, 0, s);

        if(s[ind] == '&') {                              // (8)
            if(isTrue)
                ways+= (LT * RT) % MOD;
            else
                ways += ((LF * RF)% MOD + (LT * RF)% MOD + (LF * RT)% MOD) % MOD;

        }else if(s[ind] == '|') {                        // (9)
            if(isTrue) {
                ways+= (LT * RT) % MOD;
                ways+= (LT * RF )% MOD;
                ways+= (LF * RT) % MOD;
            }else
                ways += (LF * RF) % MOD;

        }else {                                          // (10)
            if(isTrue) {
                ways+= (LT * RF) % MOD;
                ways+= (LF * RT) % MOD;
            }else
                ways += ((LF * RF) % MOD + (LT * RT)% MOD )% MOD;
        }
    }

    return ways;                                         // (11)
}

int evaluateExp(string & exp) {                          // (12)
    return f(0, exp.size()-1, 1, exp) % MOD;
}
```

### (1) `const int MOD = 1000000007;`

The number of parenthesizations is a Catalan-type number and explodes quickly, so the answer is asked modulo `10⁹ + 7`.

### (2) `long long f(int i, int j, int isTrue, string& s)`

- `f(i, j, isTrue)` returns the **number of ways** to parenthesize the substring `s[i..j]` so that it evaluates to `isTrue` (`1` means True, `0` means False).
- `i` and `j` always point at **operands** (`T`/`F`), never at operators, so every range looks like `operand op operand op ... operand` (odd length).
- The return type is `long long` so a product of two values below `10⁹ + 7` (about `10¹⁸`) still fits before the `% MOD`.
- `s` is passed by reference to avoid copying the string.

### (3) `if(i > j) return 0;`

An empty range has no way to evaluate to anything, so `0`. In this recursion it never actually happens: the left part is `(i, ind-1)` with `ind ≥ i+1`, and the right part is `(ind+1, j)` with `ind ≤ j-1`, so both are non-empty. It is a safety net (for example, for an empty expression).

### (4) `if(i == j) { ... }`: a single operand

A single operand has exactly one "parenthesization" (itself), and its value is just its own letter.

- Asked for **True** (`isTrue = 1`): `s[i] == 'T'`. The comparison yields `true`/`false`, which converts to `1`/`0`, so it returns `1` if the operand is `T`, else `0`.
- Asked for **False** (`isTrue = 0`): `s[i] == 'F'` similarly returns `1` if the operand is `F`, else `0`.

```
f(i, i, True)  for 'T' → 1,    for 'F' → 0
f(i, i, False) for 'T' → 0,    for 'F' → 1
```

### (5) `long long ways = 0;`

The running total of ways for this state, accumulated over every possible root operator.

### (6) `for(int ind = i+1; ind <= j-1; ind+=2)`: try every operator as the LAST one evaluated

- `ind` is the index of the operator we choose as the **root** (the last operator evaluated).
- `ind` starts at `i + 1`, the first operator after the first operand.
- `ind += 2` jumps from operator to operator, because operands and operators alternate (`i+1, i+3, i+5, ...`).
- The bound `ind <= j - 1` guarantees the operator has an operand on its right (`ind + 1 ≤ j`).

Choosing `ind` splits the expression into two independent parts:

```
 s[i .. ind-1]    s[ind]    s[ind+1 .. j]
   left part     operator    right part
```

Both parts again start and end on operands (`ind - 1` and `ind + 1` are operand positions), so the same function applies to them.

### (7) The four counts: `LT`, `LF`, `RT`, `RF`

```cpp
long long LT = f(i, ind-1, 1, s);     // left part  → ways to be True
long long LF = f(i, ind-1, 0, s);     // left part  → ways to be False
long long RT = f(ind+1, j, 1, s);     // right part → ways to be True
long long RF = f(ind+1, j, 0, s);     // right part → ways to be False
```

To know how the root operator turns two values into one, we need to know **both** values of both sides, so we ask each side for its number of True ways and False ways. (`LT + LF` equals the total number of parenthesizations of the left part.)

### (8) The `&` (AND) branch

```cpp
if(isTrue)
    ways += (LT * RT) % MOD;
else
    ways += ((LF * RF) % MOD + (LT * RF) % MOD + (LF * RT) % MOD) % MOD;
```

- AND is **True** only when **both** are True → `LT · RT`.
- AND is **False** in the other three combinations: (F, F), (T, F), (F, T) → `LF·RF + LT·RF + LF·RT`.
- Each product is reduced `% MOD` so it stays small; the sum is reduced again.

### (9) The `|` (OR) branch

```cpp
if(isTrue) {
    ways += (LT * RT) % MOD;       // (T, T)
    ways += (LT * RF) % MOD;       // (T, F)
    ways += (LF * RT) % MOD;       // (F, T)
} else
    ways += (LF * RF) % MOD;       // (F, F)
```

OR is **False** only when both are False; it is True in every other combination.

### (10) The `else` branch: `^` (XOR)

```cpp
if(isTrue) {
    ways += (LT * RF) % MOD;       // operands differ
    ways += (LF * RT) % MOD;
} else
    ways += ((LF * RF) % MOD + (LT * RT) % MOD) % MOD;     // operands equal
```

Any operator that is not `&` or `|` is treated as `^`. XOR is **True** when the operands **differ** and **False** when they are **equal**.

### (11) `return ways;`

The total over all choices of root operator. (This line is missing a final `% MOD`; see the note in section 6.)

### (12) `evaluateExp`

Starts on the whole expression `[0, n-1]` asking for **True**.

---

## 5. Dry Run: `exp = "T|T&F^T"` (answer 4)

```
index:   0   1   2   3   4   5   6
char:    T   |   T   &   F   ^   T
```

Each entry below is `(ways True, ways False)`.

### Single operands

```
(0,0) T → (1,0)      (2,2) T → (1,0)      (4,4) F → (0,1)      (6,6) T → (1,0)
```

### Two operands (three characters)

```
(0,2) "T|T":  | with L=(1,0), R=(1,0):   True = LT·RT + LT·RF + LF·RT = 1      False = LF·RF = 0     → (1,0)
(2,4) "T&F":  & with L=(1,0), R=(0,1):   True = LT·RT = 0                      False = 0+1+0 = 1     → (0,1)
(4,6) "F^T":  ^ with L=(0,1), R=(1,0):   True = LT·RF + LF·RT = 0+1 = 1        False = 0             → (1,0)
```

### Three operands (five characters)

```
(0,4) "T|T&F":
   root | at 1:  L=(0,0)=(1,0), R=(2,4)=(0,1):  True = 0+1+0 = 1,   False = 0
   root & at 3:  L=(0,2)=(1,0), R=(4,4)=(0,1):  True = 0,           False = 0+1+0 = 1
   total → (1, 1)

(2,6) "T&F^T":
   root & at 3:  L=(2,2)=(1,0), R=(4,6)=(1,0):  True = 1,           False = 0
   root ^ at 5:  L=(2,4)=(0,1), R=(6,6)=(1,0):  True = 0+1 = 1,     False = 0
   total → (2, 0)
```

### The whole expression `(0,6)`

```
root | at 1:  L=(0,0)=(1,0), R=(2,6)=(2,0):   True = LT·RT + LT·RF + LF·RT = 2     False = 0
root & at 3:  L=(0,2)=(1,0), R=(4,6)=(1,0):   True = 1                              False = 0
root ^ at 5:  L=(0,4)=(1,1), R=(6,6)=(1,0):   True = LT·RF + LF·RT = 0 + 1 = 1      False = LF·RF + LT·RT = 0 + 1 = 1

True  = 2 + 1 + 1 = 4   ✅
False = 0 + 0 + 1 = 1       (4 + 1 = 5 = Catalan(3) parenthesizations in total)
```

### The sub-result table (True, False)

```
          j=0      j=2      j=4      j=6
i=0     (1,0)    (1,0)    (1,1)    (4,1)    ← answer: True count of (0,6) = 4
i=2       ·      (1,0)    (0,1)    (2,0)
i=4       ·        ·      (0,1)    (1,0)
i=6       ·        ·        ·      (1,0)
```

The four True ways from the root choices:

```
root | : 2 ways → T|(T&(F^T)),  T|((T&F)^T)
root & : 1 way  → (T|T)&(F^T)
root ^ : 1 way  → ((T|T)&F)^T
```

---

## 6. Approach 2: Memoization

The state `(i, j, isTrue)` repeats heavily, so cache it in a 3D table `dp[n][n][2]` initialized to `-1`.

```cpp
const int MOD = 1000000007;
using V3 = vector<vector<vector<int>>>;
using V2 = vector<vector<int>>;

long long f(int i, int j, int isTrue, string& s, V3& dp) {
    if(i > j)
        return 0;

    if(i == j) {
        if(isTrue)
            return s[i] == 'T';
        else
            return s[i] == 'F';
    }

    if(dp[i][j][isTrue] != -1)                 // already solved
        return dp[i][j][isTrue];

    long long ways = 0;

    for(int ind = i+1; ind <= j-1; ind+=2) {
        long long LT = f(i, ind-1, 1, s, dp);
        long long LF = f(i, ind-1, 0, s, dp);
        long long RT = f(ind+1, j, 1, s, dp);
        long long RF = f(ind+1, j, 0, s, dp);

        // ... same operator branches as in the recursion ...
    }

    ways %= MOD;                               // ← reduce BEFORE storing (see note)
    return dp[i][j][isTrue] = ways;
}

int evaluateExp(string & exp) {
    int n = exp.size();
    V3 dp(V3(n, V2(n, vector<int>(2, -1))));
    return f(0, exp.size()-1, 1, exp, dp) % MOD;
}
```

### ⚠️ Overflow note about the submitted recursion and memoization

In the submitted recursion and memoization, `ways` is accumulated as a sum of terms that are each below `MOD`, but the **sum itself is never reduced** before it is returned/stored:

- **Memoization:** `dp` is a table of `int`. Storing a `long long` `ways` that is larger than `2³¹ - 1` **truncates** it, so cached values (and everything computed from them) can become wrong on long expressions.
- **Both versions:** the returned values can exceed `MOD`, so a later product `LT * RT` of two such values can overflow `long long`.

The fix is a single line: reduce before returning/storing.

```cpp
ways %= MOD;
return dp[i][j][isTrue] = ways;       // memoization   (recursion: return ways % MOD;)
```

After that, every stored/returned value is below `MOD`, so it fits in an `int` and every product fits in a `long long`. The submitted **tabulation** already does this correctly: it applies `% MOD` after **every** addition.

### Why the table is 3D with a last dimension of 2

The state is the range `(i, j)` plus the wanted truth value (`0` or `1`), so `n × n × 2` cells.

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n³)` | `O(n²)` ranges × 2 truth values × `O(n)` choices of operator |
| **Space** | `O(n²)` + `O(n)` | dp table + recursion stack |

---

## 7. Approach 3: Tabulation

```cpp
const int MOD = 1000000007;

using V3 = vector<vector<vector<int>>>;
using V2 = vector<vector<int>>;

int evaluateExp(string& s) {
    int n = s.size();

    V3 dp(n, V2(n, vector<int>(2, 0)));

    // base cases: single operands
    for(int i = 0; i < n; i++) {
        for(int j = 0; j < n; j++) {
            if (i == j) {
                if (s[i] == 'T')
                    dp[i][j][1] = s[i] == 'T';
                else
                    dp[i][j][0] = s[i] == 'F';
            }
        }
    }

    for(int i = n-1; i >= 0; i--) {
        for(int j = i+1; j < n; j++) {
            for(int isTrue = 0; isTrue <= 1; isTrue++) {

                long long ways = 0;

                for (int ind = i + 1; ind <= j - 1; ind += 2) {

                    long long LT = dp[i][ind - 1][1];
                    long long LF = dp[i][ind - 1][0];
                    long long RT = dp[ind+1][j][1];
                    long long RF = dp[ind+1][j][0];

                    if (s[ind] == '&') {
                        if (isTrue) {
                            ways = (ways + (LT * RT) % MOD) % MOD;
                        } else {
                            ways = (ways + (LF * RF) % MOD) % MOD;
                            ways = (ways + (LT * RF) % MOD) % MOD;
                            ways = (ways + (LF * RT) % MOD) % MOD;
                        }
                    }
                    else if (s[ind] == '|') {
                        if (isTrue) {
                            ways = (ways + (LT * RT) % MOD) % MOD;
                            ways = (ways + (LT * RF) % MOD) % MOD;
                            ways = (ways + (LF * RT) % MOD) % MOD;
                        } else {
                            ways = (ways + (LF * RF) % MOD) % MOD;
                        }
                    }
                    else {
                        if (isTrue) {
                            ways = (ways + (LT * RF) % MOD) % MOD;
                            ways = (ways + (LF * RT) % MOD) % MOD;
                        } else {
                            ways = (ways + (LF * RF) % MOD) % MOD;
                            ways = (ways + (LT * RT) % MOD) % MOD;
                        }
                    }
                }

                dp[i][j][isTrue] = ways;
            }
        }
    }

    return dp[0][n-1][1];
}
```

### The base case initialization

```
dp[i][i][1] = 1  if s[i] == 'T'       (a lone 'T' evaluates to True in 1 way)
dp[i][i][0] = 1  if s[i] == 'F'       (a lone 'F' evaluates to False in 1 way)
all other single-operand cells stay 0
```

This is the table form of the recursion's `if(i == j)` case. (The double loop that hunts for `i == j` can simply be a single loop over `i`.)

### Loop order

`dp[i][j]` depends on:

```
dp[i][ind - 1]    → same row, smaller column      (left part)
dp[ind + 1][j]    → LARGER row, same column       (right part)
```

So `i` runs from `n-1` **down** to `0`, and `j` runs **up** from `i + 1` to `n - 1`, exactly like the other interval DP problems. Both dependencies are filled before they are needed.

### The `j = i + 1` start and the cells that "don't matter"

- `j` starts at `i + 1` because the `i == j` cells were already filled by the base-case loop.
- The loops also visit pairs `(i, j)` where `i` or `j` lands on an **operator**. Those cells are meaningless, but they are never read by any valid (operand-to-operand) cell, so they are harmless. They only cost some extra time.

### Why it is safe from overflow here

`ways` is reduced `% MOD` **after every addition**, so each stored value is below `MOD` (fits in `int`) and every product `LT * RT` is below about `10¹⁸` (fits in `long long`).

### Complexity

| | Complexity | Reason |
|---|---|---|
| **Time** | `O(n³)` | `n²` cells × 2 truth values × `O(n)` operators |
| **Space** | `O(n²)` | `n × n × 2` table |

---

## 8. Story Points

---

**Story Point 1: "Pick the LAST operator, and the two sides become independent"**

The root operator combines two sub-expressions that were parenthesized separately. This is the same pivot idea as Burst Balloons (last balloon) and Matrix Chain Multiplication (last multiplication).

---

**Story Point 2: "Each parenthesization has exactly one root, so summing over roots never double counts"**

Different root operators correspond to different parenthesizations, so the counts are simply added.

---

**Story Point 3: "Count True and False for every range"**

An operator's output depends on both operand values, so each subproblem must provide both counts. That is why the state has the extra `isTrue` dimension of size 2.

---

**Story Point 4: "Multiply for combinations, add for choices"**

`LT · RT` is the number of ways to pair a left parenthesization with a right one; summing the truth-table rows and the root choices gives the total.

---

**Story Point 5: "Step by 2 because operands and operators alternate"**

Roots can only be operators, which sit at `i + 1, i + 3, ...`.

---

**Story Point 6: "Reduce modulo MOD before storing or returning"**

Counts grow like Catalan numbers. Reduce after every addition (as the tabulation does) so values fit in an `int` and products fit in a `long long`.

---

## 9. Complexity Summary

| Approach | Time | Space |
|---|---|---|
| Recursion | exponential | `O(n)` stack |
| Memoization | `O(n³)` | `O(n²)` + stack |
| Tabulation | `O(n³)` | `O(n²)` |

---

## 10. Interval DP Family

| Problem | State | Pivot (the last operation) | Combine |
|---|---|---|---|
| Burst Balloons | balloons `i..j` | last balloon burst | `max` |
| Min Cost to Cut a Stick | cuts `i..j` | first cut on the piece | `min` |
| Matrix Chain Multiplication | matrices `i..j` | last multiplication | `min` |
| **Boolean Evaluation** | `s[i..j]` plus a wanted truth value | **last operator evaluated** | **sum of products** |

All of them: range state, try every pivot, combine the independent left and right subresults. Here the "subresult" is a pair of counts (True, False), and the combination follows the truth table of the pivot operator.
