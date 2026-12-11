# Fencing tokens — V05-05

Status: PROPOSED. GOV-003. Runtime acceptance NOT_RUN.

## L · W
Monotonic generation per task; every mutation and dispatch checks tenant, owner and current fence. Gateway atomically records dispatch intent under current generation. External provider may not honor fence: isolate credentials, track in-flight effects and do not reissue blindly.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
Stale fence denies new local claims; previously committed claims, including those not yet sent, require outcome reconciliation independent of current ownership. Fence invalidation and claim use the same task guard per V15-04.

## Acceptance
Late worker cannot update local state or start new dispatch; in-flight external effect tracked. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
