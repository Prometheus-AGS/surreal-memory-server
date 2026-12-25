# SurrealDB 4.1.5 upgrade

The operator limited this work to the 4.1.5 dependency and deployment pins,
the two approved [Palace fixes and user stories](../../../../../openspec/changes/c4-palace-session/proposal.md),
and the KBD and OpenSpec updates. Keep the original tests unchanged.

- The SDK, schema types and deployment examples target the same release.
- A developer handing off a decision receives an error if the database rejects
  saving or deleting it.
- A long-running agent reuses the current Palace session and follows the
  replacement after reconnecting.

Verify the locked workspace and run the existing library integration target
against isolated storage and a disposable 4.1.5 server with Palace enabled.

The [earlier contract](adopted-contract.json) and [execution history](execution.md)
describe the broader connection work. The operator withdrew the additional
fixtures, transport review and load runs from this upgrade. Preserve the signed
records as history. Do not resume those runs for this request.
