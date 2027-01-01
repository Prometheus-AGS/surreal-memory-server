# Compatibility choice

Adopt the [3.17.0 release](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.17.0) from crates.io. It is the current stable SDK on 2026-12-26. Its ServerHandler implements discovery, revision negotiation and unsupported methods. Use the same tool router for stdio, Streamable HTTP and legacy SSE. Preserve the owner-bound session managers. Reuse the existing storage results and keep text consumers working.

Use the [MCP lifecycle](https://modelcontextprotocol.io/specification/2026-07-28/basic/lifecycle), [HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) and [tools contract](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) as wire references. Only the server depends directly on rmcp. UAR vendors the library separately. The A2A facade echoes submissions and has no task executor. No AG-UI interface is present.
