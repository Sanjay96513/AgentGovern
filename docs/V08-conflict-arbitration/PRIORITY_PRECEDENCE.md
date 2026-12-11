# Priority precedence — V08-04

Status: PROPOSED. GOV-005. Runtime acceptance NOT_RUN.

## L · W
Apply non-waivable constraints and deny precedence first, then authorized conflict class and task priority, bounded aging and stable tie-break. Scheduling priority does not override security, budgets, fences or evidence requirements. Record selected and rejected candidates.

## P · S · SM · D
Arbitration module owns versioned conflict and disposition records in governance API. Policy, task, resource and evidence services remain authoritative for their own data. Detect → classify → resolve eligible alternatives → revalidate admission or escalate. Conflict state OPEN → EVALUATING → RESOLVED or ESCALATED; changed snapshots reopen by recorded revision. Gateway does not consume arbitration as a permit. See [policy precedence](../V03-policy-governance/POLICY_PRECEDENCE.md), [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [evidence](../V07-evidence-governance/EVIDENCE_PROTOCOL.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
If priority policy missing or inconsistent, defer or escalate; do not infer emergency authority.

## Acceptance
High priority unauthorized action denied; tie resolution deterministic. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
