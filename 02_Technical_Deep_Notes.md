# Technical MCQs — Deep Notes, Topic Map & 45-Question Applied Bank

**Separate deep-notes pack** · Capgemini Exceller 2027 (core OA: 20 Technical MCQs + technical interview) · compiled 20 Dec 2026  
Companion docs: `00_MASTER_TOPIC_LIST.md` · `01_AI_Literacy_Deep_Notes.md` · `03_Coding_Deep_Notes.md`

> **Tags:** **[R]** = reported by 2026 candidates/brief · **[A]** = adjacent/fair-game topic not specifically recalled · **[S]** = stretch/awareness.  
> **2026 signal:** candidates most often named **SQL/DBMS** (joins, indexing, ranking, query optimization), **DSA as MCQs**, **pseudocode/OOP/C++**, then CN/OS/APIs/cloud/Git/DevOps/testing. The [A] sections below cover the “not mentioned by candidates but standard” material: OS, transactions/isolation, normalization, linked lists/trees/heaps/DP, security, SDLC, observability.

---

## 1. How technical MCQs are built

Expect three styles: **(1) trace/output**, **(2) pick the right concept/data structure/clause**, **(3) applied scenario/trade-off**. Tricks are usually boundary conditions, one changed keyword (`LEFT` vs `INNER`, `WHERE` vs `HAVING`, `>` vs `>=`), or “best first fix” in an engineering situation.

**Answer strategy:** write down invariants → test the smallest boundary input → eliminate options that are absolute or solve the wrong layer → choose the simplest correct tool.

---

## 2. Programming Logic & Pseudocode

- **Trace with a table:** columns for each changing variable. Test loop condition before body; update happens after body (unless `continue`/`break`).
- **Loop counts:** `for(i=0;i<n;i++)` → n iterations; nested `for(j=i;j<n;j++)` → n(n+1)/2 = O(n²) but exact count differs from n². `break` exits only the innermost loop.
- **Integer division/modulo:** C/C++/Java truncate toward zero (`-7/2 = -3`, `-7%2 = -1`); Python floors (`-7//2 = -4`, `-7%2 = 1`). Always check language in the stem.
- **Short-circuit:** `a && b` skips `b` if `a` false; `a || b` skips `b` if `a` true. Bitwise `&`/`|` evaluate both. This often prevents divide-by-zero/NPE.
- **Increment:** `a[i++]` indexes with old `i`, then increments. `++i` increments first. Avoid modifying the same variable twice in one expression (undefined behaviour in C/C++).
- **Pass-by-value vs reference:** primitives passed by value are copies; C++ `&`/pointer parameters mutate caller; Java passes object references by value (you can mutate object state, not reassign caller’s variable). Arrays/objects passed to functions can usually be mutated.
- **Recursion:** needs shrinking input + reachable base case; each call uses stack space; depth n → O(n) stack (stack overflow risk). Draw call tree for n=3/4.
- **Overflow:** signed 32-bit int max ≈ 2.15×10^9; 20! ≈ 2.43×10^18 fits signed 64-bit (`long long`/`int64_t`), 21! overflows 64-bit. Use 64-bit or BigInteger; check `mid = lo + (hi-lo)/2`.
- **Floating point [A]:** `0.1 + 0.2 != 0.3` exactly; don’t compare floats with `==`; use epsilon. Money → integer cents/BigDecimal.
- **Bitwise [S]:** `x & (x-1)` clears lowest set bit; power of two iff `x>0 && (x & (x-1)) == 0`; XOR finds single unpaired number; left shift `<< 1` multiplies by 2 (watch overflow).

---

## 3. Data Structures & Algorithms

### 3.1 Complexity & constraints

| Complexity | Typical n it handles (≈) | Typical pattern |
|---|---|---|
| O(1) | any | hash lookup, math formula |
| O(log n) | up to 10^18/10^9 | binary search, balanced tree, heap op |
| O(n) | up to 10^7–10^8 | two pointers, sliding window, stack, hash, prefix sum |
| O(n log n) | up to 10^6 | sort, heap top-K, divide & conquer |
| O(n²) | up to ~2000–5000 | nested loops, simple DP, all pairs |
| O(2^n) / O(n!) | n ≤ 20–22 / 10 | subsets/backtracking/permutations |

**Space:** count auxiliary memory, recursion stack, and input/output arrays separately. **Amortised:** dynamic array `push_back` is O(1) amortised; a single resize is O(n).

### 3.2 Core patterns

| Pattern | Trigger in question | Structure | Complexity |
|---|---|---|---|
| Hash map/set | frequency, duplicates, pair sum, grouping, seen-before | unordered_map/set | O(n) average |
| Two pointers | sorted pair sum, palindrome, remove duplicates, container water | indices | O(n) |
| Sliding window | longest/shortest subarray/substring with condition, fixed k | window + map/count | O(n) |
| Prefix sum/product | subarray sum = k, range sum, product except self, divisible by k | prefix array/map | O(n) |
| Stack | matching brackets, undo, previous/next greater/smaller, histogram | stack | O(n) |
| Queue/deque | BFS, sliding-window maximum, level order | queue/deque | O(n) |
| Binary search | sorted search, first/last, answer-space minimisation | low/high | O(log n) or O(n log range) |
| Heap / top-K | K largest/smallest/frequent, merge K lists, running median | min/max-heap | O(n log k) |
| Linked list pointers | cycle, middle, reverse, merge, nth from end | fast/slow, dummy node | O(n) |
| Trees | sorted BST, depth, LCA, path, validation | recursion/queue | O(n) |
| Graphs | connectivity, shortest unweighted, ordering, components | BFS/DFS, topo | O(V+E) |
| Greedy | intervals, scheduling, min coins (canonical), jumps | sort/heap | O(n log n) |
| DP | overlapping subproblems, count ways/min cost/max value | memo/table | states × transition |

### 3.3 Sorting & searching

