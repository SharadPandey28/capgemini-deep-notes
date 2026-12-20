# Coding Rounds — Deep Playbook, 20 Debugging Drills, 45 Coding Questions & 15 Worked Solutions

**Separate deep-notes pack** · Capgemini Exceller 2027 · compiled 20 Dec 2026  
Companion docs: `00_MASTER_TOPIC_LIST.md` · `01_AI_Literacy_Deep_Notes.md` · `02_Technical_Deep_Notes.md`

> **Tags:** **[R]** = reported from 2026 drives · **[A]** = adjacent/fair-game pattern · **[S]** = stretch/awareness.  
> **Important:** 2026 questions are candidate-reconstructed, not official. This document teaches the underlying pattern and gives fresh practice variants so you can handle changed wording, constraints or languages.

---

## 1. The coding rounds — what exists and what is graded

| Round | Typical format | What is graded | Reported in 2026 |
|---|---|---|---|
| **Debugging** | 1 task, 20–25 min; statement + buggy code + test cases | Correct output, minimal fix, edge handling; language usually C/C++/Java (Python on some slots) | Core OA |
| **AI-Assisted Coding** | 1 DSA-style task, ≈45 min, built-in assistant, reported ≈2,000-token budget | Understanding, prompt quality, chosen approach/data structure, complexity, token discipline, review & verification, final code | Core OA |
| **DSA coding** | 25 min, LeetCode-style function, hidden tests | Correct + efficient solution under time pressure; handle constraints/edge cases | Alpha/Root 13–16 LPA OA |
| **Prompt Engineering** | ≈20 min, write a prompt for logs/business data to produce strict output | Precise instructions, output schema/format, edge cases, no fluff | Alpha/Root 13–16 LPA OA |
| **AI-Assisted Repo Debugging** | ≈25–30 min, existing React/Django/Node/Flask/Spring repo; assistant available | Localise and fix a real full-stack bug; test passes; don’t trust assistant blindly | Alpha/Root 13–16 LPA OA |
| **AI-Assisted Feature Development** | ≈40–45 min, extend same repo | Working end-to-end feature (API + UI), clean integration, tests/manual verification | Alpha/Root 13–16 LPA OA |
| **Live interview coding** | Arrays/strings/BFS/DFS/SQL explained live | Correct code, reasoning aloud, complexity, edge cases | Interviews (11/13 LPA) |

**Universal invariants:** read input/output format exactly; use 64-bit when sums/products/answers can exceed ~2×10^9; test empty/single/duplicate/negative/max cases; never submit code you can’t explain; complexity must match constraints.

---

## 2. Debugging Mastery

### 2.1 The 20-minute protocol

1. **Read the contract (3 min):** input format, output format, 0/1-based indexing, inclusive/exclusive bounds, duplicates/negatives allowed, constraints.
2. **Reproduce the sample (4 min):** execute buggy code by hand; find the first variable/state that diverges from expected output.
3. **Localise (4 min):** identify bug family (table below); inspect only the relevant loop/branch; don’t rewrite.
4. **Patch minimally (5 min):** change the smallest number of lines; preserve signature/approach and complexity.
5. **Sweep edges (4 min):** n=1, empty, all equal, negatives/zero, wrap-around, max constraints, overflow; run every visible test.

### 2.2 Bug-family scanner

| Family | What to inspect | Typical fix |
|---|---|---|
| Boundary/off-by-one | loop `<` vs `<=`, start index 0/1, `[L,R]` equality | `>= L`, `i < n`, `lo = mid+1` correctly |
| Missing reset | accumulator/visited declared outside loop, static/global arrays reused across tests | reset per iteration/test |
| Missing update | pointer not advanced, `cur` not set, `left` not moved, both pointers swapped wrong | update state after action |
| Direction/sign/modulo | clockwise vs counter-clockwise, `(cur - t + n)%n` vs `(t - cur + n)%n`, negative modulo | derive formula on small n |
| Empty/base/null | `a[0]` on empty, `st.top()` on empty, recursion base missing, `head == null` | guard + base case |
| Type/overflow | `int` sums/products, `lo+hi`, float for money, comparator subtraction overflow | `long long`/`int64`, safe mid, `a < b` |
| Wrong operator/precedence | `=` vs `==`, `&&` vs `&`, `>` vs `>=`, post/pre-increment | parenthesise, fix operator |
| Mutation during traversal | erase while iterating, skip after `i++` inside loop, overwrite needed chars | new array/two-pointer/while |
| Graph/grid BFS/DFS | visited marked on pop, diagonal moves, boundaries after access, queue/stack confusion | mark on enqueue, bounds first, 4-dir arrays |
| DP/hash | wrong base (`dp[0]`), iteration direction, missing key init, `mp[x]` in lookup | test smallest DP table; use `find`/`count` |

