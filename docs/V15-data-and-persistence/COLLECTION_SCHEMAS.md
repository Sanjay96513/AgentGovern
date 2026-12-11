# Collection schemas — V15-03

Status: PROPOSED. GOV-002/003/007/010. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Proposed collection keys: principals (tenant, principal_id); projects (tenant, project_id); policies (tenant, project, policy_id, version); authority_guards (scope_type, scope_id, guard_kind, canonical_key); exclusion_holds (scope_type, scope_id, canonical_conflict_key); operation_records (tenant, project, operation_id); tasks (tenant, project, task_id); budgets (scope_type, scope_id, resource, window_id); reservations (tenant, project, reservation_id); permits (tenant, project, permit_id); dispatch_intents (tenant, project, operation_id); approvals/evidence/outcomes/audit_events each scoped stable ID. Scope IDs must be globally unambiguous within their scope type, including tenant identity for tenant-local keys; authorized shared scopes have an explicit owner and membership policy. Budget scope uses the same canonical scope resolution, not requesting project identity. Guard keys must resolve identically for every competing command and invalidation; shared scope must not be partitioned by project. Unique compound indexes enforce identity and idempotency; exclusion holds have one authoritative record per conflict key, with conditional ownership transitions. Exact key derivation and shared-scope access rules require qualification; query indexes on active state/deadline; schema validators enforce types and units. Exact index cardinality and shard constraints TBD. TTL is retention aid, never authorization or exposure release.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Local operation states PENDING/COMMITTED/UNKNOWN/RECONCILED are distinct from external effects. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
Invalid migrations fail closed; version-compatible readers and reviewed migration/rollback; do not delete unresolved intent or liability records.

## Acceptance
Duplicate keys, malformed types, cross-tenant queries and migration compatibility tested. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-B canonical key contract (proposed)
Use typed canonical tuples with explicit namespace and encoding version; no delimiter concatenation of untrusted strings. Scope types GLOBAL, TENANT, PROJECT and SHARED resolve respectively to deployment identity, tenant identity, tenant/project tuple and approved shared-scope identity; shared membership is separately authorized and guarded. Guard key = (scope_type, scope_id, guard_kind, canonical_key); budget key = (scope_type, scope_id, resource, window_id); exclusion key = (scope_type, scope_id, canonical_conflict_key). Exact encoding and indexes require qualification. Guard records carry eligibility_revision and write_sequence; conditional serialization writes increment write_sequence, invalidation also increments eligibility_revision. Key-family version changes require old/new common guard coverage or stopped migration; never partition a shared budget or exclusion by requesting tenant/project. Operation identity is scoped to authenticated tenant/project and stable operation ID, with command kind and canonical digest bound to record. Missing or ambiguous canonicalization denies admission/claim. See [transaction matrix](TRANSACTION_SEMANTICS.md). All tests NOT_RUN.
