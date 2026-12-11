# Controlled rule lifecycle — V03-03

Status: PROPOSED. GOV-005. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
DRAFT → REVIEW → APPROVED → ACTIVE → RETIRED or REVOKED. Approval and activation separate. Compare-and-swap active pointer; version immutable after publication. Track rule count and supersession; no autonomous creation of active policy.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Activation crash resolves authoritative pointer and audit; no silent rollback.

## Acceptance
Concurrent activation admits one winner; retired rules cannot authorize new dispatch. All cases NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
