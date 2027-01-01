# [Issue #66](https://github.com/Prometheus-AGS/surreal-memory-server/issues/66)

At fcaa897 the server pins rmcp 1.4.0 at a64be231. A client starting with server/discover cannot use its initialize-only lifecycle. The eight memory operations in src/mcp/handlers.rs emit text alone. The unconditional Palace routes can advertise unavailable operations. Older agents consume the text directly.

Keep the authenticated tenant and subject boundary in src/mcp/http.rs and src/auth/access.rs. Protect bounded private pages and progress on slow calls. The legacy session map retains its own sender after a reader leaves. Check interruptions against actual stored effects. A disconnected writer cannot infer success or safely replay a v1 write from its request ID.

The existing integration targets cover parts of the old HTTP, schema and memory behavior. They do not certify modern discovery or shutdown. Compass (dd7fdcd6) returned no match for streamable_handler across symbol, callers, callees and impact queries. Use current source and SDK dispatch for reachability.
