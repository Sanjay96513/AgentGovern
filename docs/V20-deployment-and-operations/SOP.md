# Standard operating procedures — V20-06

Status: PROPOSED. GOV-007/008/011. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Runbook template: incident/change ID, scope, authority, prerequisites, current state, safe steps, expected evidence, stop conditions, rollback and handoff. Proposed procedures cover startup preflight, emergency stop, unknown effect reconciliation, backup verification, credential rotation and controlled resume. Require explicit readmission after stop; operator must not clear uncertain reservations or exclusion holds based on elapsed time. Distinguish unknown local commit from unknown provider effect; never invoke from recovered claim. Verify emergency stop acknowledgement and reconcile prior claims before explicitly approved rearm. No live runbook executed.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
If observation differs from expected state stop procedure, preserve evidence and escalate; never improvise destructive repair.

## Acceptance
Tabletop exercises for stop, unknown effect, restore and failed credential rotation. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
