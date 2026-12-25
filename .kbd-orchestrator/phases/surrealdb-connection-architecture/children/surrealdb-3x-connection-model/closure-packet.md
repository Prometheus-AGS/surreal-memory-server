# Closure packet — surrealdb-3x-connection-model

Disposition: **CLOSED_SUPERSEDED**
Bound contract: f0adb7664c137585c5bc1ad5943c1acd68fbe24440968dd77ef6bff11572b046

## Operator decision
D-005
Close the current phase as CLOSED_SUPERSEDED, complete the reflection, and remove the 53 evidence files from Git tracking while preserving them locally. Commit and push the cleanup. Do not start the GitHub issues yet.

## Exercised
- DB-1 — PASS; evidence: .kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/items/DB-1/0001-2337c75cca5b/observation.json (sha256:570c0ee0f1b7383f7916bdf3383a3c38fb7e3070ef8ec354a5422a730e9aad71), .kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-1.json (sha256:bf4f6a7acf838fbf1ad78b24d1a8bd37886d1d435554d98db81355bf75fe6c75)
- DB-2 — PASS; evidence: .kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/items/DB-2/0002-1e051dbf5633/observation.json (sha256:7aa706fe513b1b40247099cc039c6114849d45c083b4106d3fd20e6c4bb04585), .kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-2.json (sha256:aa1103cb73e2092dd09011150907357ca864505bbdda12ed7fddaa78d974f19b)
- DB-3 — PASS; evidence: .kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/items/DB-3/0002-eaca39205e9d/observation.json (sha256:44173bc6c9e5f3efdae672babdc2328744ed0daadbee8d192e2199fb2d2232fa), .kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence/surreal-415/DB-3-repair-1.json (sha256:ee9e48bb0464d4a633b9254787c79c62cc9f4f8085aa5f01ac63390039f58090)

## Withdrawn
- scenario DB-4 → surrealdb-connection-architecture
- scope Complete mixed traffic evidence → surrealdb-connection-architecture

## Budget accounting
{"class":"estimated","values":{"firstRunFailures":1,"repairAttempts":1,"timeMinutes":116}}

## Limits
- DB-1, DB-2 and DB-3 verdicts apply only to their original candidates. The restored tests and removed checker invalidate carry-forward to the published tree.
- The scoped upgrade passed the locked build and 37 original integration tests. These did not directly exercise Palace or a rejected delete.
- DB-4 was never run. Its parent destination records the withdrawal only. No successor, issue work, benchmark, certification or deployment is authorized.
- The budget estimate covers the recorded B4 and recovery windows. Prior usage and total tool calls are unknown.

Withdrawn work carries no passing verdict. Release authorization requires its own evidence.
