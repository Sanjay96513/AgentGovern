# Execution permits — V11-06

Status: PROPOSED. GOV-001/002/003/011. Runtime acceptance NOT_RUN.

## L · W
Permit is bounded authorization record, not general credential. Bind permit ID, authenticated principal, tenant/project/task/attempt, capability version, canonical argument and target digest, constitution/policy snapshot, required evidence/approval revision refs, required recommendation revision if applicable, fence, reservation ID, applicable scoped exclusion keys, authority epoch, issued_at, expires_at and usage limit. Atomically admit or deny across required state. Proposed single-use dispatch default; multi-use requires explicit contract. Gateway conditional dispatch claim rechecks current authoritative versions and records intent. No local atomic transaction can guarantee exactly-once remote effects.

## P · S · SM · D
Permit authority service owns permit issuance and authorized revocation; policy and authority services own versioned grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns dispatch claim transition, intent and outcome via restricted transactional commands; V15 coordinator executes cross-owner atomic commands without acquiring independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
State ISSUED → DISPATCH_CLAIMED → SETTLED or UNCERTAIN; ISSUED may expire/revoke. UNCERTAIN may become ESCALATED with unresolved exposure; authorized recovery may move ESCALATED to UNCERTAIN or SETTLED on authoritative evidence and confirmed settlement. DISPATCH_CLAIMED denotes durable local claim, not remote effect confirmation. Only a fresh confirmed claim permits its assigned gateway attempt to invoke; a denied or unknown acknowledgement never permits invocation. Recovery of a previously committed claim is not permission to replay. Claimed effects require reconciliation; expiry/revocation blocks new local dispatch claims, not recovery. Lost transaction acknowledgement resolved by permit/operation ID and authoritative read.

## Acceptance
Concurrent use, digest mismatch, expired permit, revoked epoch, stale lease and uncertain commit tests. Exact transaction and remote-provider semantics pending. NOT_RUN.

```mermaid
stateDiagram-v2
 [*] --> ISSUED
 ISSUED --> EXPIRED
 ISSUED --> REVOKED
 ISSUED --> DISPATCH_CLAIMED
 DISPATCH_CLAIMED --> SETTLED
 DISPATCH_CLAIMED --> UNCERTAIN
 UNCERTAIN --> SETTLED: authoritative outcome
 UNCERTAIN --> ESCALATED
 ESCALATED --> UNCERTAIN: authorized reconciliation
 ESCALATED --> SETTLED: confirmed settlement
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-C — Validity and single-use claim contract
Permit validity is an exclusive upper-bound interval intersected with all required dependency validity intervals. Bind the applicable guard dependency set and revisions, authoritative time generation and effective validity bounds at admission; rederive and validate at the claim boundary under [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md). A changed dependency or unqualified time proof requires denial or fresh admission; no extension by heartbeat or local timestamp. Expiry/revocation may transition only an unclaimed ISSUED permit; claimed permits retain their intent and accounting. A fresh acknowledgement belongs only to the uninterrupted assigned gateway attempt and cannot be reconstructed from a persisted claim, replayed response or recovered session. Additional send-age/deadline checks can prohibit invocation after a valid claim; then reconcile without inventing a no-effect outcome. The canonical permit lifecycle retains ESCALATED as unresolved, not successful settlement; safe later settlement requires authoritative evidence and authorized reconciliation, with holds preserved until then. Exact clock, acknowledgement and send bounds remain unqualified. AC-001.01/.02/.03 and AC-011.02 NOT_RUN.

## Q07-D — Canonical permit transition conditions
| Transition | Mandatory condition |
|---|---|
| ISSUED to DISPATCH_CLAIMED | Fresh guarded conditional claim, durable unique intent |
| ISSUED to EXPIRED or REVOKED | Conditional invalidation of unclaimed permit; release is separate safe atomic command |
| DISPATCH_CLAIMED to SETTLED | Authoritative terminal outcome and confirmed conditional accounting commit |
| DISPATCH_CLAIMED to UNCERTAIN | Outcome or settlement unresolved; preserve holds |
| UNCERTAIN to ESCALATED | Bounded reconciliation exhausted; retain exposure and original identities |
| ESCALATED to UNCERTAIN | Separately authorized recovery resumes with new evidence |
| UNCERTAIN or ESCALATED to SETTLED | Authoritative terminal disposition and confirmed conditional settlement |

SETTLED means accounting disposition is terminal, not necessarily business success; record effect outcome separately. No transition from a claimed/escalated/settled permit back to ISSUED or DISPATCH_CLAIMED. No recovery transition grants invocation authority. Unknown settlement acknowledgement does not prove committed settlement; reconcile by original operation ID before any release or replacement. A permit's durable state and caller-observed acknowledgement are separate. See [uncertain execution](../V19-recovery-and-resilience/UNCERTAIN_EXECUTION.md). AC-001.02, AC-002.02, AC-007.01 NOT_RUN.
