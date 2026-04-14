# Competitive Programming Roadmap
## Codeforces par Expert (1600+) Kaise Bane — Complete Guide in Hinglish

> **Source**: cp-algorithms.com ke saare topics cover kiye hain
> **Target**: Codeforces Expert (1600–1899 rating)
> **Estimated Time**: 10–14 months (2–3 hrs/day)

---

## Codeforces Rating System

| Rating | Title | Color |
|--------|-------|-------|
| < 1200 | Newbie | Grey |
| 1200–1399 | Pupil | Green |
| 1400–1599 | Specialist | Cyan |
| **1600–1899** | **Expert** | **Blue** ← hamaara target |
| 1900–2099 | Candidate Master | Purple |
| 2100+ | Master / Grandmaster | Orange / Red |

---

## Journey Overview

```
Phase 0  →  Phase 1  →  Phase 2  →  Phase 3  →  Phase 4
Foundation  Newbie→Pupil  Pupil→Spec  Spec→Expert  Expert+
(4-6 wks)   (6-10 wks)   (10-16 wks) (16-24 wks)  (ongoing)
  800          1200         1600         1900+
```

---

---

# PHASE 0 — Foundation
## Duration: 4–6 weeks | Rating: 0 → 800

> "Seedha DSU mat seekhna — pehle C++ aur basic math solid karo."

---

### 0.1 C++ Basics + Fast I/O

**Kya hai**: CP mein C++ sabse fast language hai. Java/Python bahut slow hai for competitive purposes.

**Kyun important hai**: C++ ke bina aap Codeforces par TLE (Time Limit Exceeded) kha kar haarte rahoge. STL ke bina toh manually sab implement karna padega — ek ghante ka kaam char ghante mein hoga.

**Topics**:
- Data types: `int`, `long long`, `double`, `__int128`, `string`
- Loops, conditions, functions
- References (`&`), basic pointers
- `#include <bits/stdc++.h>` — sabse common CP header
- Fast I/O template:
  ```cpp
  ios::sync_with_stdio(false);
  cin.tie(NULL);
  ```

**Common Macros**:
```cpp
#define ll long long
#define pb push_back
#define mp make_pair
#define all(v) v.begin(), v.end()
#define F first
#define S second
const int MOD = 1e9 + 7;
const int INF = 1e9;
```

**Practice**: LeetCode Easy / Codeforces 800-rated problems (10–20 problems)

---

### 0.2 STL (Standard Template Library) — Aapka Toolkit

**Kya hai**: STL ek built-in library hai C++ mein — ready-made data structures aur algorithms.

**Kyun important hai**: `vector`, `map`, `set`, `priority_queue` — inke bina every contest mein time waste hoga manually implement karte karte.

**Must-Know Containers**:

| Container | Time Complexity | Kab Use Karo |
|-----------|----------------|--------------|
| `vector<int>` | O(1) push_back | Dynamic array |
| `pair<int,int>` | O(1) | 2 values ek saath |
| `map<int,int>` | O(log n) | Key-value, sorted |
| `unordered_map<int,int>` | O(1) avg | Hash-based fast lookup |
| `set<int>` | O(log n) | Unique sorted elements |
| `multiset<int>` | O(log n) | Sorted with duplicates |
| `priority_queue<int>` | O(log n) | Max heap (default) |
| `stack<int>` | O(1) | LIFO |
| `queue<int>` | O(1) | FIFO |
| `deque<int>` | O(1) | Double-ended queue |

**Must-Know Algorithms**:
```cpp
sort(v.begin(), v.end());           // ascending sort
sort(v.begin(), v.end(), greater<int>()); // descending
reverse(v.begin(), v.end());
binary_search(v.begin(), v.end(), x);
lower_bound(v.begin(), v.end(), x); // first >= x
upper_bound(v.begin(), v.end(), x); // first > x
unique(v.begin(), v.end());         // remove consecutive duplicates
__gcd(a, b);                        // GCD
accumulate(v.begin(), v.end(), 0);  // sum
next_permutation(v.begin(), v.end());
```

**Practice**: 15–25 problems (STL heavily use karne waale)

---

### 0.3 Basic Mathematics

**Kya hai**: Number theory ka foundation.

**Kyun important hai**: "Answer mod 10^9+7 print karo" — yeh CP ka sabse common line hai. Agar modular arithmetic nahi pata, toh answer galat aayega. GCD ke bina graph aur math problems mushkil hain.

**Topics**:
- Modular arithmetic: `(a + b) % MOD`, overflow se bachne ke tricks
- GCD/LCM: `__gcd(a, b)`, `lcm(a,b) = a/gcd(a,b)*b`
- Prime check: Trial division O(sqrt(N))
- Factorials, basic nCr concept

---

### Phase 0 Daily Schedule

```
Weekdays:
  1 hr   — Theory (C++, STL padhna, implement karna)
  1.5 hr — Codeforces 800-1000 rated problems solve karna

Weekend:
  4 hrs  — Consolidated practice
```

**Codeforces Target**: 800–1000 rated problems (Div3/Div4 A problems)

---

---

# PHASE 1 — Newbie → Pupil
## Duration: 6–10 weeks | Rating: 800 → 1200

> "Yahan se actual algorithms start hote hain."

---

### 1.1 Binary Exponentiation (Fast Power)
**cp-algorithms.com**: [Algebra → Binary Exponentiation]
**Difficulty**: ⭐ Easy | **Priority**: CRITICAL

**Kya hai**: `a^b mod p` ko O(log b) mein calculate karna.

**Kyun important hai**: Agar b = 10^18 ho, toh naive loop TLE dega. Fast power se O(log b) mein kaam hota hai. Almost har math problem mein yeh chahiye hota hai.

**Idea**:
```
a^b = (a^(b/2))^2        agar b even ho
a^b = a * (a^(b-1))      agar b odd ho
```

**Implementation**:
```cpp
long long power(long long base, long long exp, long long mod) {
    long long result = 1;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) result = result * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return result;
}
```

**Practice**: 10–15 problems

