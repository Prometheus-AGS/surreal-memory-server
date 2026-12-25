# Current waypoint

<!-- prometheus-position -->
Position: surrealdb-connection-architecture › surrealdb-3x-connection-model › execute | status: ready
Progress: changes 8/8
<!-- /prometheus-position -->

## SurrealDB 4.1.5

The operator confirmed the [upgrade and both Palace fixes](../openspec/changes/c4-palace-session/proposal.md#user-stories).
The [current plan](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/plan.md) keeps the original integration tests.
The SDK, schema types and all three deployment examples target 4.1.5.
The locked workspace build and all 37 original library integration tests passed.

The [revision 111 projection](current-waypoint.json), [signed contract](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/adopted-contract.json)
and [earlier results](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/b5/boundary-results.json) record the
previous broader phase. The operator withdrew the extra verification work
from this upgrade. Do not dispatch the former checker or load runs.
See the [execution record](phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/execution.md) for the scoped verification.

## Related records

- [Child assessment](phases/surrealdb-3x-connection-model/assessment.md)
- [Parent assessment](phases/surrealdb-connection-architecture/assessment.md)
- [Parent plan](phases/surrealdb-connection-architecture/plan.md)
- [OpenSpec proposal](../openspec/changes/fix-surrealdb-connection-architecture/proposal.md)
- [OpenSpec tasks](../openspec/changes/fix-surrealdb-connection-architecture/tasks.md)
- [Paused UAR consumer resync](phases/uar-consumer-resync/plan.md)
