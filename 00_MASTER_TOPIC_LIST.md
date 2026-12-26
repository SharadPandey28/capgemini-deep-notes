# Capgemini Exceller 2027 — Master Topic List & Evidence Tracker

**Separate deep-notes pack** · compiled 20 Dec 2026 · not part of the earlier website.

> **Evidence key**
> - **[R] Reported in 2026 drives** — explicitly recalled by candidates (or in the attached brief) for the 2027-batch drives held Sep–Dec 2026.
> - **[A] Adjacent / fair game** — not specifically recalled by candidates, but standard for this syllabus and plausible as applied MCQs or follow-ups. **This is where most “they didn’t mention it” surprises come from.**
> - **[S] Stretch / edge** — lower probability for a fresher MCQ round; know the one-line idea if you have time, don’t deep-dive before P0/P1 is solid.
>
> **Priority key:** **P0** = must know cold · **P1** = high-yield, know with examples · **P2** = awareness / if time.
> **Note:** no official syllabus or cutoff is public. [R] means candidate-reported frequency, not an official guarantee. A topic marked [A] can still appear; a topic marked [R] can be absent from your slot.

---

## 0. English Communication — Round 1 (online from home, ≈30–60 min)

| # | Topic / skill | Status | Priority | Deep notes |
|---|---|---|---|---|
| E01 | Grammar / sentence correction: SVA, modifiers, pronouns, relative pronouns, countable/uncountable, tenses, articles, prepositions, comparatives, parallelism, conditionals, reported speech, redundancy | [R] | P0 | `04_English_Communication_Deep_Notes.md` §2 |
| E02 | Reading comprehension: main idea, detail, inference, purpose, tone, NOT/EXCEPT | [R] | P0 | §3 |
| E03 | Listening: conversation/short talk; gist, names, numbers, reasons, comparisons, final decision | [R] | P0 | §4 |
| E04 | Speaking: 2 prompts × 60–90 s; mistake/lesson, future of collaboration, image comparison, opinion/workplace | [R] | P0 | §5 |
| E05 | Writing: vacation-handover email, status email/update, client escalation/workaround, bug report, meeting follow-up; 50–100 words | [R] | P0 | §6 |
| E06 | Situational judgement: scope creep, missing context, conflicting priorities, owning mistakes, handoff, ambiguity, unsafe shortcut | [R] | P0 | §7 |
| E07 | Exam-day timing, proctoring & environment (camera/mic/screen, Safe Exam Browser, one overall timer) | [R]/[A] | P0 | §10 |
| E08 | Vocabulary/confusables, active voice, concision, professional tone, proofreading under time | [A] | P1 | §2, §6 |
| E09 | Pronunciation, fillers, fluency under pressure, image-description vocabulary | [A] | P1 | §5 |

**Communication practice bank:** 24 questions with answers in `04_English_Communication_Deep_Notes.md` §9; interactive Prep Lab adds **38 MCQs + 6 writing labs + 8 speaking prompts + 30-min simulation** on the live site.

---

## 1. AI Literacy — 20 MCQs (core OA) + AI answers in interviews

