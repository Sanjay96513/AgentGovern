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
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Transaction coordinator executes only authenticated, scoped commands with explicit owner-approved mutation sets and expected versions. Admission command may issue permit and reserve capacity; gateway claim command may conditionally transition permit and insert intent; settlement command may update outcome and reservation. Coordinator cannot invent grants, change policy or issue effects. See [data ownership](DATA_OWNERSHIP.md). Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Local operation states PENDING/COMMITTED/UNKNOWN/RECONCILED are distinct from external effects. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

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
