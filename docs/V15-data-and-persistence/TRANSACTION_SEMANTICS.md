# Atomic transaction semantics — V15-04

Status: PROPOSED. GOV-001/002/003/008/011. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Admission and claim require all applicable predicates and writes in the command matrix below; abbreviated descriptions cannot waive them. Admission transaction verifies active authority and policy versions, task fence, approval/evidence and capacity; conditionally writes shared authority guard, task coordination version and applicable budget counters; persists reservation, permit and operation/audit record atomically. Dispatch transaction revalidates principal, digest, expiry, reservation, fence, required evidence and policy versions; conditionally writes the same scoped authority guard(s) used by stop/revocation, task/fence guard and reservation, transitions ISSUED → DISPATCH_CLAIMED and inserts unique intent. All mutations that invalidate eligibility must conflict on relevant guard(s); read-only snapshot checks alone do not prevent write skew. Establish deterministic guard ordering; global/shared scopes require matching guard protocol. Stop increments epoch in same ordering boundary; claims committed before stop are in-flight, not guaranteed cancelled. Only the gateway attempt holding a fresh confirmed claim may invoke. Denied or unknown claim acknowledgement prohibits invocation; recovering a previously committed claim requires reconciliation, not automatic replay. External invocation strictly outside transaction; no callback retry may invoke provider. Settlement conditionally records authoritative outcome and converts/releases reservation exactly once; unknown exposure retained. Durable commit disposition and caller-observed acknowledgement are distinct; an unknown acknowledgement is not a durable transaction state inferred by the caller. Distinguish transient transaction abort from unknown commit acknowledgement; retry commit according to qualified driver semantics and reconcile by operation ID before new transaction. Use canonical request digest to reject incompatible duplicate IDs. Exact guard granularity, time source, isolation guarantees and driver behavior remain design qualification items.

## Guard and command matrix — proposed

| Command | Required conditional writes and checks |
|---|---|
| Admission | Applicable identity, policy, capability, approval, evidence/recommendation guards; task fence; all budget pools; exclusion holds; reservation, permit, operation and audit |
| Dispatch claim | Same eligibility guards and task fence; reservation state; owned exclusion holds; permit transition, unique intent, operation and audit |
| Invalidate | Mutate authoritative revision and every applicable shared guard used by affected claims; scope-wide changes use shared scope guard; operation and audit |
| Release unused | Fence reservation/permit against new claim; prove no committed claim or possible effect; release holds, operation and audit atomically |
| Settle | Authoritative outcome, stable operation ID, measured usage and unused remainder; terminal permit/reservation disposition; release exclusions only when safe; operation and audit |

Exclusion keys derive from approved versioned domain capability contract, not agent-provided arbitrary labels. All conflicting requests must resolve to the same canonical keys; acquire all required keys atomically in deterministic order or defer. Retain holds through uncertainty; no TTL release. Required evidence and approval freshness use qualified authoritative time at claim boundary. Time uncertainty fails closed; exact commit-time expiry semantics and maximum transaction duration must be qualified, not inferred from snapshot reads. Record actual overrun and block further admission rather than suppress usage. Unknown commit never grants invocation; a recovered claim is not a fresh claim.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Transaction coordinator executes only authenticated, scoped commands with explicit owner-approved mutation sets and expected versions. Admission command may issue permit and reserve capacity; gateway claim command may conditionally transition permit and insert intent; settlement command may update outcome and reservation. Coordinator cannot invent grants, change policy or issue effects. See [data ownership](DATA_OWNERSHIP.md). Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Durable command disposition, caller-observed acknowledgement, reconciliation status and external effect outcome are separate axes; UNKNOWN acknowledgement is not a durable commit state. See the canonical operation contract in V15-04. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
On ambiguous commit inspect authoritative operation, intent and ledger; if not resolved keep blocked. Do not blindly replay remote calls or release reservations. Recovery transaction must use same scope and stable operation ID.

## Acceptance
Concurrent admission, stop/claim race, revoke/policy activation race, stale fence, duplicate settlement, write skew and lost acknowledgement cases all NOT_RUN. NOT_RUN.

