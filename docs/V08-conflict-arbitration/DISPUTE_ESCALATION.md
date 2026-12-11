# Dispute escalation — V08-05

Status: PROPOSED. GOV-005/011. Runtime acceptance NOT_RUN.

## L · W
Unresolved conflicts create durable escalation with candidate dispositions, evidence, authority snapshot, resource exposure and decision deadline. Scoped human response may choose only policy-permitted alternatives or initiate separate amendment. No informal message grants permit.

## P · S · SM · D
Arbitration module owns versioned conflict and disposition records in governance API. Policy, task, resource and evidence services remain authoritative for their own data. Detect → classify → resolve eligible alternatives → revalidate admission or escalate. Conflict state OPEN → EVALUATING → RESOLVED or ESCALATED; changed snapshots reopen by recorded revision. Gateway does not consume arbitration as a permit. See [policy precedence](../V03-policy-governance/POLICY_PRECEDENCE.md), [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [evidence](../V07-evidence-governance/EVIDENCE_PROTOCOL.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
On timeout retain safe block and notify recovery owner; deduplicate escalation and reject stale response.

## Acceptance
Unresolved disagreement cannot become execution authority; expired or mismatched response rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
