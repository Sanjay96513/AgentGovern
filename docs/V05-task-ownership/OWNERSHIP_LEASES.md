# Ownership leases — V05-04

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W
Lease uses authoritative service time, bounded TTL, heartbeat interval and current fence. Renewal requires same principal, generation and unexpired eligibility. TTL index is cleanup aid only, never authority. Maximum extension and task deadline enforced.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
On expiration prevent new dispatch; classify existing intent and reconcile before reuse. Clock uncertainty denies renewal.

## Acceptance
Delayed heartbeat, clock skew and worker loss cannot restore stale authority. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
