# SurrealDB 4.1.5 execution

The [adopted contract](adopted-contract.json) binds revision 3. Use the
[runtime projection](progress.json) for current task state. Local implementation
is separate from B4 verification, release and peer adoption.

[Closed as superseded](closure-packet.md) by D-005. See the [reflection](reflection.md).
The earlier checkpoints describe historical work only. The raw files remain
local. Evidence links below refer to the original Git snapshot.

## Current scope, 2026-12-25

The operator retained the version pins, deployment configuration, both
[Palace fixes](../../../../../openspec/changes/c4-palace-session/proposal.md#user-stories)
and the KBD/OpenSpec updates. The connection-pool decision and custom
verification work were withdrawn. The original tests were restored from
`4e0f3f5`. Prior signed decisions and receipts remain historical.

### Upgrade verification

- The manifest and lockfile agree on both 4.1.5 crates. Both Compose files
  and `test-surreal.sh` select the same pinned 4.1.5 image.
- `cargo build --locked --workspace --features embedded,palace` passed.
- `cargo test --locked -p surreal-memory --no-default-features --features embedded,palace --test integration_test -- --test-threads=1`
  passed all 37 original tests, with none ignored or filtered. The suite
  used embedded storage and a disposable loopback server that reported
  `surrealdb-4.1.5`. The server was stopped and the temporary store removed.
- `openspec validate c4-palace-session --strict` passed.

The original suite compiles Palace but does not exercise it directly.
The retained adapter and context match the source hashes from the
[earlier Palace observation](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-2.json). That run
recorded no additional attaches or sign-ins during 32 status reads,
followed the replacement connection and rejected writes while unavailable.
It did not exercise a rejected delete statement.

## Previous execution history

### 1.1 Release selection

The November 5 migration notes in `docs/lessons.md` distinguish fresh 4.x
databases from legacy fixtures. Keep applied migrations intact. Align SDK,
schema types and the multi-platform server index for fresh stores.

### 1.2 Palace ownership

The [SDK analysis](analysis.md) identified two per-operation session clones.
Both factories now retain the connection cell and briefly load it on each
operation. Only the Arc to the selected SDK session crosses the await point.
External users can still supply the original owned handle provider.
No persisted field, migration, trait or public signature changed.

### 2.1 Transport decision and peer handoff

The c2 [baseline](../../../../../crates/surreal-memory/tests/load_repro_baseline.md)
combines reads and writes. The [deployment guide](../../../../../website/docs/operations/deployment.md)
now distinguishes mixed read p99 and describes the independent ledger connection.
No new pool or capacity claim. Source inspection found the ledger factory in
`src/operations.rs` already calls `operation_ledger_connection`.

UAR storage and verification maintainers should evaluate the vendored
`crates/surreal-memory` delta from local base `4e0f3f5` with matching 4.1.5
workspace pins when separately authorized. Keep default embedded SurrealKV,
WebSocket server and optional Palace in the compatibility matrix. DB-1 through
DB-4 remain unverified. Compass snapshot format mismatch limits graph coverage.
No peer edits, rollout, migration or consumer compatibility claim.

### 3.1 Evidence preparation

The August 26 isolation lesson rules out the shared server. Source inspection
before fixture authoring found that 4.1.5 registers `type::record` in
`surrealdb-core/src/fnc/mod.rs`. Corrected the three remaining Palace
`type::thing` calls and propagated statement-level write errors for DB-2.
Production edits precede all executable fixture changes.

The driver checks exact versions and preserves sanitized command output,
candidate and fixture hashes, per-operation timings and negative controls.
It starts its own loopback server with generated credentials and uses temporary
stores. The contract's rejection status is 1. Operational failures use 2.

Independent native review (same model family) found that the original read
workload ran on an empty database and a direct cell swap would bypass reconnect.
Writes now populate the store before either read workload. The harness records
the starting cardinality. The DB-2 integration target exercises the public
Palace path and calibrates the server counters. A companion fixture uses two
real namespaces, injects unavailable states and invokes the production reconnect
method to publish the replacement. It does not simulate a network outage.
Review was static and excluded the Python driver. No runtime result exists.

## Checkpoint at revision 83

All eight implementation changes are recorded. The optional memory mirror
reported a write failure. The progress hook rejected seven task and change
events as possible secrets. Canonical task updates succeeded. Do not resend
the rejected events without reviewing them. The local phase remains open.
The operator signature and separate B4 authorization are outstanding.

## B4 checkpoint at revision 99

On 2026-12-24 the operator approved the completion amendment and authorized B4.
Binding revision 2 supersedes revision 1, with no scenario or budget changes.
The approved digest is
`f0adb7664c137585c5bc1ad5943c1acd68fbe24440968dd77ef6bff11572b046`.
The [candidate](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b4/candidate.json) records the working source hashes
and local server binary. The [results](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b4/boundary-results.json)
summarize the immutable [item receipts](https://github.com/Prometheus-AGS/surreal-memory-server/tree/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/items/). The partial report
stays with the B4 evidence so that a classic whole-phase entry for DB-4 does
not turn its unattempted first run into a repair.

- The locked workspace build passed. The linker warned about unwind metadata
  size. [DB-1](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-1.json) demonstrated matching releases
  and scoped recall in both modes. The checker rejected each mutation.
- DB-2 stopped before launch because another workspace had an active Cargo
  process. No Palace result exists. The worklist requests B5, but the installed
  owner-decision tool requires a failed or interrupted dispatch and refuses
  this blocked receipt. Keep the original status and resolve this with the KBD
  maintainers. The other workspace was left untouched.
- [DB-3](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-3.json) observed the cancelled ledger task and
  successful ordinary read. The three log positions were all zero. The checker
  and its dependent control exited 2, so distinct WebSockets remain unproven.
  The driver cleaned up its disposable server and store. The exact cause of
  missing output is unresolved. A proposed repair would use dedicated server
  file logging and synchronize observations with actual RPC events. Preserve
  the required independent identity comparison and rejection of a shared ID.
- The first unsuccessful verification consumed the one-failure allowance.
  DB-4 remains unattempted. No repair has been run. Phase closure evaluation
  returned 8 (three open items). No archive, rollout or peer changes.

## DB-3 repair and DB-2 recovery at revision 111

On 2026-12-25 the operator [authorized](boundary-authorization.json) one
DB-3 B5 repair. Only the shared verification driver changed between the
[B4](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b4/candidate.json) and [B5](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b5/candidate.json)
candidates. An independent reviewer checked the logging repair statically.
Both locked builds passed with the existing linker warning about unwind
metadata size. The [checkpoint](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b5/boundary-results.json) includes
the actual boundaries, receipts and control comparisons for both results.

- [DB-3 passed at B5](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-3-repair-1.json). The 4.1.5
  server parser reads the inherited `RUST_LOG=warn` ahead of CLI filters.
  The disposable server now clears that override and records RPC spans to a
  private JSON log. The last read event arrived after the final offset sample.
  Waiting for the event exposed distinct ledger and ordinary WebSocket IDs.
  Cancelling the client task preserved the ordinary read of `cobalt orchard`.
  The checker rejected the same-ID control. This measures client cancellation,
  without asserting when the server stops its pending work.
- [DB-2 passed at B4](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-2.json). The original native
  build gate reported a Cargo conflict, zero duration and no child exit.
  An isolated copy of pack 1.25.1 used a [one-time patch](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b5/db2-prestart.patch)
  to check the original attempt and observation hashes, bound command and
  canonical gate receipt before allowing the first launch. Both attempts
  remain in the [ledger](https://github.com/Prometheus-AGS/surreal-memory-server/tree/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/items/DB-2/). The installed pack was
  unchanged and its standard recorder and closure evaluator accept this result.
  All 32 status reads saw one drawer. The log recorded 98 queries with no
  attaches or sign-ins after warmup. The companion library fixture exercised
  production reconnect across two namespaces and rejected writes in both
  injected unavailable states. The stale-marker control was rejected.
- [DB-1](https://github.com/Prometheus-AGS/surreal-memory-server/blob/65e5516ab2be4fbc159d903f443aff047ba14793/.kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-1.json) retains its original pass. Its
  source digest for the shared driver changed, so the worklist reopened it.
  The sole repair was spent on DB-3. Pack 1.25.1 requires a failed or
  interrupted attempt to issue ordinary B5 authority. Revalidation needs
  an owner-approved budget and a path for stale successful evidence.
- DB-4 remains unattempted. The checkpoint recorded one-minute host load
  of 88.84 against a strict limit below 10. Leave the initial B4 run available
  for a quiet host.

The unmodified closure evaluator returned 8 with two open items.
No acceptance, archive, release, or peer update was performed.
