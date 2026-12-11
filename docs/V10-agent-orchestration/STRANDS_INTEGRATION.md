# Strands integration — V10-06

Status: PROPOSED. GOV-006/012. Runtime acceptance NOT_RUN.

## L · W — Contract
Proposed adapter maps Strands agent invocation and tool requests into neutral task, evidence and capability contracts; tool wrappers submit to governed gateway, never direct credentials. Exact SDK hooks and versions not verified. Adapter owns translation, not authorization. Streaming model output cannot trigger effects before permit.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
On cancellation or adapter crash reconcile tool intent and usage; do not infer cancellation of provider effect.

## Acceptance
Contract tests with synthetic agent and tool; bypass, streaming and cancellation tests pending dependency qualification. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
