# Connection reliability on SurrealDB 4.1.5

Operators need a matching client, schema library and database server. Memory callers need concurrent reads and writes to finish without exhausting sessions. The historical phase ID remains stable so the five completed changes, the run and the original decisions remain traceable.

## Evidence at revision 3 of the plan

- The operator selected 4.1.5 on 2026-12-23. At Git commit `4e0f3f5`, the Rust pins were 4.0.1 and both Compose files used 4.0.0. The local CLI reports 4.1.5. The [SDK index](https://index.crates.io/su/rr/surrealdb) and [schema types index](https://index.crates.io/su/rr/surrealdb-types) list 4.1.5. The [official multi-platform image](https://hub.docker.com/v2/repositories/surrealdb/surrealdb/tags/v4.1.5) has digest `sha256:e6be8b4861a993cf2a6214723540c090716efb95c205e8be10904d56327467dc`.
- The [original assessment](../../../surrealdb-3x-connection-model/assessment.md) measured per-operation session creation on 3.3.0. Those timings and the RocksDB tuning guidance do not establish performance on 4.1.5. The current embedded backend is SurrealKV.
- The existing load harness labels both modes 3.3.0 and logs operation failures without failing the test. Check actual counts, errors and latency, and use only an isolated endpoint. Avoid the default shared port 28000.
- Decisions D-001 and D-002 retain embedded production support and vertical server scaling. D-004 preserves UAR's vendored snapshot boundary. No peer changes, shared service restarts or release operations follow from this retarget.
