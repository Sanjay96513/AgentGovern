# Backup and restore — V20-07

Status: PROPOSED. GOV-007/008/010. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Use owner-approved encrypted consistent backup of authoritative ledger, schema/configuration versions and necessary audit; separate keys, access control, retention holds and restore manifest. Record snapshot boundary, checksum and backup verification. Restore into isolated environment first; compare integrity and identify post-snapshot external operations from independent authoritative sources. Before rearm disable old workers/credentials and establish authority epoch and fencing high-water values beyond every potentially issued value using independently qualified evidence; never accept stale permits. Reconstruct unresolved operations, reservations, exclusions and idempotency keys. If authoritative history or high-water evidence is missing, remain stopped. RPO/RTO and retention values unapproved.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
Failed verification quarantines backup; missing external effect history keeps affected scope stopped. Never replay provider effects from backup or reuse stale fencing generations. Missing independent high-water evidence blocks rearm.

## Acceptance
Restore drill, corrupted snapshot, missing post-snapshot intent, old credentials and retention-hold scenarios. NOT_RUN.

```mermaid
flowchart TD
 A[Verified backup] --> B[Isolated restore]
 B --> C[Integrity and version checks]
 C --> D[Reconcile post-snapshot effects]
 D --> E{History and old worker fencing verified}
 E -->|No| F[Remain stopped]
 E -->|Yes| J{Independent high-water evidence verified}
 J -->|No| F
 J -->|Yes| K[Reconstruct holds and operation identities]
 K --> L{New epoch and generations safe and owner approval}
 L -->|No| F
 L -->|Yes| G[Explicit rearm]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-F — Backup and restore evidence manifest (proposed)
Manifest binds backup ID, canonical scope set, source deployment/cluster identity, consistent snapshot boundary and transaction/oplog position where qualified, schema/configuration/policy versions, encryption and key references (never key material), file/object digests, retention/legal holds, producer identity, creation/completion evidence, independent verification and restore compatibility. Include independent high-water ledger/range references, covered generation families and scope bounds, and authoritative post-snapshot operation-history sources; the backup does not itself certify later history. Require a restorable consistent snapshot, integrity and completeness validation and separately approved RPO/RTO, retention and recovery cost limits. No schedule, topology, external store or numerical target adopted.

Restore workflow: authorize exact incident/scope and isolated environment; disable effectful egress and workers; validate manifest and restore data without importing usable provider credentials; confirm old allocator/worker fencing and independent history closure; reconstruct all unresolved IDs, liabilities and exclusions; validate independent generation bounds; allocate and persist new generations while stopped; verify negative stale-authority and restore consistency fixtures; obtain independent review and explicit bounded owner rearm; conditionally activate authoritative scope and verify acknowledgement before enabling fresh execution. Unknown stage or failed check remains stopped; restore/migration is not business replay. Recovery read-only access is separately approved and qualified. See [disaster recovery](../V19-recovery-and-resilience/DISASTER_RECOVERY.md). AC-008.02, AC-011.02 NOT_RUN.
