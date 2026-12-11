# Fallback ownership — V06-05

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W
Fallback is a preconfigured role or candidate set, not an active second owner. Reassignment requires lease/fence invalidation and safe dispatch classification. Preserve original obligation ID; new attempt has new generation. All unresolved potentially effectful outcomes block unsafe re-execution, regardless of impact class. A recovery assignment is not authority for a new invocation.

## P · S · SM · D
Responsibility module in governance API owns versioned obligation and assignment records; coordination owns task lease; gateway owns effect intent/outcome. Scheduler proposes assignment, authority validates eligibility, conditional write assigns, principal acknowledges, verifier qualifies completion. State: UNASSIGNED → ASSIGNED → ACKNOWLEDGED → COMPLETED or ESCALATED; reassign only through recorded transition. No independent infrastructure commitment. See [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
Unknown prior effect goes to reconciliation owner; fallback execution admitted only when safe.

## Acceptance
Late original owner cannot act; unknown prior outcome cannot cause duplicate fallback effect. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
