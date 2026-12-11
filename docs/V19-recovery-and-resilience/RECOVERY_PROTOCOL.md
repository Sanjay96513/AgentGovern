# Recovery protocol — V19-01

Status: PROPOSED. GOV-003/007/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Classify incidents by authority availability, local transaction disposition and external effect certainty. Identify affected scope and request authorized containment through applicable shared guards; confirm durable stop disposition or mark containment uncertain and escalate; block replacement effectful execution while containment is unconfirmed. Retain previously committed claims as in-flight. Preserve resource reservations and exclusion holds until safe authoritative disposition. Then identify operation IDs and current scope, acquire separately authorized recovery ownership, inspect authoritative ledgers and provider evidence. Settle known outcomes conditionally; retain unknown exposure and escalate. Recovery permission never grants new business effects.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation, exclusion holds and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
Bound recovery attempts, preserve original operation and evidence, and require approved re-admission before resumed execution.

## Acceptance
Crash at each admission, claim, invocation and settlement boundary; no duplicate external effect or premature release. NOT_RUN.

```mermaid
flowchart TD
 A[Incident detected] --> B{Containment confirmed}
 B -->|No| H[Hold and escalate]
 B -->|Yes| C{Local commit resolved}
 C -->|No| F[Hold and reconcile original operation]
 C -->|Yes| D{Terminal effect or safe no-effect proven}
 D -->|No| F
 D -->|Yes| E[Conditional settlement]
 E --> J{Settlement confirmed}
 J -->|No| F
 J -->|Yes| I[Close or review distinct eligible intent]
 F --> G{Resolved within bounds}
 G -->|Yes| C
 G -->|No| H
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

Q07-D: containment uncertainty blocks replacement execution; classify local commit before remote effect, then settlement acknowledgement. Authoritative proof of no possible claim/send may avoid provider query; absence of provider status is not proof. Preserve business effect and operation identities, guard revisions, holds and usage through escalation. No retry solely on provider idempotency while original effect remains unresolved under initial conservative profile. Terminal complete effect returns prior result; residual work or definitive no-effect retry requires separately authorized fresh admission. See [uncertain execution](UNCERTAIN_EXECUTION.md). AC-007.01 and AC-008.01 NOT_RUN.
