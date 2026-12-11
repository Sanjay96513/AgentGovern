# CI/CD design — V20-03

Status: PROPOSED. GOV-008/011. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Proposed stages: exact source checkout, Markdown/link/Mermaid checks, later authorized lint/unit/integration/security tests, reproducible image build, artifact digest and independent review, explicit deployment approval. No CI configuration or workflow installed. Protect secrets, isolate runners, pin dependencies and prohibit untrusted PRs from accessing production credentials. Verify dependency manifests, resolved lockfiles, imports and transitive graph against ADR-009: DeepEval research inspiration only, no dependency or SDK integration. No Redis in reference stack. Record exact-baseline evidence; do not pass unrun checks. Test success never opens implementation or deployment gates automatically.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
Failed checks block promotion; retain logs and artifact digest. Rollback artifact requires schema compatibility and authorized deployment; never bypass approval to fix failure.

## Acceptance
Pipeline contract tests for failed gate, changed artifact, untrusted PR and denied deployment. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
