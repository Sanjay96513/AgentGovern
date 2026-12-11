# Agent router — V10-03

Status: PROPOSED. GOV-003/006. Runtime acceptance NOT_RUN.

## L · W — Contract
Filter eligible registered principals by capability, policy scope, availability, separation of duties and budget. Rank only eligible candidates with deterministic tie-break and recorded reason. Assignment uses atomic ownership and separate admission. Model recommendation is advisory.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
No eligible route defers/escalates; fallback cannot exceed scope or reuse uncertain effect.

## Acceptance
High-scoring unauthorized agent excluded; concurrent routes cannot create duplicate active owner. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
