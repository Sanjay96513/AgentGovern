# Consensus protocol — V09-02

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W
Versioned round: OPEN → SEALED → VALIDATING → AGGREGATED → QUALIFIED, REJECTED, DEFERRED or ESCALATED. Require distinct authenticated eligible principals and evidence groups per policy. Quorum and decision threshold are separate; abstentions and missing submissions explicit. No default majority rule for any task; explicit versioned policy defines eligible evidence, quorum and threshold regardless of impact class.

## P · S · SM · D
Collective decision module runs in proposed governance API; independent agent runtime submits scoped observations through authenticated ingress. Round coordinator seals submissions; evidence service validates; aggregator evaluates policy-permitted alternatives; admission consumes qualified recommendation reference. Round owns membership, cutoff, revisions and recommendation; evidence service owns observations and qualification; authorization service owns permits. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md). No new deployment commitment.

## R
Late submissions require a new round; material late evidence invalidates the eligibility of an affected recommendation through the applicable shared claim guards. Preserve the sealed historical round; duplicate submissions deduplicate by principal and round version; conflicting revisions quarantine.

## Acceptance
Duplicate identity cannot inflate quorum; missing required role blocks qualification even if numerical majority exists. NOT_RUN.

```mermaid
stateDiagram-v2
 [*] --> OPEN
 OPEN --> SEALED
 SEALED --> VALIDATING
 VALIDATING --> AGGREGATED
 VALIDATING --> DEFERRED
 AGGREGATED --> QUALIFIED
 AGGREGATED --> REJECTED
 VALIDATING --> REJECTED
 AGGREGATED --> ESCALATED
 AGGREGATED --> DEFERRED
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
