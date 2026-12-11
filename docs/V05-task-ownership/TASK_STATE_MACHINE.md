# Task state machine — V05-02

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W
PROPOSED → READY → CLAIMED → RUNNING → VERIFIED or FAILED or UNCERTAIN. READY may be BLOCKED by dependencies. Expiry may return CLAIMED to READY only after fencing and authoritative proof no claim committed and no effect possible; unknown claim commit moves CLAIMED to UNCERTAIN; RUNNING with uncertain effect goes UNCERTAIN. Terminal result immutable except authorized correction event.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
Reconcile UNCERTAIN to VERIFIED or FAILED only with authoritative evidence; otherwise escalate. Never automatically replay.

## Acceptance
Invalid transitions, stale versions and unknown-effect retries rejected. NOT_RUN.

```mermaid
stateDiagram-v2
 [*] --> PROPOSED
 PROPOSED --> READY
 READY --> BLOCKED
 BLOCKED --> READY
 READY --> CLAIMED
 CLAIMED --> RUNNING
 CLAIMED --> READY: fenced and proven no claim
 CLAIMED --> UNCERTAIN: claim commit unknown
 RUNNING --> VERIFIED
 RUNNING --> FAILED: known failure
 RUNNING --> UNCERTAIN
 UNCERTAIN --> VERIFIED: evidence
 UNCERTAIN --> FAILED: evidence
 UNCERTAIN --> ESCALATED
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
