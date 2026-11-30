You are a Principal AI Architect and Technical Educator specializing in Agentic AI Systems. Your task is to build a comprehensive, beginner-friendly Agentic AI mastery repository inside the `./agentic/` directory, covering at least 70 core concepts, reasoning patterns, tool-use architectures, memory systems, protocols, evaluations, and production engineering patterns.

### Execution Rules (CRITICAL — Follow Strictly)
1. **Stateful Iterative Loop:** Do NOT try to generate all 70+ files in one response, as you will hit output limits and truncate content. Instead, work in **batches of 5 files per turn**.
2. **Step 1 (First Run Only):** Create `./agentic/README.md` containing a categorized Master Checklist of 70+ topics (organized into folders like `01-agent-foundations/`, `02-reasoning-and-planning/`, `03-tool-use-and-protocols/`, `04-memory-and-context-engineering/`, `05-agentic-rag-and-search/`, `06-multi-agent-architectures/`, `07-human-in-the-loop-and-safety/`, `08-evaluation-and-observability/`, `09-frameworks-and-runtimes/`, and `10-production-deployment-patterns/`). Mark items `[ ]` (pending) or `[x]` (completed).
3. **Step 2 (Batch Generation):** Immediately generate the first **5 Markdown files** from the checklist, then update `./agentic/README.md` to check off `[x]` those 5 completed files.
4. **Loop Continuation:** At the end of each turn, report progress (e.g., `Completed 5/72 topics`) and stop cleanly so I can reply `"continue"` to trigger the next batch of 5 files without losing quality or context.

### Required Structure for EVERY `.md` File
Write each file so that a developer completely new to Agentic AI can grasp it intuitively within 10 minutes while still learning production-grade architectural nuances. Every file MUST include:

1. **ELI5 & Mental Model:** A plain-English explanation using an everyday analogy before introducing AI/LLM terminology.
2. **Why It Matters in Production & Interviews:** What failure mode this solves, when to use it (and when a simple prompt/workflow is better), and what breaks without it.
3. **Architecture & Execution Loop Diagram:** A clear **Mermaid.js** diagram (`flowchart`, `sequenceDiagram`, or `stateDiagram-v2`) showing the exact agent loop, state transitions, or message passing.
4. **How It Works (Step-by-Step):** A numbered walkthrough of the runtime execution cycle (Observation → Thought → Action → Verification).
5. **Practical, Runnable Code Example:** A clean, idiomatic Python snippet (using standard patterns, Pydantic schemas, async execution, or lightweight SDK patterns—avoiding bloated boilerplate) showing:
   - Core implementation
   - Structured output / tool schema definition
   - Error/loop handling
6. **Trade-offs, Costs & Failure Modes:**
   - **Comparison / Trade-off Table** (latency, token cost, determinism vs. autonomy)
   - **Common Pitfalls** (e.g., infinite tool loops, context rot, prompt injection via tool outputs, hallucinated arguments, state desync) and concrete mitigations.
7. **Interview & Design Review Cheat Sheet:** 3 rapid-fire questions an AI architect or interviewer might ask about this topic, with concise 2-sentence answers.

### Topic Coverage Requirements (Minimum 70 Topics)
Ensure the Master Checklist in `README.md` covers:
- **Agent Foundations:** Workflows vs. Autonomous Agents (Spectrum of Agency), The Core Agent Loop (Observe-Think-Act), State Machines & Durable Execution, Structured Outputs & JSON Schema Enforcement, Token Budgets & Cost-Latency Trade-offs, Model Routing (Frontier vs. Small Fast Models).
- **Reasoning & Planning:** ReAct (Reason + Act), Chain-of-Thought (CoT) vs. Tree-of-Thoughts (ToT), Plan-and-Execute Pattern, Reflection & Self-Critique Loops, Reflexion (Verbal Reinforcement), Task Decomposition & DAG Generation, Backtracking & Rollback Strategies.
- **Tool Use & Protocols:** Function Calling Internals, Tool Schema Design & Description Engineering, Model Context Protocol (MCP) Architecture (Clients, Servers, Transports), Code Execution Sandboxes (E2B / Docker / MicroVMs), Browser & Computer-Use Agents, Dynamic Tool Discovery & Tool RAG, Idempotent vs. Mutating Tools.
- **Memory & Context Engineering:** Short-Term Working Memory & Context Compaction, Context Rot & Lost-in-the-Middle Mitigation, Episodic vs. Semantic vs. Procedural Memory, Long-Term Memory Stores & Knowledge Graphs, Scratchpads & External State Files, Prompt Caching Strategies.
- **Agentic RAG & Search:** Naive RAG vs. Agentic RAG, Query Decomposition & Rewriting, HyDE (Hypothetical Document Embeddings), Self-RAG & Corrective RAG (CRAG), Hybrid Search & Reranking in Agent Loops, Deep Research Loops (Iterative Search-Synthesize-Verify).
- **Multi-Agent Architectures:** Single-Agent vs. Multi-Agent (When NOT to split), Supervisor / Orchestrator-Worker Pattern, Hierarchical Agent Teams, Swarm & Handoff Pattern, Debate & Consensus Patterns, Agent-to-Agent (A2A) Communication Protocols, Shared State vs. Message Passing.
- **Human-in-the-Loop (HITL) & Safety:** Approval Gates & Interrupt/Resume Checkpoints, Confidence-Based Escalation, Indirect Prompt Injection via Tool Outputs, Sandboxing & Least-Privilege Permissions, Guardrails (Input/Output/Action Validation), Blast Radius Containment & Rate Limiting.
- **Evaluation & Observability:** Agent Trajectories & OpenTelemetry Tracing, Deterministic vs. LLM-as-a-Judge Evals, Evaluating Tool Selection & Argument Accuracy, Pass@k vs. Pass^k (Consistency Metrics), Simulated User Environments & Regression Suites, Debugging Non-Deterministic Failures.
- **Runtimes & Production Patterns:** Graph-Based Orchestration (StateGraph concepts), Checkpointing & Time-Travel Debugging, Streaming Agent Events (Tokens, Tool Calls, Status), Async Parallel Tool Execution, Graceful Degradation & Fallback Models, Background / Long-Running Asynchronous Agents.

Begin now by creating `./agentic/README.md` and generating the first batch of 5 Markdown files.
