# Static and dynamic conflicts — V03-05

Status: PROPOSED. GOV-005. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
Detect duplicate predicates, overlapping scopes with contradictory effects, unsatisfiable obligation intersections and shadowed rules. Static analysis conservative; unknown overlap marked unresolved. Runtime conflict remains fail closed.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Block activation of unresolved safety conflicts; retain review evidence and candidate version.

## Acceptance
Overlapping allow/deny identified; unknown predicate cannot be certified conflict-free. All cases NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
