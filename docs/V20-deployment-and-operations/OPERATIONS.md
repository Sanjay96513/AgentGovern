# Operational management — V20-02

Status: PROPOSED. GOV-007/008/011. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Define owner, operator, independent verifier and recovery role; assign on-call and escalation responsibilities before runtime admission. Daily operational review covers authority state, unresolved operations, budget exposure including overruns, unresolved exclusion holds, guard/clock consistency, backups, telemetry gaps and dependency health. Maintenance requests specify scope, affected versions, risk, resource limits and rollback. No assumed staffing or SLA.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
Contain incidents through authorized stop, preserve audit and recover only through verified state. Maintenance completion does not automatically rearm.

## Acceptance
Operational review checklist and incident drill with role separation; no actual operation performed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