### 2.3 Language-specific traps

- **C/C++:** signed overflow undefined; `sizeof`/unsigned comparisons; `vector<int> a(n)` zeros; `int` division truncates; `getline` after `cin >>` needs `ignore`; missing `return` in non-void; `NULL` deref; comparator must be strict weak ordering.
- **Java:** `==` on Strings/objects compares references (use `.equals`); `Integer` cache/`==`; integer division; overflow silently wraps; `NullPointerException`; `ArrayIndexOutOfBounds`; `ConcurrentModificationException`; no unsigned int; use `long`, `StringBuilder`.
- **Python:** `//` floors negatives, `%` sign follows divisor; mutable default args (`def f(a=[])`); indentation/logic vs braces; `is` vs `==`; modifying list while iterating; recursion depth limit (~1000); `int` arbitrary precision.
- **Input formats:** C++ use `ios::sync_with_stdio(false); cin.tie(nullptr);`; if function signature is given, do **not** add `main`/I/O.

### 2.4 Twenty debugging drills — spot the bug, apply the fix

Each: buggy idea → fix → test to verify. Original drills mapped to the families above.

| ID | Buggy code / idea | Bug & minimal fix | Verify with |
|---|---|---|---|
| **DBG-01 [R]** | `dist = (cur - t + n) % n; total += dist;` (loop over targets, `cur` never changed) | Counter-clockwise + missing update → `dist = (t - cur + n) % n; total += dist; cur = t;` | n=5, targets [4,1], start 1 → 5 |
| **DBG-02** | `while (l < r) { swap(s[l++], s[r]); }` | `r` never decremented → `swap(s[l++], s[r--])` | `"abcd"` → `"dcba"` |
| **DBG-03 [R]** | `long long sum=0; for i { for j=i.. { sum += a[j]; if(sum>L && sum<=R) ans++; } }` | sum not reset per i; `>` excludes L → move `sum=0` inside outer loop; `sum>=L && sum<=R` | a=[1,2,3], L=3,R=4 → 2 |
| **DBG-04** | Prefix-map `cnt[0]=1; for x: sum+=x; cnt[sum]++; ans+=cnt[sum-k];` | Inserts current prefix before lookup → counts empty subarray when k=0 → swap order: `ans += cnt[sum-k]; cnt[sum]++;` | a=[1,2,3], k=3 → 2 ([3],[1,2]); k=0 → 0 with positives |
| **DBG-05 [A]** | `if (a[mid] == x) { ans=mid; lo=mid+1; }` | Finds last occurrence → for first set `hi=mid-1`; use `mid = lo+(hi-lo)/2` | [1,2,2,2,3], x=2 → 1 |
| **DBG-06 [R]** | `reverse(nums,0,n-1); reverse(nums,0,k-1); reverse(nums,k,n-1);` | k not normalised → `if(n==0)return; k%=n;` before reversals | [1,2,3,4,5], k=7 → [4,5,1,2,3] |
| **DBG-07** | On closing bracket: `char t=st.top(); st.pop();` without checking type; no empty check | Crashes on `")"`; accepts `"(]"` → check `st.empty()` first; compare matching pair before pop | `"([{}])"` true, `"(]"` false, `"))"` false |
| **DBG-08 [A]** | Longest substring: `if(last.count(c)) left = last[c];` | Left can move backwards → `left = max(left, last[c]+1)`; update `last[c]=i` | `"abba"` → 2 (`"ab"`/`"bb"`? longest is `"ab"` or `"ba"` = 2) |
| **DBG-09 [R]** | `freq[x]++; pairs += freq[x]/2;` | Overcounts: count 3 adds another 1, count 4 adds 2 → `if(freq[x]%2==0) pairs++;` or sum `c/2` after loop | [5,5,5,5] → 2 |
| **DBG-10** | `int total=0; for(int x:a) total+=x; int mid=(lo+hi)/2;` | 32-bit overflow / mid overflow → `long long total`, `mid=lo+(hi-lo)/2` | 2×10^5 values ~10^9 → > int |
| **DBG-11 [A]** | BFS islands: enqueue neighbour `'1'` but never mark it `'0'` | Re-enqueues cells forever / overcounts → `grid[nr][nc]='0';` before `q.push` | mixed 3×3 grid → 3 islands |
| **DBG-12 [A]** | Grid BFS marks `visited` only when popping; push every in-bounds neighbour without checking | Same cell queued many times → OOM/TLE; mark on enqueue or skip if visited before push; distance = parent+1 | 2×2 all ones → shortest 2 |
| **DBG-13** | `int mx = a[0];` for max; `int mn = 0;` for min over negatives | Crashes on empty; `mn=0` fails all-positive or all-negative depending | empty → sentinel/handle; all negatives → initialize `a[0]`/`INT_MIN` |
| **DBG-14 [A]** | `sort(v.begin(), v.end(), [](auto a, auto b){ return a-b; });` with large ints / `return a<=b;` | Comparator overflow or violates irreflexivity `comp(x,x)` false → `return a < b` or compare tuple/long long | sort values ±2×10^9 |
| **DBG-15** | `for (int i=0;i<n;i++){ if(a[i]<0){ i++; continue; } ans+=a[i]; }` (sum positives) | `i++` plus `continue` skips the element after every negative → remove the extra `i++`; `continue` alone; or filter in one pass | [1,-2,3,4] → 8 (buggy gives 5) |
| **DBG-16 [A]** | Reverse list: `cur->next = prev; prev = cur; cur = cur->next;` | Lost next node after overwriting `cur->next` → save `nxt=cur->next` before reversing | 1→2→3→4 → 4→3→2→1 |
| **DBG-17 [A]** | 0/1 knapsack: `for w=wt..W dp[w]=max(dp[w],dp[w-wt]+val);` | Ascending w reuses item → loop `for w=W; w>=wt; --w` | one item wt=2 val=3, W=4 → 3 not 6 |
| **DBG-18 [A]** | `dp[0]=0; for i=1..n dp[i]=dp[i-1]+dp[i-2];` for climb stairs (1/2 steps) | Base `dp[0]` should be 1 (one way to stand at step 0); ensure dp[1]=1; avoid i-2 negative | n=1→1, n=2→2, n=3→3 |
| **DBG-19** | `for (int i=0; i<=s.size(); i++) if (isupper(s[i])) ...` | `<=` reads `'\0'`/out of bounds; `isupper` needs unsigned char → `i < s.size()` and cast | `"aBc"` → 1 uppercase |
| **DBG-20** | `for x: freq[x]++; if(freq[x]) ans++;` to count values appearing ≥2 times | Counts every occurrence → `if(++freq[x] == 2) ans++;` | [1,1,2,2,2,3] → 2 (1 and 2) |