| # | Topic / subtopic | Status | Priority | Deep notes section |
|---|---|---|---|---|
| A01 | AI vs ML vs DL vs Generative AI; supervised / unsupervised / reinforcement learning; classification vs generation | [A] | P0 | `01_AI_Literacy_Deep_Notes.md` §2 |
| A02 | Foundation models; base vs instruction-tuned/chat; pretraining vs fine-tuning vs prompting | [R] | P0 | §2 |
| A03 | LLM mechanics: next-token prediction, tokens/subwords, context window, sampling (temperature, top-p/top-k), seeds, non-determinism | [R]/[A] | P0 | §2 |
| A04 | Embeddings, semantic similarity, vector databases, cosine similarity, hybrid search | [R]/[A] | P0 | §2, §4 |
| A05 | Hallucination: types, causes, warning signs, mitigation ladder | [R] | P0 | §2, §5 |
| A06 | Model limits: knowledge cutoff, arithmetic/counting, memory, causal reasoning, long-horizon drift, confidence ≠ correctness | [R]/[A] | P0 | §2 |
| A07 | Evaluation basics: precision, recall, F1, accuracy vs class imbalance, confusion matrix, overfitting/underfitting, train/val/test, data leakage | [A] | P1 | §2, §6 |
| A08 | Multimodal models (text/image/audio/code) — what “multimodal” means | [A] | P2 | §2 |
| A09 | Prompt anatomy: role, context, task, constraints, examples, output schema, delimiters | [R] | P0 | §3 |
| A10 | Zero-shot, one-shot, few-shot, system/user/assistant messages, prompt chaining | [R] | P0 | §3 |
| A11 | Structured output (JSON/CSV/SQL), schema/format constraints, parsing/validation, “output only code” | [R] | P0 | §3 |
| A12 | Prompt iteration and debugging: isolate failing case, expected vs actual, minimal fix; self-critique limits | [R] | P0 | §3 |
| A13 | Token budgeting (≈2,000-token AI-coding round), concise prompts, avoiding chit-chat/context stuffing | [R] | P0 | §3 + Coding §3 |
| A14 | Prompt security: direct vs indirect prompt injection, data exfiltration, over-privileged tools | [A] | P1 | §3, §5 |
| A15 | RAG: ingest → chunk → embed → index → retrieve → rerank → generate with citations | [R] | P0 | §4 |
| A16 | Chunking trade-offs, overlap, metadata filters, top-k, hybrid (keyword+vector) search, reranking | [A]/[R] | P0 | §4 |
| A17 | RAG failure modes: stale index, missing ingestion, irrelevant chunks, ignored context, conflicting sources, wrong citations, context overflow | [R]/[A] | P0 | §4 |
| A18 | RAG evaluation: retrieval recall@k, hit-rate, MRR, faithfulness/groundedness, answer relevance, golden set | [A] | P1 | §4, §6 |
| A19 | RAG vs fine-tuning vs prompting vs long context vs tools: decision rules | [R] | P0 | §4 |
| A20 | AI agents: plan → tool call/act → observe → refine; tool use/function calling; memory; stopping conditions; guardrails | [R] | P0 | §4 |
| A21 | Workflows vs agents; multi-step pipelines; human-in-the-loop checkpoints; agent failure loops, retries, idempotency, cost/step budgets | [R]/[A] | P1 | §4 |
| A22 | MCP (Model Context Protocol) — what problem it solves (tool/data integration standard) | [R]* | P2 | §4 |
| A23 | Agentic AI risks: indirect injection, excessive agency, destructive actions, data exfiltration | [A] | P1 | §4, §5 |
| A24 | Privacy/PII: public LLM leakage, API keys, retention/training terms, redaction, approved enterprise tools | [R] | P0 | §5 |
| A25 | Bias & fairness: historical data bias, proxy features, sample bias, evaluation per group, fairness metrics awareness | [R] | P0 | §5 |
| A26 | Responsible AI practices: transparency/disclosure, accountability, human review, consent, copyright/licensing of AI output | [R] | P0 | §5 |
| A27 | AI code risks: hallucinated APIs/packages, slopsquatting/typosquatting, vulnerable defaults, missing auth, secrets, licence/provenance | [A]/[R] | P0 | §5, §7 |
| A28 | Evaluation & monitoring: representative golden sets, edge/adversarial cases, regression tests, LLM-as-judge limits, drift, feedback loops, red teaming | [A] | P1 | §6 |
| A29 | AI-assisted coding: how to direct/review an assistant, prompt patterns, token discipline, explain every line | [R] | P0 | §7 + Coding §3 |
| A30 | AI-generated tests: mocking the unit under test, tautological assertions, `any`, weak coverage | [A] | P1 | §7 |
| A31 | Automated UI testing: Selenium/Playwright/Cypress, TypeScript test frameworks, stable selectors, explicit waits vs sleeps, cross-browser flakiness | [R] | P1 | §7 |
| A32 | Test types: unit/integration/E2E, black/white box, regression, smoke, sanity, performance/load, accessibility awareness | [A] | P1 | §7 |
| A33 | API testing: status codes, JSON schema, auth, idempotency, error/edge cases, Postman/Newman basics | [A] | P2 | §7 |
| A34 | CI test hygiene: flaky test quarantine, parallelisation, coverage vs mutation, test pyramids | [A] | P2 | §7 |
| A35 | AI for productivity: summarisation, extraction, classification, translation, brainstorming, code explanation, document drafts — task fit | [A] | P2 | §2, §3 |
| A36 | AI coding tool landscape awareness: Copilot/inline completion, chat assistants, agentic IDE agents, CLIs, code review bots | [A] | P2 | §7 |
| A37 | Retrieval vs model memory; tool use for math/time/search; function/tool schema basics | [A] | P1 | §2, §4 |
| A38 | Data flywheel / feedback data / annotation quality awareness | [A] | P2 | §6 |
| A39 | Model selection trade-offs: capability vs latency vs cost vs privacy vs context | [A] | P2 | §2 |
| A40 | “AI literacy” vs ML engineering: you are not expected to train models; you are expected to use/judge them safely | — | P0 | §1 |

