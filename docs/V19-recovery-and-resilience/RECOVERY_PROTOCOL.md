# Recovery protocol — V19-01

Status: PROPOSED. GOV-003/007/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Classify incidents by authority availability, local transaction disposition and external effect certainty. Identify affected scope and request authorized containment through applicable shared guards; confirm durable stop disposition or mark containment uncertain and escalate; block replacement effectful execution while containment is unconfirmed. retain previously committed claims as in-flight. Preserve resource reservations and exclusion holds until safe authoritative disposition. Then identify operation IDs and current scope, acquire separately authorized recovery ownership, inspect authoritative ledgers and provider evidence. Settle known outcomes conditionally; retain unknown exposure and escalate. Recovery permission never grants new business effects.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation, exclusion holds and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
Bound recovery attempts, preserve original operation and evidence, and require approved re-admission before resumed execution.

## Acceptance
Crash at each admission, claim, invocation and settlement boundary; no duplicate external effect or premature release. NOT_RUN.

```mermaid
flowchart TD
 A[Incident detected] --> B[Contain and fence]
 B --> C[Inspect authoritative records]
 C --> D{External outcome known}
 D -->|Yes| E[Conditional settlement]
 D -->|No| F[Hold and reconcile]
 F --> G{Resolved within bounds}
 G -->|Yes| E
 G -->|No| H[Escalate]
 E --> I[Authorized readmission review]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
