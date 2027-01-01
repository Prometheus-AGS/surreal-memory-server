# Issue #66 implementation

The OpenSpec digest binding was corrected to the canonical path-and-content digest. The signed metadata correction changed zero scenarios. Keep the original test files and raw evidence out of the change.

## C1

Pinned rmcp 3.17.0 exactly. Cargo resolved its lockfile dependencies with a targeted update. The SDK handles both discovery and legacy initialization. Reuse the server router for list and dispatch. Preserve the per-owner HTTP services, timeout and enabled transports.

## C2

Seven Palace routes exist in src/mcp/mod.rs, matching the seven names in the reference. Gate each with the existing feature. The signed revision 3 amendment corrected MCP-3 to seven without adding a tool. The eight scoped memory operations keep text and expose structured values. Use the existing compact page and lean search projection to preserve cursor, size and embedding behavior.

## C3

Bound the legacy handshake with the SDK session default and cancel an established session when its event reader leaves. Stop queued work for a dead reader. Mark MCP HTTP responses private and non-cacheable. Preserve principal-bound storage and the bounded channels. Honor request cancellation on the five scoped read operations. Keep writes separate from cancellation and reconcile a lost acknowledgement by read-back.

The old supervisor returned after any worker exited. Signal all transports, let the SDK drain stdio and Axum drain HTTP and bound that wait with the existing operation deadline. Preserve task failures. Linux FIFO stdio can use the SDK nonblocking transport. Other platforms may need stdin EOF. No runtime behavior has been verified.

## C4 and local UAR handoff

[Support table and client examples](../../../website/docs/reference/mcp-tools.md) cover discovery, fallback, result fields, interruption handling and rollback. [REST limits](../../../website/docs/reference/rest-api.md#a2a) describe what the A2A facade actually does.

For uar-trust-tools and uar-verifier on [UAR #551](https://github.com/Prometheus-AGS/universal-agent-runtime/issues/551), compare the #66 candidate against fcaa897. UAR 06c7a0e5 pins rmcp 3.9.0 and vendors only crates/surreal-memory. This change leaves that library and its traits and schema intact. No vendor update is needed to consume the binary's protocol changes. Keep existing text parsing on legacy negotiation. For modern clients send per-request metadata and consume the documented structured fields. Check MCP-1 through MCP-7 against the selected client before claiming interoperability.

Evidence is limited to source and lockfile inspection. The Compass snapshot predates this work. No peer edit, live UAR run, message, release or deployment is authorized. The existing tests remain unchanged.

## Boundary status

Four implementation tasks recorded. OpenSpec strict document validation passed. Five optional progress-memory hook attempts rejected the generated path for the older task-stream-reliability phase, which matches the recorder’s secret pattern. The canonical task and change transitions succeeded. No override or replay was used.

### B4 checkpoint

The owner approved [revision 3](implementation-complete.manifest.json) and separately [authorized B4](boundary-authorization.json). Both locked builds passed. Another Cargo process delayed the integration command before launch. The four original targets then ran once and all 26 tests passed.

MCP-1 discovery and listing succeeded on stdio and authenticated HTTP without initialization. Both transports rejected the unsupported revision with `-32022`. Read-back showed no write. The frozen client performed read-back over HTTP and then closed stdin. After rejection, rmcp 3.17.0 was still waiting for a valid stdio request. The server reported `connection closed: initialize request` and exited 1. The client reported a teardown error and exited 2, so the required rejection exit 1 was missing.

The initial B4 run stopped at MCP-1. The original checkpoint, client, binaries, transcripts and logs remain outside Git.

### B5 shutdown repair and resumed B4

The [signed amendment](b5-shutdown.manifest.json) allowed one client shutdown repair. All eight scenarios and command definitions stayed identical. The client now completes a read-only stdio exchange after successful observations when the connection is still waiting for a valid request. It still checks the server exit. The same binaries were used.

[Results](boundary-results.json) show MCP-1 passed on rerun and MCP-2 passed on its first run, including both expected rejections. MCP-3 confirmed the default list omitted Palace tools. It stopped at the `update_memory` schema comparison. The client compared against the exported `UpdateMemoryRequest` body, which only includes `content`. The MCP handler at fcaa897 and the live schema both require `id` and `content`. The assertion skipped the normal pre-EOF exchange and the client then reported an initialization error on shutdown. The Palace-enabled comparison, MCP-3 control and remaining five scenarios were not run. No repair remains authorized.

### B5 schema comparison and resumed B4

The [authorized repair](b5-schema.manifest.json) changed only the verification client’s comparison against the MCP parameter structs at fcaa897. It restored the original required ID for updates and mindmap name plus optional user and agent identifiers for node and edge calls. The comparison still requires exact property and required field sets. Both builds exposed identical base schemas. Only the enabled build advertised the seven Palace tools. Both transports rejected resources/list with -32601.

[The checkpoint](boundary-results.json) retains the earlier attempts. MCP-4 stopped on the first add_memory result. The client compared both JSON representations at binary64 precision. The captured ID and all other non-embedding fields matched, and all 384 values were identical at the declared f32 precision. The failed assertion preceded a second error on shutdown. The remaining operations, MCP-4 control and MCP-5 through MCP-8 were not run. No further repair was made.

### B5 embedding comparison and resumed B4

The [authorized amendment](b5-embedding.manifest.json) added 30 active minutes and 40 tool calls. The client compared only the numeric embedding components as ordered f32 bytes. The same two binaries and unchanged scenario definitions were retained.

MCP-4 passed all eight operations and both invalid-input checks. MCP-5 passed tenant pagination, private responses, session ownership and denial checks. During MCP-6 the client received the correct record for read 4 and sent cancellation for search 3. The next reply belonged to write 5 and carried its expected content. The client assumed reply 3 had to arrive first and stopped. No conclusion about cancellation follows from that order. The server exited cleanly.

[Results](boundary-results.json) retain the earlier receipts. MCP-6 remains blocked before reconnection, shutdown under traffic and its negative control. MCP-7 and MCP-8 were not run. The extended time and tool budgets have capacity left. No additional repair is authorized.

### B5 concurrent response correlation and resumed B4

The [MCP-6 client repair](b5-correlation.manifest.json) matched read 4 and write 5 by ID and marker. The client required the SDK to log cancellation and suppression for search 3 and checked for unexpected replies through shutdown. Both the scenario and disconnect control passed. After restart the baseline record survived, the interrupted writes showed no duplicates, and the closed SSE session returned 404.

MCP-7 sent a progress token with request 12. Compression returned “No memories to compress” without a progress event. The client could not establish a slow operation. The [checkpoint](boundary-results.json) records this limitation and preserves the earlier attempts. The rest of MCP-7 and MCP-8 have no verdict.
