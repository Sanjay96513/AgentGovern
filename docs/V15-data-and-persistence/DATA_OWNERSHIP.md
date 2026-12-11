# Data ownership — V15-05

Status: PROPOSED. GOV-006/010. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Authority owns identities, approval/revocation and guards; policy owns snapshots; coordination owns tasks/fences; resource module owns ledgers/reservations; permit authority service owns issuance and authorized revocation; gateway owns conditional dispatch claim transition, intent and outcome via authorized transactional service; evidence owns provenance and qualification revisions; collective module owns recommendation revisions; conflict module owns approved exclusion-key contracts and hold policy; coordinator executes scoped hold transitions atomically with admission, claim and settlement; audit owns event history; domain owns business state. Cross-owner atomic invariant changes require explicit transaction coordinator, not arbitrary collection writes. Coordinator is a persistence execution boundary, not a logical owner. Only defined scoped commands may mutate multiple owners' records under the V15-04 command matrix: admission (applicable eligibility guards, task fence, all budget pools, exclusion holds, reservation, permit, operation and audit); claim (same eligibility guards, task fence, reservation, owned exclusions, permit transition, unique intent, operation and audit); invalidation (authoritative revision and applicable shared guards, operation and audit); release unused (conditional fencing, authoritative no-claim/no-effect proof, reservation and exclusion release, operation and audit); settlement (authoritative outcome, measured usage, reservation/permit disposition, safe exclusion release, operation and audit). Invalidation commands use relevant shared guards, including identity, capability, approval, evidence and recommendation revisions. No module may release an exclusion or reservation independently of the authoritative claim/effect disposition. Exact authorization matrix, guard granularity and database roles remain to be qualified. API read models are projections, never execution authority.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Local operation states PENDING/COMMITTED/UNKNOWN/RECONCILED are distinct from external effects. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
On projection divergence rebuild from authoritative versions/events; if authoritative owners disagree freeze affected scope and reconcile.

## Acceptance
Unauthorized cross-module write, tenant crossover and stale projection tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
