# Issue #66 implementation plan

One [OpenSpec change](../../../openspec/changes/mcp-memory-client-compatibility/tasks.md) with four tasks. The lead owns the root manifest and lock, MCP code and support documentation. Independent verification follows the KBD boundary policy.

| Task | Exit criteria | Implementation |
| --- | --- | --- |
| C1 | MCP-1, MCP-2 | Exact SDK pin, lock and necessary transport API adaptations |
| C2 | MCP-3, MCP-4 | Feature-aware discovery and dual results for add_memory, get_memory, update_memory, delete_memory, search_memories, hybrid_search_memories, get_all_memories and get_memory_history |
| C3 | MCP-5, MCP-6, MCP-7 | Preserve tenant and subject isolation, resolve concrete disconnect gaps and qualify existing concurrency, cancellation, replay and progress behavior |
| C4 | MCP-8 | Document support, uncertainties, rollback and UAR coordination |

Existing tests remain unchanged. No new protocol engine, OAuth/EMA, client credentials, storage changes, cache or replay redesign, unrelated upgrades, UAR edits, deployment or release. No automatic issue closure.

At separately authorized B4, use isolated loopback endpoints and temporary stores with synthetic credentials, local test markers and the real server. Preserve baseline fcaa897 and compare legacy results against the original integration expectations. Run the existing integration targets once. Drive the candidate over stdio and HTTP with a local standard-library client from stdin, preserving sanitized requests and responses locally. Check the eight scenarios and negative controls in contract order, including discovery with and without Palace. Freeze client input before execution. Mark missing collaborators or inconclusive interruptions unexercised. Do not infer success from an exit status.

## Task model assignments

C1–C4 use the current Codex lead (native GPT-6) as the sole implementer. Use the repository Rust and transport guidance. Owner approval covers implementation only. Reuse the existing KBD administrative time, tool and no-progress limits and stop at the first failure. Zero repairs are authorized.
