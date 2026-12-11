# Approval center — V17-08

Status: PROPOSED. GOV-001/011. Runtime acceptance NOT_RUN.

## L · W — UI contract
Queue scoped approval requests with authenticated requester, exact operation, canonical digest, policy version, evidence, risk, budget, expiry and permitted disposition. Require explicit approve/deny/defer and rationale where policy requires; confirmation repeats effect scope. Separate implementation authorization from runtime operation approval. Approval never directly dispatches. Kill switch command shows scope and in-flight reconciliation warning; rearm requires explicit owner authorization, authoritative reconciliation disposition and new epoch. Display stop command acknowledgement separately from remote cancellation, which is not guaranteed. A stale projection must not disable an otherwise authorized emergency stop; the server resolves current scope and guards. Unknown acknowledgement is shown as unconfirmed containment, with operation lookup and escalation.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
Lost response remains pending or uncertain; query operation state; stale digest or expired request disables decision until refreshed.

## Acceptance
Wrong role, expired approval, changed digest and duplicate submit tests; no optimistic success. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
