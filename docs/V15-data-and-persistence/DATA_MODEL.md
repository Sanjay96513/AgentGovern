# Data model — V15-01

Status: PROPOSED. GOV-002/003/007/010. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Canonical entities: principal, project, constitution/policy snapshot, task, lease, budget ledger, reservation, approval, evidence, permit, dispatch intent, outcome, audit event, operation record, versioned eligibility guard and exclusion hold. Guard scope is explicit (tenant, project or authorized shared scope); guard kind, canonical key, revision, epoch where applicable and owner identify the serialization boundary. Exclusion hold binds canonical conflict key, operation, task attempt, fence, state and reconciliation reference. Every entity has an explicit canonical scope, stable ID, schema version, revision and timestamps. Tenant/project records include both tenant and project identity where applicable; shared-scope records use approved scope type and canonical scope ID rather than an arbitrary requesting project. Scope resolution and authorization must be identical for competing commands. Domain payload remains external by default. Explicit references bind permit to principal, task attempt, fence, budget, policy/constitution and approval/evidence/recommendation revisions, capability version, argument/target digest, authority epoch, expiry and applicable exclusion keys per V11-06. Distinguish task, permit, reservation and external effect states; no inferred success from a local commit.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners submit narrow authorized commands through the scoped transaction coordinator, the only authoritative runtime database writer under the proposed V15-02/04/05 topology. The gateway retains provider credentials and invokes only on a fresh confirmed claim with qualified send eligibility. The diagram describes proposed control flow, not verified enforcement. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Durable command disposition, caller-observed acknowledgement, reconciliation status and external effect outcome are separate axes; UNKNOWN acknowledgement is not a durable commit state. See the canonical operation contract in V15-04. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
Missing or inconsistent references block new effects; preserve intent and reconstruct projections from authoritative records under controlled reconciliation.

## Acceptance
Cross-scope references rejected; lifecycle invariants and referential integrity tested. NOT_RUN.

```mermaid
flowchart LR
 A[Authority and policy] --> T[Scoped transaction coordinator]
 B[Task and budget] --> T
 C[Gateway intent and outcome] --> T
 D[Evidence and audit] --> T
 T -->|Only authoritative runtime writer| L[(Governance ledger)]
 L --> E[Read projections]
 C --> Q{Fresh confirmed claim and send eligibility}
 Q -->|Yes| F[Domain provider]
 Q -->|No| X[Block invocation and reconcile]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