\* MCP was asked in one 11 LPA interview (candidate project used MCP), not in the MCQ round.

**AI Literacy question bank in this pack:** 40 fresh applied MCQs in `01_AI_Literacy_Deep_Notes.md` §9 (answers + explanations) — includes 12 questions on [A] topics not recalled by candidates.

---

## 2. Technical MCQs — 20 MCQs (core OA) + technical interviews

| # | Topic / subtopic | Status | Priority | Deep notes section |
|---|---|---|---|---|
| T01 | Pseudocode tracing, loops, nested loops, break/continue, short-circuit AND/OR evaluation, post/pre-increment | [R] | P0 | `02_Technical_Deep_Notes.md` §2 |
| T02 | Integer division, modulo with negatives, overflow, fixed-width integers, float precision, type casting | [A] | P0 | §2 |
| T03 | Pass-by-value vs reference, recursion/call stack/base cases, static vs dynamic binding | [R]/[A] | P0 | §2, §5 |
| T04 | Bitwise basics: AND/OR/XOR, shifts, power-of-two check, swap/xor trick awareness | [A] | P2 | §2 |
| T05 | Complexity: Big-O/Θ/Ω, common recurrences, amortised analysis, time vs space trade-offs, input constraints to algorithm | [R] | P0 | §3 |
| T06 | Arrays & strings: traversal, two pointers, sliding window, prefix/suffix sums/products, rotation, binary search on answer | [R] | P0 | §3 |
| T07 | Hashing: map/set, collisions, average vs worst case, counting, dedup, grouping, custom hash awareness | [R] | P0 | §3 |
| T08 | Stacks/queues/deques/monotonic stack, heaps/priority queues, top-K | [R] | P0 | §3 |
| T09 | Linked lists: singly/doubly, cycle detection, reversal, merge, fast/slow pointers, dummy node | [A] | P1 | §3 |
| T10 | Binary search: sorted/rotated, first/last occurrence, lower/upper bound, overflow-safe mid, duplicates | [R]/[A] | P0 | §3 |
| T11 | Sorting: bubble/selection/insertion/merge/quick/heap/counting/radix; stability, in-place, adaptive, worst cases | [R]/[A] | P0 | §3 |
| T12 | Trees: terminology, traversals (pre/in/post/level), BST, height/balance, heap vs BST, tries awareness | [A] | P1 | §3 |
| T13 | Graphs: representations, BFS, DFS, topological sort, cycle detection, connected components, Dijkstra, MST awareness | [R]/[A] | P0 | §3 |
| T14 | Greedy, divide & conquer, backtracking, DP (memo/tabulation, 1D/2D, knapsack/LCS/LIS awareness) | [A] | P1 | §3 |
| T15 | Relational model, keys (PK/FK/unique/candidate), constraints, ER basics, NULL semantics | [R] | P0 | §4 |
| T16 | Normalization 1NF/2NF/3NF/BCNF, functional dependency, transitive/partial dependency, denormalization | [A]/[R] | P0 | §4 |
| T17 | SQL: SELECT/WHERE/ORDER/LIMIT, joins (inner/left/right/full/cross/self), GROUP BY/HAVING, DISTINCT, aggregates | [R] | P0 | §4 |
| T18 | Subqueries vs joins vs CTEs; correlated subqueries; EXISTS vs IN vs NULL traps; UNION vs UNION ALL | [A] | P0 | §4 |
| T19 | Window functions: ROW_NUMBER/RANK/DENSE_RANK, OVER/PARTITION BY, running totals, nth highest | [R] | P0 | §4 |
| T20 | Indexing: clustered/nonclustered, B+ tree, composite index leftmost prefix, covering, selectivity, write cost, EXPLAIN/query optimization | [R] | P0 | §4 |
| T21 | Transactions & ACID, isolation levels, anomalies (dirty/non-repeatable/phantom/lost update), locking/deadlock awareness | [A]/[R] | P0 | §4 |
| T22 | Views, stored procedures, triggers awareness; DELETE vs TRUNCATE vs DROP; DDL/DML/TCL | [R]/[A] | P1 | §4 |
| T23 | NoSQL types, SQL vs NoSQL choice, replication/sharding/CAP awareness, N+1 query problem | [R]/[A] | P1 | §4 |
| T24 | OOP pillars with examples: encapsulation, abstraction, inheritance, polymorphism | [R] | P0 | §5 |
| T25 | C++/Java: classes, constructors/destructors, constructor/destructor order, `virtual`, pure virtual/abstract, virtual destructor, vtable | [R] | P0 | §5 |
| T26 | Overloading vs overriding, static vs dynamic binding, access specifiers, `final`/`sealed`, `this`/`super`, static members | [R]/[A] | P0 | §5 |
| T27 | Copy vs reference, shallow vs deep copy, default copy ctor, rule of three/five awareness, smart pointers, RAII | [A] | P1 | §5 |
| T28 | Abstract class vs interface, multiple inheritance, diamond problem/virtual inheritance awareness, composition vs inheritance, SOLID awareness | [A] | P1 | §5 |
| T29 | Operating system: process vs thread, context switch, scheduling (FCFS/SJF/RR), IPC, system calls, user vs kernel mode, interrupts | [R]/[A] | P1 | §6 |
| T30 | Concurrency: race condition, mutex/semaphore/monitor, deadlock 4 conditions, prevention (lock order, timeout), starvation/livelock awareness | [R]/[A] | P0 | §6 |
| T31 | Memory: virtual memory, paging, segmentation, page fault, thrashing, fragmentation, stack vs heap, memory leak | [A] | P1 | §6 |
| T32 | Filesystems/inode basics, caching/locality, process states, zombie/orphan awareness | [A] | P2 | §6 |
| T33 | Networks: OSI/TCP-IP layers, devices, protocols & ports, TCP vs UDP, 3-way handshake, flow/congestion control awareness | [R]/[A] | P0 | §7 |
| T34 | IP/addressing: IPv4/IPv6, public/private, NAT, subnetting/CIDR basics, ARP, DNS resolution, DHCP, ICMP/ping/traceroute | [A] | P1 | §7 |
| T35 | Application layer: HTTP methods, idempotency/safety, status codes, headers, cookies/sessions, JWT/OAuth awareness, CORS, HTTPS/TLS, HTTP/1.1 vs 2 vs 3, WebSocket | [R] | P0 | §7 |
| T36 | REST API design: resources, versioning, pagination, rate limiting, retries/backoff, idempotency keys, API gateway/load balancer/reverse proxy/CDN | [R]/[A] | P0 | §7 |
| T37 | Software engineering: SDLC, Agile/Scrum/Kanban, requirements, estimation, code review, tech debt | [R]/[A] | P1 | §8 |
| T38 | Git: repo/commit/branch/merge/rebase/cherry-pick/stash/tags, revert vs reset, remote vs local, conflict resolution, PR workflow | [R] | P0 | §8 |
| T39 | CI/CD: pipeline stages, build/test/deploy, parallelisation/caching, blue-green/canary/feature flags, rollback | [R] | P0 | §8 |
| T40 | Testing: unit/integration/system/E2E/UAT, black/white box, regression/smoke/sanity, TDD, mocking, boundary/equivalence | [A] | P1 | §8 |
| T41 | Docker vs VM, image/container/registry, Dockerfile basics, orchestration/Kubernetes awareness | [R]/[A] | P0 | §8 |
| T42 | Cloud: IaaS/PaaS/SaaS/FaaS, regions/AZs, auto-scaling, load balancers, serverless, managed DBs, shared responsibility | [R]/[A] | P1 | §8 |
| T43 | Security: CIA triad, authentication vs authorization, hashing vs encryption vs encoding, salting, OWASP Top 10 (SQLi, XSS, CSRF, IDOR, SSRF, command injection), secrets management | [R]/[A] | P0 | §8 |
| T44 | Observability & resilience: structured logs, metrics, traces, SLI/SLO awareness, timeout, retry+jitter, circuit breaker, bulkhead, rate limit | [A]/[R] | P1 | §8 |
| T45 | Architecture awareness: monolith vs microservices, caching strategies/TTL/invalidation, message queues/async, REST vs GraphQL vs gRPC awareness, CAP | [A] | P2 | §8 |
| T46 | Modern data/AI engineering awareness: data pipeline, ETL vs ELT, data lake vs warehouse, feature store, API keys vs tokens, AI-assisted dev | [A] | P2 | §8 |