```mermaid
sequenceDiagram
 participant A as Admission
 participant D as MongoDB ledger
 participant G as Gateway
 participant P as Provider
 A->>D: Conditional admission transaction
 alt Admission rejected or unknown
 D-->>A: No usable permit; reconcile unknown commit
 else Admission confirmed
 D-->>A: Permit and reservation
 G->>D: Guard write and dispatch claim transaction
 alt Claim denied or unknown
 D-->>G: No invocation; reconcile unknown commit
 else Fresh confirmed claim
 D-->>G: Durable claim
 G->>P: Invoke outside transaction
 P-->>G: Outcome or uncertainty
 G->>D: Conditional settlement or hold
 end
 end
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-B — Proposed guard coverage and mutation contract
These are logical guard-family identifiers, not deployed schemas. All applicable rows are mandatory; no finite list waives a newly discovered eligibility predicate. Admission and claim derive a server-side dependency set from authenticated scope, current policy, capability and task; bind canonical keys and eligibility revisions in the permit. Recompute the set at claim, compare it with the bound set, and reject missing, additional or changed dependencies until fresh admission. Every relevant guard must receive a real conditional write in the same transaction, not a no-op update or snapshot read. Separate monotonic eligibility revision (changed on invalidation) from contention/write sequence (changed on every successful serialization touch); ordinary compatible admissions do not invalidate each other's permits. Never use counter wraparound or TTL to reset identity.

| Family | Invalidating mutation | Logical authority | Required common write boundary | Acceptance subcases |
|---|---|---|---|---|
| GF-01 | Scope membership, parent scope, stop/resume | Authority | SCOPE_EPOCH at every applicable scope | AC-001.03, AC-010.01, AC-011.02 |
| GF-02 | Principal suspension, delegation or credential revocation | Identity/authority | PRINCIPAL at identity scope; SCOPE_EPOCH for bulk change | AC-001.03, AC-010.01 |
| GF-03 | Constitution or policy activation/retirement | Policy authority | POLICY_ACTIVE at each applicable policy scope | AC-001.03, AC-005.01 |
| GF-04 | Capability grant, descriptor, provider/config revision or retirement | Capability authority | CAPABILITY and applicable SCOPE_EPOCH | AC-001.03, AC-006.02 |
| GF-05 | Approval decision, revocation or supersession | Approval authority | APPROVAL for required decision or obligation | AC-001.03, AC-011.01 |
| GF-06 | Evidence qualification, contradiction, supersession | Evidence authority | EVIDENCE for required obligation/version family | AC-001.03, AC-004.02 |
| GF-07 | Recommendation invalidation or material late evidence | Collective authority | RECOMMENDATION for required recommendation family; evidence mutation must fence dependent recommendations or shared scope atomically | AC-004.02 |
| GF-08 | Task reassignment, cancellation, fence/lease mutation | Coordination | TASK_FENCE for task; applicable SCOPE_EPOCH for bulk cancellation | AC-003.01, AC-003.02 |
| GF-09 | Budget limit/window/membership change, overrun or suspension | Resource authority | BUDGET_POLICY and actual budget counter at canonical pool scope | AC-002.01, AC-002.03 |
| GF-10 | Reservation release, settlement or permit revocation | Resource/permit authority through scoped command | RESERVATION and PERMIT records with conditional state writes | AC-001.02, AC-002.02 |
| GF-11 | Exclusion contract change, hold acquisition/release | Conflict authority and scoped coordinator | EXCLUSION_POLICY and canonical exclusion hold records | AC-005.02, AC-012.02 |
| GF-12 | Required breaker/config/clock eligibility change | Authorized operations/authority | EXECUTION_ENV at affected provider/capability/scope; qualified time predicate separately | AC-008.01, AC-001.01 |

Scope hierarchy and membership are themselves guarded; derive parent/shared scope set using authoritative membership, not caller input. Changes to dependency membership or key derivation serialize with the old and new affected keys or a common ancestor guard touched by every affected admission/claim. If complete coverage cannot be established, stop the affected scope before migration and keep it stopped until old claims, holds and revisions reconcile. Missing/unknown guard, clock, scope or predicate fails closed. Time passage alone is not a guard mutation; Q07-C must qualify expiry at claim boundary. No live implementation admitted.

### Command dispositions and serialization
Admission: validate authority and all capacity pools, acquire exclusion holds, issue permit and reservation in one conditional transaction. Claim: recheck all applicable predicates, ownership and freshness, transition permit once and insert unique intent plus operation/audit. Invalidation: authorized owner writes authoritative revision plus common guard(s), operation/audit atomically. Release unused: conditional fence against claim plus authoritative proof no committed claim or possible effect. Settlement: verified outcome, stable operation identity, measured usage and safe hold release; unknown exposure stays held. Stop/resume: use scope guard and monotonic epoch, stop does not cancel prior claims; resume requires explicit owner authority and reconciled scope. Every command uses a deterministic canonical key order and scoped idempotency digest. Conflict/changed revision denies or defers and requires fresh evaluation; ambiguous commit prohibits invocation and release until authoritative lookup; duplicate matching operation returns prior disposition, never fresh invocation authority. No provider invocation inside transaction or driver retry callback. Required audit failure prevents new claim. Exact MongoDB role, clock and driver qualification remain open.

## Q07-C — Time and claim linearization contract (proposed)
Use UTC absolute validity intervals [not_before, expires_at), with exclusive expiry. Derive effective validity as the intersection of permit, task lease/deadline, required approval, evidence/recommendation, credential and capability validity, and applicable resource-window constraints. Missing required bounds or incompatible intervals deny. Do not use agent clocks, browser time, TTL deletion, MongoDB logical timestamps or wall-clock samples alone as proof of current authorization. A qualified authority-time source must supply a conservative interval [L,U] containing actual UTC time, a freshness bound and a health/generation identifier. Local monotonic elapsed time is only for bounded durations, not absolute authorization. Source, uncertainty limits, drift and failover behavior remain unqualified.

### Conservative admission and claim proof
At each new transaction attempt, resolve applicable time-dependent predicates and GF-12 health generation. Require L >= effective not_before and U + B_commit < effective expires_at, where B_commit is a qualified upper bound from the time observation to the latest possible successful commit linearization. Include clock uncertainty growth, sampling age, transaction work, network delay, server scheduling, failover and commit behavior in the proof. The bound must cover actual possible commit, not merely caller timeout or expected latency; a configured driver timeout or transaction lifetime alone is not proof. If a hard commit bound cannot be established, require a separately qualified atomic expiry-enforcement mechanism at the database linearization boundary; otherwise deny time-bounded claims. No numerical defaults adopted. Admission alone never proves claim freshness. Retry a definitely aborted transaction only with renewed predicates, time proof and guard reads/writes; never carry a prior time sample across retries. Expiry materialization is conditional and cannot erase an earlier committed claim or release unresolved holds.

### Acknowledgement and invocation boundary
A fresh claim is an invocation-specific capability of the assigned live gateway attempt, not a reusable database status. Bind attempt identity, process generation, permit/operation IDs, digest, fencing token and one-shot invocation disposition. Only the original uninterrupted attempt receiving a qualified successful commit acknowledgement for its own newly performed claim may consume that in-memory authorization once. No duplicate result, recovered process, status lookup or unknown acknowledgement may recreate it. A claim whose commit acknowledgement has entered uncertainty remains non-invocable even if later reconciliation proves commit. Bound acknowledgement age and claim-to-send interval independently; if acknowledgement is too late, clock health fails, local deadline expires or the attempt is interrupted, do not send; reconcile the durable claim and hold exposure until safe disposition. The send-age rule is an additional restriction, not a guarantee that a later stop cannot race a previously committed claim. Exact thresholds and transport single-attempt semantics are unqualified. Provider-side retry/redelivery is prohibited unless separately governed and qualified; Q07-D specifies the recovery contract.

| Transaction observation | Allowed action |
|---|---|
| Definitely aborted before commit | Bounded new transaction attempt with renewed authority/time checks and stable logical operation identity |
| Fresh confirmed commit in original attempt | Invoke at most once only if all invocation-specific freshness conditions hold |
| Unknown commit acknowledgement | No invocation or release; qualified commit-status resolution or reconciliation using original operation identity |
| Previously committed or duplicate result | Return authoritative state only; no invocation |
| Commit status cannot be established | Keep affected exposure held and escalate; no new conflicting effect |
| Expiry, unhealthy clock or deadline exceeded | Deny new claim; preserve earlier committed claims and reconcile |

A qualified driver may resolve the same transaction commit without re-executing its body; once acknowledgement is classified unknown for an effectful claim, later success is recovery evidence only. A missing record from an unqualified read is not proof of abort. Before any replacement, establish authoritative disposition and satisfy provider recovery rules, new admission and fresh claim. No provider I/O in a transaction body or retry callback. Acceptance maps AC-001.01/.02/.03, AC-003.01, AC-008.01 and AC-011.02; deterministic cases require exact-boundary expiry, clock skew/backward step, stale time sample, prolonged commit, stepdown, lost acknowledgement, duplicate response, restart and delayed send. All NOT_RUN.

## Q07-F — Restore generation continuity
The proposed independent issuance/upper-bound protocol in [disaster recovery](../V19-recovery-and-resilience/DISASTER_RECOVERY.md) must cover every potentially usable epoch, task fence and replay-sensitive revision; durability in a restored database alone is insufficient. Before use, generation issuance requires independently durable upper-bound coverage; on restore prove old allocator closure and allocate beyond all potentially issued values while stopped. Unknown independent evidence or incomplete scope/history blocks rearm. Exact protocol and failure domain not qualified. AC-008.02 NOT_RUN.

## Q07-H — Canonical operation disposition axes (proposed)
Durable command evidence: COMMITTED only when an authoritative committed operation record is established; ABORTED only from qualified definitive abort evidence (not a missing record); NOT_ESTABLISHED denotes lack of authoritative disposition, not a persisted transaction state. Caller observation: PENDING, CONFIRMED_COMMIT, CONFIRMED_ABORT or UNKNOWN_ACK, correlated to exact attempt/session and observation source. Reconciliation: NOT_REQUIRED, REQUIRED, IN_PROGRESS, RESOLVED or ESCALATED, separately recorded. External outcome is independently classified by V19-05. These are proposed logical values, not deployed schemas. A command commit can coexist with UNKNOWN_ACK; reconciliation does not rewrite historical observation or recreate fresh claim authority. No COMMITTED/ABORTED result inferred from timeout or absent unqualified read. Coordinator is sole authoritative runtime writer; gateway submits scoped commands. AC-001.02, AC-007.02, AC-008.01 NOT_RUN.
