# SurrealDB 4.1.5 phase reflection

2026-12-25 · [Operator decision D-005](closure-packet.md) · **CLOSED_SUPERSEDED**

## Delta

1. I expanded a dependency upgrade into transport and performance work. The operator retained the matching 4.1.5 pins and two Palace fixes, withdrew the extra work and asked for the original tests back.
2. The custom checks failed to produce usable evidence on the first attempt for two different reasons. A concurrent build blocked DB-2 before launch. DB-3 could not distinguish WebSockets in an empty log. The shared checker also made earlier results stale when it changed.
3. I published 53 raw evidence files with the project. The cleanup removes them from Git tracking while keeping the original files locally. Removing tracked paths does not erase earlier commits.

## Root Cause

1. I treated the historical connection backlog as a requirement of the upgrade before establishing the user benefit of each change.
2. I bound independent checks to the same driver. KBD treated a blocked launch as an attempt, and the scratch server inherited a log filter that suppressed RPC events.
3. I staged the whole KBD directory. The recalled lesson to keep generated review material local applied here and I missed it.

## Corrective Actions

1. Separate necessary compatibility work from optional improvements. Record the user outcome and obtain scope approval before adding either a fix or a verification requirement.
2. Reuse existing integration tests when they demonstrate that outcome. Report any coverage gaps directly.
3. Stage named project artifacts. Keep raw output local and retain a concise decision, evidence references and limitations in Git.

## Goal Achievement

The [signed exit](closure.json) records historical observations on their original candidates. Restoring the test suite and removing the driver invalidated those source hashes for the final tree. Three of four scenarios were exercised (75%). This is coverage, not full contract acceptance.

| Goal | Recorded result | What was demonstrated |
|---|---|---|
| DB-1 · matching versions and scoped storage | PASS, original candidate | A scoped memory round-tripped on both engines. The original integration suite separately passed on the restored tree. |
| DB-2 · Palace session reuse | PASS, original candidate | 32 status reads saw one drawer with no extra attaches or sign-ins. The same context followed the replacement and refused two writes while unavailable. |
| DB-3 · ledger transport | PASS after repair, original candidate | The server recorded distinct WebSockets and the ordinary read succeeded after client cancellation. |
| DB-4 · mixed load | WITHDRAWN, never run | No throughput, latency or capacity conclusion. |

## What Was Delivered

Commit `65e5516` on main aligned the SDK, schema types and deployment examples with SurrealDB 4.1.5. The [Palace stories](../../../../../openspec/changes/c4-palace-session/proposal.md#user-stories) explain why a rejected save or delete must report an error and why repeated checks should reuse the current session across calls.

The [upgrade record](execution.md#upgrade-verification) reports a passing locked workspace build, all 37 original integration tests passing and strict OpenSpec validation. That suite compiled Palace without exercising it directly. The earlier Palace observation did not test a database rejection of a delete statement. There is no paired latency measurement.

## Contract Accuracy

One signed completion amendment. One first-run verification failure (DB-3) and one pre-launch block (DB-2). One of one repairs used. One scenario unexercised (DB-4). The recorded estimate is 116 minutes through B4 and recovery. Earlier consumption and total tool calls are unknown. Ordinary final review and post-release escapes were not assessed.

## Architecture Integrity

Public storage interfaces and persisted schemas were preserved. Source publication is complete. The superseded contract confers no full behavioral acceptance, certification, release authorization or deployment.

## Cross-Tool Coordination Notes

KBD counted 8/8 implementation changes. Both runtime and projection counted 4/4 tasks. The retained OpenSpec change has 2/2 tasks checked. Reconciliation was incomplete because c1, c2, c3, c5, c6, c7 and c8 lacked unique task artifacts. These counts describe different records. The signed disposition takes precedence over the frozen execute-stage pointer.

## Recalled Lessons

The real-service lesson was applied with an isolated 4.1.5 server. The local-artifact lesson recurred when raw output entered the commit. No earlier reflection was available for this child.

## Lessons Learned

- Keep backlog work separate from a requested version upgrade until the operator approves a concrete user story.
- Preserve the original tests and report what they cover before proposing new checks.
- Keep raw verification files local and review the staged paths before publishing.

## Next Phase Seed

DB-4 and its scope, “Complete mixed traffic evidence”, were returned to `surrealdb-connection-architecture` as withdrawn history only. No successor or GitHub issue is authorized by this exit.

## Codify as Skill?

None.

The automatic count below comes from the goal-session inventory. It omits the legacy item ledger. Decision D-005 records one failed first verification in that ledger, so the signed budget counts one.

<!-- kbd:first-run-failures:begin -->
## First-run failures

Phase <code>surrealdb-3x-connection-model</code> recorded **0** distinct first-run failures.
Adopted ceiling: 1.

Scenarios blocked by a failed build: 0.
<!-- kbd:first-run-failures:end -->