### 2.5 Debugging checklist to memorise

`Contract → sample trace → first divergence → family → minimal patch → n=1/empty/duplicates/negatives/extremes → run visible tests.`

---

## 3. AI-Assisted Coding Playbook

### 3.1 What the grader sees

1. **Understanding** — did you read constraints/format correctly?
2. **Prompt quality** — clear spec vs “solve this”.
3. **Problem solving** — sensible approach/data structure/complexity, not brute force by default.
4. **Review & adapt** — did you test/inspect and fix failures intelligently?
5. **Token discipline** — reported ≈2,000-token budget per round; successful 2026 candidates used ≈350–800 tokens. Your prompt words + assistant code + follow-ups count.

### 3.2 Prompt framework (60–140 words)

`[Language/version + role] + [Exact task] + [Input format] + [Output format] + [Constraints] + [Approach/data structure + complexity] + [Edge cases] + [Output-only instruction]`

**Template — implement:**
> Write a **C++17** program/function. Input: **…**. Output: **…**. Constraints: **N ≤ …, values ≤ …**. Use **[data structure/pattern]** and target **O(…) time, O(…) space**. Handle **empty/N=1/duplicates/negative/large values** with **long long** where needed. Follow the exact input/output format. Return **only the complete code, no explanation**.

**Template — fix a failure:**
> For input **…**, expected **…**, actual **…**. The issue appears in **[function/loop]**, which currently **…**. Find the root cause and return **only the minimal patch**; keep the signature and **O(…)** approach.

