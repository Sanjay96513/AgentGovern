# Reason codes — V16-03

Status: PROPOSED. GOV-001/005/008. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Stable machine-readable namespace: AUTH_REQUIRED, SCOPE_DENIED, POLICY_DENIED, POLICY_CONFLICT, APPROVAL_REQUIRED, EVIDENCE_STALE, CAPACITY_EXHAUSTED, FENCE_STALE, PERMIT_EXPIRED, PERMIT_REVOKED, STOP_ACTIVE, DIGEST_MISMATCH, REVISION_CONFLICT, DEPENDENCY_UNAVAILABLE, COMMIT_UNKNOWN, EFFECT_UNKNOWN, RETRY_EXHAUSTED, EXCLUSION_HELD, CLAIM_NOT_FRESH, GUARD_REVISION_STALE, RECOMMENDATION_STALE, CLOCK_UNCERTAIN, RESOURCE_OVERRUN. EXCLUSION_HELD defers conflicting work; CLAIM_NOT_FRESH prohibits invocation; COMMIT_UNKNOWN and EFFECT_UNKNOWN require distinct reconciliation paths. No reason code alone grants retry authority. Each code has severity, safe public explanation, retry class and recovery action; internal details redacted. Unknown codes default nonretryable until understood.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation state is distinct from task, permit and remote effect lifecycle. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
Preserve original cause and correlation; never replace uncertainty with generic success or failure. Version reason taxonomy without silent semantic changes.

## Acceptance
Every denial and uncertainty case returns stable typed reason; public responses leak no secrets. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
