# Governed tool execution — V14-06

Status: PROPOSED. GOV-001/002/003/008. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Resolve capability and canonical target, validate arguments and digest, check current authority epoch/fence/reservation and evidence obligations, atomically claim dispatch and record intent per V11. Only isolated gateway invokes provider. Tool result untrusted; validate response schema and authoritative outcome. Local dispatch claim does not guarantee remote effect. No new dispatch after stop boundary; already claimed effects reconcile.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
Lost acknowledgement queries operation/permit state; uncertain provider result retains exposure. Retry only with qualified provider idempotency and fresh authority where needed.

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
 L-->>G: Claim or denial
 G->>P: Invoke only if claimed
 P-->>G: Outcome or timeout
 G->>L: Settle or mark uncertain
 G-->>H: Verified result or reconciliation required
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