**Technical question bank in this pack:** 45 fresh applied MCQs in `02_Technical_Deep_Notes.md` §10 — includes algorithmic traces, SQL, OOP code output, OS/CN, Git/DevOps/security.

---

## 3. Coding rounds — debugging, AI-assisted coding, DSA, prompt writing, project build

### 3.1 Round map

| Round | Format | Expected skills | Status | Priority | Deep notes |
|---|---|---|---|---|---|
| C01 | Debugging (20–25 min, 1 task) | Read code, reproduce sample, localise bug, minimal fix, edge tests | [R] | P0 | `03_Coding_Deep_Notes.md` §2 |
| C02 | AI-assisted coding (≈45 min, ≈2,000 tokens) | Understand → choose approach → prompt spec → inspect → test → fix | [R] | P0 | §3 |
| C03 | DSA coding (25 min, higher packages) | Medium arrays/hash/graph/grid/greedy, function format, whitespace | [R] | P0 (13–16 LPA) | §4, §6 |
| C04 | Prompt engineering section | Write prompt for logs/data/business scenario with strict output format | [R] | P0 (13–16 LPA) | §4.4 |
| C05 | AI-assisted repo debugging | Full-stack bug in React/Node/Django/Flask/Spring; inspect, trace, test | [R] | P0 (13–16 LPA) | §4.5 |
| C06 | AI-assisted feature development | Extend existing app end-to-end under time limit | [R] | P0 (13–16 LPA) | §4.6 |
| C07 | Live technical interview coding | Arrays/strings, BFS/DFS, SQL, explain code, complexity | [R] | P0 | §6 |
| C08 | Output/input format discipline | stdin/stdout vs function signature; long long; exact wording; no debug prints | [A] | P0 | §4.1 |

