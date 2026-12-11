# MongoDB reference architecture — V15-02

Status: PROPOSED. GOV-002/003/010. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Proposed replica-set topology supporting qualified multi-document transactions; no Redis. Governance API and isolated gateway use scoped service identities and authenticated encrypted connections. Primary authoritative reads and majority acknowledged durable transactions proposed; exact driver options, topology, clock semantics, failover and capacity require verification. Do not treat read snapshot alone as protection against concurrent authority changes. Qualify majority commit acknowledgement, primary stepdown, transient abort versus unknown commit, monotonic fence/epoch preservation, authoritative clock and expiry at claim linearization. Fail closed when clock or commit certainty is unavailable. No provider call inside driver transaction callbacks.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Local operation states PENDING/COMMITTED/UNKNOWN/RECONCILED are distinct from external effects. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
During unavailable primary or uncertain commit deny new dispatch, query operation IDs once authoritative service restored; backups and restoration require separate qualification.

## Acceptance
Replica failover, transaction conflicts and unavailable primary preserve invariants; no actual database configured. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
