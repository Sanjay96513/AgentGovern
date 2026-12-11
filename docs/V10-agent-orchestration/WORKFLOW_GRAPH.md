# Workflow graph — V10-04

Status: PROPOSED. GOV-003/006. Runtime acceptance NOT_RUN.

## L · W — Contract
Versioned directed acyclic graph defines tasks, required predecessor states, typed outputs, conditional branches, owners and bounded retries. Reject cycles unless separately modeled as bounded iterations with explicit admission. Workflow completion requires verified mandatory obligations, not agent assertion.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
Recover graph progress from durable task state; replay only safe idempotent transitions; unknown effects block dependent tasks.

## Acceptance
Cycle detection, missing predecessor, duplicate event and restart preserve eligibility. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
