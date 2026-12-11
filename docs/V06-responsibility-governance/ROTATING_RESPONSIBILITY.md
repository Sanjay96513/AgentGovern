# Rotating responsibility — V06-04

Status: PROPOSED. GOV-003. Runtime acceptance NOT_RUN.

## L · W
For recurring collective duties use versioned schedule, stable eligible member order, epoch and last completed slot. Advance only after completion or explicit skipped-slot disposition. Do not rotate an in-flight effectful task just because time elapsed. Eligibility and capacity override rotation preference.

## P · S · SM · D
Responsibility module in governance API owns versioned obligation and assignment records; coordination owns task lease; gateway owns effect intent/outcome. Scheduler proposes assignment, authority validates eligibility, conditional write assigns, principal acknowledges, verifier qualifies completion. State: UNASSIGNED → ASSIGNED → ACKNOWLEDGED → COMPLETED or ESCALATED; reassign only through recorded transition. No independent infrastructure commitment. See [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
If selected principal unavailable, persist skip reason and assign eligible successor; avoid endless rotation by bounded attempts.

## Acceptance
Repeated cycles allocate eligible duties deterministically; absent member never causes an unowned duty. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
