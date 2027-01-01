# Derived method context

Method: VLBV (project-pin); phase: mcp-memory-client-compatibility; revision: 219; status: RESOLVED_REFERENCES.

This is a recovery index, not execution permission. Resolve current canonical decisions and contract before dependent action.

```json
{
  "schemaVersion": 1,
  "kind": "kbd.derived-method-context",
  "generatedAt": "2026-12-30T12:00:04.153Z",
  "authority": "derived-read-only-index; canonical signed decisions, phase binding, contract and governing host policy remain authority",
  "projectId": "7831e934-53c6-4541-828b-504a430f7d9f",
  "runId": "project-20260826T061706Z",
  "phaseId": "mcp-memory-client-compatibility",
  "sourceRevision": 219,
  "phaseDirectory": ".kbd-orchestrator/phases/mcp-memory-client-compatibility",
  "contract": {
    "path": ".kbd-orchestrator/phases/mcp-memory-client-compatibility/adopted-contract.json",
    "observation": "observed",
    "sha256": "03e9d706af3e79a545fb525c089dffc9ada9a438689b3e54d24c9400b441528b",
    "contractDigest": "3ef7708f4d5a277c45e9907f67172ca65ea0b6de10ea7ab44f456f4a9a6101ae",
    "binding": {
      "contractPath": ".kbd-orchestrator/phases/mcp-memory-client-compatibility/adopted-contract.json",
      "contractDigest": "3ef7708f4d5a277c45e9907f67172ca65ea0b6de10ea7ab44f456f4a9a6101ae",
      "scenarioDigests": {
        "MCP-1": "72ff20e91f82cec088ff8607d84d6b2e84c624582c6ddb09c82b50a514c2ff53",
        "MCP-2": "cca449e1b218097a720f7e3d1e0353faee9e8806adc099edb2708db5273480ce",
        "MCP-3": "c6ec1d00bc56285ba99f63090b8d21ae5799699857d4b7ff1ffd2f4f9b6b0f01",
        "MCP-4": "55fa2efd04c1ffa2950c79a4aa496f6662e121dd16ac75b5eb901f5b9ed13e81",
        "MCP-5": "c8345906758c62861d83b12688dc084a1f9cc83e0c878433cc66efdc174e6608",
        "MCP-6": "3fb55ab4ced07d1a45595990d5cebf6284ccf352cdb5419f1dc7486af458155c",
        "MCP-7": "be2cd5c7ac92c5036b9f918480dfd41f4c9708d0386ec847a92e941ce6f83e96",
        "MCP-8": "b01381555c92a8b41da2ea7713239e62037c4cf7758475cee2998589302de780"
      },
      "planRevision": 3,
      "adoptionDecisionId": "contract-adoption-mcp-memory-client-compatibility-3ef7708f",
      "bindingRevision": 7,
      "authority": {
        "manifestRaw": "{\"action\":\"amend-contract\",\"approver\":\"travis@tribehealthsolutions.com\",\"contractPath\":\".kbd-orchestrator/phases/mcp-memory-client-compatibility/adopted-contract.json\",\"kind\":\"kbd.scope-authority\",\"namespace\":\"prometheus-kbd-scope-amendment\",\"newContractDigest\":\"3ef7708f4d5a277c45e9907f67172ca65ea0b6de10ea7ab44f456f4a9a6101ae\",\"nonce\":\"88df7c8d864aed42981280d67d43e91b\",\"phaseId\":\"mcp-memory-client-compatibility\",\"previousContractDigest\":\"6f81345dcbefb8a67716efcde17702579c74fa271c3a8161a9bad77bc2904746\",\"projectId\":\"7831e934-53c6-4541-828b-504a430f7d9f\",\"reason\":\"Issue 66 owner requested fixing the MCP-6 block and finishing validation. One B5 verification client repair for concurrent request correlation, retaining cancellation checks, followed by MCP-6 through MCP-8. No production, existing test or acceptance criteria changes.\",\"runId\":\"project-20260826T061706Z\",\"scenarioChanges\":{\"added\":[],\"modified\":[],\"removed\":[]},\"schemaVersion\":\"1\",\"timestamp\":\"2026-12-27T23:01:04Z\"}",
        "manifestSha256": "0132f49442d3a2f7413f1c9b113a6ecf9cef930ccaa9c3994575bbfc03adc011",
        "signature": "-----BEGIN SSH SIGNATURE-----\nU1NIU0lHAAAAAQAAADMAAAALc3NoLWVkMjU1MTkAAAAgsgqOvzJMpDfEY0CKRyfxixLl97\nUxT+bg/r6Jl4BBHFcAAAAecHJvbWV0aGV1cy1rYmQtc2NvcGUtYW1lbmRtZW50AAAAAAAA\nAAZzaGE1MTIAAABTAAAAC3NzaC1lZDI1NTE5AAAAQCw5wxHRHCpagidn4ZNa3VWd1wt6gy\ndABUWDbUwz9yJnNHC11HOBv3MDQ+fd1KeqjTz32Lrc5LxT0J+GenO29gU=\n-----END SSH SIGNATURE-----\n",
        "approver": "travis@tribehealthsolutions.com",
        "namespace": "prometheus-kbd-scope-amendment",
        "allowedSignersSha256": "4c32adefb70e281e6c78f3ecb562088ef82209c54a9a01b1ed630ba3ed78a573"
      }
    },
    "identity": {
      "projectId": "7831e934-53c6-4541-828b-504a430f7d9f",
      "runId": "project-20260826T061706Z",
      "phaseId": "mcp-memory-client-compatibility",
      "planRevision": 3,
      "contractDigest": "3ef7708f4d5a277c45e9907f67172ca65ea0b6de10ea7ab44f456f4a9a6101ae"
    }
  },
  "selectedMethod": "VLBV",
  "methodSource": "project-pin",
  "deviation": null,
  "methodDecision": null,
  "retiredMethods": [],
  "references": [],
  "includedValue": [
    "Modern discovery",
    "Legacy continuity",
    "Accurate capabilities",
    "Scoped memory results",
    "Private sessions and pages",
    "Interruptions and correlation",
    "Progress and bounded delivery",
    "Support and rollback"
  ],
  "exclusions": [
    "Existing test changes, new unit tests or test frameworks",
    "New A2A engine, AG-UI, OAuth server, EMA and client credentials",
    "Storage, cache or replay redesign and unrelated dependency upgrades",
    "UAR edits, release and deployment"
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
      "path": "CLAUDE.md",
      "observation": "observed",
      "sha256": "442125e6db76fee32f7671dc0009025cd304d80089caf2a8ccde1486a9453c38"
    },
    {
      "path": ".kbd-orchestrator/constraints.md",
      "observation": "observed",
      "sha256": "dc95c30cdc9850d2468aebb5189bbc7ea40308f9759b32c390430604f717aaa1"
    }
  ],
  "effectiveRules": {
    "harness": null,
    "profile": "not-found",
    "files": [
      "AGENTS.md",
      "CLAUDE.md",
      ".kbd-orchestrator/constraints.md"
    ],
    "shadowing": null
  },
  "policyConflicts": [],
  "candidateAndEvidence": {
    "freshness": "Invalidate affected observations after changes to source, inputs, configuration, SDK or reference. Retain previous evidence locally.",
    "paths": [
      ".kbd-orchestrator/phases/mcp-memory-client-compatibility/boundary-results.json",
      "Local evidence outside Git"
    ]
  },
  "budgets": {
    "adopted": {
      "timeMinutes": 180,
      "toolCalls": 150,
      "firstRunFailures": 1,
      "repairAttempts": 0,
      "noProgressLimit": 3,
      "tokenBudget": "UNKNOWN",
      "tokenFallback": "Use the elapsed-time and tool ceilings, whichever arrives first.",
      "exhaustion": "Stop and checkpoint at the first failure or resource ceiling. No repair authorized.",
      "extensions": [
        {
          "repairAttempts": 1,
          "reason": "Issue 66 owner authorized one B5 repair limited to verification client shutdown, rerun MCP-1 and continue MCP-2 through MCP-8. No production code, existing tests or acceptance criteria changes."
        },
        {
          "repairAttempts": 1,
          "reason": "Issue 66 owner authorized one B5 repair limited to client schema comparison against the original MCP implementation, rerun MCP-3 and continue MCP-4 through MCP-8. No production code, existing tests or acceptance criteria changes."
        },
        {
          "repairAttempts": 1,
          "timeMinutes": 30,
          "toolCalls": 40,
          "reason": "Issue 66 owner authorized one B5 repair limited to f32 embedding comparison in the verification client, 30 more active verification minutes and 40 more tool calls, rerun MCP-4 and continue MCP-5 through MCP-8. No production code, existing tests or acceptance criteria changes."
        },
        {
          "repairAttempts": 1,
          "reason": "Issue 66 owner requested fixing the MCP-6 block and finishing validation. One B5 verification client repair for concurrent request correlation, retaining cancellation checks, followed by MCP-6 through MCP-8. No production, existing test or acceptance criteria changes."
        }
      ]
    },
    "consumption": {
      "firstRunFailures": 5,
      "noProgress": 0,
      "repairAttempts": 4,
      "timeMinutes": 175,
      "toolCalls": 181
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
    "nodeVersion": "v26.5.0",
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
