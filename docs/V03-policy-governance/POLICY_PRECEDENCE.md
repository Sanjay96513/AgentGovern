# Authority precedence — V03-04

Status: PROPOSED. GOV-001/005. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
Non-waivable safety/system constraints precede constitution, owner policies, delegation and task permit. Applicable explicit deny overrides allow. Within compatible obligations use intersection; ambiguous conflicts deny or escalate. Priority cannot override higher authority.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Missing context or conflicting units yields explicit reason and no dispatch.

## Acceptance
Permute input order: same decision; lower-level allow cannot defeat higher deny. All cases NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
