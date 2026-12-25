# Connection ownership on 4.1.5

The checksum-verified [4.1.5 SDK](https://static.crates.io/crates/surrealdb/surrealdb-4.1.5.crate) allocates a new session ID and invokes `clone_session` in `src/lib.rs` lines 401–416. The existing `SurrealStorage::live_db` obtains an Arc from the current connection cell. Both `PalaceContext` factories dereference that Arc and clone the SDK instance. The nine adapter operations all acquire their database through the same private provider.

Keep `PalaceAdapter::new` compatible with existing callers. A crate-private shared provider can load the current cell once per operation, clone the Arc, and surface reconnecting and failed states. Capturing the original Arc forever would strand the adapter after a connection replacement. Retain the independent ledger transport. A per-call session clone cannot provide transport isolation.

The Compass MCP reader rejected the snapshot format. The local call graph identified the context factories, but its freshness is unknown. Current Rust source and the exact SDK crate establish the ownership behavior. Session counts, reconnect behavior, and mixed-load latency still require phase-end observations.
