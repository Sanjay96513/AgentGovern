# Security architecture — V11-01

Status: PROPOSED. GOV-001/010/011. Runtime acceptance NOT_RUN.

## L · W — Contract
Threat model: prompt injection, confused deputy, stolen identity, cross-tenant access, stale authority, replay, credential exfiltration, tool bypass and uncertain effects. Treat model/adapter/tool output as untrusted. Separate API and credential-bearing gateway trust zones, restrict egress, authenticate services, redact audit. Owner authority bounded by non-waivable invariants. No model access to raw provider secrets.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
Security incident blocks new dispatch, revokes affected authority, retains uncertain exposures and initiates scoped reconciliation; preserve redacted evidence.

## Acceptance
Negative authorization, injection, credential isolation, cross-tenant and restart/fault tests. NOT_RUN.

```mermaid
flowchart LR
 A[Untrusted agents] --> B[Authenticated governance API]
 B --> C[Authority and admission ledger]
 B --> D[Isolated gateway]
 D --> C
 D --> E[Scoped external provider]
 D --> F[Audit and reconciliation]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
