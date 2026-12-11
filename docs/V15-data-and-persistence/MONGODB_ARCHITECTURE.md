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

## Q07-C — Candidate driver and clock qualification
Proposed baseline is a replica set with primary read preference, transaction snapshot read concern and majority commit write concern, subject to exact server/driver/topology qualification. Confirm durable authoritative lookup semantics after failover; majority reads alone do not prove absence of an unresolved transaction. Record session/transaction identity, logical operation ID and commit disposition separately. Qualify driver labels and retry behavior for definite abort versus unknown commit, including stepdown, delayed acknowledgement and process interruption; disable any wrapper behavior that would repeat external effects. Driver commit retries for the original transaction are distinct from transaction-body retries. No automatic retry is allowed to recreate fresh invocation authority after an unknown claim acknowledgement.

Use the conservative time contract in [transaction semantics](TRANSACTION_SEMANTICS.md). Primary wall time, logical cluster time, transaction lifetime, max commit time and client deadline are not individually evidence of a hard UTC commit bound. Qualify clock source, conservative uncertainty, sampling freshness, skew, backward steps, failover and authority-time generation. If the bound or atomic expiry mechanism cannot be proved, time-bounded admission/claim remains blocked; no fallback to local wall clock. Candidate settings are not selected production versions or empirically verified guarantees. AC-001.01/.02, AC-002.02 and AC-008.01 NOT_RUN.

## Q07-E — Database access qualification
Candidate topology admits only authenticated encrypted coordinator connections for authoritative runtime writes, with explicitly enumerated collection/action privileges and a separate read/export path constrained by server-side scope. No database connection credentials in gateway, agent, adapter or browser. The gateway requests scoped transaction commands; its logical ownership of claim/outcome does not imply direct collection access. Deny public database ingress, broad runtime readWriteAnyDatabase/root/userAdmin roles, arbitrary cross-tenant queries and unapproved administrative operations. Runtime account cannot alter validators/indexes or delete unresolved records; separate approved maintenance identity handles migrations and retention. Verify actual grants, forbidden-action results, authentication/TLS settings, network reachability and command filters in an isolated environment after authorization. Collection-level access is not row-level isolation, and privileged administrator/coordinator compromise is outside ordinary client denial guarantees. See [data ownership](DATA_OWNERSHIP.md). No database configured; all qualification NOT_RUN.
