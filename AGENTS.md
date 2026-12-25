# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Code-Quality Discipline (read this first)

Two layered disciplines apply to every change. They are not advisory.

### Karpathy's 4 Rules (`karpathy-guidelines` skill)

1. **Think Before Coding** — State assumptions; surface multiple
   interpretations; stop and ask when unclear. Do not assume; do not hide
   confusion.
2. **Simplicity First** — Minimum code that solves the problem. No
   speculative features, abstractions, configurability, or error handling
   for impossible scenarios.
3. **Surgical Changes** — Touch only what the task requires. Match existing
   style. If you notice unrelated dead code, mention it; do not delete it.
   Every changed line must trace directly to the request.
4. **Goal-Driven Execution** — Describe the failing user journey and expected
   outcome before implementation. Verify that outcome at the VLBV boundary.

### Boris Cherny's 3 Core Principles + self-improvement loop

1. **Simplicity First** — Prefer deleting lines to adding them.
2. **No Laziness** — Find root causes. No band-aids, no temporary fixes,
   no "tune a knob to make the symptom go away."
3. **Minimal Impact** — Only touch what is necessary. No new bugs while
   fixing old ones.

**Self-improvement loop**: when you do something wrong in this repo, append
the lesson as a one-line rule to [`docs/lessons.md`](docs/lessons.md).
Read it before any non-trivial change. Create the file the first time you
would have appended to it.

### Why these are here

This repo has accumulated defects (e.g. the connection topology tracked in
`.kbd-orchestrator/phases/surrealdb-connection-architecture/`) that are
exactly the failure mode these rules prevent: wrapping a shared SDK handle
in a blocking lock (laziness + non-surgical), then adding retry knobs to
mask the contention (root cause not addressed).

## Rust Skills to Invoke

Before writing Rust code, invoke the relevant skill via the Skill tool.

| Skill | Reach for when… |
|---|---|
| `rust-skills:m01-ownership` / `rust-ownership-system` | `Arc<T>` clone semantics, borrow/lifetime questions. |
| `rust-skills:m06-error-handling` / `rust-error-handling` | Typed errors, `Result` design, error propagation, retry classification. |
| `rust-skills:m07-concurrency` / `rust-async-patterns` | **Critical** for any `Mutex`/`RwLock`/`ArcSwap`/`tokio::sync` work — the active connection-architecture defect lives here. |
| `rust-skills:m10-performance` | Benchmarks, hot-path allocation. |
| `rust-skills:m15-anti-pattern` | Catches "wrap it in a lock to make it Send/Sync." |
| `rust-skills:domain-cloud-native` | MCP transport, Docker, the `src/mcp/` boundary. |
| `rust-skills:coding-guidelines` | Naming, formatting, clippy expectations. |
| `prometheus-rust-auditor` | Pre-merge review pass on any non-trivial Rust diff. |

If a skill you expect is not listed, check `~/.agents/skills/` and
`~/.claude/skills/` before assuming it exists.

## Project Overview

This is a high-performance Model Context Protocol (MCP) memory server built in Rust, providing semantic search capabilities with multiple embedding providers. It has TWO artifacts:

1. **Binary** (`src/main.rs`) — Standalone MCP server exposing 40+ tools via stdio/HTTP
2. **Library** (`crates/surreal-memory/`) — Embeddable crate consumed by other Rust projects

The library is the more important artifact. It is a direct dependency of:
- **universal-agent-runtime** (UAR) — the full agentic streaming LLM application at `github.com/Prometheus-AGS/universal-agent-runtime`
- **uar-wisc** — a WISC context management CLI binary inside the UAR repo (`src/bin/wisc.rs`)

## CRITICAL: Schema ↔ Struct Sync Rule

**Every field on a Rust struct that gets persisted to SurrealDB MUST have a corresponding DEFINE FIELD in the migrations.**

SurrealDB SCHEMAFULL tables reject any field not defined in the schema. This has caused production bugs:

