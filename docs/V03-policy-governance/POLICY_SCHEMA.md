# Versioned policy contract — V03-02

Status: PROPOSED. GOV-001/005. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
Required fields: tenant/project, policy_id, version, scope, effect, typed predicates, obligations, priority, validity interval, author, approval provenance, digest. Reject unknown operators, arbitrary executable expressions and ambiguous units. Canonical serialization and schema version required.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Invalid or incompatible schema quarantined; retain last verified snapshot only if still authorized.

## Acceptance
Malformed predicate, duplicate ID/version, invalid interval and cross-tenant target rejected. All cases NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
