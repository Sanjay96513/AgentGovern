# Collective intelligence — V09-01

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W
An aggregation round binds tenant/project, task, question, policy snapshot, required roles, evidence cutoff, quorum and decision rule. Independent observations precede shared deliberation. Aggregate only qualified evidence references; retain unknowns and dissent. Outputs are recommendations, not permits.

## P · S · SM · D
Collective decision module runs in proposed governance API; independent agent runtime submits scoped observations through authenticated ingress. Round coordinator seals submissions; evidence service validates; aggregator evaluates policy-permitted alternatives; admission consumes qualified recommendation reference. Round owns membership, cutoff, revisions and recommendation; evidence service owns observations and qualification; authorization service owns permits. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md). No new deployment commitment.

## R
If evidence expires or policy changes, invalidate round outcome and start a new version. Missing required evidence leads to defer or escalate.

## Acceptance
A unanimous unsupported recommendation cannot qualify; stale round cannot satisfy admission. NOT_RUN.

```mermaid
flowchart TD
 A[Independent observation round] --> B[Seal submissions]
 B --> C[Qualify evidence and correlation]
 C --> D[Aggregate alternatives and dissent]
 D --> E{Required evidence satisfied}
 E -->|Yes| F[Qualified recommendation]
 E -->|No| G[Defer or escalate]
 F --> H[Independent execution admission]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
