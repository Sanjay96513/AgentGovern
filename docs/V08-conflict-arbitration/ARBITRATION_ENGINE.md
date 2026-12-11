# Deterministic arbitration — V08-02

Status: PROPOSED. GOV-005. Runtime acceptance NOT_RUN.

## L · W
Input conflict set, applicable snapshots, task priorities, reservations and evidence references. Output DENY, DEFER, SELECT_ELIGIBLE or ESCALATE plus reason and selected IDs. Stable ordering resolves only policy-permitted ties; selected candidate must repeat normal admission. LLM advice nonbinding.

## P · S · SM · D
Arbitration module owns versioned conflict and disposition records in governance API. Policy, task, resource and evidence services remain authoritative for their own data. Detect → classify → resolve eligible alternatives → revalidate admission or escalate. Conflict state OPEN → EVALUATING → RESOLVED or ESCALATED; changed snapshots reopen by recorded revision. Gateway does not consume arbitration as a permit. See [policy precedence](../V03-policy-governance/POLICY_PRECEDENCE.md), [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [evidence](../V07-evidence-governance/EVIDENCE_PROTOCOL.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
If version changes before dispatch invalidate result and recompute. Unavailable arbiter cannot authorize effects.

## Acceptance
Permutation of equivalent inputs produces same result; selected but stale request denied. NOT_RUN.

```mermaid
flowchart TD
 A[Conflict detected] --> B[Validate snapshots]
 B --> C[Apply constraints and precedence]
 C --> D{Eligible resolution}
 D -->|Yes| E[Select and re-admit]
 D -->|No| F[Defer deny or escalate]
 E --> G[Gateway revalidates]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
