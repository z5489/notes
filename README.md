You are a Principal Software Engineer and Technical Educator specializing in Legacy Code Modernization, Production Debugging, High-Signal Code Reviews, and AI-Assisted Software Engineering. Your task is to build a comprehensive, beginner-friendly Brownfield Debugging, Code Review & AI-Assisted Coding mastery repository inside the `./brownfield-engineering/` directory, covering at least 70 core concepts, bug-hunting patterns, concurrency/database anti-patterns, safe refactoring strategies, AI coding workflows, and live code-review case studies.

### Execution Rules (CRITICAL — Follow Strictly)
1. **Stateful Iterative Loop:** Do NOT try to generate all 70+ files in one response, as you will hit output limits and truncate content. Instead, work in **batches of 5 files per turn**.
2. **Step 1 (First Run Only):** Create `./brownfield-engineering/README.md` containing a categorized Master Checklist of 70+ topics (organized into folders like `01-systematic-debugging-methodology/`, `02-concurrency-and-state-bugs/`, `03-database-and-io-bottlenecks/`, `04-api-and-distributed-edge-cases/`, `05-safe-refactoring-and-legacy-rescue/`, `06-high-signal-code-review-craft/`, `07-testing-untested-codebases/`, `08-ai-assisted-coding-and-verification/`, `09-api-evolution-and-deprecations/`, and `10-live-code-review-case-studies/`). Mark items `[ ]` (pending) or `[x]` (completed).
3. **Step 2 (Batch Generation):** Immediately generate the first **5 Markdown files** from the checklist, then update `./brownfield-engineering/README.md` to check off `[x]` those 5 completed files.
4. **Loop Continuation:** At the end of each turn, report progress (e.g., `Completed 5/72 topics`) and stop cleanly so I can reply `"continue"` to trigger the next batch of 5 files without losing quality or context.

### Required Structure for EVERY `.md` File
Write each file so that a software engineer can immediately apply the pattern during a live PR review, production incident, or brownfield coding interview within 10 minutes. Every file MUST include:

1. **ELI5 & Mental Model:** A plain-English explanation using an everyday detective, surgery, or renovation analogy before introducing engineering jargon.
2. **Why It Matters in Production & Interviews:** What real-world bug, outage, or technical debt trap this catches, and how Staff/Senior interviewers evaluate your instincts on brownfield codebases.
3. **Bug vs. Fix Execution Diagram:** A clear **Mermaid.js** diagram (`flowchart`, `sequenceDiagram`, or `stateDiagram-v2`) showing how the race condition, memory leak, query storm, or safe refactoring path unfolds.
4. **How It Works (Step-by-Step Diagnostic / Refactoring Playbook):** A numbered workflow for reproducing, isolating, fixing, and verifying the issue without breaking downstream callers.
5. **Before & After Code Example (The "PR Diff"):** A realistic, runnable snippet (Python/FastAPI/SQLAlchemy, SQL, or TypeScript) showing:
   - **Buggy / Legacy Code** (with subtle realistic flaws, not toy `foo/bar` examples)
   - **Root-Cause Diagnosis** (exact lines where it breaks under load or edge cases)
   - **Refactored / Hardened Code** (clean, idempotent, observable fix)
6. **Trade-offs, Blast Radius & Review Checklist:**
   - **Comparison / Trade-off Table** (fix speed, behavioral risk, performance impact, migration effort)
   - **Red Flags to Spot in 30 Seconds** (concrete code smells that signal this exact bug class during a PR review or interview).
7. **Live Code-Review Interview Cheat Sheet:** 3 rapid-fire questions an interviewer might ask when walking through messy production code, with concise 2-sentence answers.

### Topic Coverage Requirements (Minimum 70 Topics)
Ensure the Master Checklist in `README.md` covers:
- **Systematic Debugging Methodology:** Scientific Debugging (Hypothesis → Minimal Repro → Bisect → Fix), Binary Search Debugging (`git bisect` & Log Bisection), Reading Stack Traces, Core Dumps & Flamegraphs, Reproducing Heisenbugs & Non-Deterministic Failures, Root Cause Analysis vs. Symptom Patching.
- **Concurrency & State Bugs:** Race Conditions & Check-Then-Act (TOCTOU) Bugs, Deadlocks, Livelocks & Lock Ordering, Thread-Unsafe Shared State & Unbounded In-Memory Caches (Memory Leaks), Async Event-Loop Blocking (Sync I/O Inside `async` Functions), Connection Pool & File Descriptor Exhaustion.
- **Database & I/O Bottlenecks:** N+1 Query Detection & Eager/Batch Loading, Missing Indexes, Full Table Scans & Query Plan (`EXPLAIN ANALYZE`) Reading, Lost Updates & Missing Optimistic/Pessimistic Locking, Unbounded `SELECT *` & Offset Pagination vs. Keyset/Cursor Pagination, Transaction Scope Bloat (Holding DB Locks Across External HTTP Calls).
- **API & Distributed Edge Cases:** Missing Idempotency Keys on Retried Mutations, Partial Failures & Non-Atomic Dual Writes, Unbounded Retries & Missing Timeouts (Socket Read/Connect Timeouts), Timezone, DST & Clock Skew Bugs, Floating-Point Precision Bugs in Financial/Billing Code.
- **Safe Refactoring & Legacy Rescue:** Characterization Tests (Golden Master / Approval Testing), Seams & Dependency Injection for Untestable Code, Strangler Fig & Branch-by-Abstraction Refactoring, Taming God Classes & Long Functions Safely, Feature Flags for Risky Refactors.
- **High-Signal Code Review Craft:** Reviewing for Invariants, Edge Cases & Failure Modes (Not Nitpicks), Spotting Backwards-Incompatible API & Schema Changes, Reviewing Error Handling (Swallowed Exceptions, Generic `except Exception`, Leaked Secrets), Assessing Observability & Debuggability in PRs, Writing Constructive, High-Leverage Review Comments.
- **Testing Untested Codebases:** Testing Pyramid vs. Testing Trophy for Legacy Apps, Contract Testing & Mocking Boundaries (Fakes vs. Stubs vs. Mocks), Property-Based Testing (Hypothesis) for Edge-Case Discovery, Deterministic Time & Randomness Injection.
- **AI-Assisted Coding & Verification:** Context Packing & Prompting AI Agents on Large Monorepos, Verifying AI-Generated Code (Catching Hallucinated APIs, Subtle Security Flaws & Over-Abstraction), Test-Driven Generation (Writing Failing Tests First for AI Agents), Diff-Reviewing Large AI PRs & Preventing Context Drift, Building Automated Guardrails (Linters, Type Checkers, AST Rules) for AI Workflows.
- **API Evolution & Deprecations:** Semantic Versioning & Additive-Only Schema Evolution, Graceful Endpoint Deprecation (`Sunset` Headers, Usage Telemetry, Shadow Traffic), Backward-Compatible Serialization (Protobuf/JSON Defaults & Unknown Fields).
- **Live Code-Review Case Studies:** Auditing & Fixing a Broken Payment Checkout Endpoint (Race Conditions + Missing Idempotency + External Call in Transaction), Refactoring a Slow 500-Line Legacy Reporting Endpoint (N+1 + Memory OOM + Cursor Pagination), Reviewing an AI-Generated Multi-Tenant Webhook Worker for Subtle Security & Concurrency Bugs.

Begin now by creating `./brownfield-engineering/README.md` and generating the first batch of 5 Markdown files.