**Template — optimize/review:**
> Review this **O(N²)** solution for the problem above (**N ≤ 2×10^5**). Identify the bottleneck, propose an **O(N log N)/O(N)** approach using **[pattern]**, then return the optimized code only. Do not change the I/O format.

### 3.3 Token discipline rules

- **Check language + signature before typing.** One 2026 candidate burned 800 tokens because C was still selected instead of C++, producing 90 lines of C.
- **Don’t ask for long explanations** unless required; don’t paste the whole problem plus three alternative languages.
- **Decide the approach yourself.** Name it in the prompt; assistants default to generic brute force when constraints are omitted.
- **Ask for one thing at a time only when needed:** implementation first; follow-up only on a concrete failure.
- **No chit-chat, no “are you sure?” loops.**
- **Inspect before running:** bounds, types, base cases, wrong language syntax, hidden extra output/prints.

### 3.4 Verification protocol (last 10 minutes)

1. Run provided samples (if visible tests).
2. Run your edge list: empty/smallest, all equal, duplicates, negatives/zero, max-size (overflow), sorted/reverse-sorted, wrap-around.
3. Trace one nontrivial case manually.
4. Compare complexity to constraints; if too slow, change approach—not variable names.
5. Remove debug prints; match output format exactly.

### 3.5 Prompt Engineering section (13–16 LPA) [R]

Reported task: given system/security logs, write a prompt so an AI identifies records with highest error frequency and returns strict CSV `{error_code},{date(YYYY-DD-MM)},{server_code},{endpoint}`. Another slot used banking/customer scenarios.

**Prompt recipe for a strict-output task:**
1. Role/context: “You are a log analyst. You will receive rows with fields …”
2. Definitions: what “highest error frequency” means (count, ties/ordering rule, top-N or all max).
3. Exact output: header? delimiter, date format, field order, no prose/fences, one record per line.
4. Parsing rules: case sensitivity, whitespace, malformed rows, duplicates, missing fields, timezone.
5. Edge cases: no errors → output `NONE`; ties → sort by code/server or list all; large input → deterministic rule.
6. Output-only and examples of one input row + expected output row.

**Sample answer skeleton:** *“You are a log analyst. Parse each record as `timestamp | error_code | server | endpoint` (split on `|`, trim spaces, ignore blank/malformed lines). Group valid lines by error_code and count occurrences. Keep records whose error_code has the maximum count; if ties, include all. Output only CSV header `ErrorCode,Date,Server,Endpoint` followed by one line per matching log record, date reformatted as YYYY-DD-MM, endpoint without query string, no markdown fences. If no valid errors exist output `NONE`. Example: …”*

### 3.6 Worked prompt — Minimum Category Replacements (≈68 words, 91 tokens)

> Write a C++17 program. Input: N, then N integers, each 1, 2 or 3. In one operation replace any element with any category; print the minimum replacements needed so all elements have the same category. Use three frequency counters, no sorting: keep the maximum frequency and print N minus it. O(N) time, O(1) extra space. Handle N=1. Output only the code.

This covers task, language, I/O, constraints, approach, complexity, edge case and output-only — the grader can see the reasoning before code appears.

---

## 4. Higher-Package Track (Alpha/Root 13–16 LPA)

