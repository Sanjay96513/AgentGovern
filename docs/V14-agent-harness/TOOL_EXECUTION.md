# Governed tool execution — V14-06

Status: PROPOSED. GOV-001/002/003/008. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Resolve capability and canonical target, validate arguments and digest, check current authority epoch/fence/reservation, capability and approval revisions, required recommendation/evidence revisions and applicable exclusion guards, atomically claim dispatch and record intent per V11. Only isolated gateway invokes provider. Tool result untrusted; validate response schema and authoritative outcome. Local dispatch claim does not guarantee remote effect. No new local dispatch claim may commit after the applicable stop boundary. A claim committed earlier may still reach the provider; treat it as in-flight and reconcile. Stop is not a guarantee of remote cancellation. Denied or unknown claim acknowledgements never authorize invocation; resolve unknown commits through authoritative operation lookup. A recovered committed claim does not itself authorize replay or a second invocation.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
Lost acknowledgement queries operation/permit state; uncertain provider result retains exposure. Under Q07-D, replacement requires resolved local commit and terminal no-effect proof, exclusion of delayed original send, reconciled exposure and fresh scoped admission. Provider idempotency alone cannot authorize replacement during uncertainty. Completed effects return prior result; terminal partial effects require separately authorized residual intent. A recovered claim alone never permits replay.

## Acceptance
Concurrent permit consumption, changed target, stop/dispatch race, timeout and partial outcome tests. NOT_RUN.

```mermaid
sequenceDiagram
 participant H as Harness
 participant G as Gateway
 participant L as Authority ledger
 participant P as Provider
 H->>G: Scoped permit and request
 G->>L: Conditional dispatch claim
 alt Denied or unknown claim
 L-->>G: Denial or unknown commit
 G-->>H: No invocation; reconcile if unknown
 else Fresh confirmed claim
 L-->>G: Durable claim
 G->>P: Invoke once under claim
 P-->>G: Outcome or timeout
 G->>L: Settle or mark uncertain
 G-->>H: Verified result or reconciliation required
 end
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

Q07-C: invocation requires the original uninterrupted gateway attempt's fresh confirmed claim acknowledgement, consumed at most once, with qualified acknowledgement-age and claim-to-send limits. Persisted claim, duplicate response, lost acknowledgement or recovered checkpoint never restores invocation authority. If the attempt misses its send deadline, is interrupted or clock health is uncertain, prohibit send and reconcile the committed intent; no inference of no effect from elapsed time. Driver transaction retry is not provider retry. See [time and transaction contract](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md). AC-001.01/.02 and AC-008.01 NOT_RUN.