### 3.2 Debugging bug families & subpatterns

| # | Bug family | Examples / triggers | Status | Priority | Worked Qs in Coding doc |
|---|---|---|---|---|---|
| D01 | Boundary / off-by-one | `i < n-1` vs `i < n`, inclusive `[L,R]` with `>` vs `>=`, binary search lo/hi updates | [R] | P0 | DBG-01…DBG-05 |
| D02 | Missing reset / stale accumulator | `sum` outside loop, prefix not reset, visited/flag not cleared between cases | [R] | P0 | DBG-03, DBG-09 |
| D03 | Missing state update | pointer not advanced, `cur` not set to target, window left not moved | [R] | P0 | DBG-01, DBG-02 |
| D04 | Wrong direction / sign / modulo | circular distance `(t-c+n)%n` vs `(c-t+n)%n`, 1-based vs 0-based, negative modulo | [R] | P0 | DBG-01, DBG-06 |
| D05 | Empty / base case / null | empty array, `n=0`, empty stack `top()`, recursion base, dummy head | [A] | P0 | DBG-07, DBG-13 |
| D06 | Integer overflow / wrong type | `int` sums, `mid=(lo+hi)/2`, factorial 20, counts up to 1e10 | [A] | P0 | DBG-10 |
| D07 | Wrong comparator / operator precedence | `=` vs `==`, `&&` vs `&`, `<=` vs `<`, comparator returning `a-b` overflow | [A] | P0 | DBG-14, DBG-15 |
| D08 | Loop variable / mutation bugs | `i++` inside + in for, erase while iterating, swap indices, duplicate pointer move | [A] | P1 | DBG-15, DBG-16 |
| D09 | Graph/grid traversal | visited marked on pop not push, diagonal counted as neighbour, bounds check order, wrong directions | [A] | P1 | DBG-11, DBG-12 |
| D10 | Hash/DP bugs | missing key init, wrong base `dp[0]=1`, iteration direction in knapsack, double counting | [A] | P1 | DBG-17, DBG-18 |
| D11 | String/char bugs | `'\0'`/length, ASCII case, spaces, substring bounds, in-place overwrite | [A] | P1 | DBG-19, DBG-20 |
| D12 | Linked list / tree | null deref, losing next pointer, wrong merge link, wrong recursion return | [A] | P1 | §2.5 patterns |