### 4.1 DSA coding — 25 minutes [R]

- Reported: `products` list `[name, year, price]` + `queries` (`Type1` year equals; `Type2` price > x; `Type3` price < x) → return `List<List<String>>` of names per query; other slots: 2D grid/graph BFS (Number of Islands style), array manipulation.
- **Approach:** read return type/function signature; parse numeric strings with `stoll`; one pass per query is fine for typical N/Q (O(NQ)); if large, pre-sort by year/price with prefix structures — check constraints. Preserve input order of names within each result unless specified.
- **Practice:** 25-minute timer on medium array/hash/string/grid questions; write function-only code, no `main` if platform gives signature; use 64-bit for prices/sums.

### 4.2 Prompt writing — 20 minutes [R]

See §3.5. Practice with: security logs, banking transaction disputes, customer-support tickets, CSV cleanup. Always include schema, definitions, ordering/ties, malformed rows, output-only.

### 4.3 AI-assisted repo debugging — 25–30 min [R]

- Reported stack choices: **React, Django, Node.js, Flask, Spring** (varies); e-commerce delivery address wasn’t saved/displayed after order completion; config/README locked; assistant suggests files but may not find exact bug.
- **Method:** reproduce flow → check browser Network tab (request payload/status/response) → frontend form/state/handler → API route/controller → validation/schema/ORM model/migration → DB row → render. Common bugs: missing field in request body, wrong property name (`address` vs `deliveryAddress`), controller not persisting, missing migration/column, serialization omission, wrong state update, async not awaited. Fix minimal files, run tests/build, check one hidden test.
- **Prep:** build a small full-stack CRUD app in your chosen stack (React+Node/Express, Django, Flask, Spring Boot). Practise tracing a form → API → DB → UI flow in under 10 minutes.

### 4.4 Feature development — 40–45 min [R]

- Reported: wallet app transaction list → add **pagination, max 10 per page, Prev/Next, page numbers, API + frontend**.
- **Backend:** endpoint accepts `page`/`pageSize` (cap 10), returns `{items, page, pageSize, totalItems, totalPages}`; compute offset `(page-1)*size`; stable sort (e.g., `createdAt DESC, id DESC`); validate page bounds.
- **Frontend:** state `page`, fetch on change, render items, Prev disabled at 1, Next disabled at last, page buttons, loading/error/empty states, keep total consistent.
- **Practice features:** search/filter + debounce, sort, CRUD modal with validation, auth guard/role-based route, file upload, CSV export, infinite scroll awareness. Test end-to-end; keep changes scoped.

---

## 5. Fifteen Fully Worked Solutions (C++17)

### 5.1 COD-01 Minimum Category Replacements [R] — O(N), O(1)
Count 1/2/3; answer `N - max(c1,c2,c3)`.
```cpp
int minReplacements(vector<int>& a){ int c[4]={}; for(int x:a) c[x]++; return (int)a.size() - max({c[1],c[2],c[3]}); }
```

### 5.2 COD-02 Count Equal Pairs [R] — O(N) average
Each value with frequency f contributes `f/2` pairs.
```cpp
long long countPairs(vector<int>& a){ unordered_map<int,int> f; long long p=0; for(int x:a){ if(++f[x]%2==0) p++; } return p; }
```

### 5.3 COD-03 Next Greater Element to right [R] — O(N) monotonic stack
Scan right→left; pop values ≤ current (strictly greater); top is answer; push index.
```cpp
vector<int> nextGreater(vector<int>& a){ int n=a.size(); vector<int> ans(n,-1), st;
  for(int i=n-1;i>=0;--i){ while(!st.empty() && a[st.back()]<=a[i]) st.pop_back();
    if(!st.empty()) ans[i]=a[st.back()]; st.push_back(i); } return ans; }
```

