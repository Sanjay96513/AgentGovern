# Retention policy — V15-07

Status: PROPOSED. GOV-007/010. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Classify identity, policies, evidence, intent/outcome, audit and evaluation data by sensitivity, legal obligations and operational necessity. Define owner-approved retention windows; unresolved effects, active resource and exclusion holds, unresolved operations, fence/epoch high-water marks needed to prevent stale authority, idempotency keys within risk window and investigation/legal holds protected from expiry. Minimize domain payload and secrets; deletion/anonymization authorized, audited and propagated to projections/backups according to policy. No durations assumed.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Durable command disposition, caller-observed acknowledgement, reconciliation status and external effect outcome are separate axes; UNKNOWN acknowledgement is not a durable commit state. See the canonical operation contract in V15-04. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
Suspend deletion on uncertain disposition or hold; validate backup restoration and deletion consistency; retain required evidence without unnecessary personal data.

## Acceptance
TTL expiry cannot remove active reservation/intent; hold, scoped deletion and redaction tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
