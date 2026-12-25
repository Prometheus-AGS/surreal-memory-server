# Current waypoint

<!-- prometheus-position -->
Position: surrealdb-connection-architecture › surrealdb-3x-connection-model › execute | status: ready
Progress: changes 8/8
<!-- /prometheus-position -->

## SurrealDB 4.1.5 — CLOSED_SUPERSEDED

[Decision D-005](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/closure-packet.md) closed the child phase at revision
114. The signed disposition takes precedence over the last execute-stage
pointer. [Reflection](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/reflection.md) is complete. No successor has started.

The [scoped upgrade](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/execution.md#upgrade-verification) was pushed
at `65e5516` with both [Palace fixes](../openspec/changes/c4-palace-session/proposal.md#user-stories).
The locked build and 37 original integration tests passed. The broader
contract was superseded. DB-4 was withdrawn without a load run.
Raw evidence stays local to the original checkout.

## Related records

- [Child assessment](phases/surrealdb-3x-connection-model/assessment.md)
- [Parent assessment](phases/surrealdb-connection-architecture/assessment.md)
- [Parent plan](phases/surrealdb-connection-architecture/plan.md)
- [OpenSpec proposal](../openspec/changes/fix-surrealdb-connection-architecture/proposal.md)
- [OpenSpec tasks](../openspec/changes/fix-surrealdb-connection-architecture/tasks.md)
- [Paused UAR consumer resync](phases/uar-consumer-resync/plan.md)
