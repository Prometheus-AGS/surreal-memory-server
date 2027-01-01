## ADDED Requirements

### Requirement: Modern discovery

The server and its support documentation SHALL satisfy MCP-1 under the following conditions.

#### Scenario: MCP-1 Modern discovery
- **WHEN** a 2026-07-28 client starts with server/discover and calls tools/list directly over stdio and authenticated /mcp/http
- **THEN** Return the requested IDs, advertise 2026-07-28 and tools, and serve the list without initialize or a session ID.
- **AND** Send an unsupported protocol revision with a tool call. Reject the request before execution.

### Requirement: Legacy continuity

The server and its support documentation SHALL satisfy MCP-2 under the following conditions.

#### Scenario: MCP-2 Legacy continuity
- **WHEN** a 2025-03-26 client initializes, sends notifications/initialized and lists tools over stdio, Streamable HTTP and legacy SSE
- **THEN** Negotiate the supported revision, preserve HTTP session ownership and deliver the correlated list on the original connection.
- **AND** Present an unknown legacy session ID. Require refusal without creating or taking over a session.

### Requirement: Accurate capabilities

The server and its support documentation SHALL satisfy MCP-3 under the following conditions.

#### Scenario: MCP-3 Accurate capabilities
- **WHEN** a client inspects the server and tool list with Palace disabled and enabled
- **THEN** Advertise tools only, preserve input schemas, expose the seven Palace tools only in the enabled build and list each approved memory tool once.
- **AND** Request resources/list without an advertised capability. Require JSON-RPC -32601.

### Requirement: Scoped memory results

The server and its support documentation SHALL satisfy MCP-4 under the following conditions.

#### Scenario: MCP-4 Scoped memory results
- **WHEN** an agent adds, reads, searches, hybrid searches, lists, updates, reads history and deletes a uniquely marked scoped memory
- **THEN** Compare structuredContent alone and legacy text separately to the stored ID, marker, scope, metadata, available provenance, update history and deletion. Preserve array order, optional embeddings, pagination and exact legacy deletion wording.
- **AND** Send a blank search and an invalid page limit. Require invalid parameters and no successful data.

### Requirement: Private sessions and pages

The server and its support documentation SHALL satisfy MCP-5 under the following conditions.

#### Scenario: MCP-5 Private sessions and pages
- **WHEN** two verified principals use the same filter and follow private cursors over HTTP
- **THEN** Return only each tenant’s own records with an advancing cursor. Keep tenant and subject session ownership, default denial and private responses.
- **AND** Use another owner’s session on both transports, cross tenants with a cursor and call without credentials. Require denial or no foreign records for the cursor. Deny restricted user tokens.

### Requirement: Interruptions and correlation

The server and its support documentation SHALL satisfy MCP-6 under the following conditions.

#### Scenario: MCP-6 Interruptions and correlation
- **WHEN** a client overlaps uniquely identified reads and writes, cancels a read, disconnects and reconnects during a write, then shuts down during traffic
- **THEN** Match each delivered response to its ID and marker. Reconcile unknown effects by reading stored state. Observe at most one effect per submitted write across reconnect and no new effect from replaying a response. Preserve cancellation and stop owned work on shutdown.
- **AND** Disconnect before acknowledgement and reconnect without resubmission. Reject fabricated success, orphaned sessions, duplicate effects or a response for a different call.

### Requirement: Progress and bounded delivery

The server and its support documentation SHALL satisfy MCP-7 under the following conditions.

#### Scenario: MCP-7 Progress and bounded delivery
- **WHEN** a slow supported call carries a progress token, an HTTP notification arrives and a client consumes paginated results slowly
- **THEN** Preserve the supplied token and increasing progress until termination, bodyless HTTP 202 for an accepted notification, bounded queues and existing page limits including the single oversized record exception. Resume or close cleanly.
- **AND** Omit the token and disconnect the reader. Require no unsolicited or late progress. Reject pages exceeding the count limit.

### Requirement: Support and rollback

The server and its support documentation SHALL satisfy MCP-8 under the following conditions.

#### Scenario: MCP-8 Support and rollback
- **WHEN** an operator compares the published support table to the locked dependency graph, wire observations and UAR checkout
- **THEN** Match exact versions, supported and unexercised paths, rollback revision and library-only UAR handoff. Label A2A as a placeholder and AG-UI as absent.
- **AND** Reject any claim of A2A 1.0.1, AG-UI 1.0, live UAR certification or a verified path without evidence.