### 5.4 COD-04 Maximum Prime Subarray Sum [R, constraints fixed] — O(N²+ S log log S)
If N ≤ 2000 and positive values: sieve primes up to total sum; check all subarray sums via running sum; update best prime. Re-read real constraints: if N is 10^5, a different insight is intended.
```cpp
long long maxPrimeSubarray(vector<int>& a){
  int n=a.size(); long long total=0; for(int x:a) total+=x;
  vector<bool> isP(total+1,true); if(total>=0) isP[0]=false; if(total>=1) isP[1]=false;
  for(long long p=2;p*p<=total;++p) if(isP[p]) for(long long q=p*p;q<=total;q+=p) isP[q]=false;
  long long best=-1;
  for(int i=0;i<n;++i){ long long s=0; for(int j=i;j<n;++j){ s+=a[j]; if(s>best && isP[s]) best=s; } }
  return best;
}
```

### 5.5 COD-05 Circular Route Cost [R family] — O(Q), O(1)
Total clockwise steps from `cur` to `t` on circle 1..N: `(t - cur + N) % N`; then `cur = t`.
```cpp
long long circularCost(long long n, vector<long long>& targets){
  long long cur=1, total=0; for(long long t:targets){ total += (t - cur + n) % n; cur=t; } return total;
}
```

### 5.6 COD-06 Count Subarrays with Sum in [L,R] [R family] — O(N) positive array
`countAtMost(X)` with two pointers; answer = `atMost(R) - atMost(L-1)`. For general (negative) arrays, use prefix sums + ordered map/Fenwick.
```cpp
long long atMost(vector<int>& a, long long X){ if(X<0) return 0; long long sum=0, ans=0; int l=0;
  for(int r=0;r<(int)a.size();++r){ sum+=a[r]; while(l<=r && sum>X) sum-=a[l++]; ans += r-l+1; } return ans; }
long long inRange(vector<int>& a, long long L, long long R){ return atMost(a,R) - atMost(a,L-1); }
```

### 5.7 COD-07 Product of Array Except Self [R interview] — O(N), O(1) extra
Store prefix products in `ans`; sweep right→left with running suffix.
```cpp
vector<long long> productExceptSelf(vector<int>& a){ int n=a.size(); vector<long long> ans(n,1); long long p=1;
  for(int i=0;i<n;++i){ ans[i]=p; p*=a[i]; } p=1;
  for(int i=n-1;i>=0;--i){ ans[i]*=p; p*=a[i]; } return ans; }
```

### 5.8 COD-08 Group Anagrams [R interview] — O(N·L log L), O(N·L)
Key = sorted word (or 26-count string for O(N·L)). Map key → words.
```cpp
vector<vector<string>> groupAnagrams(vector<string>& words){
  unordered_map<string, vector<string>> mp;
  for(auto &w: words){ string k=w; sort(k.begin(),k.end()); mp[k].push_back(w); }
  vector<vector<string>> res; for(auto &[k,v]:mp) res.push_back(v); return res;
}
```

### 5.9 COD-09 Third Largest Distinct [R interview] — O(N), O(1)
Use sentinel `LLONG_MIN`; skip duplicates of first/second; return -1 if third unfilled.
```cpp
int thirdLargest(vector<int>& a){ long long f=LLONG_MIN,s=LLONG_MIN,t=LLONG_MIN;
  for(int x:a){ long long v=x; if(v==f||v==s) continue;
    if(v>f){ t=s; s=f; f=v; } else if(v>s){ t=s; s=v; } else if(v>t){ t=v; } }
  return t==LLONG_MIN ? -1 : (int)t; }
```

### 5.10 COD-10 Second Minimum in O(N) [R interview] — O(N), O(1)
Track smallest and second smallest distinct; empty/single/equal cases → -1.
```cpp
int secondMin(vector<int>& a){ long long m1=LLONG_MAX,m2=LLONG_MAX;
  for(int x:a){ long long v=x; if(v<m1){ m2=m1; m1=v; } else if(v>m1 && v<m2){ m2=v; } }
  return m2==LLONG_MAX ? -1 : (int)m2; }
```

### 5.11 COD-11 Final Coordinates from Move String [R interview] — O(N)
L/R change x; U/D change y (define sign convention in the question).
```cpp
pair<int,int> finalPos(string s){ int x=0,y=0;
  for(char c:s){ if(c=='L') x--; else if(c=='R') x++; else if(c=='U') y++; else if(c=='D') y--; } return {x,y}; }
```

