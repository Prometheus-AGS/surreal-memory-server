# Derived method context

Method: VLBV (project-pin); phase: surrealdb-3x-connection-model; revision: 114; status: RESOLVED_REFERENCES.

This is a recovery index, not execution permission. Resolve current canonical decisions and contract before dependent action.

```json
{
  "schemaVersion": 1,
  "kind": "kbd.derived-method-context",
  "generatedAt": "2026-12-25T18:11:17.055Z",
  "authority": "derived-read-only-index; canonical signed decisions, phase binding, contract and governing host policy remain authority",
  "projectId": "7831e934-53c6-4541-828b-504a430f7d9f",
  "runId": "project-20260826T061706Z",
  "phaseId": "surrealdb-3x-connection-model",
  "sourceRevision": 114,
  "phaseDirectory": ".kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model",
  "contract": {
    "path": ".kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/adopted-contract.json",
    "observation": "observed",
    "sha256": "3fc5d647cd10e5fabe1ab8275eec4412b0955c2edb0e5147208034238426cb50",
    "contractDigest": "f0adb7664c137585c5bc1ad5943c1acd68fbe24440968dd77ef6bff11572b046",
    "binding": {
      "contractPath": ".kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/adopted-contract.json",
      "contractDigest": "f0adb7664c137585c5bc1ad5943c1acd68fbe24440968dd77ef6bff11572b046",
      "scenarioDigests": {
        "DB-1": "b8b9074ef4a70972226c2ef6d3855a23e64a0a9439b77691aed348c5a055d70d",
        "DB-2": "9a1c59b053e8fdaf02b7ad7b1ca993caa370a54b9f2d2c6a0b89aa56319793dc",
        "DB-3": "49d7143a3f9849b40814161472fb63f48443c9bd107c19513d7f212786f4e153",
        "DB-4": "6b71d257aea41665253136181f421744ca9eb8175c61cdd05d277f5830732556"
      },
      "planRevision": 3,
      "adoptionDecisionId": "contract-adoption-surrealdb-3x-connection-model-f0adb766",
      "bindingRevision": 2,
      "authority": {
        "manifestRaw": "{\"action\":\"amend-contract\",\"approver\":\"travis@tribehealthsolutions.com\",\"contractPath\":\".kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/adopted-contract.json\",\"kind\":\"kbd.scope-authority\",\"namespace\":\"prometheus-kbd-scope-amendment\",\"newContractDigest\":\"f0adb7664c137585c5bc1ad5943c1acd68fbe24440968dd77ef6bff11572b046\",\"nonce\":\"1861ea90797e09407ea34de2bcd9b32e\",\"phaseId\":\"surrealdb-3x-connection-model\",\"previousContractDigest\":\"3a7811bfeba99fcc5f32cd73112850ad723b527fec336306211a42ea09926a4b\",\"projectId\":\"7831e934-53c6-4541-828b-504a430f7d9f\",\"reason\":\"Record completed implementation for the SurrealDB 4.1.5 phase. Keep all four scenarios and budgets unchanged. Verification requires separate authority.\",\"runId\":\"project-20260826T061706Z\",\"scenarioChanges\":{\"added\":[],\"modified\":[],\"removed\":[]},\"schemaVersion\":\"1\",\"timestamp\":\"2026-12-23T22:58:05Z\"}",
        "manifestSha256": "0ff9ea06288677a4c99ffc53b609f7140497e7ce9cdc177e77208139c746c1ae",
        "signature": "-----BEGIN SSH SIGNATURE-----\nU1NIU0lHAAAAAQAAADMAAAALc3NoLWVkMjU1MTkAAAAgsgqOvzJMpDfEY0CKRyfxixLl97\nUxT+bg/r6Jl4BBHFcAAAAecHJvbWV0aGV1cy1rYmQtc2NvcGUtYW1lbmRtZW50AAAAAAAA\nAAZzaGE1MTIAAABTAAAAC3NzaC1lZDI1NTE5AAAAQAoXA1obadSdFHsLMAPjMCGjSBvlUL\n+d0lmooy374T25Zs9FvXq5RlFwxmdDd3x7oZzq0ZxTuk7E5FuqEOFn7gM=\n-----END SSH SIGNATURE-----\n",
        "approver": "travis@tribehealthsolutions.com",
        "namespace": "prometheus-kbd-scope-amendment",
        "allowedSignersSha256": "4c32adefb70e281e6c78f3ecb562088ef82209c54a9a01b1ed630ba3ed78a573"
      }
    },
    "identity": {
      "projectId": "7831e934-53c6-4541-828b-504a430f7d9f",
      "runId": "project-20260826T061706Z",
      "phaseId": "surrealdb-3x-connection-model",
      "planRevision": 3,
      "contractDigest": "f0adb7664c137585c5bc1ad5943c1acd68fbe24440968dd77ef6bff11572b046"
    }
  },
  "selectedMethod": "VLBV",
  "methodSource": "project-pin",
  "deviation": null,
  "methodDecision": null,
  "retiredMethods": [],
  "references": [],
  "includedValue": [
    "Matching releases and scoped storage",
    "Palace session reuse across reconnect",
    "Independent ledger transport",
    "Complete mixed traffic evidence"
  ],
  "exclusions": [
    "Breaking public constructors or storage traits",
    "Live databases, deployments and peer changes",
    "GPU model quality or capacity claims beyond the measured workload"
  ],
  "stage": "execute",
  "stageAuthority": {
    "operations": [
      "author agreed production without generated-code verification"
    ],
    "implementationComplete": true,
    "verificationAuthority": "separately authorized whole-value-phase boundary required; this index grants none",
    "executableTestAuthoring": "governed by host policy; where that policy is production-first, defer until the complete agreed production work"
  },
  "governingInstructions": [
    {
      "path": "AGENTS.md",
      "observation": "observed",
      "sha256": "125eb0fa664d4270cd5614ceb95df9f5595cd6797f9d11404e90181938526805"
    },
    {
      "path": ".kbd-orchestrator/constraints.md",
      "observation": "observed",
      "sha256": "dc95c30cdc9850d2468aebb5189bbc7ea40308f9759b32c390430604f717aaa1"
    }
  ],
  "effectiveRules": {
    "harness": "codex",
    "profile": "found",
    "files": [
      "AGENTS.md",
      ".kbd-orchestrator/constraints.md"
    ],
    "shadowing": null
  },
  "policyConflicts": [],
  "candidateAndEvidence": {
    "freshness": "Invalidate affected results on a change to the candidate, procedure, environment, fixtures, oracle or bound requirements.",
    "paths": [
      ".kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/boundary-results.json",
      ".kbd-orchestrator/phases/surrealdb-connection-architecture/children/surrealdb-3x-connection-model/evidence"
    ]
  },
  "budgets": {
    "adopted": {
      "timeMinutes": 180,
      "toolCalls": 150,
      "firstRunFailures": 1,
      "repairAttempts": 1,
      "noProgressLimit": 3,
      "tokenBudget": "UNKNOWN",
      "tokenFallback": "Use the elapsed-time and tool ceilings, whichever arrives first.",
      "exhaustion": "Checkpoint and mark BLOCKED. Stop after one distinct first-run failure. B5 needs separate approval."
    },
    "consumption": {
      "firstRunFailures": 1,
      "repairAttempts": 1,
      "timeMinutes": 116
    }
  },
  "unresolved": {
    "boundaryObligations": {},
    "blockers": [],
    "instruction": "Unknown side effects require reconciliation before retry, not a fresh attempt assumption."
  },
  "preserve": [
    "latest non-superseded method decision and retiredMethods; old commands/memory are context only",
    "original contract snapshots, evidence and source/build/configuration/fixture/assertion identity",
    "all budget consumption/high-water marks, including UNKNOWN prior usage; never reset on recovery",
    "unresolved effects and cleanup/receipt obligations; reconcile uncertain effects before retry"
  ],
  "hostCapabilities": {
    "platform": "darwin",
    "nodeVersion": "v24.21.0",
    "observedInterfaces": [
      "canonical status",
      "typed phase disposition",
      "project-owned file identity"
    ],
    "executionInterception": "not provided by this helper",
    "commandInventoryIsPermission": false
  },
  "control": {
    "mode": "instruction-only",
    "observed": [
      "canonical references and file identities"
    ],
    "enforced": [
      "only named existing signed runtime mutations; no generic shell/tool interception claimed"
    ],
    "unsupported": [
      "universal model obedience or arbitrary tool interception"
    ]
  },
  "status": "RESOLVED_REFERENCES",
  "blockers": []
}
```
