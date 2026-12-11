# Configuration governance — V20-05

Status: PROPOSED. GOV-001/010/011. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Versioned typed configuration separates deployment settings, policy and secrets. Manifest includes environment ID, schema/version, dependency endpoints, limits, time source, identity settings and approved feature flags. Validate at startup and on approved reload; unknown fields or unsafe missing values fail closed. Secret references resolved only by authorized service; no raw credentials in repo, UI or logs. Security-relevant changes must participate in applicable shared guard invalidation; bind approved config revision, capability/exclusion-key version and qualified authoritative clock to admission and claim. If safe atomic invalidation is not qualified, contain affected scope before change.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
Invalid reload retains last verified configuration only where still authorized; otherwise stop affected operations. Record digest and approved rollback.

## Acceptance
Malformed config, secret leakage, stale revision and concurrent policy/config changes tested. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