### 5.12 COD-12 Top K Frequent Elements — O(N log K), O(N)
Count frequencies; min-heap of `(freq,value)` capped at K; remaining heap = top K.
```cpp
vector<int> topKFrequent(vector<int>& a, int k){ unordered_map<int,int> f; for(int x:a) f[x]++;
  priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
  for(auto &[v,c]:f){ pq.push({c,v}); if((int)pq.size()>k) pq.pop(); }
  vector<int> res; while(!pq.empty()){ res.push_back(pq.top().second); pq.pop(); } return res; }
```

### 5.13 COD-13 Longest Substring Without Repeating Characters — O(N)
`last[ch]` index; move `left = max(left, last[c]+1)` when repeated inside window.
```cpp
int longestUnique(string s){ vector<int> last(256,-1); int left=0, best=0;
  for(int r=0;r<(int)s.size();++r){ unsigned char c=s[r]; if(last[c]>=left) left=last[c]+1; last[c]=r; best=max(best,r-left+1); }
  return best; }
```

### 5.14 COD-14 Merge Intervals — O(N log N)
Sort by start; merge when `next.l <= cur.r` (use `<` for strictly overlapping).
```cpp
vector<vector<int>> mergeIntervals(vector<vector<int>>& in){ sort(in.begin(),in.end()); vector<vector<int>> res;
  for(auto &v:in){ if(res.empty() || res.back()[1] < v[0]) res.push_back(v); else res.back()[1]=max(res.back()[1],v[1]); } return res; }
```

### 5.15 COD-15 Rotate Array Right by K — O(N), O(1)
`k %= n`; reverse all, reverse first k, reverse rest.
```cpp
void rotate(vector<int>& a, int k){ int n=a.size(); if(n==0) return; k%=n;
  reverse(a.begin(),a.end()); reverse(a.begin(),a.begin()+k); reverse(a.begin()+k,a.end()); }
```

---

## 6. Remaining Coding Question List — Pattern, Approach & Complexity

Use these as timed practice (25–30 min each). For AI-coding practice, write a 60–140-word prompt before coding.

