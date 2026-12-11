# Responsibility model — V06-01

Status: PROPOSED. GOV-003/011. Runtime acceptance NOT_RUN.

## L · W
Assign an accountable principal for every mandatory obligation and a separate verifier where policy requires it. Model obligation ID, task ID, role, due condition, accountable owner, fallback owner, evidence requirement and version. Responsibility is a duty, not a grant of execution authority. A scheduler cannot close an obligation merely because an agent claims completion.

## P · S · SM · D
Responsibility module in governance API owns versioned obligation and assignment records; coordination owns task lease; gateway owns effect intent/outcome. Scheduler proposes assignment, authority validates eligibility, conditional write assigns, principal acknowledges, verifier qualifies completion. State: UNASSIGNED → ASSIGNED → ACKNOWLEDGED → COMPLETED or ESCALATED; reassign only through recorded transition. No independent infrastructure commitment. See [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
If no eligible owner exists, block the dependent work and escalate; preserve responsibility record through reassignment.

## Acceptance
Mandatory obligation cannot be orphaned or closed without required evidence; unauthorized owner cannot acquire execution rights. NOT_RUN.

```mermaid
flowchart TD
 A[Mandatory obligation] --> B{Eligible owner}
 B -->|Yes| C[Atomic assignment]
 B -->|No| D[Escalate]
 C --> E[Acknowledge]
 E --> F{Verified completion}
 F -->|Yes| G[Close]
 F -->|No| H[Reconcile or assign fallback]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
