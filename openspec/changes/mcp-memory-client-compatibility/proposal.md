## Why

New coding agents need to discover and use scoped memory without an initialization round trip. Existing clients depend on session ownership, text responses and predictable reconnect behavior.

## What Changes

- Pin rmcp 3.17.0 and adapt the existing server transports.
- Advertise only available tools and add machine-readable results to the eight approved memory operations while retaining legacy text.
- Address concrete interruption and isolation gaps and document client support, limits and rollback.

## Capabilities

### New Capabilities
- `mcp-memory-client-compatibility` covers the MCP wire behavior for issue #66.

## Impact

The root binary, dependency lock and protocol documentation change. Keep storage, existing tests, peer repositories and other protocols unchanged.
