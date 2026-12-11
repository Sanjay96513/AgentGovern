# Task dependencies — V05-07

Status: PROPOSED. GOV-003/006. Runtime acceptance NOT_RUN.

## L · W
Versioned DAG of task IDs, required predecessor terminal states, typed outputs and scope. Reject cycles and cross-scope unauthorized edges. READY only when required outputs verified. Failed predecessor blocks or explicitly routes authorized fallback.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
Recompute eligibility from durable predecessor records; ambiguous predecessor remains blocked.

## Acceptance
Cycle, missing output, late event and failed dependency tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
