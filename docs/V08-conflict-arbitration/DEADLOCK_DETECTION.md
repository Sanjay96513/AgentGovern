# Deadlock detection — V08-03

Status: PROPOSED. GOV-005/008. Runtime acceptance NOT_RUN.

## L · W
Build scoped wait-for graph from durable ownership and resource dependencies. Detect cycles over a consistent snapshot; distinguish deadlock from ordinary waiting and unknown external effects. Select revocable victim using approved priority and cost rules; never release uncertain exposure to break cycle.

## P · S · SM · D
Arbitration module owns versioned conflict and disposition records in governance API. Policy, task, resource and evidence services remain authoritative for their own data. Detect → classify → resolve eligible alternatives → revalidate admission or escalate. Conflict state OPEN → EVALUATING → RESOLVED or ESCALATED; changed snapshots reopen by recorded revision. Gateway does not consume arbitration as a permit. See [policy precedence](../V03-policy-governance/POLICY_PRECEDENCE.md), [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [evidence](../V07-evidence-governance/EVIDENCE_PROTOCOL.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
Abort only after an atomic transition prevents new claims and establishes no committed claim or possible effect; retain uncertain exposure and exclusion guards. Requeue only through normal admission after verified safe disposition. Escalate unresolvable cycles.

## Acceptance
Synthetic cycle detected; stale snapshot revalidated; unknown dispatch retains holds. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
