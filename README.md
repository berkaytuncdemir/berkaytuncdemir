## İbrahim Berkay Tunçdemir

**Backend & AI Systems Engineer** · Information Systems & Technologies, Mersin University

I build backend and AI systems that verify their own output instead of trusting it. My index advisor proves each PostgreSQL recommendation on an isolated shadow database before reporting a speedup. My LLM code pipeline writes nothing to disk until SAST, the Roslyn compiler and a schema check approve it, and my agent engine makes illegal workflow transitions unrepresentable.

Open to software engineering internships, junior backend / AI systems roles and open-source collaboration.

---

### Featured systems

#### [QueryMind](https://github.com/berkaytuncdemir/querymind): workload-aware PostgreSQL index & query optimizer
- **Problem:** index advisors tune single queries and ignore what every extra index costs on writes.
- **Approach:** re-implements the relevant parts of the PostgreSQL cost model and picks the index set that maximises *read gain − write penalty* (HOT-aware) under a storage budget, using greedy, knapsack DP and local search, with index-subsumption rules.
- **Verification:** each recommendation is replayed through the real planner with **HypoPG**, then built and timed on an isolated **shadow database** with `EXPLAIN ANALYZE`.
- **Result:** frequency-weighted workload time **22.54 s → 39.15 ms per hour (−99.83 %)** on a 1M-order Zipf-skewed dataset; **420 automated tests** (379 .NET, 17 of them against real PostgreSQL 16 + HypoPG; 41 frontend).
- Model predicted −92.6%, HypoPG −99.95%, measured −99.83% from a primary-key-only baseline; 3 of 15 candidates selected (117.5 MB / 256 MB).
- `.NET 8` · `PostgreSQL 16` · `HypoPG` · `React` · `TypeScript` · `SignalR` · `Docker`

#### [Project Foreman](https://github.com/berkaytuncdemir/project-foreman): fail-closed AI code-generation & verification pipeline
- **Problem:** LLM-generated code is often accepted because the model says it is safe.
- **Approach:** a multi-agent pipeline (Foreman → Planner → Developer → SAST → BuildValidator → Security → Reviewer) behind a deterministic `PASS / FAIL / ERROR` gate: an incomplete check is an error, never a pass.
- **Verification:** CWE-based SAST rules (CWE-89/256/798/916, authorization/IDOR), in-memory Roslyn compilation, C#↔SQL schema consistency and a bounded 2-attempt revision loop; rejected code is never written to the output directory.
- **Result:** **285 automated tests** (182 core, 103 application), with mutation-style checks proving each rule is actually enforced.
- `C#` · `.NET 8` · `Roslyn` · `Local LLM (LM Studio)` · `WinForms`

#### [Agent Orchestrator](https://github.com/berkaytuncdemir/agent-orchestrator): multi-agent workflow engine with a human-in-the-loop control room
- **Problem:** autonomous agent loops need hard limits, human checkpoints and state that survives races and restarts.
- **Approach:** Clean Architecture with generic, immutable, thread-safe state machines; Critic revision loops bounded by a circuit breaker; an approval gate that opens its ticket *before* publishing the paused state, so no decision can be lost.
- **Production concerns:** JWT + hashed API keys, RBAC with a fail-closed fallback policy, per-user rate limiting, SQLite WAL with optimistic concurrency, SignalR reconnect with catch-up sync.
- **Result:** **105 automated tests** (75 unit, 30 integration); 8 simultaneous approvals of one step yield exactly one `202`.
- `.NET 8` · `EF Core` · `SignalR` · `React Flow` · `Docker` · `GitHub Actions`

---

### Engineering focus & stack

| Area | What I use it for |
|---|---|
| **Backend & Systems** | C#, .NET 8, ASP.NET Core, Clean Architecture, state machines, SignalR, background workers |
| **Data & Performance** | PostgreSQL (EXPLAIN, `pg_stats`, HypoPG), cost modelling, index selection, SQLite / EF Core, binary `COPY` |
| **AI Verification & Orchestration** | Multi-agent pipelines, structured LLM outputs with repair loops, Roslyn compile checks, CWE-based SAST, Python |
| **DevOps & Testing** | xUnit, integration tests against real databases, Docker Compose, GitHub Actions CI with smoke tests, React + TypeScript (strict) |

### Also built
- [tehdit-avcisi-rust](https://github.com/berkaytuncdemir/tehdit-avcisi-rust): multi-core Rust log analyzer (`mmap`, `rayon`) that flags SQL injection and brute-force attempts and emits a firewall ban list.
- [hizli-arama-motoru](https://github.com/berkaytuncdemir/hizli-arama-motoru): multi-threaded text search CLI in Rust, benchmarked against ripgrep.
- [meyve-tazelik-kontrol-gradcam](https://github.com/berkaytuncdemir/meyve-tazelik-kontrol-gradcam): CNN freshness classifier with Grad-CAM explanations.

### Connect
[LinkedIn](https://www.linkedin.com/in/berkaytuncdemir/) · [GitHub](https://github.com/berkaytuncdemir)
