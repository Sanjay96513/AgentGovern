# Escalation protocol — V06-06

Status: PROPOSED. GOV-003/011. Runtime acceptance NOT_RUN.

## L · W
Escalate on no eligible owner, missed duty deadline, contradictory evidence, unsafe request or unresolved effect. Envelope includes correlation ID, obligation, scope, reason, attempted actions, evidence, current exposure and requested decision. Route to scoped human or authorized recovery role; bounded retry and acknowledgement.

## P · S · SM · D
Responsibility module in governance API owns versioned obligation and assignment records; coordination owns task lease; gateway owns effect intent/outcome. Scheduler proposes assignment, authority validates eligibility, conditional write assigns, principal acknowledges, verifier qualifies completion. State: UNASSIGNED → ASSIGNED → ACKNOWLEDGED → COMPLETED or ESCALATED; reassign only through recorded transition. No independent infrastructure commitment. See [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
Escalation transport failure persists durable pending record; keep risky work blocked. Human response must be authenticated and scoped.

## Acceptance
Missing acknowledgement and stale response cannot grant authority; duplicate escalation is deduplicated. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
