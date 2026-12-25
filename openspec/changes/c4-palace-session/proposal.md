## Why

The workspace used SurrealDB 4.0.1 while the deployment examples selected
4.0.0. The SDK, schema types and server image now target 4.1.5 together.

## User stories

### Trust a saved or deleted decision

As a developer handing off work to another agent, I want to know whether
Palace actually saved my decision before I close my session. If I delete an
obsolete instruction, I want to know whether that request succeeded too.

Previously, a database statement could fail while the agent still received a
drawer ID or a deletion confirmation. Palace now reports the rejection, so I
can keep my original note or retry the deletion before handing off.

### Keep working through a reconnect

As a developer using a long-running agent, I want repeated Palace status
checks to use my current session and a check after reconnection to reflect
the replacement database without restarting the agent.

A single status check counts drawers, lists wings and lists rooms. The old
adapter cloned the database client separately for all three calls. These
reads now reuse the connected session. While the connection is unavailable,
Palace returns an error instead of writing to the retired database.

## What Changes

- Pin the SDK, schema types, lockfile and server images to 4.1.5.
- Address drawers with `type::record` and propagate create and delete errors.
- Reuse the current Palace session and follow connection replacements.

## Capabilities

### New Capabilities

- `connection-compatibility` covers version alignment and Palace operations.

### Modified Capabilities

None.

## Impact

The two Palace changes preserve public APIs, stored data and schema.
Existing integration tests remain unchanged. No live deployment is involved.