| ID | Problem | Pattern / approach | Time / space |
|---|---|---|---|
| COD-16 | Maximum Subarray (Kadane) + circular variant | running best/current; circular = max(normal, total − minSubarray) | O(N) / O(1) |
| COD-17 | Two Sum / 3Sum / pair with target | hash map for 2Sum; sort + two pointers for 3Sum, skip duplicates | O(N) / O(N²) |
| COD-18 | Longest subarray sum = K (positives; general) | sliding window (positives); prefix sum + map of earliest index (general) | O(N) |
| COD-19 | Subarray sum divisible by K | prefix sum mod K (handle negatives), count remainders | O(N) |
| COD-20 | Majority Element | Boyer–Moore voting; verify if not guaranteed | O(N), O(1) |
| COD-21 | Trapping Rain Water / Container With Most Water | prefix/suffix max or two pointers; container = two pointers moving shorter wall | O(N) |
| COD-22 | Search in Rotated Sorted Array (distinct/duplicates) | binary search, identify sorted half; duplicates may force `lo++` | O(log N) avg |
| COD-23 | Find Minimum in Rotated Sorted Array | binary search compare mid with hi | O(log N) |
| COD-24 | Kth Largest Element | min-heap size k O(N log k); quickselect average O(N) | O(k) / O(N) |
| COD-25 | Merge Two Sorted Arrays/Lists | two pointers / dummy node | O(n+m) |
| COD-26 | Linked List: reverse, detect cycle, middle, nth from end | prev/cur/next; fast-slow pointers; two passes or one pass | O(N), O(1) |
| COD-27 | Valid Palindrome / reverse words / anagram / char frequency | two pointers + `isalnum`; hash/sorted signature | O(N) |
| COD-28 | First non-repeating character / count distinct duplicates | frequency map with order or second pass | O(N) |
| COD-29 | Valid BST / kth smallest / LCA / diameter | inorder bounds or inorder list; recursion postorder heights | O(N) |
| COD-30 | Level order / zigzag / right view / max depth | BFS queue with level-size snapshot; or DFS depth | O(N) |
| COD-31 | Number of Islands / flood fill / rotten oranges | BFS multi-source with time; mark visited on enqueue | O(MN) |
| COD-32 | Shortest path in grid / maze | BFS 4-dir; distance = parent+1; early exit at target | O(MN) |
| COD-33 | Cycle in directed graph / course schedule | Kahn topological sort or DFS colors; if processed < nodes → cycle | O(V+E) |
| COD-34 | Clone graph / connected components | hash map old→new + BFS/DFS; DSU for components | O(V+E) |
| COD-35 | Climbing stairs / house robber / min cost stairs | 1D DP rolling variables | O(N), O(1) |
| COD-36 | Coin change (min coins / number of ways) | unbounded DP: min coins initialise INF, ways initialise dp[0]=1; loop coins outer for combinations | O(amount×coins) |
| COD-37 | 0/1 knapsack / subset sum / partition equal subset | DP capacity; 1D loop downward for 0/1; subset sum target = total/2 | O(N×W) |
| COD-38 | LCS / edit distance / longest palindromic subsequence | 2D DP; edit distance transitions insert/delete/replace; palindrome via LCS with reverse or interval DP | O(N²) |
| COD-39 | LIS (longest increasing subsequence) | patience tails + binary search (strict uses lower_bound) | O(N log N) |
| COD-40 | Spiral Matrix / Set Matrix Zeroes / rotate image | boundary pointers; first row/col flags; transpose + reverse | O(MN) |
| COD-41 | Trapping/Stock: Best Time to Buy & Sell Stock | running minimum; single pass | O(N), O(1) |
| COD-42 | Sorting: custom comparator, sort colors (Dutch flag), merge sort count | comparator `a<b`; three pointers for 0/1/2; merge counting inversion | O(N log N) |
| COD-43 | Count subarrays with sum = K (negatives) | prefix map initialised `{0:1}`; add count then increment | O(N) |
| COD-44 | Binary search on answer: ship packages / split array / allocate books | monotonic feasibility check + binary search range | O(N log sum) |
| COD-45 | SQL live: find duplicates / dept above average / customers with no orders / consecutive seat numbers | `GROUP BY HAVING COUNT>1`; window AVG; anti-join; self-join with `id - ROW_NUMBER()` grouping | depends |

**Low-confidence recall note (COD-33 variant):** one 2026 candidate recalled “students in groups 1/2/3, arrange same group together with minimum swaps; sample `1 3 2 2 2 1 2 3` → 5”. The operation (adjacent swaps vs arbitrary swaps vs replacements) is unclear and the sample could not be reproduced from simple frequency logic. If you see a grouping question, read the exact operation and constraints; for minimum adjacent swaps to group all 1s together, use positions of 1s: `sum |pos[i] - pos[mid]|` adjusted for grouped offsets (median). For arbitrary swaps between two groups, count mismatched positions. Don’t memorise “5”.

---

## 7. Coding Round Revision Sheet

- **Debugging:** contract → trace sample → first divergence → bug family → minimal patch → edge sweep. Watch `<` vs `<=`, resets, updates, direction, empty/base, overflow, visited marking.
- **AI coding:** understand → choose approach → 60–140 word prompt (I/O, constraints, data structure, complexity, edge cases, code only) → check language → sample + edges → minimal follow-up with exact failing input/expected/actual → submit.
- **DSA 25 min/higher package:** read signature/return type; check constraints for complexity; handle large sums with `long long`; test empty/single/duplicates; don’t print debug output.
- **Repo debugging:** network tab → API → DB/ORM → UI state; check payload field names, serialization, validation, migration.
- **Feature build:** API contract + pagination + UI states (loading/empty/error/disabled buttons); test complete flow.
- **Prompt writing:** role, input schema, definitions (ties/ordering), strict output format, no prose, malformed/no-data behavior, one example.

*End of Coding Deep Notes.*
