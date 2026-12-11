# Policy dashboard — V17-06

Status: PROPOSED. GOV-005/011. Runtime acceptance NOT_RUN.

## L · W — UI contract
Display active constitution/policy versions, candidate diffs, scope, conflict findings, approval history and retirement dependencies. Propose, review, approve and activate are separate actions, each with authority checks. No agent-generated rule auto-activation. Expose reason codes and unresolved conflicts.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
Stale candidate digest or base revision forces refresh and review; preserve prior active version unless revoked.

## Acceptance
Concurrent activation, unauthorized edit and unresolved conflict cases. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
