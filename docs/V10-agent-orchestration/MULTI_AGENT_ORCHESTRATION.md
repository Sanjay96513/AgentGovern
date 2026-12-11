# Multi-agent orchestration — V10-01

Status: PROPOSED. GOV-006. Runtime acceptance NOT_RUN.

## L · W — Contract
Orchestrator manages task DAG, scheduling, result collection and bounded recovery; it has no authority to bypass admission. Each effectful operation requests an independent scoped permit. Task envelope contains tenant/project, task ID, intent digest, dependencies, role, budget and deadline. No domain logic in core.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
On worker failure recover authoritative task/intent state before requeue. Unknown external outcome blocks effectful retry.

## Acceptance
Two framework adapters execute identical governance contract; bypass requests denied. NOT_RUN.

```mermaid
flowchart TD
 A[Project workflow] --> B[Framework adapter]
 B --> C[Task registry and routing]
 C --> D[Atomic ownership]
 D --> E[Governance admission]
 E --> F[Isolated gateway]
 F --> G[Provider outcome]
 G --> H[Reconciliation and task state]
 H --> B
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
