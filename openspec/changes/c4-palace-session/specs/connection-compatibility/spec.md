## ADDED Requirements

### Requirement: Match the SDK and server on SurrealDB 4.1.5

The workspace SHALL resolve `surrealdb` and `surrealdb-types` at exactly
4.1.5. Both Compose files and the standalone server example SHALL use the
same pinned 4.1.5 image.

#### Scenario: Use memory with the upgraded database

- **WHEN** a caller stores a memory and reads it back on a fresh embedded database or a disposable 4.1.5 server
- **THEN** the returned memory has the saved ID and content

### Requirement: Report the result of each Palace write

Palace SHALL use the SurrealDB 4.1.5 record constructor for drawer IDs and
propagate statement errors from creation and deletion to the caller.

#### Scenario: Save a handoff decision

- **WHEN** Palace saves a new decision successfully
- **THEN** the caller receives the drawer ID and can retrieve the decision by that ID

#### Scenario: The database rejects a write

- **WHEN** SurrealDB rejects a drawer creation or deletion
- **THEN** the caller receives an error without a new drawer ID or deletion confirmation

### Requirement: Share the current Palace session

Palace SHALL use the current storage session for each operation and follow
a replacement connection without requiring the caller to recreate the context.

#### Scenario: Check Palace status repeatedly

- **GIVEN** a connected Palace context
- **WHEN** the caller checks drawer, wing and room counts repeatedly
- **THEN** these reads reuse the session without additional attaches or sign-ins

#### Scenario: A connection is replaced

- **WHEN** the connection is unavailable
- **THEN** new writes fail without reaching the retired database
- **WHEN** storage publishes a replacement connection
- **THEN** the same context reads from the replacement database
