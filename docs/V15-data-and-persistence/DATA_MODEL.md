# Data model — V15-01

Status: PROPOSED. GOV-002/003/007/010. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Canonical entities: principal, project, constitution/policy snapshot, task, lease, budget ledger, reservation, approval, evidence, permit, dispatch intent, outcome, audit event, operation record, versioned eligibility guard and exclusion hold. Guard scope is explicit (tenant, project or authorized shared scope); guard kind, canonical key, revision, epoch where applicable and owner identify the serialization boundary. Exclusion hold binds canonical conflict key, operation, task attempt, fence, state and reconciliation reference. Every scoped entity has tenant/project, stable ID, schema version, revision and timestamps. Domain payload remains external by default. Explicit references bind permit to task attempt, fence, budget, approval/evidence/recommendation revisions, capability version and applicable exclusion keys. Distinguish task, permit, reservation and external effect states; no inferred success from a local commit.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Local operation states PENDING/COMMITTED/UNKNOWN/RECONCILED are distinct from external effects. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
Missing or inconsistent references block new effects; preserve intent and reconstruct projections from authoritative records under controlled reconciliation.

## Acceptance
Cross-scope references rejected; lifecycle invariants and referential integrity tested. NOT_RUN.

```mermaid
flowchart LR
 A[Authority and policy] --> L[(Governance ledger)]
 B[Task and budget] --> L
 C[Gateway intent and outcome] --> L
 D[Evidence and audit] --> L
 L --> E[Read projections]
 C --> F[Domain provider]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