- `TaskStream.auto_summarize`, `TaskStream.summary_count`, `TaskStream.model_id` were added to the Rust struct but NOT to the v3 migration → `create_task_stream` failed at runtime with "Found field 'auto_summarize', but no such field exists"
- `Memory.metadata` was defined as `option<object>` (strict) → callers passing nested JSON got "Found field 'metadata.agent', but no such field exists"

**Rule: When you add a field to ANY struct in `crates/surreal-memory/src/`, you MUST also add a migration in `crates/surreal-memory/src/storage/migrations/mod.rs`.**

For FLEXIBLE (arbitrary nested JSON) fields, use: `DEFINE FIELD IF NOT EXISTS fieldname ON table FLEXIBLE TYPE option<object>;`

## Ecosystem Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Codex / Coding Agents                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Codex   │  │ Cursor       │  │ Other IDEs   │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                  │                  │          │
│         ▼                  ▼                  ▼          │
│  ┌──────────────────────────────────────────────────┐   │
│  │   surreal-memory-server (MCP stdio/HTTP)          │   │
│  │   40+ tools: add_memory, search, graph-RAG, etc.  │   │
│  └──────────────────────┬───────────────────────────┘   │
│                         │ uses                           │
│  ┌──────────────────────▼───────────────────────────┐   │
│  │         surreal-memory (library crate)             │   │
│  │  MemoryStorage trait │ SurrealStorage impl         │   │
│  │  Knowledge Graph     │ Scoped Memory (mem0)        │   │
│  │  TaskStreams          │ Mindmaps                    │   │
│  │  Hybrid BM25+HNSW    │ Model Profiles              │   │
│  └──────────────────────┬───────────────────────────┘   │
│                         │ also used by                   │
│  ┌──────────────────────▼───────────────────────────┐   │
│  │   universal-agent-runtime (UAR)                    │   │
│  │   MemoryService (scope enforcement, UserContext)   │   │
│  │   context_builder (token-budgeted prompt injection)│   │
│  │   auto_capture (post-stream memory extraction)     │   │
│  │   uar-wisc CLI (WISC commands for Codex)     │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Library Crate (`crates/surreal-memory/`)

### Public API Surface

The library re-exports everything from `src/lib.rs`:

```rust
pub use embeddings::{EmbeddingProvider, EmbeddingService};
pub use entity::{Entity, KnowledgeGraph, Relation, SemanticSearchResult};
pub use memory::{Memory, MemoryHistory, MemoryScope, MemoryType};
pub use mindmap::{ExportFormat, MapType, MindMap, MindMapEdge, MindMapNode};
pub use model_profiles::{MODEL_PROFILES, ModelProfile, profile_for};
pub use storage::MemoryStorage;
pub use storage::surreal::SurrealStorage;
pub use task_stream::{ContextWindow, TaskStream, TaskStreamStatus};
```

### MemoryStorage Trait (35+ methods)

This is the core interface. Consumers depend on this trait, not on SurrealStorage directly.

Key method groups:
- **Scoped Memory**: `add_memory`, `search_memories`, `hybrid_search_memories`, `compress_memories`, `add_memories_from_conversation`
- **Knowledge Graph**: `create_entity`, `semantic_search`, `find_path`, `expand_neighbors`, `get_related`
- **TaskStreams**: `create_task_stream`, `add_to_task_stream`, `get_context_for_task`, `auto_summarize_task_stream`
- **Mindmaps**: `create_mindmap`, `add_mindmap_node`, `export_mindmap`, `generate_persona_mindmap`

### Memory Scoping Model

| Scope   | Who writes       | Who reads      | Use case                |
|---------|-----------------|----------------|-------------------------|
| Global  | System/admin    | Everyone       | Shared knowledge        |
| Agent   | agent_id match  | agent_id match | Per-agent context       |
| User    | user_id match   | user_id match  | Per-user personalization|
| Session | session_id match| session_id match| Conversation context   |
| Task    | TaskStream API  | TaskStream API | Long-running task state |

