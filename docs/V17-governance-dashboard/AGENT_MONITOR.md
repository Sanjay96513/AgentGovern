# Agent monitor — V17-07

Status: PROPOSED. GOV-003/007/010. Runtime acceptance NOT_RUN.

## L · W — UI contract
Show registered principals, eligibility, assigned obligation, task state, lease deadline, fence, current permit status, resource consumption, outstanding exclusion holds, local claim state and outstanding intents and last verified outcome. Distinguish durable claim from remote invocation, heartbeat from successful execution and agent-reported result from independently verified result. Scoped views redact sensitive data.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
Stale heartbeat triggers status unknown, not failure or automatic reassignment; authorized recovery uses ledger.

## Acceptance
Late heartbeat and stale generation cannot produce false active ownership; tenant isolation verified. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
