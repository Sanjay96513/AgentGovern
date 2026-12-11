# Bounded policy growth — V03-07

Status: PROPOSED. GOV-005. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
Inventory active rules, owner, last applicable use and supersession. Propose retirement with dependency and coverage review. No automatic deletion based on inactivity. Retired versions retained per audit policy; invalidate affected permits through shared guard writes according to approved transition; no new local claims against retired policy, and earlier claims remain subject to reconciliation.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Reconcile active pointer and outstanding permits; rollback requires new approved activation.

## Acceptance
Retiring last applicable allow yields default deny; historical decision remains traceable. All cases NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