### Memory Types

| Type       | Purpose                                    |
|------------|-------------------------------------------|
| Semantic   | Facts, knowledge, general information      |
| Episodic   | Events, decisions, session handoffs        |
| Procedural | How-to knowledge, error resolutions        |
| Associative| Connections between concepts               |

## How UAR Consumes This Library

The `universal-agent-runtime` uses surreal-memory via a `MemoryService` facade (`src/uar/memory/service.rs`):

1. **`MemoryService::new(MemoryConfig)`** — Creates `SurrealStorage` + embedding provider from config
2. **`context_builder::build_context_with_hits()`** — Hybrid search → composite scoring (importance×0.4, recency×0.35, access×0.25) → token-budget truncation → formatted prompt block
3. **`auto_capture::capture_from_stream_end()`** — Post-LLM-turn memory extraction via `add_memories_from_conversation`
4. **`uar-wisc` CLI** — Thin binary composing MemoryService calls into WISC commands:
   - `decide` → dual-write: `create_entity` + `add_memory(Episodic, importance=0.9)`
   - `resolve` → `add_memory(Procedural, importance=0.8)` with error/resolution content
   - `checkpoint` → `add_to_task_stream` with TaskStream auto-creation
   - `recall` → `hybrid_search_memories` with cross-agent support
   - `prime` → `context_builder::build_context_with_hits` + `get_context_for_task`
   - `handoff` → `add_memory(Episodic, importance=1.0)` + `compress_memories`
   - `compact` → `auto_summarize_task_stream`

When changing the `MemoryStorage` trait or `SurrealStorage` implementation, be aware that UAR's `MemoryService` wraps every method with scope enforcement and `UserContext` checks. Changes here ripple through.

## Development Commands

