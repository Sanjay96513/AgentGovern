# Agent accountability — V06-02

Status: PROPOSED. GOV-003/007. Runtime acceptance NOT_RUN.

## L · W
Record accepted assignment, lease/fence, expected outcome, deadline, progress evidence and final disposition. Attribute action to authenticated principal and task attempt; distinguish reported outcome from verified outcome. Do not infer misconduct from model output or timeout alone.

## P · S · SM · D
Responsibility module in governance API owns versioned obligation and assignment records; coordination owns task lease; gateway owns effect intent/outcome. Scheduler proposes assignment, authority validates eligibility, conditional write assigns, principal acknowledges, verifier qualifies completion. State: UNASSIGNED → ASSIGNED → ACKNOWLEDGED → COMPLETED or ESCALATED; reassign only through recorded transition. No independent infrastructure commitment. See [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
Missing heartbeat triggers review of ownership and potential external effects; do not mark success or punish automatically.

## Acceptance
Audit links obligation to action and verifier; unsupported completion denied. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
