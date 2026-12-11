# Task ownership — V05-01

Status: PROPOSED. GOV-003. Runtime acceptance NOT_RUN.

## L · W
One active lease generation per tenant/project/task. Task includes immutable intent digest, owner principal, lease deadline, monotonic fence, status and attempt ID. Claim is conditional on eligibility and dependency completion. Ownership alone does not authorize effects.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
If owner disappears, fence old generation and reconcile possible dispatch before reassignment of effectful work.

## Acceptance
Concurrent claims yield at most one current owner; cross-tenant claim denied. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
