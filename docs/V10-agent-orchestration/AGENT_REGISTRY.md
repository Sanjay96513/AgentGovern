# Agent registry — V10-02

Status: PROPOSED. GOV-006/010. Runtime acceptance NOT_RUN.

## L · W
Versioned registration records principal ID, tenant/project, role, framework adapter/version, model reference, declared capabilities, approved capability references, isolation class, lifecycle and health. Declared capabilities are not grants. Registry states REGISTERED, ELIGIBLE, SUSPENDED, RETIRED; eligibility depends on authority, qualification and runtime readiness.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
Suspend compromised or unavailable principal and revoke eligible routing. Security-relevant suspension must invalidate required authorization through applicable shared authority guards, not registry metadata alone. Reconcile active leases and previously committed claims; never delete audit lineage.

## Acceptance
Unregistered, suspended and cross-project principals excluded from routing; registry edits do not expand authority. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
