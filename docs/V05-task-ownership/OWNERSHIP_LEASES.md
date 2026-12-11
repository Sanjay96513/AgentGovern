# Ownership leases — V05-04

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W
Lease uses authoritative service time, bounded TTL, heartbeat interval and current fence. Renewal requires same principal, generation and unexpired eligibility. TTL index is cleanup aid only, never authority. Maximum extension and task deadline enforced.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
On expiration prevent new local dispatch claims; classify existing intent and reconcile before reuse. Clock uncertainty denies renewal.

## Acceptance
Delayed heartbeat, clock skew and worker loss cannot restore stale authority. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

Q07-C: lease validity uses an exclusive expiry and the qualified authority-time interval per [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md). Renewal must prove the old lease remains eligible through conditional renewal commit; reassignment on time expiry must prove the old lease is definitely expired (conservative lower time bound at decision), fence the old generation atomically and classify outstanding claims. An uncertain clock neither extends authority nor proves expiry or permits reassignment. Prior committed claims remain in-flight; heartbeat/TTL alone never releases exposure. AC-003.01 and AC-008.01 NOT_RUN.