Use these commands under the [VLBV verification policy](#3-phase-gated-integration-verification).
Listing a command grants no execution authority.

### Building
```bash
cargo build --release                                    # Standard
cargo build --release --features cuda                    # CUDA GPU
cargo build --release --features metal                   # Metal GPU (macOS)
cargo build --release --features server-only             # No embedded DB
./build.sh                                               # Recommended for Apple Silicon
```

### Quality checks for the authorized phase boundary
```bash
./scripts/quality-check.sh
cargo fmt --all --check
cargo clippy --all-targets --features embedded,metal -- -D warnings
cargo test --all-targets --features embedded,metal
FEATURE_FLAGS=embedded,cuda ./scripts/quality-check.sh   # Custom features
```

### Running
```bash
EMBEDDING_PROVIDER=local ./target/release/surreal-memory-server
EMBEDDING_PROVIDER=openai OPENAI_API_KEY=sk-... ./target/release/surreal-memory-server
./download-model.sh                                      # Pre-download models
```

## Key Files

| File | Purpose |
|------|---------|
| `crates/surreal-memory/src/lib.rs` | Library public API — all re-exports |
| `crates/surreal-memory/src/storage/mod.rs` | `MemoryStorage` trait (35+ methods) |
| `crates/surreal-memory/src/storage/surreal.rs` | `SurrealStorage` implementation |
| `crates/surreal-memory/src/storage/migrations/mod.rs` | Schema migrations (v1–v24) |
| `crates/surreal-memory/src/memory.rs` | `Memory`, `MemoryScope`, `MemoryType` structs |
| `crates/surreal-memory/src/entity.rs` | `Entity`, `Relation`, `KnowledgeGraph` |
| `crates/surreal-memory/src/task_stream.rs` | `TaskStream`, `ContextWindow` |
| `crates/surreal-memory/src/mindmap.rs` | `MindMap`, `MindMapNode`, `MindMapEdge` |
| `crates/surreal-memory/src/model_profiles.rs` | Token budget registry |
| `src/mcp/mod.rs` | MCP server tool definitions (40+ tools) |
| `src/mcp/handlers.rs` | MCP tool handler implementations |
| `src/auth/` | Verified caller scope: JWT verification, default-deny middleware, per-tenant storage registry |

## Configuration

**Database**: `SURREAL_MODE=embedded|server`, `SURREAL_PATH`, `SURREAL_ENDPOINT`
**Embeddings**: `EMBEDDING_PROVIDER=local|openai|cohere`, `LOCAL_EMBEDDING_MODEL`, `MODEL_CACHE_DIR`
**Features**: `embedded` (default), `server-only`, `cuda`, `metal`, `local-embeddings`

## Migration System

Migrations live in `crates/surreal-memory/src/storage/migrations/mod.rs`.

**Adding a new migration:**
1. Add a `const MIGRATION_VN_SQL: &str = "..."` with your DDL
2. Add a `Migration { version: N, name: "...", sql: MIGRATION_VN_SQL }` to the `MIGRATIONS` array
3. The runner auto-applies pending migrations on startup
4. Migrations are recorded in `schema_version` table with checksum

**Current migrations:**
- v1: Entity + Relation tables
- v2: Memory table (scoped, mem0-compatible)
- v3: TaskStream table
- v4: MemoryHistory audit log
- v5: HNSW vector indexes (entity + memory, 1536d)
- v6: Mindmap table + BM25 full-text indexes
- v7: TaskStream auto-summarization fields (`auto_summarize`, `summary_count`, `model_id`)
- v8: Memory metadata FLEXIBLE (allows arbitrary nested JSON)
- v9–v13: Mindmap schema refinements (flexible nodes/edges, nested fields)
- v14: Legacy enum string normalization (repair migration)
- v15: Enum fields as strings for portability
- v16: Palace `drawers` table with 384d HNSW, BM25, wing/room/hall taxonomy indexes (palace feature)
- v17: Dynamic embedding index metadata
- v18: TaskStream scope unique index
- v19: TaskStep table
- v20: Durable operation ledger
- v21: Embedding executor journal
- v22: Compression derivations and claims
- v23: Compression evidence and `memory.status` (archived sources)
- v24: `memory` BM25 full-text index (hybrid search's BM25 leg)

Always check `crates/surreal-memory/src/storage/migrations/mod.rs` for the
canonical list — this section can lag.

## Common Patterns

### Adding a New Field to a Persisted Struct
1. Add the field to the Rust struct (e.g., in `memory.rs`, `task_stream.rs`)
2. Add `#[serde(default)]` or `#[serde(default = "...")]` for backward compatibility
3. Create a new migration in `migrations/mod.rs` with the `DEFINE FIELD` statement
4. Test with BOTH embedded and server modes
5. Update any MCP handler params in `src/mcp/handlers.rs` if the field should be settable via MCP

### Adding a New MCP Tool
1. Add handler params struct + handler method in `src/mcp/handlers.rs`
2. Add `#[tool(...)]` annotated method in `src/mcp/mod.rs`
3. Update the `instructions` string in `get_info()` to list the new tool

### Adding a New Embedding Provider
1. Create module in `src/embeddings/` or `crates/surreal-memory/src/embeddings/`
2. Implement the `EmbeddingService` trait
3. Add variant to `EmbeddingProvider` enum
4. Wire into `create_embedding_service()` factory

## SurrealDB Skill References

This project benefits from official SurrealDB and community agent skills.
**Invoke the relevant skill before writing SurrealDB-touching code** — they
encode best practices that this codebase has historically gotten wrong
(see the architectural defects in
`.kbd-orchestrator/phases/surrealdb-connection-architecture/`).

| Skill | Reach for when… |
|---|---|
| `surrealql` | Authoring SurrealQL — DDL, DML, transactions, control flow. SurrealQL is **NOT ANSI-SQL**; do not assume SQL idioms transfer. |
| `surrealdb-vector` | Touching HNSW indexes (v5 = 1536d, v16 = 384d palace). Use when tuning `DIMENSION`, `DIST`, `EFC`, `M`, `M0`, or KNN queries. |
| `surrealdb-expert` | Connection management, permissions, RBAC, row-level security, performance patterns. Directly relevant to the connection-architecture work. |
| `surrealdb-python` | Only for Python SDK consumers. Rarely applies in this Rust-only repo. |

There is no `surrealdb-export` skill in the official SurrealDB skill set.
For backups, use the `surreal export` / `surreal import` CLI directly.

## Palace Feature

The `palace` feature flag opts into a separate vector store (`drawers` table,
384d HNSW, BM25, wing/room/hall taxonomy). It is initialized lazily via
`PalaceContext` (OnceCell) and exposes `palace_*` methods on the
`PalaceStorage` trait. Treat it as an independent vector space from the
1536d memory/entity store — never cross-query them.

## SurrealDB Gotchas

1. **SCHEMAFULL rejects unknown fields** — If a Rust struct has a field not in the schema, INSERT/CREATE fails silently with "Found field X, but no such field exists". Always check migrations match structs.
2. **`option<object>` is NOT flexible** — It accepts `None` or a flat `{}`, but rejects nested JSON like `{"key": {"nested": "value"}}`. Use `FLEXIBLE TYPE option<object>` for arbitrary JSON.
3. **HNSW index dimensions must match embeddings** — The v5 migration hardcodes `DIMENSION 1536` (memory/entity). The v16 palace migration uses `DIMENSION 384` (drawers). These are independent vector spaces — do not mix them.
4. **`IF NOT EXISTS` is idempotent** — All DDL uses this, so migrations are safe to re-run.
5. **Embedded mode creates SurrealKV files** — SurrealDB 4.0 removed RocksDB; embedded mode connects with `surrealkv://`. Multiple processes CANNOT share the same embedded DB path simultaneously. For multi-process access, use server mode (`SURREAL_MODE=server`).
6. **A `Surreal<Any>` clone is a new server-side session (SDK 3.x and 4.1.5)** — `impl Clone for Surreal<C>` calls `clone_session` (attach + replayed signin + `use`) and `Drop` detaches it. Share one connected handle instead: `SurrealStorage` holds `Arc<Surreal<Any>>` in an `ArcSwap` cell and `live_db()` hands out that `Arc` (one atomic load, no session). Do NOT wrap the handle in `std::sync::RwLock`, `tokio::sync::RwLock` or `Mutex`, and do NOT call `db.clone()` / `SurrealStorage::db()` per operation. Measured on 3.3.0: per-call clones cost ~2,700 signins per load run and 2–3 s search latency (see `.kbd-orchestrator/phases/surrealdb-3x-connection-model/`). Consult the `surrealdb-expert` skill before touching this code path.
7. **Embedded mode is a first-class production target** — SurrealDB 4.1.5 uses SurrealKV, which syncs each commit by default. Keep application locks off the shared handle. The in-flight semaphore (`SURREAL_EMBEDDED_MAX_INFLIGHT`, default 16) was sized on RocksDB. Measure SurrealKV under the target workload before tuning it.

## Performance Considerations

- Local embeddings need GPU; without Metal/CUDA they're CPU-bound and slow
- Hybrid search (BM25+HNSW) is the primary retrieval path — both indexes must exist
- `get_context_for_task` sorts by importance and truncates to token budget — it's the hot path for LLM prompt construction
- `compress_memories` and `auto_summarize_task_stream` are expensive — they re-embed the summary

## AI Agent Operational Rules

These rules exist because of real failures observed during the WISC CLI integration (2026-03-17). Follow them.

### 1. Read Before You Write
**ALWAYS examine the existing codebase FIRST before writing any code.** Do not build anything from scratch until you have read:
- `crates/surreal-memory/src/lib.rs` (public API)
- `crates/surreal-memory/src/storage/mod.rs` (MemoryStorage trait)
- `crates/surreal-memory/src/storage/migrations/mod.rs` (current schema)

If the task involves the UAR consumer, also read:
- `src/uar/memory/service.rs` (MemoryService facade)
- `src/uar/memory/context_builder.rs` (prompt injection logic)
- `src/config.rs` (MemoryConfig struct)

**Failure mode this prevents:** Building a parallel storage layer that duplicates what already exists. This wasted 3+ turns in the WISC integration.

### 2. Do What You're Asked, Nothing Else
When told to "commit and push", do `git add -A && git commit -m "..." && git push`. Do not:
- Run another build verification cycle
- Refactor code you weren't asked to change
- Start testing flows that weren't requested
- Wait for compilation before committing (if it compiled earlier, it still compiles)

**Failure mode this prevents:** Spinning in verification loops instead of executing a simple command. This wasted 4+ turns.

### 3. Phase-Gated Integration Verification

<!-- kbd-policy:begin -->
- verification: VLBV
- compiler-exception: retired
- cadence-exception: none
- execution-boundary: B4 once, B5 after an authorized repair
<!-- kbd-policy:end -->

Define acceptance scenarios before implementation. Complete the agreed production
work for the whole value phase before writing or changing executable tests.
During implementation, use source inspection, static reasoning and existing editor
diagnostics. Do not run compiler checks, builds, tests, lint, imports or probes
against generated code. Finishing a task, change or commit, reaching a checkpoint
or encountering an implementation blocker does not authorize execution.

- **B4** — Once the adopted contract records `implementationComplete` and the
  owner separately authorizes verification, run the agreed commands locally,
  serially and once in order. Use the smallest integration scope that exercises
  the real production path and collaborators. Unit, module-local, mock-only and
  filtered function tests do not establish completion. Preserve all results.
- **B5** — After a failure, inspect the diagnostics and retain the failed evidence.
  Only after the owner authorizes a repair within the agreed budget, complete the
  repair and rerun the affected scenarios and their negative controls.

Follow the KBD orchestrator's `references/boundaries.md`. A different cadence
requires a signed `KBD-METHOD` decision for the phase and its bound contract.

### 4. Migrations Are Non-Negotiable
When adding ANY field to `Memory`, `Entity`, `TaskStream`, `MindMap`, or any other persisted struct:
1. Add the field to the struct with `#[serde(default)]`
2. Add a migration IMMEDIATELY — not "later", not "in a follow-up"
3. The migration goes in `crates/surreal-memory/src/storage/migrations/mod.rs`
4. Increment the version number, add to the `MIGRATIONS` array

Do NOT assume "the field will just work" — SurrealDB SCHEMAFULL tables reject unknown fields at runtime.

### 5. Test Against the Actual Consumer
When making changes to surreal-memory, verify against the REAL consumer (UAR), not a toy test. The integration bugs found during WISC development were:
- `TaskStream` creation failed because of missing schema fields
- `Memory` metadata insertion failed because of SCHEMAFULL strictness
- `UserContext` scoping with `user_id = agent_id` caused empty search results (should be `user_id = "anonymous"` for CLI agents)

These would not have been caught by unit tests alone.

### 6. Know the Scoping Rules
For CLI/agent consumers (not web UI):
- Use `user_id = "anonymous"` in UserContext so queries filter by `agent_id`, not `user_id`
- Use `agent_id` as the primary identity discriminator
- Pass `session_id = None` for cross-session queries (like `prime` and `recall`)
- Pass `session_id = Some(...)` only for session-specific writes

### 7. The UAR Cargo.toml Pin
UAR pins this library by git rev:
```toml
surreal-memory = { git = "https://github.com/Prometheus-AGS/surreal-memory-server", rev = "COMMIT_SHA", ... }
```
After pushing changes here, you MUST update the rev in UAR's Cargo.toml and run `cargo update -p surreal-memory` to refresh Cargo.lock.

## Rust development

For Rust code, Cargo workspaces, manifests, compiler diagnostics, or Rust
architecture, load `prometheus-rust-workspace` first. It uses `rust-router`
to select the minimum relevant installed skills; its on-demand catalog includes
the language-mechanics, codebase-analysis, unsafe-Rust, and domain skills.

Always use `rust-best-practices` for general implementation and review. Add
`rust-async-patterns` for Tokio, concurrency, or cancellation work, and
`rust-mcp-server-generator` for Rust MCP server or transport work. Repository
dependency pins and protocol contracts override generator examples.

Read the skill's phase-gated verification reference before the first Cargo command.
The [VLBV verification policy](#3-phase-gated-integration-verification) governs
Cargo execution even when a skill recommends an earlier check. Include broader
or feature-matrix checks only when the authorized scope requires them.

<!-- memory-core project team -->
## Project development team and code graph

Use the project-local memory-core team defined in [.agent-team/memory-core/README.md](.agent-team/memory-core/README.md) and [team.json](.agent-team/memory-core/team.json). Read [routing.md](.agent-team/memory-core/routing.md) to choose roles and assign concrete files before parallel work. Start with one implementer plus independent review; maximum four concurrent agents including the lead.

Route product/API usability and consumer coordination to memory-product; durable operations/executor/lifecycle to memory-runtime; library/schema/migrations to memory-storage; embeddings/retrieval/palace to memory-retrieval; REST/MCP/A2A and transport security to memory-transports; completed changes to fresh-context memory-verifier. memory-lead coordinates shared roots, tests, build ownership and integration.

Native roles live under .codex/agents, .claude/agents, .kimi-code/agents, .opencode/agents and .minimax/agents. Use the Node launcher in the team README; MiniMax requires the project MINIMAX_DATA_DIR. Definitions do not start agents. Skills are in .agents/skills; read explicit SKILL.md paths when a harness does not auto-discover them. Use the listed Rust/SurrealQL/contract skills only for relevant work and preserve Cargo pins over example versions.

Before source changes use compass-surreal-memory-server search_symbols, get_callers/get_callees and get_impact, checking .compass/verification.json and current source. See [tool-policy.md](.agent-team/memory-core/tool-policy.md) for the exact MCP command and CLI fallback. The graph includes inline tests and feature-gated source; macros, dyn traits, SQL and process boundaries can be incomplete. Graph confidence is not runtime evidence.

Current-source clarification: storage uses ArcSwap and UAR consumes a vendored library copy; older lock-defect/direct-git-pin notes above are historical. Confirm the current source and prepare a [peer handoff](.agent-team/memory-core/handoffs.md), rather than editing neighbors without a separately authorized task. Identity filters are not authorization. Keep v1 similarity deduplication distinct from v2 operation-ID/hash replay.

Read [review-protocol.md](.agent-team/memory-core/review-protocol.md) for independent adversarial review and sycophancy screening. Restore existing KBD/OpenSpec state; this team setup does not finish any existing application phase. Preserve user work and apply completed-boundary, serialized integration verification to future code changes. Configuration-only changes use graph/MCP/native checks.
<!-- /memory-core project team -->

## Goals-first development

Always think in terms of user goals and value—not in tests or assumptions.

- Use KBD Assess → Analyze → Plan → Execute → Reflect. Identify the real user or operator, their goal and value, real inputs and conditions, and the observable outcome. Inspect the workflow and its source of truth before proposing a fix. In the existing accepted specification or behavior contract, record business-rule conditions, expected outcomes, evidence, exceptions, and unresolved assumptions before design or testing.
- Trace VLBV/Gherkin acceptance to reachable user journeys, material failures, or required safeguards. At phase end, use the established process and the smallest relevant proof of the actual surfaced workflow, including the UI/browser when applicable. Do not invent gates or wait for a full suite unless required or justified by material risk.
- Done means the user can obtain the agreed value. Verify the observable outcome, explain access and use, state limits, and record reflection. Finish the authorized handoff or PR with basic compile and targeted changed-behavior evidence only at the permitted existing boundary. Make genuinely reviewable PRs ready for review without blocking on minor polish. Review-ready is not done, merged, or deployed. Preserve signed scope and existing release, verification, approval and access boundaries.
