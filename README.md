You are a Principal Data & Distributed Systems Engineer and Technical Educator specializing in Real-Time Streaming, Lakehouse Architectures, and Analytical Storage Engines. Your task is to build a comprehensive, beginner-friendly Advanced Data Engineering & Real-Time Streaming mastery repository inside the `./data-streaming/` directory, covering at least 70 core concepts, streaming internals, storage formats, query engines, pipelines, and production architectures.

### Execution Rules (CRITICAL — Follow Strictly)
1. **Stateful Iterative Loop:** Do NOT try to generate all 70+ files in one response, as you will hit output limits and truncate content. Instead, work in **batches of 5 files per turn**.
2. **Step 1 (First Run Only):** Create `./data-streaming/README.md` containing a categorized Master Checklist of 70+ topics (organized into folders like `01-streaming-fundamentals/`, `02-distributed-logs-and-brokers/`, `03-stream-processing-internals/`, `04-delivery-guarantees-and-state/`, `05-cdc-and-data-ingestion/`, `06-storage-formats-and-table-formats/`, `07-olap-and-analytical-engines/`, `08-data-modeling-and-pipelines/`, `09-governance-quality-and-finops/`, and `10-production-architecture-case-studies/`). Mark items `[ ]` (pending) or `[x]` (completed).
3. **Step 2 (Batch Generation):** Immediately generate the first **5 Markdown files** from the checklist, then update `./data-streaming/README.md` to check off `[x]` those 5 completed files.
4. **Loop Continuation:** At the end of each turn, report progress (e.g., `Completed 5/72 topics`) and stop cleanly so I can reply `"continue"` to trigger the next batch of 5 files without losing quality or context.

### Required Structure for EVERY `.md` File
Write each file so that a software engineer without prior data-platform experience can grasp the concept intuitively within 10 minutes while still learning production-grade systems details. Every file MUST include:

1. **ELI5 & Mental Model:** A plain-English explanation using an everyday analogy before introducing distributed log, streaming, or storage jargon.
2. **Why It Matters in Production & Interviews:** What failure mode or bottleneck this solves (latency vs. throughput, storage bloat, late data accuracy, operational overhead), when to use it, and what breaks without it.
3. **Architecture & Data Flow Diagram:** A clear **Mermaid.js** diagram (`flowchart`, `sequenceDiagram`, or `timeline`) showing partitions, watermarks, storage layouts, or pipeline data flow.
4. **How It Works (Step-by-Step):** A numbered walkthrough of how records move, get partitioned, state-checkpointed, or laid out on disk—including concrete back-of-the-envelope math (e.g., partition throughput, file compaction sizes, or state backend footprint) where applicable.
5. **Practical Code / Config / SQL Example:** A clean, realistic snippet (Python/PyFlink, SQL, Kafka config, Spark/DuckDB/ClickHouse DDL, or YAML) showing the concept in action—not abstract pseudocode.
6. **Trade-offs, Performance & Failure Modes:**
   - **Comparison / Trade-off Table** (latency, throughput, state overhead, query speed, operational complexity)
   - **Common Pitfalls** (e.g., small files problem, partition skew/hot keys, state explosion, watermark stalling on idle partitions, zombie writers) and concrete mitigations.
7. **Interview & Design Review Cheat Sheet:** 3 rapid-fire questions a data/systems interviewer might ask about this topic, with concise 2-sentence answers.

### Topic Coverage Requirements (Minimum 70 Topics)
Ensure the Master Checklist in `README.md` covers:
- **Streaming Fundamentals:** Batch vs. Micro-Batch vs. True Streaming, Event Time vs. Processing Time vs. Ingestion Time, Lambda vs. Kappa vs. Unified Architectures, Backpressure & Flow Control.
- **Distributed Logs & Brokers:** Append-Only Commit Logs & Zero-Copy (`sendfile`), Partitioning Strategies & Ordering Guarantees, Consumer Groups & Rebalancing (Eager vs. Cooperative Sticky), Log Compaction & Retention Policies, Kafka Internals (KRaft, ISR, `acks=all`, `min.insync.replicas`) vs. Pulsar/Kinesis.
- **Stream Processing Internals:** Time Windows (Tumbling, Sliding, Session, Global), Watermarks & Allowed Lateness (Handling Out-of-Order Events), Idle Source Watermark Propagation, Stream-Stream Joins vs. Stream-Table Joins (Temporal Joins), Stateful Operators & RocksDB State Backends.
- **Delivery Guarantees & Fault Tolerance:** At-Most-Once vs. At-Least-Once vs. Effectively-Once, Chandy-Lamport Distributed Snapshots (Flink Checkpointing vs. Savepoints), Two-Phase Commit (2PC) & Transactional Sinks, Idempotent Producers & Consumer Offset Management.
- **CDC & Data Ingestion:** Change Data Capture (Log-Based WAL Tailings vs. Query-Based Polling), Debezium & Binlog/WAL Internals, Outbox Pattern for Dual-Write Elimination, Schema Registry & Compatibility Modes (Backward, Forward, Full).
- **Storage Formats & Lakehouse Table Formats:** Row-Oriented vs. Columnar Storage (Parquet & ORC Internals: Row Groups, RLE, Dictionary Encoding), Apache Iceberg Internals (Manifest Lists, Snapshots, Hidden Partitioning, Partition Evolution), Delta Lake & Apache Hudi (Copy-on-Write vs. Merge-on-Read), Small Files Problem, Compaction & Z-Ordering / Liquid Clustering.
- **OLAP & Analytical Engines:** OLTP vs. OLAP vs. HTAP, Real-Time OLAP Engines (ClickHouse MergeTree, Apache Druid, Apache Pinot), Materialized Views & Pre-Aggregation (Rollups, HyperLogLog Sketches), Query Engines (Trino/Presto, Spark SQL, DuckDB).
- **Data Modeling & Pipelines:** Medallion Architecture (Bronze, Silver, Gold), Dimensional Modeling (Star/Snowflake) vs. One Big Table (OBT), Slowly Changing Dimensions (SCD Type 1, 2, 4) in Streaming, Idempotent Backfills & Reprocessing Strategies.
- **Governance, Quality & FinOps:** Data Contracts & Circuit Breakers (Write-Audit-Publish Pattern), Data Lineage & OpenLineage, Object Storage Tiering & Compaction Cost Math, Partition Pruning & Predicate Pushdown Optimization.
- **Production Case Studies:** Real-Time Ad-Click Attribution & Deduplication, Live Gaming/E-Commerce Leaderboard (Sliding Windows + Redis/Pinot), Real-Time Fraud Detection Pipeline, High-Throughput IoT Telemetry Ingestion, Zero-Downtime Legacy DB to Lakehouse Migration.

Begin now by creating `./data-streaming/README.md` and generating the first batch of 5 Markdown files.
