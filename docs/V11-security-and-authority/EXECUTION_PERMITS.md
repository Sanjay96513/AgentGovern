# Execution permits — V11-06

Status: PROPOSED. GOV-001/002/003/011. Runtime acceptance NOT_RUN.

## L · W — Contract
Permit binds ID, tenant/project, principal, task/attempt, capability, canonical target, request digest, policy/constitution versions, fence, reservation ID, evidence digest if required, approval reference, issue/expiry and revocation epoch. Single-use by default for effectful dispatch. State ISSUED → CONSUMED or EXPIRED or REVOKED; consumed intent remains reconcilable. Atomic conditional consumption and intent record required. No reusable wildcard permit.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
Lost commit response query permit and intent by stable operation ID. Expiry or revocation blocks new dispatch, not reconciliation. External effects not atomic with local ledger.

## Acceptance
Concurrent consumption admits one intent; mismatched digest or stale epoch denied; unknown commit never blindly retries. NOT_RUN.

```mermaid
stateDiagram-v2
 [*] --> ISSUED
 ISSUED --> CONSUMED: conditional intent commit
 ISSUED --> EXPIRED
 ISSUED --> REVOKED
 CONSUMED --> [*]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
