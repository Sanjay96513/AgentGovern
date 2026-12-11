# Circuit breaker — V19-06

Status: PROPOSED. GOV-002/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Per qualified provider/capability scope, track eligible transient failures in explicit window and approved thresholds. CLOSED permits normal admission; OPEN defers new affected local claims via the applicable shared guard when breaker eligibility is a required predicate; previously committed claims remain in-flight; HALF_OPEN permits bounded authorized probes only. Breaker never overrides policy, stop state, capacity or idempotency. Distinguish provider health probe from replay of business effect. Thresholds remain unqualified.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
Persist or reconstruct breaker state conservatively after restart; unauthorized probe denied; unresolved effects continue reconciliation independently.

## Acceptance
Concurrent probes, provider recovery, stop-active and restart scenarios; no automatic authority rearm. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
