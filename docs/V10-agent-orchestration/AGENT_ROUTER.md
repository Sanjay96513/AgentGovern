# Agent router — V10-03

Status: PROPOSED. GOV-006/003. Runtime acceptance NOT_RUN.

## L · W
Filter by project scope, approved capability, workload, budget, separation-of-duties, isolation and qualification. Rank only eligible candidates using explicit versioned policy and stable tie-break. Record candidate exclusions. Route returns proposal; assignment and admission must atomically validate current state. No model name implies capability.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
If candidate becomes unavailable or snapshot changes, re-evaluate eligibility; reconcile or conditionally release existing reservations before new admission, retaining unknown exposure; no unbounded fallback loop.

## Acceptance
Unauthorized but high-ranked candidate excluded; concurrent routing cannot bypass claim or capacity limits. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
