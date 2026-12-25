# Open items — surrealdb-3x-connection-model

Derived view. The item ledger and canonical gate receipts are authoritative.

Open: 2. Cleared: 2.

| Item | Boundary | Reason | Next action |
|---|---|---|---|
| DB-1 | B5 | stale-source(scripts/verify-surreal-415.py) | complete the agreed repair, record the owner's B5 authorization (kbd-boundary-authorize.mjs --boundary B5 --item DB-1), then: kbd-item-run.mjs run --phase surrealdb-3x-connection-model --item DB-1 |
| DB-4 | B4 | never-run | with the B4 authorization recorded: kbd-item-run.mjs run --phase surrealdb-3x-connection-model --item DB-4 |
