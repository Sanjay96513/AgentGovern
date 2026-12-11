# Kill switch and emergency authority — V11-08

Status: PROPOSED. GOV-001/008/011. Runtime acceptance NOT_RUN.

## L · W
Authorized scoped stop increments monotonic authority epoch and blocks new local dispatch claims and admission for affected project/capabilities. Persist stop state and audit reason. Gateway conditional dispatch claim and stop activation must share an ordering boundary; a dispatch claim committed before stop may still reach provider and is treated as in-flight, not cancelled. No guarantee of remote cancellation. Disable direct credential paths; preserve separately authorized read-only reconciliation and safe settlement. Resume requires explicit owner approval and new epoch; never silently reactivate stale permits.

## P · S · SM · D
Permit authority owns issuance and authorized revocation; authority and policy services own grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns conditional claim transition, intent and outcome; V15 coordinator executes scoped atomic commands without independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
If authority state unavailable deny new dispatch. Enumerate outstanding intents, hold uncertain exposure, reconcile, then issue authorized resume. Bound notification and recovery attempts.

## Acceptance
Race stop versus dispatch claim; reject post-stop claims and old epoch after resume; preserve in-flight accounting and audit. NOT_RUN.

```mermaid
sequenceDiagram
 participant O as Owner
 participant A as Authority ledger
 participant G as Gateway
 participant P as Provider
 O->>A: Authorized stop and increment epoch
 G->>A: Conditional dispatch claim
 A-->>G: Deny stale or stopped scope
 Note over G,P: Earlier claims remain in-flight
 G->>P: Reconcile authorized outstanding effect
 G->>A: Record disposition
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

Q07-B: stop and resume mutate the applicable SCOPE_EPOCH guard in the same authoritative transaction as state, epoch and audit; admission and claim touch every applicable ancestor/shared scope guard. Unknown stop acknowledgement is not confirmed containment. Server resolves current scoped guard for authenticated stop; resume requires fresh revision and explicit owner approval. See [guard matrix](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md). Proposed; NOT_RUN.
