# Idempotency contract — V05-06

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W
Key namespace tenant/project/capability/operation; canonical request digest, outcome reference, state and retention horizon. Same key and digest returns prior compatible result; different digest conflicts. Provider semantics independently qualified; local deduplication is not exactly-once external effect.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
Unknown outcome retains key and blocks replay until reconciliation or proven safe retry; no silent eviction within risk window.

## Acceptance
Duplicate requests, mismatched digest and crash after dispatch do not cause unsafe repeated effects. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
