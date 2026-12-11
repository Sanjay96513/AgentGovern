# Responsibility assignment — V06-03

Status: PROPOSED. GOV-003. Runtime acceptance NOT_RUN.

## L · W
Select from eligible principals using required capability, authorization, available capacity, separation-of-duties constraints and deterministic tie-break. Atomic assignment writes version and acknowledgment deadline. A principal may explicitly decline; scheduler must record reason and select authorized fallback.

## P · S · SM · D
Responsibility module in governance API owns versioned obligation and assignment records; coordination owns task lease; gateway owns effect intent/outcome. Scheduler proposes assignment, authority validates eligibility, conditional write assigns, principal acknowledges, verifier qualifies completion. State: UNASSIGNED → ASSIGNED → ACKNOWLEDGED → COMPLETED or ESCALATED; reassign only through recorded transition. No independent infrastructure commitment. See [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
On competing assignment or stale acknowledgment use conditional version checks; if no candidate eligible escalate.

## Acceptance
Concurrent assignments cannot create two accountable owners; missing capabilities exclude candidate. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
