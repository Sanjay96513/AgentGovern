# Atomic task claims — V05-03

Status: PROPOSED. GOV-003. Runtime acceptance NOT_RUN.

## L · W
Conditional update matches tenant/project/task, expected version, eligible state and absent/expired safe lease. Increment fence, assign principal and expiry, persist claim audit. If coupled to resource admission, use one qualified transaction or explicit non-dispatchable intermediate state.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
Lost commit acknowledgment resolved using claim operation ID and authoritative read; no double claim on retry.

## Acceptance
Race claims, duplicate operation ID and transaction abort preserve exclusive ownership. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
