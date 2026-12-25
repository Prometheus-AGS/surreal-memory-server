## Context

The workspace resolves both Rust dependencies centrally. The default embedded
feature uses SurrealKV. Server mode connects through the configured endpoint.

## Goals / Non-Goals

Align the 4.1.5 pins, surface failed Palace writes and reuse the current
session. Preserve public APIs, existing tests and stored schemas.

## Decisions

Pin the OCI index digest so Linux arm64 and amd64 use the same release.
Use `type::record` for drawer creation, lookup and deletion. Check the
statement result before returning a drawer ID or confirming deletion.

Keep the public owned-handle constructor. Both internal context factories
load the current connection cell on each operation and clone the Arc.
Release the cell guard before awaiting database work.

## Risks / Trade-offs

Saving a session handle permanently could direct requests to a retired
database. Reading the cell per operation lets a long-lived context follow
reconnects. A replacement connection can legitimately authenticate again.