### 3.3 AI-coding prompt skills

| # | Skill | Why graded / how it fails | Priority |
|---|---|---|---|
| P01 | Restate I/O + constraints + format | Wrong reading of problem wastes entire token budget | P0 |
| P02 | Choose approach before prompting | Assistant guesses brute force O(n²) instead of hash/stack/window | P0 |
| P03 | Name data structures, variables, invariant | Reduces hallucinated or bloated code | P0 |
| P04 | State time/space complexity target | Proves understanding; forces efficient implementation | P0 |
| P05 | List edge cases | Hidden tests typically empty/single/duplicate/negative/overflow | P0 |
| P06 | Fix language + signature + “code only” | Wrong language selector caused 90 lines of C in 2026 | P0 |
| P07 | Token discipline (target 300–800) | 2,000-token cap includes follow-ups/output; long prose burns budget | P0 |
| P08 | Verification protocol | Run samples + edges; show exact failing input/expected/actual for fixes | P0 |
| P09 | Complexity/explanation if asked | Some platforms ask approach/complexity in prompt | P1 |

### 3.4 Coding question list — master index

| ID | Problem | Pattern | Round type | Source tag | Solution in Coding doc |
|---|---|---|---|---|---|
| COD-01 | Minimum Category Replacements (1/2/3) | frequency count | AI coding | 2026 recall | §5 #1 |
| COD-02 | Count Equal Pairs / shoes | hash map / sort | AI coding | 2026 recall | §5 #2 |
| COD-03 | Next Greater Element | monotonic stack | AI coding | 2026 recall | §5 #3 |
| COD-04 | Max Prime Subarray Sum | prefix sums + sieve | AI coding | 2026 recall | §5 #4 |
| COD-05 | Circular Route Cost | modulo arithmetic | debug / AI coding | 2026 recall family | §5 #5 |
| COD-06 | Count Subarrays with Sum in [L, R] | two pointers / prefix | debug / AI coding | 2026 recall family | §5 #6 |
| COD-07 | Product of Array Except Self | prefix/suffix | interview / DSA | 13 LPA recall | §5 #7 |
| COD-08 | Group Anagrams | hash signature | interview / DSA | 13 LPA recall | §5 #8 |
| COD-09 | Third Largest Distinct | top-k variables | interview / debug | reported interview | §5 #9 |
| COD-10 | Second Minimum in O(N) | single pass | interview | 13 LPA recall | §5 #10 |
| COD-11 | Move String Final Coordinates | simulation | interview | 13 LPA recall | §5 #11 |
| COD-12 | Top K Frequent Elements | heap / bucket | DSA | reported bank | §5 #12 |
| COD-13 | Two Sum / pair sum variants | hash map / two pointers | DSA | classic | §6 list |
| COD-14 | Maximum Subarray (Kadane) + circular variant | DP / prefix | DSA | classic | §6 list |
| COD-15 | Longest Substring Without Repeating Characters | sliding window | DSA | reported bank | §5 #13 |
| COD-16 | Longest Subarray Sum = K (positives / general) | window / prefix map | DSA | classic | §6 list |
| COD-17 | Merge Intervals / insert interval | sort + sweep | DSA / debug | reported bank | §5 #14 |
| COD-18 | Rotate Array right by K | reversal | debugging | 14 Oct recall | §5 #15 |
| COD-19 | First/Last Position in Sorted Array | binary search | debugging / DSA | classic | §2 + §6 |
| COD-20 | Search in Rotated Sorted Array | binary search | DSA | reported bank | §6 list |
| COD-21 | Valid Parentheses / min removals | stack | debug / DSA | classic | §2 + §6 |
| COD-22 | Daily Temperatures / next greater variants | monotonic stack | DSA | classic | §6 list |
| COD-23 | Sliding Window Maximum | deque | DSA | classic | §6 list |
| COD-24 | Reverse Linked List / detect cycle / middle | linked list pointers | DSA | classic | §6 list |
| COD-25 | Merge Two Sorted Lists / arrays | two pointers | DSA | classic | §6 list |
| COD-26 | Valid BST / BST kth smallest / LCA | tree traversal | DSA | classic | §6 list |
| COD-27 | Level Order / right view of binary tree | BFS queue | DSA | classic | §6 list |
| COD-28 | Number of Islands / flood fill | BFS/DFS grid | DSA / debug | 13–16 pattern | §2 + §6 list |
| COD-29 | Cycle in directed graph / course schedule | topological sort | DSA | higher package | §6 list |
| COD-30 | Climbing Stairs / House Robber / Coin Change | 1D DP | DSA | classic | §6 list |
| COD-31 | 0/1 Knapsack / Subset Sum / Partition | 2D DP | DSA | classic | §6 list |
| COD-32 | LCS / Edit Distance awareness | 2D DP | DSA | classic | §6 list |
| COD-33 | Group-wise minimum swaps (1/2/3) | grouping / greedy | AI coding | 2026 low-confidence recall | §6 note |
| COD-34 | Product queries (Type1/2/3) | simulation / filtering | DSA | 13–16 recall | §4.4 + §6 |
| COD-35 | Largest prime subarray *sum* variant with bigger N | prefix + number theory | DSA | stretch | §6 note |
| COD-36 | Subarray sum divisible by K | prefix sum + mod map | DSA | classic | §6 list |
| COD-37 | Majority Element (Boyer-Moore) | voting | DSA | classic | §6 list |
| COD-38 | Trapping Rain Water / Container With Most Water | two pointers / stack | DSA | classic | §6 list |
| COD-39 | Kth Largest Element | heap / quickselect | DSA | classic | §6 list |
| COD-40 | Spiral Matrix / Set Matrix Zeroes | matrix indexing | DSA | classic | §6 list |
| COD-41 | Grid shortest path (BFS) | unweighted BFS | DSA | higher package | §6 list |
| COD-42 | Word frequency / anagram / palindrome checks | strings + hash | DSA | classic | §6 list |
| COD-43 | SQL: second/nth highest salary, dept averages, duplicates, self-join | SQL | live interview / OA | reported interviews | Technical §4 |
| COD-44 | SQL: find customers with no orders / consecutive numbers | SQL | live interview | classic | Technical §4 |
| COD-45 | Mini project feature: pagination (API + UI), search/filter, CRUD, auth guard | full-stack | 13–16 feature round | 2026 recall | Coding §4.6 |

**Debugging question bank:** 20 buggy programs with fixes in `03_Coding_Deep_Notes.md` §2.6 (DBG-01…DBG-20).
**Coding problem list:** 45 entries above; 15 fully worked solutions in §5; remaining 30 with pattern/approach/complexity in §6.

---

## 4. Study sequence (how to use these documents)

1. **Pass 1 — P0 only (Days 1–4):** read AI Literacy §§2–7 + Technical §§2–8, tick every P0 row above.
2. **Pass 2 — question banks:** solve AI 40 MCQs + Technical 45 MCQs; for every miss, write concept → trap → rule.
3. **Pass 3 — labs (Days 5–7):** 20 debugging questions (timed 20 min each, at least 8 written out), 6–8 AI-coding prompts, then 15 worked coding solutions without looking.
4. **Pass 4 — P1 topics + mocks (Days 8–10):** read remaining P1 sections, add 10 P1 MCQs from each bank, then take the full mock on the earlier website or a self-timed set.

**Coverage promise:** every [A]/[S] topic here is standard CS/SE/AI-literacy material for a fresher software-engineering assessment; none is invented. If a topic is [S], learn the definition, one use case and one limitation — do not spend hours on proofs or exotic implementations.
