# Identity and access — V11-02

Status: PROPOSED. GOV-001/010. Runtime acceptance NOT_RUN.

## L · W — Contract
Principal identity bound to authenticated credential, tenant/project membership, role, status and authorization generation. Distinguish human, service and agent principals. Use short-lived credentials, least privilege, rotation and explicit revocation; never trust caller-supplied identity alone. Provider and protocol choices unqualified.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
Expired/revoked credentials reject new requests; unavailable identity store fails closed; rotate compromised credential and reconcile outstanding effects.

## Acceptance
Impersonation, expired credential, cross-scope role and disabled principal denied. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
