# Capability permissions — V11-04

Status: PROPOSED. GOV-001/010. Runtime acceptance NOT_RUN.

## L · W — Contract
Versioned capability descriptor defines operation, input schema, target allowlist, allowed roles, effect class, resource units, approval requirements, timeout and idempotency semantics. Scope match includes tenant/project and canonical target; deny unknown tool or unrecognized arguments. Registration alone never grants permission.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
Schema or capability revision invalidates incompatible permits; unknown provider semantics restrict to non-effectful or explicitly qualified operation.

## Acceptance
Target traversal, extra arguments, unknown capability and cross-tenant use rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