| Sort | Best | Average | Worst | Space | Stable? | Notes |
|---|---|---|---|---|---|---|
| Bubble | O(n) w/ flag | O(n²) | O(n²) | O(1) | Yes | adjacent swaps |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No* | few swaps |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | great for nearly sorted/online |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | linked lists, external sort |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | worst when pivots unbalanced; randomise pivot |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No | in-place, not cache-friendly |

*Stable if implemented with shifting instead of swapping. **Binary search:** sorted/monotonic predicate; lower_bound = first index with `a[i] >= x`; upper_bound = first `> x`; first occurrence keeps searching left after a match. **BFS** queue = shortest unweighted path; **DFS** recursion/stack = reachability/components/backtracking. **Dijkstra** requires non-negative weights; **Bellman-Ford** handles negatives (O(VE)); **MST** Prim/Kruskal; **topological sort** only DAG (Kahn's indegree/BFS or DFS finish order). **DP:** define state, transition, base, order; 0/1 knapsack iterates capacity downward for 1D; LCS 2D table; LIS O(n log n) with patience; don’t use DP when greedy is provably valid.

---

## 4. DBMS & SQL (highest-yield technical area)

### 4.1 Relational foundations

- **Keys:** super key (any unique identifier), candidate key (minimal), primary key (chosen candidate; unique + NOT NULL, one per table), alternate key (other candidate), foreign key (references PK/unique; enforces referential integrity, can be NULL unless constrained), composite key (multi-column). `UNIQUE` allows NULLs in many engines.
- **Constraints:** NOT NULL, UNIQUE, CHECK, DEFAULT, PK, FK (`ON DELETE/UPDATE CASCADE/SET NULL/RESTRICT`).
- **NULL:** means unknown, not 0/empty. `col = NULL` is unknown; use `IS NULL`. `COUNT(*)` rows; `COUNT(col)` non-null; `AVG/SUM` ignore NULLs. `NOT IN (subquery with NULL)` yields no rows → use `NOT EXISTS`. `NULL = NULL` isn’t true (use `IS NOT DISTINCT FROM` where supported).
- **Normalization:** **1NF** atomic values; **2NF** 1NF + no partial dependency on part of a composite key; **3NF** 2NF + no transitive dependency (non-key → non-key); **BCNF** every determinant is a candidate key. **Denormalization** intentionally duplicates for read speed/analytics. OLTP (normalized transactions) vs OLAP (star schema/warehouse).
- **ER basics [S]:** entity, attribute, relationship, cardinality (1:1, 1:N, M:N via junction table), weak entity.

### 4.2 SQL logical execution order

`FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT (aliases, window functions) → DISTINCT → ORDER BY → LIMIT/OFFSET`

`WHERE` filters rows before grouping and **cannot** use aggregate functions; `HAVING` filters groups after aggregation. You can’t reference a SELECT alias in WHERE (most engines) but can in ORDER BY.

### 4.3 Joins & query patterns

- **INNER JOIN:** matching rows only. **LEFT JOIN:** all left rows + NULL right. **RIGHT JOIN:** mirror. **FULL OUTER:** both. **CROSS JOIN:** Cartesian product. **SELF JOIN:** same table with aliases (employee–manager, pairs).
- **Unmatched rows:** `A LEFT JOIN B ON … WHERE b.key IS NULL`. A filter on B in WHERE after LEFT JOIN removes NULL-extended rows → effectively INNER; put it in ON if you must preserve all A rows.
- **Aggregate:** `GROUP BY dept_id HAVING AVG(salary) > 80000`. Every non-aggregated SELECT column should be grouped or aggregated.
- **Above department average:** join to `(SELECT dept_id, AVG(salary) avg_sal FROM emp GROUP BY dept_id)` or `AVG(salary) OVER (PARTITION BY dept_id)`.
- **Nth highest with ties:** `DENSE_RANK() OVER (ORDER BY salary DESC) = n`; without ties `LIMIT 1 OFFSET n-1`; `MAX(salary) WHERE salary < (SELECT MAX(salary) …)` gives 2nd highest distinct.
- **Ranking:** `ROW_NUMBER()` unique sequential; `RANK()` ties share rank then gap (1,1,3); `DENSE_RANK()` ties share, no gap (1,1,2).
- **CTE vs subquery:** CTE (`WITH`) improves readability/reuse; recursive CTE for hierarchies; optimizer may inline. **UNION** removes duplicates (sort/hash); **UNION ALL** keeps all (faster). **EXISTS** stops at first match, often good for semi-joins; `IN` works but watch NULLs. **Correlated subquery** references outer row (can be O(n²) without index).
- **Window functions [A]:** `SUM() OVER (PARTITION BY … ORDER BY …)` running total; `LAG/LEAD` previous/next row; `NTILE`; unlike GROUP BY, they keep rows.
- **DML/DDL:** DELETE (row-wise, WHERE, triggers, rollback-able), TRUNCATE (all rows, fast, DDL, resets identity in many DBs, usually no WHERE/triggers), DROP (removes table structure). `ALTER` changes schema. `GRANT/REVOKE` DCL; `COMMIT/ROLLBACK/SAVEPOINT` TCL.
- **Views:** virtual table from a query; simplifies access/security; simple views may be updatable; materialized views store results (refresh needed). **Stored procedures/functions:** precompiled logic near data; triggers run automatically on events (use sparingly).

### 4.4 Indexes & optimization [R]

- **B+ tree index:** balanced, range scans + equality O(log n); data warehouses may use bitmap/hash. **Clustered index** determines physical row order (usually PK; one per table; InnoDB stores rows in PK order); **non-clustered/secondary** stores key + row locator; many allowed.
- **Composite index `(a,b,c)`:** leftmost prefix rule — helps predicates on `(a)`, `(a,b)`, `(a,b,c)`; equality then range (`a=5 AND b>10`) works well; skipping `a` (only `b`) does not seek. Column order matters.
- **Covering index:** contains all columns needed by query → index-only scan. **Selectivity:** high-cardinality columns benefit more; low-selectivity booleans less.
- **Costs:** every INSERT/UPDATE/DELETE maintains indexes → slower writes, disk/memory. Unused indexes are pure overhead. Functions/arithmetic on indexed column in WHERE (`WHERE YEAR(created_at)=2026`, `WHERE salary+0=…`) can disable index use → rewrite range predicate. Leading wildcard `LIKE '%abc'` can’t use a B-tree for seek. `SELECT *` fetches unneeded columns; avoid N+1 queries (ORM fetch parent + one query per child → use JOIN/eager loading/batch).
- **Optimization workflow:** `EXPLAIN`/execution plan → find full scans/high rows examined/sorts → add/adjust indexes, rewrite query, avoid N+1, paginate (keyset > huge OFFSET), cache where appropriate, keep statistics updated. More indexes ≠ faster overall.

### 4.5 Transactions, concurrency & NoSQL [A]

- **ACID:** Atomicity (all-or-nothing/undo log), Consistency (constraints/valid state), Isolation (concurrent transactions don’t corrupt), Durability (committed survives crash/redo log/WAL).
- **Anomalies:** dirty read (read uncommitted), non-repeatable read (same row changes), phantom read (new rows satisfy predicate), lost update (two read-modify-write overwrite).
- **Isolation levels:** READ UNCOMMITTED (all anomalies possible) → READ COMMITTED (no dirty reads; Oracle/Postgres default) → REPEATABLE READ (no non-repeatable; phantoms possible in theory; MySQL InnoDB uses next-key locks/MVCC) → SERIALIZABLE (none; slowest). Know the trade-off: consistency vs concurrency.
- **Locks/deadlock:** shared/exclusive; two-phase locking; deadlock = circular wait; DB detects and aborts one victim; prevention = consistent lock ordering, short transactions, timeouts.
- **NoSQL [S]:** key-value (Redis, DynamoDB), document (MongoDB), column-family (Cassandra/HBase), graph (Neo4j). Choose document/flexible schema for evolving aggregates; graph for relationships; key-value for caching/simple lookups; relational for transactions/joins/integrity. **CAP awareness:** during a network partition choose consistency or availability; PACELC adds latency trade-off. Replication (read scaling/failover; async lag/stale reads) vs sharding (horizontal partition; choose shard key; cross-shard joins/transactions hard).

---

## 5. OOP & C++

### 5.1 Pillars & concepts

- **Encapsulation:** bundle state + methods, hide invariants behind interface (private balance, validated withdraw). **Abstraction:** expose essential behaviour, hide implementation (interface/abstract class). **Inheritance:** is-a reuse/extension. **Polymorphism:** one interface, many forms (compile-time overloading/templates; runtime virtual functions).
- **Class vs object:** blueprint vs instance. **Constructor:** initialises object, same name as class, no return type, can overload; default/copy/parameterised; initializer list for const/reference members. **Destructor:** cleanup, `~Class()`, no params, one per class. **Order:** base constructor → derived constructor → derived destructor → base destructor.
- **Access:** `private` (class only), `protected` (class + derived), `public` (all); `friend` breaks encapsulation deliberately; `static` belongs to class (one copy, no `this`); `const` method doesn’t modify object; `final` (C++/Java)/`sealed` prevents override/inherit.
- **Overloading vs overriding:** overloading = same name, different parameters, same scope, compile-time; overriding = derived redefines base `virtual` with identical signature, runtime dispatch through base pointer/reference. Return-type-only difference is illegal. C++ `override` keyword catches mismatches (e.g., missing `const` → accidental hiding).
- **Virtual functions & vtable:** base declares `virtual`; object has vptr → vtable of most-derived overrides; call via base pointer/reference dispatches dynamically. Without `virtual`, resolved by static type. Default arguments resolved statically; constructors/destructors calling virtual functions use current-construction type (don’t call pure virtual from ctor/dtor).
- **Virtual destructor:** if a class is meant to be deleted through base pointer and has virtual functions, destructor must be `virtual`; otherwise derived destructor is skipped → leak/undefined behaviour. `virtual ~Base() = default;`.
- **Pure virtual/abstract:** `virtual void f() = 0;` makes class abstract (can’t instantiate; can hold pointers/references; may have data/implemented methods). Derived must override all pure virtuals or remain abstract. **Interface:** contract with no state (Java interface; C++ abstract class with pure virtuals). Use abstract class for shared fields/partial implementation, interface for capability.
- **Java/C++ differences [S]:** Java has no pointers (references), single class inheritance + multiple interfaces; C++ supports multiple inheritance → diamond ambiguity → virtual inheritance; Java `super`/C++ `Base::`; Java GC vs C++ manual/RAII/smart pointers (`unique_ptr`, `shared_ptr`, `weak_ptr` to break cycles).
- **Shallow vs deep copy:** default copy copies pointer addresses (both objects share memory → double free/mutation); deep copy allocates new resource. Rule of three/five (copy ctor, copy assign, dtor, move ctor, move assign).
- **Composition vs inheritance:** has-a vs is-a; composition is more flexible, avoids fragile base class/diamond. **SOLID [A]:** Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion. **Design patterns [S]:** know names/one-liners: Factory, Singleton (global state caveats), Observer, Strategy, Decorator, Adapter, MVC.

### 5.2 Quick output templates

- `Base* p = new Derived(); p->show();` → **Base** if `show()` not virtual, **Derived** if virtual.
- With virtual destructor `B(){cout<<"B";} D(){cout<<"D";} ~D(){"d"} ~B(){"b"}`: `B* p=new D(); delete p;` → **BDdb**. Without virtual dtor → only `Bb` (UB).
- `Animal a;` with pure virtual → compile error. Derived missing override → still abstract.

---

## 6. Operating Systems [A]

- **Process vs thread:** process = program in execution with own address space, resources, PCB; threads = lightweight execution units within a process sharing code/data/heap/files but with own registers, stack, PC, thread ID. Context switch between processes heavier (page tables/TLB) than threads. IPC: pipes, message queues, shared memory (fastest, needs synchronisation), sockets, signals.
- **Process states:** new → ready → running → waiting/blocked → terminated; interrupts/preemption move running→ready.
- **Scheduling:** FCFS (convoy effect), SJF (optimal avg waiting but starvation; needs burst estimate), SRTN preemptive, Priority (starvation → aging), Round Robin (time quantum; responsive; quantum too small = overhead, too large = FCFS), Multilevel feedback queues. Metrics: waiting, turnaround (`completion - arrival`), response, throughput. Know how to draw Gantt chart for RR/FCFS.
- **Synchronisation:** critical section requirements: mutual exclusion, progress, bounded waiting. Race condition = outcome depends on interleaving. Mutex (binary lock ownership), semaphore (integer counter, wait/P and signal/V; binary vs counting), monitor (condition variables + mutex), spinlock (busy-wait, useful when wait short/multicore). Classic problems [S]: producer–consumer (bounded buffer), readers–writers, dining philosophers.
- **Deadlock:** four Coffman conditions — mutual exclusion, hold and wait, no preemption, circular wait — all must hold. Handling: prevention (break a condition, e.g., consistent lock ordering/request all at once), avoidance (safe state/Banker’s algorithm; resource allocation graph), detection + recovery (abort/rollback victim), ignore (Ostrich; common in general OS). Distinguish deadlock from starvation (never scheduled) and livelock (busy changing state, no progress).
- **Memory:** logical vs physical; MMU; contiguous allocation → external fragmentation; paging (fixed-size pages/frames, page table, internal fragmentation), segmentation (variable, logical units, external fragmentation); TLB cache for translations; page fault → load page from disk (demand paging); thrashing = excessive paging due to too many processes/few frames → reduce multiprogramming or add memory; working set. Virtual memory gives isolation + illusion of more memory. Stack (function frames, local vars, grows down) vs heap (dynamic allocation, grows up, fragmentation).
- **File systems/I/O [S]:** inode stores metadata + pointers to data blocks (name kept in directory); contiguous/linked/indexed allocation; RAID 0 stripe (speed, no redundancy), RAID 1 mirror, RAID 5 parity. Caching/locality (temporal/spatial) underpins CPU caches, TLB, page cache.

---

## 7. Computer Networks & APIs [R/A]

- **Layers:** OSI 7 (Physical, Data Link, Network, Transport, Session, Presentation, Application) vs TCP/IP 4/5 (Network Access/Link, Internet, Transport, Application; Physical+Link). Encapsulation: data → segment (TCP) → packet (IP) → frame (Link) → bits. Devices: hub (L1), switch/bridge (L2 MAC), router (L3 IP), gateway/proxy/L4 load balancer (various).
- **TCP vs UDP:** TCP connection-oriented, reliable, ordered, flow control (window), congestion control (slow start, AIMD), 3-way handshake SYN → SYN-ACK → ACK, 4-way close; used by HTTP/1–2, SMTP, SSH, file transfer. UDP connectionless, no delivery/order guarantees, low overhead, no handshake; used by DNS (mostly), DHCP, VoIP, games, streaming, QUIC/HTTP3. TCP “reliable” doesn’t prevent application duplicates — hence idempotency.
- **Addressing:** IPv4 32-bit dotted decimal, IPv6 128-bit hex; private ranges 10/8, 172.16/12, 192.168/16; NAT maps private→public; CIDR `/24` = 256 addresses (254 usable) on IPv4; subnet mask separates network/host; ARP resolves IP→MAC on local network; DNS resolves name→IP (hierarchy: root → TLD → authoritative; recursive resolver + caching with TTL); DHCP assigns IP/gateway/DNS; ICMP for ping/traceroute.
- **HTTP:** stateless request/response over TCP (HTTP/2 multiplexes streams over one connection; HTTP/3 over QUIC/UDP). Methods: GET (safe, idempotent, cacheable), POST (create/process, neither safe nor idempotent by default), PUT (full replace, idempotent), PATCH (partial, not necessarily idempotent/safe), DELETE (idempotent), HEAD, OPTIONS (CORS preflight). Safe = doesn’t change server state; idempotent = repeated identical requests have same effect as one.
- **Status codes:** 200 OK, 201 Created, 204 No Content; 301/302/304; 400 Bad Request, 401 Unauthenticated, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 408 Timeout, 409 Conflict, 410 Gone, 412 Precondition Failed, 415 Unsupported Media Type, 422 Unprocessable Entity, 429 Too Many Requests; 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.
- **Headers/cookies/auth:** Content-Type, Accept, Authorization, Cache-Control, ETag/If-None-Match (304), CORS (`Access-Control-Allow-Origin/Methods/Headers`, preflight OPTIONS; enforced by browser; `*` incompatible with credentials). Cookies store session ID; set `HttpOnly`, `Secure`, `SameSite`. **Authentication** proves identity (password, OAuth, JWT, MFA); **authorization** decides permissions (RBAC/ABAC). JWT = signed claims (not encrypted; don’t store secrets; validate signature/exp/aud); OAuth2 = delegated authorization framework (authorization code + PKCE for web/mobile, client credentials for service); API key identifies app/project, not a user session; access token is scoped, time-limited.
- **HTTPS/TLS:** TLS handshake authenticates server cert (CA chain), negotiates keys, provides confidentiality + integrity; symmetric encryption for data after asymmetric key exchange. HTTPS does not prevent SQLi/XSS/broken authorization.
- **REST & API design:** resources/URIs, HTTP verbs, statelessness, representations (JSON), standard statuses; versioning (`/v1` or header); pagination (offset/limit or cursor/keyset); filtering/sorting; rate limiting (429 + Retry-After/token bucket); caching; retries with backoff+jitter; idempotency keys for POST payments/orders; webhooks (signed); GraphQL (single endpoint, client-specified fields; caching/complexity challenges) and gRPC (HTTP/2 + protobuf, internal service RPC) awareness. Load balancer (L4/L7, health checks), reverse proxy (TLS termination, caching/compression), API gateway (auth, rate limits, routing), CDN (edge static content), WebSocket (full-duplex after HTTP upgrade for real-time).

---

## 8. Software Engineering, Git, DevOps, Cloud & Security

- **SDLC:** requirements → design → implementation → testing → deployment → maintenance; Waterfall (sequential, fixed requirements) vs Agile (iterative, feedback); Scrum (sprints, roles PO/SM/dev, backlog, daily standup, review, retro, velocity, story points) vs Kanban (continuous flow, WIP limits). Estimation: story points vs hours; tech debt; code review.
- **Git:** snapshot-based DAG; working dir → staging (index) → local repo → remote. `commit`, `branch`, `checkout/switch`, `merge` (merge commit, preserves history), `rebase` (replays commits → linear history, **rewrites hashes**; never rebase shared public branches), `cherry-pick` (copy a commit), `stash`, `fetch` vs `pull` (fetch+merge), `tag`. **Undo:** `revert` creates inverse commit (safe on shared branch); `reset --soft/--mixed/--hard` moves branch pointer (hard discards changes; local only); `restore` working file; `amend` rewrites last commit (not pushed/shared). Conflicts: edit markers, `git add`, continue/rebase/merge. `.gitignore` for build/secret files; PR reviews; feature branch workflow.
- **CI/CD:** continuous integration (frequent merges + automated build/tests), continuous delivery (always releasable, manual approve), deployment (auto to prod). Pipeline: checkout → install/cache → lint/typecheck → unit/integration tests (parallel/shard) → security/dependency scan → build artifact/image → deploy staging → smoke/E2E → deploy prod (blue-green: two envs switch; canary: small % traffic; rolling; feature flags decouple deploy/release). Pipeline slowness: profile bottleneck, cache deps, parallelise, impacted tests on PR + nightly full suite, don’t skip quality gates.
- **Containers/cloud:** Docker image (immutable layers; Dockerfile) vs container (running instance; shares host kernel; namespaces/cgroups isolation) vs VM (hypervisor + guest OS, heavier, stronger isolation). Registry pushes/pulls; volumes for persistence; orchestration (Kubernetes: pods, deployments, services, scaling/self-healing; awareness [S]). Cloud models: IaaS (VMs/network/storage; you manage OS+app), PaaS (provider manages OS/runtime; you deploy code), SaaS (finished app), FaaS/serverless (event functions, scale-to-zero, cold starts). Auto-scaling, load balancers, object storage, managed DBs; shared responsibility (provider secures cloud, customer secures data/IAM/config).
- **Resilience & observability [A]:** timeout; retry only idempotent/with key + exponential backoff + jitter + cap; circuit breaker (closed→open→half-open); bulkhead; rate limiting/load shedding; graceful degradation. Logs (structured, request IDs, levels, no secrets/PII), metrics (latency/error rate/traffic/saturation — RED/USE), traces (distributed spans), health checks, alerting on symptoms/SLOs. Cache strategies: cache-aside (lazy), read-through, write-through (sync both), write-behind (async, risk), TTL + invalidation/versioned keys; cache stampede mitigation; Redis eviction. Message queues (Kafka/RabbitMQ/SQS): async decoupling, buffering, retries/DLQ, at-least-once → idempotent consumers; at-most-once vs exactly-once caveats. Monolith vs microservices (independent deploy/scaling vs distributed complexity); CAP/PACELC.
- **Security:** **CIA** confidentiality/integrity/availability; authentication vs authorization; least privilege; defence in depth; hashing (one-way; bcrypt/Argon2 + salt for passwords, not MD5/SHA alone) vs encryption (reversible; symmetric AES, asymmetric RSA/ECC, TLS hybrid) vs encoding (not security; Base64). **OWASP-style:** SQL injection (parameterised queries/ORM, least DB privilege), XSS stored/reflected/DOM (output encoding, CSP, `textContent`), CSRF (anti-CSRF tokens, SameSite), IDOR (object-level authorization), SSRF (validate/allowlist outbound URLs), command injection (avoid shell, use arg arrays), insecure deserialization, broken access control, security misconfiguration, vulnerable dependencies, secrets in repo. Never log secrets; secrets manager/env; leaked key → revoke/rotate immediately + purge history; input validation server-side (client-side is UX only); WAF is extra layer not fix. OAuth/JWT pitfalls (alg none, no exp check, storing tokens in localStorage XSS risk).
- **Testing [A]:** unit (isolated, fast, mock dependencies), integration (modules/DB/API together), system/E2E (full flow), UAT/acceptance; black-box (behaviour) vs white-box (internals); regression, smoke, sanity, exploratory; TDD red-green-refactor; equivalence partitioning + boundary value analysis; mock/stub/fake/spy; coverage is necessary-not-sufficient; flaky tests quarantine + root cause. Performance: load vs stress vs spike vs soak; latency percentiles (p50/p95/p99) not just average; throughput; bottleneck analysis. Accessibility awareness (WCAG basics, semantic HTML, labels, keyboard, contrast).

---

## 9. Rapid-Fire Cheat Sheet

| Concept | One-line answer |
|---|---|
| DBMS highest-yield traps | `LEFT JOIN … WHERE right.col IS NULL`; WHERE vs HAVING; DENSE_RANK for ties; composite index leftmost prefix |
| Transaction anomalies | dirty read, non-repeatable read, phantom, lost update |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Normal forms | 1NF atomic; 2NF no partial on composite key; 3NF no transitive dependency; BCNF every determinant candidate key |
| Hash lookup | O(1) average, O(n) worst-case collisions |
| Quicksort worst | O(n²) unbalanced pivots; average O(n log n) |
| Dijkstra | non-negative weights; priority queue; O((V+E)logV) |
| Inorder BST | sorted order |
| Virtual destructor | required for deleting derived via base pointer |
| `BDdb` | base ctor → derived ctor → derived dtor → base dtor |
| Overload vs override | same name diff params compile-time vs same signature virtual runtime |
| Process vs thread | separate address space vs shared address space, own stack/registers |
| Deadlock 4 conditions | mutual exclusion, hold & wait, no preemption, circular wait |
| Thrashing | excessive paging; reduce degree of multiprogramming/add RAM |
| TCP vs UDP | reliable ordered connection vs lightweight unreliable datagrams |
| 401 vs 403 vs 409 | unauthenticated vs forbidden vs state/version conflict |
| PUT vs POST vs PATCH | idempotent full replace vs create/process vs partial update |
| HTTPS | TLS confidentiality/integrity/server auth; not app authorization/SQLi fix |
| Docker vs VM | shares host kernel vs guest OS on hypervisor |
| Git revert vs reset | safe new inverse commit on shared branch vs rewrite local pointer/discard |
| Race fix | mutex/atomic/immutable state; `count++` not atomic |
| Retry storm fix | timeout + bounded retries + exponential backoff + jitter + circuit breaker |
| Leaked secret | revoke/rotate immediately, audit, purge history, secret manager + scanning |
| Cached stale data | TTL + write-through/invalidation/versioned keys |
| Password storage | salted bcrypt/Argon2 hash, never plaintext/reversible encryption/MD5 |

---

## 10. Applied Question Bank — 45 MCQs

### A. Logic & pseudocode (Q1–Q5)

**TQ-01.** `int s=0; for(int i=1;i<=6;i+=2) s+=i;` What is `s`? A. 9 B. 12 C. 16 D. 21  
**Answer: A (9).** i takes 1, 3, 5 (7 > 6 stops) → 1+3+5=9. Trap: summing 1..6 or including 6.

**TQ-02.** `int x=-7; cout << x/2 << " " << x%2;` in C++? A. -3 -1 B. -4 1 C. -3 1 D. -4 -1  
**Answer: A.** C++ truncates toward zero: -7/2 = -3, remainder -1 (satisfies -3*2 + (-1) = -7). Python would give -4 1.

**TQ-03.** `bool ok=false; int a=5; if(ok && 10/(a-5) > 1) cout<<"X"; else cout<<"Y";` prints? A. X B. Y C. runtime error D. compile error  
**Answer: B.** `&&` short-circuits; division never evaluated when ok false. With `&` it would divide by zero.

**TQ-04.** `void f(int a, int &b){a=10; b=20;} int main(){int x=1,y=2; f(x,y); cout<<x<<" "<<y;}` → ? A. 10 20 B. 1 20 C. 10 2 D. 1 2  
**Answer: B.** `a` is a copy; `b` is a reference alias to y → y becomes 20.

**TQ-05.** How many iterations for `for(int i=0;i<4;i++) for(int j=i;j<4;j++)`? A. 8 B. 10 C. 16 D. 6  
**Answer: B (10).** 4+3+2+1 = 10 = n(n+1)/2, not n²=16.

### B. DSA (Q6–Q14)

**TQ-06.** Which operation is O(log n) worst-case on a sorted array of n? A. Linear search B. Binary search C. Insert at front D. Find maximum  
**Answer: B.** Half interval each step. Find max is O(n); insertion front O(n) due shifting.

**TQ-07.** Best average complexity for checking whether two unsorted arrays share any element (n, m sizes)? A. O(nm) only B. Insert smaller into hash set, scan larger → O(n+m) average C. O(log n + log m) D. O(n log n) only  
**Answer: B.** Hash set membership O(1) average; sorting both + two pointers is O(n log n + m log m), also fine but slower average than hash.

**TQ-08.** Which structure for “nearest greater element on the right” in O(n)? A. Queue B. Monotonic decreasing stack scanning right-to-left C. Max-heap D. Trie  
**Answer: B.** Pop ≤ current, top is next greater; each index once. Heap gives global max, not nearest.

**TQ-09.** `unordered_map` lookup worst-case O(n) because: A. Hash collisions can chain/probe into one bucket B. Maps cannot store integers C. Rehashing is forbidden D. It sorts keys  
**Answer: A.** Average O(1) assumes good hash/distribution; adversarial collisions degrade to linear.

**TQ-10.** For `count subarrays with sum = K` (positive and negative numbers), which handles it in O(n) average? A. Sliding window only B. Prefix sum + hash map of earlier prefix frequencies C. Binary search D. Sort array  
**Answer: B.** Count `prefix[j] - K` seen before; sliding window fails with negatives; sorting destroys contiguity.

**TQ-11.** What does `mid = lo + (hi - lo) / 2` avoid compared with `(lo + hi) / 2`? A. Infinite loops B. Integer overflow when lo+hi exceeds int range C. Off-by-one D. Duplicate values  
**Answer: B.** Safe for 64-bit/large indices. Loop progress still depends on `lo = mid+1` / `hi = mid-1`.

**TQ-12.** Level-order traversal of a binary tree uses: A. Stack B. Queue C. Min-heap D. Hash set  
**Answer: B.** BFS queue; size snapshot per level for level lists/right view.

**TQ-13.** Dijkstra with a negative edge weight is unsafe because: A. Priority queues cannot store negatives B. A later negative edge may improve an already-finalised vertex C. Graph must be a tree D. Negative edges always form cycles  
**Answer: B.** Use Bellman-Ford for negative edges (no negative cycle) or Johnson reweighting.

**TQ-14.** 0/1 knapsack DP with 1D array `dp[0..W]`: why iterate capacity `w` downward? A. To allow reusing the same item unlimited times B. To ensure each item is used at most once by reading previous-iteration states C. To sort weights D. Downward iteration reduces time to O(W)  
**Answer: B.** Upward iteration would read updated `dp[w-wt]` from same item → unbounded knapsack. Downward keeps 0/1.

### C. DBMS & SQL (Q15–Q23)

**TQ-15.** `users(id,name)`, `orders(id,user_id,total)`. Return all users including those with zero orders; for users with orders show each order row, with NULLs otherwise. Correct join? A. `users INNER JOIN orders` B. `users LEFT JOIN orders ON users.id=orders.user_id` C. `orders LEFT JOIN users` D. `users CROSS JOIN orders`  
**Answer: B.** Left table users preserved.

**TQ-16.** To list users with NO orders using the schema above: A. `users LEFT JOIN orders ON users.id=orders.user_id WHERE orders.id IS NULL` B. `users INNER JOIN orders … WHERE orders.total=0` C. `orders RIGHT JOIN users … WHERE users.id IS NULL` D. `SELECT COUNT(*) FROM orders`  
**Answer: A.** Anti-join pattern; B finds zero-total orders not missing orders; C would test orders.id null not users without orders.

**TQ-17.** `SELECT dept_id, AVG(salary) FROM emp GROUP BY dept_id HAVING AVG(salary) > 50000;` Why HAVING not WHERE? A. WHERE cannot filter rows B. HAVING filters groups after aggregation; AVG is not available row-wise in WHERE C. HAVING runs before GROUP BY D. WHERE is slower  
**Answer: B.** Row filters go in WHERE before grouping; group aggregate conditions in HAVING.

**TQ-18.** Salaries: 100, 100, 80, 60. Which returns 80 for “second highest distinct”? A. `ORDER BY salary DESC LIMIT 1 OFFSET 1` B. `DENSE_RANK() OVER (ORDER BY salary DESC)=2` C. `RANK() OVER (ORDER BY salary DESC)=2` D. `ORDER BY salary ASC LIMIT 1`  
**Answer: B.** 100→dense rank 1, 80→2. A returns 100 (duplicate row at offset 1); C gives 100→1, 80→3 so no row =2; D returns 60.

**TQ-19.** Index `(dept_id, salary)`. Which predicate can seek efficiently using the index? A. `WHERE salary > 50000` only B. `WHERE dept_id = 3 AND salary > 50000` C. `WHERE LOWER(dept_id) = '3'` D. `ORDER BY salary` alone  
**Answer: B.** Equality on leading column then range on second; B-trees ordered by dept_id first, then salary. Functions on column/only trailing column don’t get leftmost seek.

**TQ-20.** A table `EMP(emp_id PK, dept_id, dept_name)` where dept_name depends only on dept_id (not on emp_id). Which normal form is violated? A. 1NF B. 2NF C. 3NF D. None  
**Answer: C.** Transitive dependency emp_id → dept_id → dept_name; store dept_name in a separate DEPT table. (Assuming atomic values and single-column PK, 1NF/2NF hold.)

**TQ-21.** Which isolation anomaly is “a transaction re-runs the same range query and sees new rows inserted by another committed transaction”? A. Dirty read B. Non-repeatable read C. Phantom read D. Lost update  
**Answer: C.** Phantom = new rows in a range; non-repeatable = same row’s value changes; dirty = uncommitted data; lost update = overwritten concurrent write.

**TQ-22.** A table has 5 indexes. A bulk `INSERT` of 1 million rows becomes slower than expected. Most likely reason? A. Indexes must be updated for every inserted row; extra structures cost write time/storage B. Indexes disable transactions C. Primary keys stop working D. SELECT queries run first  
**Answer: A.** Indexes speed reads but tax writes. Bulk-load tactics: drop/rebuild or minimal indexes where appropriate.

**TQ-23.** A page of 50 posts triggers 1 query for posts + 50 queries for authors. What is this and the best fix? A. Deadlock; add retries B. N+1 query problem; fetch authors via JOIN or batched `IN`/eager loading C. Normalization; split tables more D. Cache stampede; raise TTL  
**Answer: B.** N+1. Eager load/JOIN or batch. (COUNT question: 51 total queries.)

### D. OOP & C++ (Q24–Q29)

**TQ-24.** `struct A{A(){cout<<"A";} ~A(){cout<<"a";}}; struct B:A{B(){cout<<"B";} ~B(){cout<<"b";}}; int main(){B x;}` prints? A. ABba B. ABab C. BAba D. ABab reversed  
**Answer: A.** Base ctor A → derived ctor B → derived dtor b → base dtor a.

**TQ-25.** With `struct A{virtual void f(){cout<<"A";}}; struct B:A{void f() override{cout<<"B";}};` what does `A* p=new B(); p->f();` print? A. A B. B C. AB D. compile error  
**Answer: B.** Virtual dispatch through vtable uses most-derived override.

**TQ-26.** Which declaration makes `delete basePtr` properly call derived destructor? A. `virtual ~Base();` B. `~Base() = 0;` only C. `static ~Base();` D. Nothing needed  
**Answer: A.** Virtual destructor ensures derived then base destruction. Pure virtual destructor still needs a definition and doesn’t replace virtual destructor semantics.

**TQ-27.** A class has `virtual void draw()=0;` and no other pure virtuals. Which is true? A. It can be instantiated if no object is created with `new` B. It is abstract; derived must implement draw() to be instantiated C. It cannot have constructors D. Derived classes cannot add data members  
**Answer: B.** Abstract classes can have constructors/data/implemented methods; cannot instantiate directly.

**TQ-28.** `int add(int,int)` and `double add(double,double)` in one class is: A. Overriding B. Overloading resolved at compile time C. Runtime polymorphism D. Invalid duplicate definition  
**Answer: B.** Same name, different parameter list → overload; return type alone would be invalid.

**TQ-29.** `struct Base{ void show(){cout<<"B";} }; struct D:Base{ void show(){cout<<"D";} }; Base* p=new D(); p->show();` prints: A. B B. D C. BD D. runtime error  
**Answer: A.** Non-virtual → static type Base decides. Add `virtual` in Base (and `override` in D) to print D.

### E. Operating Systems (Q30–Q34)

**TQ-30.** Which is shared by threads of the same process? A. Stack and registers B. Heap, global data, open files, code C. Page table only per-thread D. PID and process ID  
**Answer: B.** Threads share address space (code/data/heap) and resources; each has own stack, registers, PC, thread ID. Processes don’t share address space by default.

**TQ-31.** Which schedule can cause the convoy effect and is non-preemptive? A. Round Robin B. FCFS C. SRTN D. Multilevel feedback  
**Answer: B.** One long CPU-bound job delays many short jobs (FCFS). Round Robin is preemptive time-sliced.

**TQ-32.** A process spends most time paging because it has too few frames while too many processes are resident. This is: A. Fragmentation B. Thrashing C. Deadlock D. Starvation  
**Answer: B.** Thrashing: high page-fault rate, low CPU utilisation; fix by reducing multiprogramming/adding memory/working-set tuning.

**TQ-33.** Which is NOT one of the four necessary conditions for deadlock? A. Mutual exclusion B. Hold and wait C. Preemption D. Circular wait  
**Answer: C.** The condition is **no preemption**; breaking any one condition prevents deadlock. Consistent lock ordering breaks circular wait.

**TQ-34.** Two threads do `balance = balance + 10` and `balance = balance - 10` concurrently without locks; final balance can be wrong. This is: A. Race condition/lost update B. Deadlock C. Thrashing D. Fragmentation  
**Answer: A.** Read-modify-write interleaving loses updates; use mutex/atomic transaction.

### F. Networks & APIs (Q35–TQ-39)

**TQ-35.** Which pair is correct? A. DNS: IP→MAC; ARP: name→IP B. DNS: name→IP; ARP: IP→MAC on local link C. Both resolve domain names D. DNS uses only TCP; ARP uses HTTP  
**Answer: B.** DNS resolves hostnames to IPs (UDP 53 mostly; TCP for large/zone transfers), ARP finds MAC for local IP.

**TQ-36.** A client retries `POST /payments` after a timeout and gets double-charged. Best API-level fix? A. Switch to GET B. Client-generated `Idempotency-Key` per payment attempt, stored server-side with unique constraint and cached result C. Increase client timeout only D. Return 200 before charging  
**Answer: B.** Makes retries safe for non-idempotent creation; server returns original outcome.

**TQ-37.** Browser at `https://app.example.com` fetches `https://api.other.com`; response blocked by CORS. Why? A. HTTPS expired B. Browser same-origin policy; API must allow the origin via CORS headers/preflight (or proxy same-origin) C. API only accepts POST D. Wrong DNS  
**Answer: B.** CORS is browser-enforced; server config `Access-Control-Allow-Origin/Methods/Headers` + OPTIONS handling. Postman doesn’t enforce it.

**TQ-38.** Which HTTP method is safest to retry automatically after a network timeout on the same resource? A. POST without key B. PUT with same full representation C. PATCH incrementing a counter D. None  
**Answer: B.** PUT is idempotent: repeating replaces with same state. GET/DELETE also idempotent; POST creates duplicates; non-idempotent PATCH may compound.

**TQ-39.** An API returns 403 while user is logged in; returns 401 when token expired. Which is correct? A. 401 authn failed/missing; 403 authenticated but not authorized B. 401 forbidden; 403 unauthenticated C. Both mean not found D. 403 only for server crash  
**Answer: A.** 401 = who are you?; 403 = I know you, you lack permission.

### G. SE, Git, DevOps, Cloud & Security (Q40–Q45)

**TQ-40.** A teammate rebased a shared `develop` branch and force-pushed; others had pulled it. What problem? A. History rewritten, commit hashes changed → divergent branches/conflicts/lost work B. Docker images invalid C. Database deadlocks D. Only commit messages lost  
**Answer: A.** Rebase rewrites commits; don’t rewrite shared public history. Use merge on shared branches; rebase private feature branches only.

**TQ-41.** A production secret key was committed 3 days ago, then deleted in a new commit. Best action? A. Rename variable; history is clean enough B. Revoke/rotate key now, audit usage, purge from history, move to secret manager, add scanning C. Make PR private D. Change Git author  
**Answer: B.** Deleted file remains in Git history/clones; rotation is the only reliable containment.

**TQ-42.** CI pipeline: build 3m, tests 18m, deploy 2m. What is the best first improvement? A. Skip tests on Fridays B. Profile tests; parallelise/shard, cache deps, run impacted tests on PRs + full nightly; keep gates C. Remove alerts D. Add more manual approvals  
**Answer: B.** Test stage is 78% of duration; attack bottleneck without removing quality gates.

**TQ-43.** A Docker container differs from a VM mainly because: A. Containers share host OS kernel and package app+dependencies; VMs run guest OS on hypervisor B. Containers don’t isolate processes C. VMs can’t run Linux D. Containers need no image  
**Answer: A.** Containers = OS-level isolation via namespaces/cgroups; lighter/faster; weaker isolation boundary than VM.

**TQ-44.** Which SQL-injection mitigation is correct? A. Client-side JavaScript validation only B. Parameterised queries/prepared statements, allowlist validation and least-privilege DB user C. Hide error messages only D. Use HTTPS only  
**Answer: B.** Parameters separate code from data; validation and least privilege reduce impact. WAF/error hiding are not fixes.

**TQ-45.** A service calls a flaky downstream API. Which design best prevents cascading retry storms? A. Retry immediately in an infinite loop B. Timeouts + bounded retries with exponential backoff and jitter + circuit breaker C. Remove all logging D. Double the thread pool on every failure  
**Answer: B.** Backoff/jitter reduce synchronized load; timeouts free resources; circuit breaker fails fast; combine with idempotency and fallbacks.

*End of Technical Deep Notes.*
