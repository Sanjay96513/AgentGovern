# Agent registry — V10-02

Status: PROPOSED. GOV-006/010. Runtime acceptance NOT_RUN.

## L · W — Contract
Versioned registration binds authenticated principal, project, adapter type, capability descriptors, model lineage, eligibility, owner and status. Registration declares capabilities but grants no permissions. Disable or revoke with generation increment; check active status at dispatch.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
Stale registrations rejected; unknown identity fails closed. Reconcile in-flight work after revocation.

## Acceptance
Cross-tenant lookup, forged registration and disabled principal denied. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
