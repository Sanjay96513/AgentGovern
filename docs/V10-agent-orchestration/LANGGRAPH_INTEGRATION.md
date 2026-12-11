# LangGraph integration — V10-07

Status: PROPOSED. GOV-006/012. Runtime acceptance NOT_RUN.

## L · W — Contract
Proposed adapter maps graph nodes, edges and checkpoints into governed task IDs and dependency state. Checkpoints are orchestration state, not authoritative execution ledger. Resume revalidates policy, fence, budget and prior tool outcome. Exact APIs and versions unqualified.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
Restart from checkpoint consults durable governance ledger; unresolved effect prevents node replay.

## Acceptance
Checkpoint replay, parallel nodes and stale permit tests; no framework execution performed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