**CF Problems (solve karo):**
1. [CF 1A — Theatre Square](https://codeforces.com/problemset/problem/1/A) (800) — basic math + overflow
2. [CF 1033D — Divisors](https://codeforces.com/problemset/problem/1033/D) (1600) — fast power needed
3. [CF 1422C — Bargain](https://codeforces.com/problemset/problem/1422/C) (1600) — powers of 10 mod p
4. [CF 1225C — p-binary](https://codeforces.com/problemset/problem/1225/C) (1600) — powers of 2
5. [CF 300C — Beautiful Numbers](https://codeforces.com/problemset/problem/300/C) (1600) — modular arithmetic
6. [CSES 1095 — Fibonacci Numbers](https://cses.fi/problemset/task/1095) — matrix exponentiation

---

### 1.2 GCD, Extended GCD, Linear Diophantine Equations
**cp-algorithms.com**: [Algebra → GCD, Extended GCD, Linear Diophantine]
**Difficulty**: ⭐⭐ Easy-Medium | **Priority**: CRITICAL

**Kya hai**:
- GCD: Euclidean Algorithm — `gcd(a, b) = gcd(b, a % b)`
- Extended GCD: `ax + by = gcd(a, b)` ke liye x, y nikalna
- Linear Diophantine: `ax + by = c` ka integer solution

**Kyun important hai**: Extended GCD se modular inverse nikalte hain. Linear Diophantine equations bahut saare problems mein aate hain.

**Key fact**: `ax + by = c` ka integer solution exist karta hai **iff** `gcd(a, b) | c`

**Practice**: 10–15 problems

**CF Problems (solve karo):**
1. [CF 1294C — Product of Three Numbers](https://codeforces.com/problemset/problem/1294/C) (1400) — factorization
2. [CF 2B — The Least Round Way](https://codeforces.com/problemset/problem/2/B) (1500) — prime factorization
3. [CF 1114C — Trailing Loves](https://codeforces.com/problemset/problem/1114/C) (1600) — prime factorization
4. [CSES 1081 — Common Divisors](https://cses.fi/problemset/task/1081) — GCD queries
5. [CF 1033B — Creating the Contest](https://codeforces.com/problemset/problem/1033/B) (1100) — GCD logic
6. [CF 1249C — Spanning Tree for a Brick](https://codeforces.com/problemset/problem/1249/C) (1900) — GCD application

---

### 1.3 Fibonacci Numbers
**cp-algorithms.com**: [Algebra → Fibonacci Numbers]
**Difficulty**: ⭐ Easy | **Priority**: Medium

**Kya hai**: 0, 1, 1, 2, 3, 5, 8, 13, 21... — Fibonacci sequence.

**Kyun important hai**: Matrix exponentiation se N-th Fibonacci O(log N) mein nikalta hai. DP problems mein foundation hai. Pisano period bhi important concept hai.

**Key properties**: `F(n) = F(n-1) + F(n-2)`, matrix form, Binet's formula

**CF Problems (solve karo):**
1. [CSES 1095 — Fibonacci Numbers](https://cses.fi/problemset/task/1095) — N-th Fibonacci, N upto 10^18 (matrix exp)
2. [CF 446C — DZY Loves Fibonacci Numbers](https://codeforces.com/problemset/problem/446/C) (1800) — Fibonacci-like sequences
3. [CF 226E — Noble Knight's Path](https://codeforces.com/problemset/problem/226/E) (2400) — Fibonacci + Zeckendorf
4. [CF 1543C — Need for Pink Slips](https://codeforces.com/problemset/problem/1543/C) (1500) — recursive thinking
5. [CF 392C — Yet Another Number Sequence](https://codeforces.com/problemset/problem/392/C) (1700) — matrix exp Fibonacci variant

---

### 1.4 Sieve of Eratosthenes
**cp-algorithms.com**: [Algebra → Sieve of Eratosthenes, Linear Sieve]
**Difficulty**: ⭐ Easy | **Priority**: CRITICAL

**Kya hai**: Ek baar mein sabhi prime numbers 1 to N tak nikalna.

**Kyun important hai**: "Sabhi primes upto 10^7 chahiye" — Trial division O(sqrt(N)) per query bahut slow hai. Sieve O(N log log N) mein ek baar sab calculate karta hai.

**Standard Sieve**:
```cpp
vector<bool> is_prime(N+1, true);
is_prime[0] = is_prime[1] = false;
for (int i = 2; i * i <= N; i++) {
    if (is_prime[i]) {
        for (int j = i*i; j <= N; j += i)
            is_prime[j] = false;
    }
}
```

**Linear Sieve**: O(N) time — aur smallest prime factor bhi milta hai

**Practice**: 12–18 problems

**CF Problems (solve karo):**
1. [CF 230B — T-Primes](https://codeforces.com/problemset/problem/230/B) (1300) — classic sieve, check if perfect square of prime
2. [CF 26A — Almost Prime](https://codeforces.com/problemset/problem/26/A) (1200) — exactly 2 prime factors
3. [CSES 1183 — Counting Divisors](https://cses.fi/problemset/task/1183) — count divisors for many numbers
4. [CF 1114C — Trailing Loves](https://codeforces.com/problemset/problem/1114/C) (1600) — prime factorization + sieve
5. [CF 938E — Max GCD](https://codeforces.com/problemset/problem/938/E) (2000) — prime sieve + GCD
6. [CF 1033A — King of Thieves](https://codeforces.com/problemset/problem/1033/A) (900) — simple warm-up
7. [CF 762B — USB Codeforces](https://codeforces.com/problemset/problem/762/B) (1400) — number properties

---

### 1.5 BFS (Breadth First Search)
**cp-algorithms.com**: [Graphs → BFS]
**Difficulty**: ⭐⭐ Easy-Medium | **Priority**: CRITICAL

**Kya hai**: Graph ko level-by-level traverse karna — queue use karke.

**Kyun important hai**: Unweighted graph mein **shortest path** nikalna = BFS. "Minimum steps mein X se Y tak pahuncho" — yeh BFS hai.

**Template**:
```cpp
vector<int> dist(n, -1);
queue<int> q;
q.push(src);
dist[src] = 0;
while (!q.empty()) {
    int u = q.front(); q.pop();
    for (int v : adj[u]) {
        if (dist[v] == -1) {
            dist[v] = dist[u] + 1;
            q.push(v);
        }
    }
}
```

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1192 — Counting Rooms](https://cses.fi/problemset/task/1192) — BFS/DFS flood fill on grid
2. [CSES 1193 — Labyrinth](https://cses.fi/problemset/task/1193) — BFS shortest path grid
3. [CSES 1195 — Message Route](https://cses.fi/problemset/task/1195) — BFS path reconstruction
4. [CF 242C — King's Path](https://codeforces.com/problemset/problem/242/C) (1500) — BFS on infinite grid
5. [CF 329B — Biridian Forest](https://codeforces.com/problemset/problem/329/B) (1200) — multi-source BFS
6. [CF 1051C — Vasya and Multiset](https://codeforces.com/problemset/problem/1051/C) (1500) — BFS + logic
7. [CF 1215D — BFS](https://codeforces.com/problemset/problem/1215/D) (1400) — count distinct BFS orderings
8. [CF 1063B — Elections](https://codeforces.com/problemset/problem/1063/B) (1400) — BFS application

---

### 1.6 DFS (Depth First Search)
**cp-algorithms.com**: [Graphs → DFS]
**Difficulty**: ⭐⭐ Easy-Medium | **Priority**: CRITICAL

**Kya hai**: Graph ko depth-first traverse karna — stack/recursion use karke.

**Kyun important hai**: Connected components dhundna, cycle detect karna, tree problems — sab DFS se hota hai.

**Applications**:
- Connected components count
- Cycle detection
- Tree diameter, tree DP
- Topological sort (modified DFS)

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1192 — Counting Rooms](https://cses.fi/problemset/task/1192) — DFS/BFS flood fill
2. [CSES 1196 — Building Teams](https://cses.fi/problemset/task/1196) — bipartite check via DFS
3. [CSES 1669 — Round Trip II](https://cses.fi/problemset/task/1669) — find cycle in directed graph (DFS)
4. [CF 510C — Fox And Names](https://codeforces.com/problemset/problem/510/C) (1700) — topo sort / DFS
5. [CF 1033E — Hidden Bipartiteness](https://codeforces.com/problemset/problem/1033/E) (1600) — DFS on tree
6. [CF 580C — Kefa and Park](https://codeforces.com/problemset/problem/580/C) (1500) — DFS on tree
7. [CF 1292B — Ternary String](https://codeforces.com/problemset/problem/1292/B) (1300) — DFS thinking

---

### 1.7 Binary Search
**cp-algorithms.com**: [Numerical Methods → Binary Search]
**Difficulty**: ⭐ Easy | **Priority**: CRITICAL

**Kya hai**: Sorted array mein O(log N) mein element dhundna.

**Kyun important hai**: "Binary search on answer" — ek bahut powerful technique hai. "Kya X possible hai?" type questions mein answer par binary search karo.

**Binary Search on Answer pattern**:
```cpp
// "minimum X such that check(X) = true" dhundna
long long lo = 0, hi = 1e18;
while (lo < hi) {
    long long mid = lo + (hi - lo) / 2;
    if (check(mid)) hi = mid;
    else lo = mid + 1;
}
// answer = lo
```

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1085 — Array Division](https://cses.fi/problemset/task/1085) — binary search on answer
2. [CSES 1086 — Factory Machines](https://cses.fi/problemset/task/1086) — binary search on answer
3. [CSES 1091 — Concert Tickets](https://cses.fi/problemset/task/1091) — binary search + multiset
4. [CF 702C — Cellular Network](https://codeforces.com/problemset/problem/702/C) (1400) — binary search
5. [CF 460C — Present](https://codeforces.com/problemset/problem/460/C) (1700) — binary search + bitwise OR
6. [CF 1029B — Creating the Contest](https://codeforces.com/problemset/problem/1029/B) (1100) — greedy + binary search thinking
7. [CF 1201C — Maximum Median](https://codeforces.com/problemset/problem/1201/C) (1600) — binary search on answer
8. [CF 1030C — Vasya and Golden Ticket](https://codeforces.com/problemset/problem/1030/C) (1100) — greedy

---

### 1.8 Basic Dynamic Programming
**cp-algorithms.com**: [DP → Introduction, Knapsack]
**Difficulty**: ⭐⭐⭐ Medium | **Priority**: CRITICAL

**Kya hai**: "Overlapping subproblems" wale problems ko memoization/tabulation se solve karna.

**Kyun important hai**: DP CP ka sabse important topic hai. Rating 1200 ke baad DP ke bina koi kaam nahi.

**Classic Problems**:

| Problem | State | Transition |
|---------|-------|------------|
| Fibonacci | `dp[i]` | `dp[i] = dp[i-1] + dp[i-2]` |
| 0/1 Knapsack | `dp[i][w]` | include ya exclude item i |
| Coin Change | `dp[amount]` | min coins to make amount |
| LCS | `dp[i][j]` | LCS of first i, j chars |
| Grid paths | `dp[i][j]` | paths from (0,0) to (i,j) |

**DP Steps**:
1. State define karo — kya store karna hai?
2. Base cases set karo
3. Transition write karo — current state previous se kaise aata hai?
4. Answer kahan hai?

**Practice**: 25–35 problems

**CF Problems (solve karo):**
1. [CSES 1636 — Coin Combinations I](https://cses.fi/problemset/task/1636) — unbounded knapsack
2. [CSES 1637 — Coin Combinations II](https://cses.fi/problemset/task/1637) — ordered coin combinations
3. [CSES 1158 — Book Shop](https://cses.fi/problemset/task/1158) — 0/1 Knapsack
4. [CSES 1639 — Edit Distance](https://cses.fi/problemset/task/1639) — classic LCS/edit distance DP
5. [CSES 1144 — Maximum Subarray Sum](https://cses.fi/problemset/task/1144) — Kadane's algorithm
6. [CF 189A — Cut Ribbon](https://codeforces.com/problemset/problem/189/A) (1400) — unbounded knapsack
7. [CF 455A — Boredom](https://codeforces.com/problemset/problem/455/A) (1500) — DP on array
8. [CF 1051D — Bicolorings](https://codeforces.com/problemset/problem/1051/D) (1400) — DP counting
9. [CF 1033D — Divisors](https://codeforces.com/problemset/problem/1033/D) (1600) — DP + counting

---

### 1.9 String Hashing + Rabin-Karp
**cp-algorithms.com**: [Strings → String Hashing, Rabin-Karp]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**: String ko ek number mein convert karna (hash) taaki comparison O(1) ho.

**Kyun important hai**: "Kya substring A equal hai substring B se?" — naive comparison O(N) hai. Hash se O(1) mein check hota hai.

**Polynomial Rolling Hash**:
```
hash(s) = s[0]*p^0 + s[1]*p^1 + ... + s[n-1]*p^(n-1)  (mod M)
```

**Double Hashing** use karo — collision probability near-zero ho jati hai.

**Rabin-Karp**: Pattern matching O(N+M) average, uses rolling hash.

**Practice**: 12–15 problems

**CF Problems (solve karo):**
1. [CF 271D — Good Substrings](https://codeforces.com/problemset/problem/271/D) (1800) — classic string hashing
2. [CF 1033F — Cram Time](https://codeforces.com/problemset/problem/1033/F) (1600) — string comparison
3. [CF 1200E — Compress Words](https://codeforces.com/problemset/problem/1200/E) (1900) — hashing for string merging
4. [CSES 1753 — String Matching](https://cses.fi/problemset/task/1753) — pattern matching (hashing or KMP)
5. [CF 1535E — Gold Coins](https://codeforces.com/problemset/problem/1535/E) (1600) — substring hashing
6. [CF 954F — Runner's Warm-up](https://codeforces.com/problemset/problem/954/F) (2200) — hashing + palindrome

---

### Phase 1 Daily Schedule

```
Weekdays (2–3 hrs):
  30 min — Theory + cp-algorithms padhna
  1.5–2 hr — 2–3 problems solve karna

Weekend (5–7 hrs total):
  Div3/Div4 contest participate karo
  Upsolvinge — jo nahi hua woh usi din karo

Weekly Goal: 15–20 problems
```

**Contest Strategy**:
- Div3 aur Div4 participate karo
- Pehle 20 min mein A aur B target karo
- Wrong answer se penalty lagti hai — sochke submit karo
- **Upsolving sabse important hai** — har missed problem ek lesson hai

---

---

# PHASE 2 — Pupil → Specialist
## Duration: 10–16 weeks | Rating: 1200 → 1600

> "Ab standard algorithms aate hain — yahan competition serious hota hai."

---

### 2.1 Euler's Totient Function + Divisors
**cp-algorithms.com**: [Algebra → Euler's Totient, Number of Divisors]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**:
- `phi(n)` = 1 to n mein kitne numbers n ke saath coprime hain
- Number of divisors, Sum of divisors

**Kyun important hai**: Fermat's little theorem — `a^(p-1) ≡ 1 (mod p)` — isse modular inverse nikalte hain. Multiplicative functions, divisor sum problems mein bahut use hota hai.

**Key formulas**:
```
phi(p) = p - 1                    (p prime)
phi(p^k) = p^(k-1) * (p-1)
phi(mn) = phi(m)*phi(n)           (if gcd(m,n)=1)
d(n) = (e1+1)(e2+1)...(ek+1)     (n = p1^e1 * p2^e2 * ... pk^ek)
```

**CF Problems (solve karo):**
1. [CF 776E — The Holmes Children](https://codeforces.com/problemset/problem/776/E) (1600) — Euler's totient chain
2. [CF 906D — Power Tower](https://codeforces.com/problemset/problem/906/D) (2000) — Euler's theorem for towers
3. [CSES 1713 — Counting Divisors](https://cses.fi/problemset/task/1713) — count divisors for array
4. [CF 1474E — What Is It](https://codeforces.com/problemset/problem/1474/E) (2200) — divisor properties
5. [CF 383E — Vowels](https://codeforces.com/problemset/problem/383/E) (1800) — counting with totient

---

### 2.2 Modular Inverse
**cp-algorithms.com**: [Algebra → Modular Inverse]
**Difficulty**: ⭐⭐ Medium | **Priority**: CRITICAL

**Kya hai**: `a^(-1) mod p` nikalna — jaise division mod p mein.

**Kyun important hai**: `(a / b) mod p` seedha nahi hota. Isliye `a * b^(-1) mod p` use karte hain. nCr mod p ke liye essential hai.

**Methods**:
```cpp
// Method 1: Fermat's little theorem (prime modulus ke liye)
long long inv = power(a, MOD - 2, MOD);

// Method 2: Extended GCD (general)
// ax ≡ 1 (mod m) => x = modular inverse
```

**CF Problems (solve karo):**
1. [CSES 1079 — Binomial Coefficients](https://cses.fi/problemset/task/1079) — nCr mod p, needs inverse
2. [CF 1514C — Product 1 Modulo N](https://codeforces.com/problemset/problem/1514/C) (1600) — modular inverse
3. [CF 1696E — Placing Jinas](https://codeforces.com/problemset/problem/1696/E) (1700) — nCr mod p
4. [CF 1294C — Product of Three Numbers](https://codeforces.com/problemset/problem/1294/C) (1400) — modular logic
5. [CF 1549E — The Three Little Pigs](https://codeforces.com/problemset/problem/1549/E) (1700) — precompute factorials + inverse

---

### 2.3 Chinese Remainder Theorem (CRT)
**cp-algorithms.com**: [Algebra → CRT, Garner's Algorithm]
**Difficulty**: ⭐⭐⭐ Medium | **Priority**: Medium

**Kya hai**: System of congruences solve karna:
```
x ≡ a1 (mod m1)
x ≡ a2 (mod m2)
...
```

**Kyun important hai**: Competitive problems mein kabhi kabhi multiple modular conditions ek saath aati hain. CRT ka unique solution milta hai agar m1, m2, ... coprime hain.

**CF Problems (solve karo):**
1. [CF 1350D — Orac and Medians](https://codeforces.com/problemset/problem/1350/D) (1900) — modular system
2. [CF 582C — Superior Periodic](https://codeforces.com/problemset/problem/582/C) (2000) — CRT
3. [CF 906B — Sereja and Suffixes](https://codeforces.com/problemset/problem/906/B) (1300) — modular
4. [CF 1428E — Carrots for Rabbits](https://codeforces.com/problemset/problem/1428/E) (2200) — modular system
5. [CF 7C — Line to Cashier](https://codeforces.com/problemset/problem/7/C) (1700) — modular arithmetic

---

### 2.4 Integer Factorization + Primality Tests
**cp-algorithms.com**: [Algebra → Integer Factorization, Primality Tests]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Kya hai**:
- Trial division: O(sqrt(N)) per number
- Pollard's Rho: O(N^(1/4)) — fast factorization for large numbers
- Miller-Rabin: Probabilistic primality test O(k log^2 N)

**Kyun important hai**: Large numbers (10^18) ke factorization ke liye trial division TLE dega. Pollard's Rho aur Miller-Rabin advanced problems mein use hota hai.

**CF Problems (solve karo):**
1. [CF 1033B — Creating the Contest](https://codeforces.com/problemset/problem/1033/B) (1100) — basic factorization
2. [CF 1294B — Lucky?](https://codeforces.com/problemset/problem/1294/B) (900) — digit sum check
3. [CF 1228D — Complete Tripartite](https://codeforces.com/problemset/problem/1228/D) (1800) — factorization
4. [CF 1458B — Jumbo Extra Cheese](https://codeforces.com/problemset/problem/1458/B) (1400) — prime factorization
5. [CF 665F — Four Divisors](https://codeforces.com/problemset/problem/665/F) (2000) — factorization + sieve
6. [CF 1572C — Paint the Fence](https://codeforces.com/problemset/problem/1572/C) (1700) — factorization

---

### 2.5 Disjoint Set Union (DSU / Union-Find)
**cp-algorithms.com**: [Data Structures → DSU]
**Difficulty**: ⭐⭐ Medium | **Priority**: CRITICAL

**Kya hai**: Groups/components track karna — "kya A aur B same group mein hain?"

**Kyun important hai**: Kruskal's MST, dynamic connectivity, aur bahut saare graph problems mein DSU essential hai. Path compression + union by rank se near O(1) per operation milta hai.

**Template**:
```cpp
int parent[N], rank[N];

int find(int x) {
    if (parent[x] != x)
        parent[x] = find(parent[x]); // path compression
    return parent[x];
}

void unite(int a, int b) {
    a = find(a); b = find(b);
    if (a == b) return;
    if (rank[a] < rank[b]) swap(a, b);
    parent[b] = a;
    if (rank[a] == rank[b]) rank[a]++;
}
```

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1084 — Two Sets](https://cses.fi/problemset/task/1084) — basic DSU
2. [CSES 1194 — Building Roads](https://cses.fi/problemset/task/1194) — DSU to find components
3. [CF 722C — Destroying Array](https://codeforces.com/problemset/problem/722/C) (1600) — offline DSU (reverse order)
4. [CF 566D — Restructuring Company](https://codeforces.com/problemset/problem/566/D) (1800) — DSU with extra info
5. [CF 1559D — Mocha and Diana](https://codeforces.com/problemset/problem/1559/D) (1700) — DSU on two graphs
6. [CF 1213G — Distinctification](https://codeforces.com/problemset/problem/1213/G) (2500) — DSU on tree
7. [CF 1033C — Permutation Game](https://codeforces.com/problemset/problem/1033/C) (1800) — graph components

---

### 2.6 Fenwick Tree (Binary Indexed Tree / BIT)
**cp-algorithms.com**: [Data Structures → Fenwick Tree]
**Difficulty**: ⭐⭐⭐ Medium-Hard | **Priority**: CRITICAL

**Kya hai**: Point update + Range sum query — O(log N) dono operations mein.

**Kyun important hai**: "Index i par value add karo, aur range [l, r] ka sum nikalo" — yeh pattern bahut common hai. Segment Tree se implement karna easy hai BIT.

**Template**:
```cpp
int bit[N];

void update(int i, int val) {
    for (; i < N; i += i & (-i))
        bit[i] += val;
}

int query(int i) {
    int sum = 0;
    for (; i > 0; i -= i & (-i))
        sum += bit[i];
    return sum;
}

// Range sum [l, r]
int range_query(int l, int r) {
    return query(r) - query(l - 1);
}
```

**Practice**: 20–25 problems

**CF Problems (solve karo):**
1. [CSES 1217 — Collecting Numbers](https://cses.fi/problemset/task/1217) — BIT for counting
2. [CSES 1218 — Collecting Numbers II](https://cses.fi/problemset/task/1218) — BIT with updates
3. [CF 459D — Pashmak and Parmida's Problem](https://codeforces.com/problemset/problem/459/D) (1800) — BIT + LIS
4. [CF 380C — Sereja and Brackets](https://codeforces.com/problemset/problem/380/C) (1800) — segtree/BIT
5. [CF 597C — Subsequences](https://codeforces.com/problemset/problem/597/C) (2000) — DP + BIT
6. [CF 1093G — Multidimensional Queries](https://codeforces.com/problemset/problem/1093/G) (2300) — BIT
7. [CF 1389F — Bicolored Segments](https://codeforces.com/problemset/problem/1389/F) (1900) — BIT + greedy

---

### 2.7 Segment Tree
**cp-algorithms.com**: [Data Structures → Segment Tree]
**Difficulty**: ⭐⭐⭐ Medium-Hard | **Priority**: CRITICAL

**Kya hai**: Range queries aur updates O(log N) mein — BIT se zyada powerful.

**Kyun important hai**: Range min/max query, range update — yeh BIT se nahi hota easily. Segment Tree CP ka ek core data structure hai. Div2 C/D problems mein bahut aata hai.

**Types**:
- Point update + Range query (sum, min, max)
- Range update + Point query
- Range update + Range query (lazy propagation — harder)

**Practice**: 25–30 problems — is topic mein sabse zyada practice lagti hai

**CF Problems (solve karo):**
1. [CSES 1741 — Sum Queries](https://cses.fi/problemset/task/1741) — range sum with updates
2. [CSES 1143 — Hotel Queries](https://cses.fi/problemset/task/1143) — binary search on segtree
3. [CSES 2206 — Subarray Sum Queries](https://cses.fi/problemset/task/2206) — segtree max prefix sum
4. [CF 380C — Sereja and Brackets](https://codeforces.com/problemset/problem/380/C) (1800) — segtree with merging
5. [CF 1234D — Distinct Characters Queries](https://codeforces.com/problemset/problem/1234/D) (1600) — segtree/sets
6. [CF 1409E — Two Small Strings](https://codeforces.com/problemset/problem/1409/E) (2000) — segtree
7. [CF 915E — Physical Education Lessons](https://codeforces.com/problemset/problem/915/E) (2100) — segtree + set
8. [CF 1515G — Phoenix and Egg](https://codeforces.com/problemset/problem/1515/G) (2200) — segtree lazy

---

### 2.8 Sparse Table (RMQ)
**cp-algorithms.com**: [Data Structures → Sparse Table]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**: Static array par Range Minimum/Maximum Query — O(1) query, O(N log N) preprocessing.

**Kyun important hai**: Agar array mein koi update nahi hai aur sirf range min/max chahiye, Sparse Table Segment Tree se faster hai.

**Key idea**: `st[i][j]` = minimum of 2^j elements starting at index i

**Practice**: 10–12 problems

**CF Problems (solve karo):**
1. [CSES 1737 — Range Minimum Queries](https://cses.fi/problemset/task/1737) — classic sparse table RMQ
2. [CF 1547F — Array Stabilization](https://codeforces.com/problemset/problem/1547/F) (1900) — sparse table
3. [CF 1312E — Array Shrinking](https://codeforces.com/problemset/problem/1312/E) (2000) — sparse table
4. [CF 1446C — Xor Tree](https://codeforces.com/problemset/problem/1446/C) (1900) — RMQ
5. [CF 1612F — Forgetting Things](https://codeforces.com/problemset/problem/1612/F) (2100) — sparse table
6. [CF 689E — Mike and Geometry Problem](https://codeforces.com/problemset/problem/689/E) (2000) — range queries

---

### 2.9 LIS — Longest Increasing Subsequence (O(N log N))
**cp-algorithms.com**: [DP → LIS]
**Difficulty**: ⭐⭐⭐ Medium-Hard | **Priority**: High

**Kya hai**: Array mein longest strictly increasing subsequence ka length nikalna.

**Kyun important hai**: LIS ek classic DP problem hai jo bahut saari variations mein aata hai — LDS, LNDS, patience sorting, etc. O(N^2) DP se O(N log N) mein improve karna seekhna zaroori hai.

**O(N log N) approach**: Binary search use karke maintain karo smallest tail element for each length.

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1145 — Increasing Subsequence](https://cses.fi/problemset/task/1145) — standard LIS
2. [CF 10D — LCIS](https://codeforces.com/problemset/problem/10/D) (1900) — Longest Common Increasing Subseq
3. [CF 340E — Iahub and Permutations](https://codeforces.com/problemset/problem/340/E) (2000) — LIS variant
4. [CF 1392F — Omkar and Landslide](https://codeforces.com/problemset/problem/1392/F) (2500) — LIS based
5. [CF 1526D — Kill Anton](https://codeforces.com/problemset/problem/1526/D) (2000) — counting inversions (LIS related)
6. [CF 1101D — GCD Counting](https://codeforces.com/problemset/problem/1101/D) (1900) — LIS on tree
7. [CF 660F — Bear and Bowling](https://codeforces.com/problemset/problem/660/F) (2600) — LIS + greedy (hard)

---

### 2.10 KMP Algorithm / Prefix Function
**cp-algorithms.com**: [Strings → Prefix Function / KMP]
**Difficulty**: ⭐⭐⭐ Medium-Hard | **Priority**: High

**Kya hai**: Pattern P text T mein kitni baar aata hai — O(N+M).

**Kyun important hai**: String hashing se bhi kaam chalta hai lekin KMP exact aur always correct hai. String ke period dhundne mein bhi use hota hai. Bahut saare string problems mein KMP ya Z-function required hai.

**Prefix function**: `pi[i]` = longest proper prefix of `s[0..i]` jo suffix bhi ho

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1753 — String Matching](https://cses.fi/problemset/task/1753) — pattern matching (KMP)
2. [CF 432D — Prefixes and Suffixes](https://codeforces.com/problemset/problem/432/D) (1900) — KMP prefix function
3. [CF 471D — MUH and Cube Walls](https://codeforces.com/problemset/problem/471/D) (1900) — KMP on 2D
4. [CF 126B — Password](https://codeforces.com/problemset/problem/126/B) (1800) — Z-function/KMP to find border
5. [CF 1200E — Compress Words](https://codeforces.com/problemset/problem/1200/E) (1900) — KMP for merging strings
6. [CF 1063F — String Journey](https://codeforces.com/problemset/problem/1063/F) (3100) — Z + KMP (very hard, stretch goal)

---

### 2.11 Z-Function
**cp-algorithms.com**: [Strings → Z-Function]
**Difficulty**: ⭐⭐⭐ Medium-Hard | **Priority**: High

**Kya hai**: `z[i]` = longest substring starting at i jo prefix se match kare.

**Kyun important hai**: KMP ka alternative — sometimes Z easier lagti hai implement karna. Dono same types of problems solve karte hain. Pattern match: `pattern + "$" + text` mein Z lao.

**Practice**: 12–15 problems

**CF Problems (solve karo):**
1. [CSES 1111 — String Similarity](https://cses.fi/problemset/task/1111) — Z-function direct application
2. [CF 126B — Password](https://codeforces.com/problemset/problem/126/B) (1800) — longest border using Z
3. [CF 432D — Prefixes and Suffixes](https://codeforces.com/problemset/problem/432/D) (1900) — Z + KMP
4. [CF 1063B — Elections](https://codeforces.com/problemset/problem/1063/B) (1400) — Z-function
5. [CF 1612D — X-Magic Pair](https://codeforces.com/problemset/problem/1612/D) (1700) — string period
6. [CF 1480D — Sage's Birthday](https://codeforces.com/problemset/problem/1480/D) (1600) — Z application

---

### 2.12 Dijkstra's Algorithm
**cp-algorithms.com**: [Graphs → Dijkstra]
**Difficulty**: ⭐⭐ Medium | **Priority**: CRITICAL

**Kya hai**: Non-negative weighted graph mein single source shortest path — O(E log V).

**Kyun important hai**: "Source se har node tak minimum distance?" = Dijkstra. CP mein sabse common shortest path algorithm hai.

**Template**:
```cpp
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
vector<int> dist(n, INF);
dist[src] = 0;
pq.push({0, src});
while (!pq.empty()) {
    auto [d, u] = pq.top(); pq.pop();
    if (d > dist[u]) continue;
    for (auto [w, v] : adj[u]) {
        if (dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            pq.push({dist[v], v});
        }
    }
}
```

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1671 — Shortest Routes I](https://cses.fi/problemset/task/1671) — Dijkstra direct
2. [CSES 1674 — Flight Discount](https://cses.fi/problemset/task/1674) — modified Dijkstra
3. [CSES 1202 — Investigation](https://cses.fi/problemset/task/1202) — Dijkstra + count paths
4. [CF 20C — Dijkstra?](https://codeforces.com/problemset/problem/20/C) (1900) — Dijkstra with path reconstruction
5. [CF 543B — Destroying Roads](https://codeforces.com/problemset/problem/543/B) (1900) — Dijkstra from multiple sources
6. [CF 1715D — 2-Coloring](https://codeforces.com/problemset/problem/1715/D) (1900) — Dijkstra + DP
7. [CF 787D — Legacy](https://codeforces.com/problemset/problem/787/D) (2300) — Dijkstra + segtree graph

---

### 2.13 Bellman-Ford + 0-1 BFS
**cp-algorithms.com**: [Graphs → Bellman-Ford, 0-1 BFS]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**:
- Bellman-Ford: Negative weights handle karta hai, O(VE)
- 0-1 BFS: Edge weights sirf 0 ya 1 ho toh O(V+E) — deque use karta hai

**Kyun important hai**: Dijkstra negative weights ke saath kaam nahi karta. Negative cycle detect karna bhi Bellman-Ford se hota hai.

**CF Problems (solve karo):**
1. [CSES 1673 — High Score](https://cses.fi/problemset/task/1673) — Bellman-Ford with max
2. [CSES 1676 — Cycle Finding](https://cses.fi/problemset/task/1676) — negative cycle detection
3. [CF 295B — Greg and Graph](https://codeforces.com/problemset/problem/295/B) (1700) — Floyd or Bellman-Ford
4. [CF 1551E — Fixed Points](https://codeforces.com/problemset/problem/1551/E) (2100) — 0-1 BFS variant
5. [CF 1392G — Omkar and Pies](https://codeforces.com/problemset/problem/1392/G) (2300) — 0-1 BFS
6. [CF 1163C — Balanced Team](https://codeforces.com/problemset/problem/1163/C) (1700) — 0-1 BFS trick

---

### 2.14 Floyd-Warshall
**cp-algorithms.com**: [Graphs → Floyd-Warshall]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Kya hai**: All-pairs shortest path — O(V^3).

**Kyun important hai**: Agar V ≤ 500 ho aur har pair ka shortest path chahiye, Floyd-Warshall simplest solution hai.

```cpp
for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
```

**CF Problems (solve karo):**
1. [CSES 1672 — Shortest Routes II](https://cses.fi/problemset/task/1672) — Floyd-Warshall direct
2. [CF 295B — Greg and Graph](https://codeforces.com/problemset/problem/295/B) (1700) — Floyd in order
3. [CF 1209G — Jordан Igors](https://codeforces.com/problemset/problem/1209/G) (2200) — all-pairs shortest path
4. [CF 1743F — Intersection and Union](https://codeforces.com/problemset/problem/1743/F) (2000) — transitive closure
5. [CF 500E — New Year Domino](https://codeforces.com/problemset/problem/500/E) (2200) — graph + DP

---

### 2.15 Bridges + Articulation Points
**cp-algorithms.com**: [Graphs → Bridges, Articulation Points]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**:
- Bridge: Jo edge hata do toh graph disconnect ho jaye
- Articulation Point: Jo vertex hata do toh graph disconnect ho jaye

**Kyun important hai**: Network reliability problems, critical infrastructure problems mein yeh concept directly use hota hai. DFS tree ki properties samajhna important hai.

**Algorithm**: Tarjan's DFS with `disc[]` aur `low[]` arrays — O(V+E)

**CF Problems (solve karo):**
1. [CSES 1704 — Road Reparation](https://cses.fi/problemset/task/1704) — bridges finding
2. [CF 1033C — Permutation Game](https://codeforces.com/problemset/problem/1033/C) (1800) — graph components
3. [CF 652E — Pursuit For Artifacts](https://codeforces.com/problemset/problem/652/E) (2000) — bridges + BFS
4. [CF 1012C — Hills](https://codeforces.com/problemset/problem/1012/C) (1900) — articulation points
5. [CF 732F — Tourist](https://codeforces.com/problemset/problem/732/F) (2100) — bridges + condensation
6. [CF 1391D — 505](https://codeforces.com/problemset/problem/1391/D) (1800) — graph connectivity

---

### 2.16 Strongly Connected Components (SCC)
**cp-algorithms.com**: [Graphs → SCC]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**: Directed graph mein groups jahan har node har doosre tak pahunch sake.

**Kyun important hai**: 2-SAT ke liye prerequisite hai. Condensation graph (DAG of SCCs) se complex directed graph problems solve hote hain.

**Algorithms**: Kosaraju's (2 DFS) ya Tarjan's (1 DFS)

**CF Problems (solve karo):**
1. [CSES 1750 — Planets and Kingdoms](https://cses.fi/problemset/task/1750) — SCC + condensation
2. [CF 427C — Checkposts](https://codeforces.com/problemset/problem/427/C) (1700) — classic SCC application
3. [CF 1325F — Ehab's Last Theorem](https://codeforces.com/problemset/problem/1325/F) (2400) — SCC on special graph
4. [CF 1137E — Train Car Selection](https://codeforces.com/problemset/problem/1137/E) (2000) — condensation + DP
5. [CF 869E — The Untended Antiquity](https://codeforces.com/problemset/problem/869/E) (2100) — SCC variant
6. [CF 1239D — Catfish Farm](https://codeforces.com/problemset/problem/1239/D) (1800) — directed graph

---

### 2.17 Minimum Spanning Tree (MST)
**cp-algorithms.com**: [Graphs → Kruskal's, Prim's]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**: Graph ke saare nodes ko minimum total weight se connect karna.

**Kruskal's** (better for sparse graphs):
```
Sort edges by weight → greedily pick edges with DSU
Time: O(E log E)
```

**Prim's** (better for dense graphs):
```
Dijkstra jaisi — min heap se greedily grow tree
Time: O(E log V)
```

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CSES 1675 — Road Reparation](https://cses.fi/problemset/task/1675) — MST Kruskal
2. [CF 160D — Edges in MST](https://codeforces.com/problemset/problem/160/D) (2200) — classify MST edges
3. [CF 1139C — Edgy Trees](https://codeforces.com/problemset/problem/1139/C) (1600) — MST + counting
4. [CF 1245D — Shichikuji and Power Grid](https://codeforces.com/problemset/problem/1245/D) (1600) — MST direct
5. [CF 1369E — DeadLee](https://codeforces.com/problemset/problem/1369/E) (1900) — MST + graph
6. [CF 1286D — Anu Has a Function](https://codeforces.com/problemset/problem/1286/D) (1700) — Prim's variant

---

### 2.18 Topological Sort
**cp-algorithms.com**: [Graphs → Topological Sort]
**Difficulty**: ⭐⭐ Medium | **Priority**: CRITICAL

**Kya hai**: DAG ke nodes ko aise order mein arrange karna ki har edge u→v mein u pehle aaye.

**Kyun important hai**: "Task dependency problems" — "A complete karne se pehle B chahiye" type problems. Kahn's algorithm (BFS-based) ya DFS-based dono kaam karte hain.

**Kahn's Algorithm** (BFS):
```
1. In-degree calculate karo sabka
2. In-degree 0 wale queue mein daalo
3. Queue se nikalo, neighbors ka in-degree ghato
4. In-degree 0 ho jaye toh queue mein daalo
```

**CF Problems (solve karo):**
1. [CSES 1679 — Course Schedule](https://cses.fi/problemset/task/1679) — topological sort
2. [CSES 1681 — Game Routes](https://cses.fi/problemset/task/1681) — count paths on DAG
3. [CSES 1684 — Longest Flight Route](https://cses.fi/problemset/task/1684) — DP on DAG
4. [CF 510C — Fox And Names](https://codeforces.com/problemset/problem/510/C) (1700) — topo sort from constraints
5. [CF 825E — Minimal Labels](https://codeforces.com/problemset/problem/825/E) (1900) — topo sort + greedy
6. [CF 1385E — Directing Edges](https://codeforces.com/problemset/problem/1385/E) (1800) — topo sort check
7. [CF 1144F — Graph Without Long Directed Paths](https://codeforces.com/problemset/problem/1144/F) (1800) — topo sort + coloring

---

### 2.19 Divide and Conquer DP
**cp-algorithms.com**: [DP → Divide and Conquer DP]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: Certain DP problems jahan optimal point monotone hoti hai, unhe O(N log N) mein solve karna.

**When applicable**: `dp[i][j]` depends on `dp[i-1][k]` aur optimal k monotone hai in j.

**CF Problems (solve karo):**
1. [CF 321E — Ciel and Gondolas](https://codeforces.com/problemset/problem/321/E) (2200) — D&C DP classic
2. [CF 311E — Biologist](https://codeforces.com/problemset/problem/311/E) (2200) — D&C DP
3. [CF 1527E — Partition into equal segments](https://codeforces.com/problemset/problem/1527/E) (2400) — D&C DP
4. [CF 1603E — A Perfect Problem](https://codeforces.com/problemset/problem/1603/E) (2000) — DP optimization
5. [CF 436E — Cardboard Banners](https://codeforces.com/problemset/problem/436/E) (2300) — D&C DP variant

---

### Phase 2 Daily Schedule

```
Weekdays (2.5–3.5 hrs):
  45 min  — Theory + implementation
  1.5–2 hr — 2–4 problems
  30 min  — Editorial review

Weekend (6–8 hrs total):
  Saturday: Div2 contest participate karo (A, B, C target)
  Sunday: Full upsolve session

Weekly Goal: 20–25 problems, 1–2 contests
```

**Contest Strategy**:
- Div2 mein participate karo
- C solve karna target karo
- Agar C nahi hua, upsolve zaroor karo
- Editorial pehle 30–45 min try karne ke baad padho
- Virtual contests karo (purane contests as timed practice)

---

---

# PHASE 3 — Specialist → Expert
## Duration: 16–24 weeks | Rating: 1600 → 1900

> "Ab heavy topics aate hain — yahan se implementation complexity bhi badhti hai."

---

### 3.1 Bit Manipulation + Submask Enumeration
**cp-algorithms.com**: [Algebra → Bit Manipulation, Submask Enumeration]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**: Bits pe operations — AND, OR, XOR, shifts.

**Kyun important hai**: Bitmask DP mein essential. Subset enumeration O(3^N) efficiently karna.

**Key tricks**:
```cpp
x & (x-1)    // lowest set bit remove karna
x & (-x)     // lowest set bit nikalna
__builtin_popcount(x)  // number of set bits
// Submask enumeration:
for (int mask = fullmask; mask > 0; mask = (mask-1) & fullmask) { ... }
```

**CF Problems (solve karo):**
1. [CF 1285D — Dr. Evil Underscores](https://codeforces.com/problemset/problem/1285/D) (1600) — XOR + bit divide
2. [CF 1363C — Game On Leaves](https://codeforces.com/problemset/problem/1363/C) (1500) — XOR game
3. [CSES 1640 — Elevator Rides](https://cses.fi/problemset/task/1640) — bitmask DP
4. [CF 1559E — Mocha and Stars](https://codeforces.com/problemset/problem/1559/E) (2000) — bitmask DP
5. [CF 1523E — Arranging The Sheep](https://codeforces.com/problemset/problem/1523/E) (1900) — bitmask
6. [CF 1344D — Wonderful Flavour](https://codeforces.com/problemset/problem/1344/D) (2000) — bitmask DP
7. [CF profile/1073E — Segment Sum](https://codeforces.com/problemset/problem/1073/E) (2100) — bitmask + digit DP

---

### 3.2 Gray Code + Balanced Ternary
**cp-algorithms.com**: [Algebra → Gray Code, Balanced Ternary]
**Difficulty**: ⭐⭐ Medium | **Priority**: Low-Medium

**Gray Code**: Consecutive numbers mein exactly 1 bit change
**Balanced Ternary**: Base-3 system with digits {-1, 0, 1}

**CF Problems (solve karo):**
1. [CF 421E — Online Meeting](https://codeforces.com/problemset/problem/421/E) (2000) — Gray code application
2. [CF 1286C — R2D2 and Droid Attack](https://codeforces.com/problemset/problem/1286/C) (1900) — bit enumeration
3. [CF 914E — Palindromes in a Tree](https://codeforces.com/problemset/problem/914/E) (2200) — XOR with bits

---

### 3.3 Garner's Algorithm
**cp-algorithms.com**: [Algebra → Garner's Algorithm]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: Multiple modular representations se original number reconstruct karna.

**Kyun important hai**: Jab answer bahut bada ho aur multiple moduli mein store karna pade. CRT ka practical implementation.

**CF Problems (solve karo):**
1. [CF 1236F — Alice and the Cactus](https://codeforces.com/problemset/problem/1236/F) (2100) — Garner's + CRT
2. [CF 1278F — Cards](https://codeforces.com/problemset/problem/1278/F) (2400) — Garner's algorithm
3. [CF 1514F — Unordered Meeting](https://codeforces.com/problemset/problem/1514/F) (2200) — CRT + Garner

---

### 3.4 Discrete Logarithm (Baby-Step Giant-Step)
**cp-algorithms.com**: [Algebra → Discrete Log]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: `a^x ≡ b (mod p)` mein x nikalna — O(sqrt(p))

**BSGS Algorithm**:
```
Baby steps: Precompute a^j for j = 0..sqrt(p)
Giant steps: Check if b * (a^(-ceil))^i is in baby steps table
```

**CF Problems (solve karo):**
1. [CF 1106F — Lunar New Year and a Recursive Sequence](https://codeforces.com/problemset/problem/1106/F) (2400) — discrete log
2. [CF 1010E — We Need More Homework](https://codeforces.com/problemset/problem/1010/E) (2200) — BSGS
3. [CF 1149E — Election Promises](https://codeforces.com/problemset/problem/1149/E) (2200) — discrete log application
4. [CF 1202E — You Need to Raise em All](https://codeforces.com/problemset/problem/1202/E) (2200) — BSGS + brute

---

### 3.5 Primitive Root
**cp-algorithms.com**: [Algebra → Primitive Root]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Low-Medium

**Kya hai**: `g^k` for k = 0..phi(n)-1 generates all coprime residues mod n.

**CF Problems (solve karo):**
1. [CF 776E — The Holmes Children](https://codeforces.com/problemset/problem/776/E) (1600) — primitive root properties
2. [CF 1283D — Christmas Trees](https://codeforces.com/problemset/problem/1283/D) (1800) — number theory
3. [CF 1106F — Lunar New Year](https://codeforces.com/problemset/problem/1106/F) (2400) — primitive root + BSGS

---

### 3.6 Factorial mod p + Montgomery Multiplication
**cp-algorithms.com**: [Algebra → Factorial mod p, Montgomery Multiplication]
**Difficulty**: ⭐⭐⭐⭐ Very Hard | **Priority**: Low

**Factorial mod p**: Wilson's theorem use karke — nCr mod p jab p small ho.
**Montgomery**: Fast modular multiplication using bit tricks.

**CF Problems (solve karo):**
1. [CF 1202E — You Need to Raise em All](https://codeforces.com/problemset/problem/1202/E) (2200) — factorial mod p
2. [CF 1263F — Economic Difficulties](https://codeforces.com/problemset/problem/1263/F) (2000) — combinatorics with factorial mod p
3. [CF 1091F — New Year and the Permutation Concatenation](https://codeforces.com/problemset/problem/1091/F) (1700) — factorial + DP

---

### 3.7 FFT (Fast Fourier Transform)
**cp-algorithms.com**: [Algebra → FFT, Operations on Polynomials]
**Difficulty**: ⭐⭐⭐⭐⭐ Very Hard | **Priority**: High (for 1900+)

**Kya hai**: Polynomial multiplication O(N log N) mein.

**Kyun important hai**: "Convolution" type problems — "kitne pairs hain jinka sum/product X hai?" 10^5 elements ke saath O(N^2) TLE deta hai, FFT O(N log N) mein karta hai.

**NTT (Number Theoretic Transform)**: FFT ka integer version, modular arithmetic ke saath.

**CF Problems (solve karo):**
1. [CSES 1146 — Signal Processing](https://cses.fi/problemset/task/1146) — FFT/NTT direct
2. [CF 632E — Thief in a Shop](https://codeforces.com/problemset/problem/632/E) (2200) — polynomial exp (FFT)
3. [CF 1219F — Maximum Sum of Digits](https://codeforces.com/problemset/problem/1219/F) (2300) — NTT
4. [CF 1096G — Lucky Tickets](https://codeforces.com/problemset/problem/1096/G) (2100) — FFT convolution
5. [CF 553E — Kyoya and Train](https://codeforces.com/problemset/problem/553/E) (2500) — FFT + DP
6. [CF 1603F — December's Drunken Monk](https://codeforces.com/problemset/problem/1603/F) (2400) — NTT

---

### 3.8 Min Stack / Min Queue
**cp-algorithms.com**: [Data Structures → Min Stack/Queue]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Kya hai**: Stack/Queue jo minimum element O(1) mein de.

**Kyun important hai**: Sliding window minimum problems mein use hota hai. Two stacks se queue banane ka trick — amortized O(1).

**CF Problems (solve karo):**
1. [CF 1547G — How Many Paths?](https://codeforces.com/problemset/problem/1547/G) (1900) — monotone queue
2. [CF 1514E — Baby Rooted Tree](https://codeforces.com/problemset/problem/1514/E) (2100) — min stack
3. [CF 1080F — Matching in Bipartite](https://codeforces.com/problemset/problem/1080/F) (2100) — queue trick
4. [CF 855C — Helga Hufflepuff's Cat](https://codeforces.com/problemset/problem/855/C) (2200) — sliding window min
5. [CF 372E — Drawing a Tree](https://codeforces.com/problemset/problem/372/E) (2400) — monotone stack/queue

---

### 3.9 Sqrt Decomposition
**cp-algorithms.com**: [Data Structures → Sqrt Decomposition]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Array ko sqrt(N) size ke blocks mein divide karo — O(sqrt(N)) per query.

**Kyun important hai**: Jab proper data structure implement karna mushkil lage ya offline ho, sqrt decomposition ek "lazy" solution hai jo often enough hota hai.

**Mo's Algorithm**: Offline range queries — O((N+Q) * sqrt(N))

**CF Problems (solve karo):**
1. [CF 86D — Vasya and Arrays](https://codeforces.com/problemset/problem/86/D) (2200) — sqrt decomp
2. [CF 1093G — Multidimensional Queries](https://codeforces.com/problemset/problem/1093/G) (2300) — sqrt decomp
3. [CF 940F — Machine Learning](https://codeforces.com/problemset/problem/940/F) (2600) — Mo's algorithm
4. [CF 375D — Tree and Queries](https://codeforces.com/problemset/problem/375/D) (2000) — Mo's on tree
5. [CF 617E — XOR and Favorite Number](https://codeforces.com/problemset/problem/617/E) (2100) — Mo's algorithm
6. [CF 1093H — Multidimensional Queries Hard](https://codeforces.com/problemset/problem/1093/H) (3000) — hard sqrt

---

### 3.10 Heavy-Light Decomposition (HLD)
**cp-algorithms.com**: [Graphs → HLD]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Tree ko "heavy paths" mein decompose karna, phir path queries O(log^2 N) mein.

**Kyun important hai**: "Tree mein path [u, v] par maximum edge weight kya hai?" — Segment Tree alone se nahi hota. HLD + Segment Tree se O(log^2 N) mein hota hai.

**Idea**:
- Har node se "heavy child" woh hai jisko subtree bada hai
- Saare heavy edges ek chain banate hain
- Har chain par Segment Tree — O(log N) chains per path

**Practice**: 20–25 problems (complex implementation hai)

**CF Problems (solve karo):**
1. [CSES 1687 — Company Queries II](https://cses.fi/problemset/task/1687) — LCA (warmup for HLD)
2. [CSES 1688 — Distance Queries](https://cses.fi/problemset/task/1688) — path queries on tree
3. [CF 343D — Water Tree](https://codeforces.com/problemset/problem/343/D) (2200) — HLD classic
4. [CF 600E — Lomsat Gelral](https://codeforces.com/problemset/problem/600/E) (2400) — HLD + small-to-large
5. [CF 1017E — The Supersonic Rocket](https://codeforces.com/problemset/problem/1017/E) (2200) — HLD
6. [CF 916E — Jamie and Tree](https://codeforces.com/problemset/problem/916/E) (2500) — HLD + segtree
7. [CF 1239E — Turtle](https://codeforces.com/problemset/problem/1239/E) (2100) — HLD + lazy segtree

---

### 3.11 Centroid Decomposition
**cp-algorithms.com**: [Graphs → Centroid Decomposition]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Tree ko centroids ke basis par decompose karna — "divide and conquer on trees".

**Kyun important hai**: "Tree mein kitne paths hain jinka sum exactly K hai?" type problems. Centroid se har path exactly ek baar process hota hai.

**Property**: Tree ka centroid hata do → koi component N/2 se bada nahi hoga → recursion depth O(log N)

**CF Problems (solve karo):**
1. [CF 342E — Xenia and Tree](https://codeforces.com/problemset/problem/342/E) (2500) — centroid decomp classic
2. [CF 609F — Frogs and Mosquitoes](https://codeforces.com/problemset/problem/609/F) (2600) — centroid + segment tree
3. [CF 1676H — Morning Jogging](https://codeforces.com/problemset/problem/1676/H) (2400) — centroid decomp
4. [CF 1000G — Two-Paths](https://codeforces.com/problemset/problem/1000/G) (2600) — centroid decomp
5. [CSES 2080 — Distance Queries on a Tree](https://cses.fi/problemset/task/2080) — centroid/HLD

---

### 3.12 Treap + Randomized Heap
**cp-algorithms.com**: [Data Structures → Treap, Randomized Heap]
**Difficulty**: ⭐⭐⭐⭐⭐ Very Hard | **Priority**: Medium

**Treap**: BST + Heap — random priorities se balanced rehta hai. Split aur merge O(log N).

**Implicit Treap**: Index as key — array operations (insert, delete, reverse segment) O(log N) mein.

**Randomized Heap (Leftist Heap)**: Merge-based heap — mergeable priority queues.

**CF Problems (solve karo):**
1. [CF 19E — Fairy](https://codeforces.com/problemset/problem/19/E) (2400) — treap
2. [CF 1515H — Phoenix and Bits](https://codeforces.com/problemset/problem/1515/H) (2700) — implicit treap
3. [CF 580E — Kefa and Watch](https://codeforces.com/problemset/problem/580/E) (2200) — treap
4. [CF 896C — Willem, Chtholly and Seniorious](https://codeforces.com/problemset/problem/896/C) (2000) — ODT (interval set, treap-like)
5. [CF 1063H — Write-Erase](https://codeforces.com/problemset/problem/1063/H) (2600) — implicit treap

---

### 3.13 Sqrt Tree
**cp-algorithms.com**: [Data Structures → Sqrt Tree]
**Difficulty**: ⭐⭐⭐⭐⭐ Very Hard | **Priority**: Low

**Kya hai**: O(N log log N) preprocessing, O(1) range min/max query.

---

### 3.14 Knuth's Optimization
**cp-algorithms.com**: [DP → Knuth's Optimization]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: Certain interval DP problems ko O(N^3) se O(N^2) mein.

**When applicable**: `dp[i][j] = min over k (dp[i][k] + dp[k][j] + cost(i,j))` aur cost satisfies quadrangle inequality.

**Classic problems**: Optimal BST, Matrix Chain Multiplication, stone merging

**CF Problems (solve karo):**
1. [CF 321E — Ciel and Gondolas](https://codeforces.com/problemset/problem/321/E) (2200) — Knuth's optimization classic
2. [CF 311E — Biologist](https://codeforces.com/problemset/problem/311/E) (2200) — interval DP + Knuth
3. [CF 1527E — Partition into Segments](https://codeforces.com/problemset/problem/1527/E) (2400) — Knuth/D&C DP
4. [CF 471E — MUH and Red Bag](https://codeforces.com/problemset/problem/471/E) (2400) — interval DP
5. [CF 700E — Cool Slogans](https://codeforces.com/problemset/problem/700/E) (2600) — interval DP

---

### 3.15 DP on Broken Profile
**cp-algorithms.com**: [DP → DP on Broken Profile]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: Low-Medium

**Kya hai**: Grid mein domino tiling / profile DP.

**Idea**: Grid ko column-by-column process karo, bitmask state represent karta hai current "boundary"

**CF Problems (solve karo):**
1. [CF 411B — Shift](https://codeforces.com/problemset/problem/411/B) (2200) — profile DP
2. [CF 1239D — Catfish Farm](https://codeforces.com/problemset/problem/1239/D) (1800) — profile DP
3. [CF 225E — Toys for Pasha](https://codeforces.com/problemset/problem/225/E) (2300) — broken profile DP

---

### 3.16 Suffix Array + LCP Array
**cp-algorithms.com**: [Strings → Suffix Array]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: String ke saare suffixes sorted order mein — O(N log N) construction.

**Kyun important hai**: Unique substrings count, longest common substring, string comparison problems — Suffix Array + LCP se efficient solutions milte hain.

**LCP Array**: `lcp[i]` = common prefix between `sa[i]` and `sa[i-1]`

**Kasai's Algorithm**: LCP array O(N) mein construct karna

**Practice**: 20–25 problems

**CF Problems (solve karo):**
1. [CSES 1733 — Substring Count](https://cses.fi/problemset/task/1733) — SA or SAM
2. [CF 235C — Cyclical Quest](https://codeforces.com/problemset/problem/235/C) (1800) — SA/SAM on cyclic string
3. [CF 271D — Good Substrings](https://codeforces.com/problemset/problem/271/D) (1800) — distinct substrings with conditions
4. [CF 1063F — String Journey](https://codeforces.com/problemset/problem/1063/F) (3100) — SA + DP (extreme)
5. [CF 1063H — Write-Erase](https://codeforces.com/problemset/problem/1063/H) (2600) — SA
6. [CF 1063E — Ants](https://codeforces.com/problemset/problem/1063/E) (2300) — suffix array + LCP

---

### 3.17 Aho-Corasick Algorithm
**cp-algorithms.com**: [Strings → Aho-Corasick]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Multiple patterns simultaneously ek text mein search karna — O(N + sum(|patterns|) + matches).

**Kyun important hai**: KMP single pattern ke liye hai. Jab 1000 patterns ek text mein dhundne ho, Aho-Corasick use karte hain. Trie + failure links banao.

**Practice**: 15–20 problems

**CF Problems (solve karo):**
1. [CF 696D — Legen...](https://codeforces.com/problemset/problem/696/D) (2000) — Aho-Corasick + matrix exp
2. [CF 1422G — Ants](https://codeforces.com/problemset/problem/1422/G) (2600) — Aho-Corasick DP
3. [CF 1202D — Print a 1337-Checkered Dword](https://codeforces.com/problemset/problem/1202/D) (1600) — trie warmup
4. [CF 457E — Ant Colony](https://codeforces.com/problemset/problem/457/E) (2200) — trie + Aho-Corasick
5. [CF 580E — Kefa and Watch](https://codeforces.com/problemset/problem/580/E) (2200) — AC automaton
6. [CF 963D — Frequency of String](https://codeforces.com/problemset/problem/963/D) (2000) — Aho-Corasick

---

### 3.18 Suffix Automaton (SAM)
**cp-algorithms.com**: [Strings → Suffix Automaton]
**Difficulty**: ⭐⭐⭐⭐⭐ Very Hard | **Priority**: Medium

**Kya hai**: String ke saare substrings represent karta hai ek compact automaton mein — O(N) construction.

**Kyun important hai**: Number of distinct substrings, occurrence count of substrings — SAM se linear time mein milta hai.

**Practice**: 15–20 problems (implementation bahut complex hai)

**CF Problems (solve karo):**
1. [CSES 1733 — Substring Count](https://cses.fi/problemset/task/1733) — count distinct substrings (SAM)
2. [CF 235C — Cyclical Quest](https://codeforces.com/problemset/problem/235/C) (1800) — SAM on cyclic string
3. [CF 1063F — String Journey](https://codeforces.com/problemset/problem/1063/F) (3100) — SAM extreme
4. [CF 1063G — Ant colony](https://codeforces.com/problemset/problem/1063/G) (2500) — SAM DP
5. [CF 616F — Expensive Strings](https://codeforces.com/problemset/problem/616/F) (2400) — SAM
6. [CF 700E — Cool Slogans](https://codeforces.com/problemset/problem/700/E) (2600) — SAM + DP

---

### 3.19 Suffix Tree
**cp-algorithms.com**: [Strings → Suffix Tree]
**Difficulty**: ⭐⭐⭐⭐⭐ Very Hard | **Priority**: Low-Medium

**Kya hai**: Suffix Array se build hota hai practically — all suffixes in a tree structure.

**Ukkonen's Algorithm**: O(N) construction — very complex to implement

---

### 3.20 Manacher's Algorithm
**cp-algorithms.com**: [Strings → Manacher's]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: Saare palindromic substrings dhundna O(N) mein.

**Kyun important hai**: "String mein longest palindrome" ya "har position par palindrome radius" — O(N) solution Manacher se milta hai. Elegant algorithm.

**Practice**: 10–15 problems

---

### 3.21 Lyndon Factorization
**cp-algorithms.com**: [Strings → Lyndon Factorization]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Low

**Kya hai**: String ko Lyndon words mein factorize karna — Booth's algorithm minimum rotation ke liye.

---

### 3.22 Gaussian Elimination (Matrix)
**cp-algorithms.com**: [Linear Algebra → Gaussian Elimination]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: System of linear equations solve karna — O(N^3).

**Kyun important hai**: Modular arithmetic mein system of equations, XOR basis problems, matrix rank — inme Gaussian Elimination use hota hai.

---

### 3.23 Binomial Coefficients + Lucas's Theorem
**cp-algorithms.com**: [Combinatorics → Binomial Coefficients]
**Difficulty**: ⭐⭐ Medium | **Priority**: High

**Kya hai**: `nCr mod p` efficiently nikalna.

**Methods**:
- Pascal's Triangle — O(N^2) space, small N ke liye
- Precompute factorials — O(N log N) for large N, prime p ke liye
- Lucas's Theorem — `nCr mod p` jab p small prime ho

**Practice**: 15–20 problems

---

### 3.24 Catalan Numbers
**cp-algorithms.com**: [Combinatorics → Catalan Numbers]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Kya hai**: `C_n = C(2n, n) / (n+1)` — counts many combinatorial structures.

**What Catalan numbers count**:
- Valid bracket sequences of length 2n
- BSTs with n nodes
- Triangulations of (n+2)-gon
- Paths in grid that don't cross diagonal
- Monotonic paths in n×n grid

---

### 3.25 Inclusion-Exclusion Principle
**cp-algorithms.com**: [Combinatorics → Inclusion-Exclusion]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: |A ∪ B ∪ C| = |A| + |B| + |C| - |A∩B| - |B∩C| - |A∩C| + |A∩B∩C|

**Kyun important hai**: "At least one condition satisfy karne wale X kitne hain?" ya "exactly k conditions satisfy" — Inclusion-Exclusion classic approach hai.

**Practice**: 15–20 problems

---

### 3.26 Burnside's Lemma
**cp-algorithms.com**: [Combinatorics → Burnside's Lemma / Polya]
**Difficulty**: ⭐⭐⭐⭐⭐ Very Hard | **Priority**: Low-Medium

**Kya hai**: Rotational symmetry ke under "distinct" colorings count karna.

**Formula**: `|X/G| = (1/|G|) * Σ_{g ∈ G} |X^g|`

---

### 3.27 Stars and Bars
**cp-algorithms.com**: [Combinatorics → Stars and Bars]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Kya hai**: "n objects ko k bins mein kitne tarike se distribute karein?" = `C(n+k-1, k-1)`

---

### 3.28 Geometry — Basic to Advanced
**cp-algorithms.com**: [Geometry → All topics]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: Medium (less frequent but tricky)

**Topics**:
- Cross product (CCW check, triangle area)
- Line intersection, segment intersection
- Circle-line, circle-circle intersection
- **Convex Hull** (Graham Scan O(N log N)) — IMPORTANT
- **Convex Hull Trick + Li Chao Tree** — DP optimization
- **Sweep Line** — events sort karke process karna
- Nearest Pair of Points — O(N log N) divide and conquer
- Minimum Enclosing Circle — O(N) randomized
- Pick's Theorem: `Area = I + B/2 - 1`
- Manhattan Distance tricks

**Key warning**: Floating point precision — jab possible ho integer arithmetic use karo.

**Practice**: 20–30 problems total geometry section

---

### 3.29 LCA — Lowest Common Ancestor
**cp-algorithms.com**: [Graphs → LCA, Binary Lifting, Farach-Colton]
**Difficulty**: ⭐⭐⭐ Med-Hard | **Priority**: CRITICAL

**Kya hai**: Tree mein do nodes ka lowest common ancestor nikalna.

**Binary Lifting** (standard approach):
- `up[v][j]` = 2^j-th ancestor of v
- Preprocessing O(N log N), query O(log N)
- HLD ke liye bhi necessary

**Farach-Colton and Bender**: O(N) preprocessing, O(1) query — theoretically optimal but complex

**Practice**: 15–20 problems

---

### 3.30 Eulerian Path / Circuit
**cp-algorithms.com**: [Graphs → Eulerian Path]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Kya hai**: Har edge exactly ek baar traverse karke path/circuit banana.

**Conditions**:
- Euler Circuit: Sabhi vertices even degree hone chahiye (undirected)
- Euler Path: Exactly 2 vertices odd degree (start aur end)

**Hierholzer's Algorithm**: O(E) mein Euler circuit nikalna

---

### 3.31 Maximum Flow
**cp-algorithms.com**: [Graphs → Ford-Fulkerson, Edmonds-Karp, Dinic's, Push-Relabel]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Network mein source se sink tak maximum flow nikalna.

**Algorithms**:

| Algorithm | Time | Use |
|-----------|------|-----|
| Ford-Fulkerson | O(E * max_flow) | Concept samajhne ke liye |
| Edmonds-Karp | O(VE^2) | Simple, correct |
| **Dinic's** | O(V^2 * E) | **CP standard** |
| Push-Relabel | O(V^3) | Dense graphs |

**Dinic's Template**: Level graph build karo (BFS), phir blocking flow (DFS)

**Min-Cut Max-Flow theorem**: Max flow = Min cut (dual problem)

**Practice**: 20–25 problems

---

### 3.32 Min Cost Flow
**cp-algorithms.com**: [Graphs → Min Cost Flow]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: Medium

**Kya hai**: Minimum cost par maximum flow nikalna.

**SPFA-based**: Successive shortest paths using Bellman-Ford variant

**Practice**: 10–15 problems

---

### 3.33 Bipartite Matching
**cp-algorithms.com**: [Graphs → Kuhn's Algorithm, Hungarian Algorithm]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: High

**Kuhn's Algorithm**: Maximum bipartite matching — O(VE)

**Hungarian Algorithm**: Assignment problem (minimum cost perfect matching) — O(N^3)

**Key theorem**: Maximum matching + Minimum vertex cover = König's theorem

**Practice**: 15–20 problems

---

### 3.34 2-SAT
**cp-algorithms.com**: [Graphs → 2-SAT]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Boolean satisfiability jab har clause mein exactly 2 literals — O(N+M).

**Kyun important hai**: "Can we assign values such that all conditions are satisfied?" — 2-SAT se solve hota hai SCC using implication graph.

**Idea**:
- Har variable x ke liye 2 nodes: x aur ¬x
- Each clause (a ∨ b) → implications: ¬a → b aur ¬b → a
- SCC nikalo — agar x aur ¬x same SCC mein hain, UNSATISFIABLE

**Practice**: 15–20 problems

---

### 3.35 Kirchhoff's Theorem + Prüfer Code
**cp-algorithms.com**: [Graphs → Kirchhoff, Prüfer]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: Low-Medium

**Kirchhoff**: Labeled spanning trees count = det(Laplacian matrix) — O(N^3)
**Prüfer Code**: Tree to sequence bijection — n^(n-2) labeled trees on n nodes (Cayley's formula)

---

### 3.36 RMQ, Subarray Extremes, MEX
**cp-algorithms.com**: [Miscellaneous → RMQ, Subsegment sum, MEX]
**Difficulty**: ⭐⭐⭐ Medium-Hard | **Priority**: Medium

**RMQ**: Range Minimum Query — Sparse Table ya Segment Tree se
**Maximum Subarray**: Kadane's O(N)
**K-th Order Statistic**: QuickSelect O(N) average
**MEX Task**: Minimum excludant — smallest non-negative integer not in array

---

### 3.37 Sprague-Grundy Theorem + Game Theory
**cp-algorithms.com**: [Miscellaneous → Game Theory]
**Difficulty**: ⭐⭐⭐⭐ Hard | **Priority**: High

**Kya hai**: Combinatorial game theory — "pehle move karne wala jeetta hai?"

**Nim Game**: XOR of all heap sizes = 0 → P-position (current player loses)

**Sprague-Grundy Theorem**:
- Har game state ka ek "Grundy value" (mex) hota hai
- Nim-value mein reduce ho jata hai har game
- Compound games: XOR of individual Grundy values

**Grundy value**: `G(state) = mex({G(next_states)})`

**Practice**: 15–20 problems

---

### 3.38 Scheduling Algorithms
**cp-algorithms.com**: [Miscellaneous → Scheduling]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Medium

**One Machine Scheduling**: Minimize weighted completion time — sort by w/t
**Two Machine (Johnson's)**: Minimize makespan — O(N log N)
**Deadlines + Durations**: Greedy with exchange argument

---

### 3.39 Tortoise and Hare, Josephus, 15 Puzzle
**cp-algorithms.com**: [Miscellaneous]
**Difficulty**: ⭐⭐ Medium | **Priority**: Medium

**Floyd's Cycle Detection (Tortoise-Hare)**: Linked list cycle detect karna O(N) O(1) space
**Josephus Problem**: n log n ya O(N) variants
**15 Puzzle**: Parity-based solvability check

---

### 3.40 Stern-Brocot Tree + Continued Fractions
**cp-algorithms.com**: [Algebra → Continued Fractions, Miscellaneous → Stern-Brocot]
**Difficulty**: ⭐⭐⭐ Hard | **Priority**: Low

**Stern-Brocot**: Fraction enumeration, mediant
**Continued Fractions**: `a0 + 1/(a1 + 1/(a2 + ...))` — best rational approximations

---

### Phase 3 Daily Schedule

```
Weekdays (3–4 hrs):
  1 hr    — Theory + implementation (new topic)
  2–2.5 hr — Quality problem solving
  30 min  — Editorial review

Weekend (8–10 hrs):
  Saturday: Div1+Div2 ya Div2 contest
  Sunday: Deep upsolve + virtual contest

Weekly Goal: 15–20 quality problems, 2 contests
```

**Strategy shift at Phase 3**:
- Quantity se zyada **quality** important hai
- Ek problem par 1–2 ghante sochna normal hai
- 2200+ rated problems bhi try karo (upsolve mein)
- Weak topics identify karke focused practice karo

---

---

# PHASE 4 — Expert+ Practice aur Contest Mastery
## Rating: 1900+ | Ongoing

---

### 4.1 Advanced Topics Polish

| Topic | Difficulty | Notes |
|-------|-----------|-------|
| FFT/NTT in detail | Very Hard | Polynomial operations fully |
| Implicit Treap | Very Hard | Array operations with split/merge |
| Suffix Tree (Ukkonen's) | Very Hard | Alternative to SAM for some problems |
| Advanced Flow (MPM) | Hard | O(V^2 * sqrt(E)) |
| D'Esopo-Pape | Medium | Shortest path alternative |
| Linear Sieve applications | Hard | Multiplicative functions |
| Second Best MST | Hard | Kruskal + LCA |

---

### 4.2 Contest Execution — Psychology + Strategy

**Pre-Contest**:
```
Contest se 30 min pehle:
  - Naya topic mat padhna
  - Template ready rakho
  - 1–2 easy warm-up problems
  - Rest properly — thake dimag se contest mat do
```

**During Contest**:
```
First 5 min: Sabhi problems read karo
  - Identify "doable" problems
  - Estimate difficulty

Strategy:
  - Easiest pehle (usually A/B)
  - Max 15 min per problem initially
  - Stuck ho toh move on, baad mein return
  - Last 10 min: Submitted solutions verify karo
```

**Time per Problem**:

| Problem vs Your Rating | Time Budget |
|-----------------------|-------------|
| 300+ below rating | 5–10 min |
| ~150 below | 10–20 min |
| Near rating | 20–40 min |
| ~200 above | 40–60 min |
| 400+ above | Skip / come back |

**Before Submitting** — Checklist:
- [ ] Overflow: kya `long long` chahiye?
- [ ] Off-by-one errors (binary search, loops)
- [ ] Corner cases: n=0, n=1, n=max
- [ ] Modular arithmetic: kya sab multiplications mein mod liya?
- [ ] Edge cases in graph: disconnected graph, self-loops?

**After Wrong Answer**:
1. Problem statement dobara carefully padho
2. Small test cases manually trace karo
3. Stress test: brute force vs your solution compare karo
4. Check: n=1, empty array, all same elements

---

### 4.3 Upsolving — Rating Ka Sabse Bada Secret

```
Step 1: Contest ke baad usi din A/B upsolve karo
Step 2: C/D par 30–45 min aur try karo
Step 3: Ab bhi nahi hua → editorial padho
Step 4: Editorial samjhke KHUD implement karo
        ⚠️ Editorial ka code COPY mat karo!
Step 5: 1 week baad same problem revisit karo
```

**Progress Tracking**:
- Spreadsheet banao: Problem | Rating | Topic | Status | Time Taken
- Weak topics identify karo → wahan zyada practice
- Monthly analysis: kis topic mein improvement hua?

---

### 4.4 Resources

| Resource | Kab Use Karo |
|----------|-------------|
| **cp-algorithms.com** | Algorithm reference (primary source) |
| **CSES Problem Set** | Topic-wise curated practice |
| **Codeforces** | Main practice platform + contests |
| **AtCoder DP Contest** | DP practice (26 classic problems) |
| **CP Handbook (Antti Laaksonen)** | Free book, theory ke liye |
| **Codeforces EDU** | Topic-wise courses with problems |

**Codeforces Tips**:
- `problemset?tags=dp` se topic-wise filter karo
- `problemset?order=BY_RATING_ASC` se rating-wise order
- Gym problems (ICPC regionals) bhi try karo
- `codeforces.com/edu` — interactive courses

---

---

## Monthly Milestones

| Month | Rating Target | Key Topics | Problems (Cumulative) |
|-------|--------------|------------|----------------------|
| 1 | 800 | C++, STL, Basic Math | 50 |
| 2 | 1000 | BFS/DFS, Basic DP | 120 |
| 3 | 1100 | Sieve, Binary Search, Hashing | 200 |
| 4 | 1200 | GCD, Modular Inverse, Graphs | 300 |
| 5 | 1300 | Fenwick Tree, Segment Tree basics | 400 |
| 6 | 1400 | DSU, Dijkstra, Topological Sort | 500 |
| 7 | 1500 | LIS, KMP/Z-func, MST | 620 |
| 8 | 1550 | Seg Tree (lazy), SCC, Bridges | 750 |
| 9 | 1600 | HLD, LCA, 2-SAT | 900 |
| 10 | 1700 | Max Flow, Bipartite Matching | 1050 |
| 11 | 1800 | Suffix Array, Aho-Corasick, CHT | 1200 |
| 12 | 1900 | Combinatorics, Geometry, Game Theory | 1400 |

---

## Complete Topic Priority Matrix

### Must-Know for 1200 (Phase 1)
| Topic | Priority |
|-------|---------|
| Binary Exponentiation | CRITICAL |
| GCD + Extended GCD | CRITICAL |
| Sieve of Eratosthenes | CRITICAL |
| BFS + DFS | CRITICAL |
| Binary Search on Answer | CRITICAL |
| Basic DP (Knapsack, grid) | CRITICAL |
| DSU (basic) | High |
| String Hashing | High |

### Must-Know for 1600 (Phase 2)
| Topic | Priority |
|-------|---------|
| Modular Inverse | CRITICAL |
| Segment Tree | CRITICAL |
| Fenwick Tree | CRITICAL |
| Dijkstra | CRITICAL |
| Topological Sort | CRITICAL |
| DSU (advanced) | CRITICAL |
| KMP / Z-Function | High |
| MST (Kruskal/Prim) | High |
| LIS O(N log N) | High |
| SCC | High |
| Bridges + Articulation Points | High |
| Floyd-Warshall | Medium |
| CRT | Medium |
| Euler's Totient | Medium |

### Must-Know for 1900 (Phase 3)
| Topic | Priority |
|-------|---------|
| LCA (Binary Lifting) | CRITICAL |
| HLD | High |
| 2-SAT | High |
| Max Flow (Dinic's) | High |
| Bipartite Matching | High |
| Suffix Array + LCP | High |
| Aho-Corasick | High |
| Convex Hull | High |
| Convex Hull Trick | High |
| Inclusion-Exclusion | High |
| Sprague-Grundy | High |
| Centroid Decomposition | High |
| Manacher's | Medium |
| Min Cost Flow | Medium |
| Gaussian Elimination | Medium |
| Catalan Numbers | Medium |
| Sqrt Decomposition (Mo's) | Medium |
| Burnside's Lemma | Low-Med |
| Discrete Log | Medium |
| FFT | High (for 2000+) |

---

## Top 10 Tips (Hinglish)

**1. Consistency > Intensity**
Roz 2 ghante padhna zyada effective hai ek din 8 ghante padhne se. Marathon run karo, sprint nahi.

**2. Upsolving is Everything**
Har missed problem ek lesson hai. Contest ke baad upsolve rate directly rating se correlate karti hai.

**3. Write Code, Don't Just Read**
Algorithms sirf padhne se nahi aate — implement karke seekhte hain. Har algorithm khud se likho.

**4. Understand, Don't Memorize**
"Code save hai, paste kar dunga" kaam nahi karta. Concept samjho — variations bhi solve ho jaayenge.

**5. Time Complexity Always**
Koi bhi solution likhne se pehle time complexity calculate karo. ~10^8 operations per second rough estimate.

**6. Read Editorials Actively**
Editorial padhte waqt poochho: "Yeh idea kyun kaam karta hai? Main khud kaise sochta?" Passive reading se kuch nahi milta.

**7. Contest Regularity**
Week mein kam se kam 1 rated contest, ideally 2. Practice problems aur contest pressure dono alag skills hain.

**8. Don't Skip Basics**
Advanced topics seekhne ki jaldi mein basics weak mat chhodo. Shaky foundation par 1900 nahi tikti.

**9. CSES Problem Set is Underrated**
CSES ek curated collection hai jo topic-wise practice ke liye best hai. Seriously lo ise.

**10. Rating is a Lagging Indicator**
Pehle solve karne ki capability badhti hai, phir rating. Rating ke liye seedha koshish mat karo — consistently practice karo.

---

## Common Mistakes Jinse Bachna Hai

| Mistake | Solution |
|---------|---------|
| Topic hopping — ek chhod ke doosra | Ek topic mein enough problems solve karo before moving on |
| "Theory samajh gayi" bolke practice skip | Implementation mein bugs dhundhna bhi ek skill hai |
| Solutions ratna instead of understanding | Approach samjho, code nahi |
| No time limit in practice | Practice mein bhi timer lagao |
| Skipping easy problems (overconfidence) | 800–1000 rated mein bhi hidden tricks hote hain |
| Not using editorial properly | Editorial pehle khud try karo, copy mat karo code |

---

## cp-algorithms.com Coverage Summary

```
Phase 1 (Newbie→Pupil):
  Algebra: Binary Exp, GCD/ExtGCD, Linear Diophantine, Fibonacci, Sieve
  Graphs: BFS, DFS, Connected Components
  Numerical: Binary Search
  Strings: Hashing, Rabin-Karp
  Data Structures: DSU (basic)

Phase 2 (Pupil→Specialist):
  Algebra: Primality Tests, Factorization, Euler's Totient,
           Divisors, Modular Inverse, CRT, Linear Sieve
  Data Structures: Fenwick Tree, Segment Tree, Sparse Table, DSU
  DP: Knapsack, LIS, D&C DP
  Graphs: Dijkstra, Bellman-Ford, 0-1 BFS, Floyd-Warshall,
          Bridges, APs, SCC, Prim's, Kruskal's, Topological Sort
  Strings: KMP/Prefix Func, Z-Function
  Numerical: Ternary Search

Phase 3 (Specialist→Expert):
  Algebra: Bit Manip, Submask, Gray Code, Garner's, Discrete Log,
           Primitive Root, Factorial mod p, Montgomery, FFT
  Data Structures: Sqrt Decomp, Min Stack/Queue, HLD, Centroid,
                   Treap, Sqrt Tree, Randomized Heap
  DP: Knuth's, Broken Profile, Largest Zero Submatrix
  Strings: Suffix Array+LCP, Aho-Corasick, SAM, Suffix Tree,
           Lyndon, Manacher's, Expression Parsing
  Linear Algebra: Gaussian Elimination, Matrix Rank
  Combinatorics: Binomial Coeffs, Catalan, Inclusion-Exclusion,
                 Burnside's, Stars&Bars, K-Combinations
  Numerical: Newton's Method, Simpson's Integration
  Geometry: All geometry topics (Basic to Sweep Line, Convex Hull)
  Graphs: LCA (Binary Lifting + Farach-Colton), Eulerian Path,
          All Max Flow variants, Min Cost Flow, Kuhn's, Hungarian,
          2-SAT, Strong Orientation, Kirchhoff, Prüfer
  Misc: RMQ, Subarray extremes, K-th stat, MEX, Game Theory,
        Scheduling, Josephus, 15 Puzzle, Stern-Brocot, Tortoise-Hare,
        Continued Fractions
```

---

## Final Words

> **Yeh yaad rakho**: Competitive programming ek long-term game hai. Har problem jo tum solve karte ho, woh ek permanent skill ban jaati hai.

**Expert (1600) tak pahunchna matlab** worldwide top 15–20% competitive programmers mein aana. Yeh achievable hai — thousands of people ne kiya hai.

**Ek line mein strategy**:
*"Roz practice karo, upsolve karo, editorials samjho, implement karo — rating khud aayegi."*

**Best of luck for your CP journey! 🚀**

---

*Reference: cp-algorithms.com — Algorithm reference for all topics in this roadmap*
*Practice: codeforces.com, cses.fi/problemset, atcoder.jp*
