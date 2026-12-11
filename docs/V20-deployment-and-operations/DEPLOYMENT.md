# Deployment design — V20-01

Status: PROPOSED. GOV-008/010/011. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Proposed containerized modular API, isolated credential-bearing gateway worker, MongoDB replica-set topology and optional dashboard/telemetry. Environment manifest binds source commit, image digest, dependency lock, schema version, configuration and approved scope. Preflight verifies compatibility, backup and authority state; block new local claims for incompatible migrations, reconcile earlier committed claims and preserve resource/exclusion holds, operation identities and fence/epoch high-water marks. Verify ADR-009 dependency exclusion. Separate development, qualification and production environments; no deployment authorized. Roll forward or rollback only with reviewed state compatibility.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
Failed rollout requires authorized containment that blocks new affected local claims through shared guards; confirm stop acknowledgement or keep containment uncertain and escalate. Prior committed claims remain in-flight; reconcile outstanding intents and verify previous runtime compatibility before rollback. Never restore stale authority or re-enable old workers blindly.

## Acceptance
Synthetic deployment, incompatible schema, rollback and credential isolation scenarios. NOT_RUN.

```mermaid
flowchart TD
 A[Versioned release candidate] --> B[Isolated verification]
 B --> C{Explicit deployment approval}
 C -->|No| D[Remain blocked]
 C -->|Yes| E[Preflight and containment]
 E --> F[Bounded rollout]
 F --> G{Verified state}
 G -->|Yes| H[Owner acceptance]
 G -->|No| I[Block local claims confirm containment and reconcile]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
