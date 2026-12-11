# Resource dashboard — V17-05

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W — UI contract
Display each applicable budget scope, unit, window, limit, committed usage, reserved, uncertain exposure and remaining admissible capacity, without double-counting uncertainty already included in held reservation. Show shared account and parent cap constraints, reset time only if known, freshness and ledger revision. Never combine incompatible units. Display authoritative overrun and blocked admission, outstanding exclusion holds and unresolved settlement separately; never infer available capacity from expired holds. Budget adjustment requires explicit scoped approval and revision checks.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
Unavailable or inconsistent ledger displays unknown and blocks adjustment based on stale data.

## Acceptance
Concurrent budget update and uncertain exposure remain visible; totals reconcile with authoritative ledger. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
