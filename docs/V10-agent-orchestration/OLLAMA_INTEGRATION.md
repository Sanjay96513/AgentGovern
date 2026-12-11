# Ollama integration — V10-08

Status: PROPOSED. GOV-002/006/012. Runtime acceptance NOT_RUN.

## L · W — Contract
Proposed model adapter supports model identity/version, request limits, timeout, streaming and usage normalization. Reserve token/compute capacity before generation; settle measured usage if available. Model output cannot grant authority or directly call tools. Model catalog and provider interface qualification pending.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
Interrupted generation retains conservative usage until reconciled; fallback requires separately eligible model and budget.

## Acceptance
Test timeout, malformed output, unavailable usage and unauthorized tool request with synthetic responses. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
