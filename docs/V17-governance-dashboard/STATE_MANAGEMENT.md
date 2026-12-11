# State management — V17-04

Status: PROPOSED. GOV-007/010/011. Runtime acceptance NOT_RUN.

## L · W — UI contract
Use authenticated session/tenant/project-keyed typed state, immutable view snapshots and separate pending command records keyed by operation ID. Server revision and event sequence drive freshness; discard older responses and responses from obsolete session/project generations, detect gaps and re-fetch. Track local command commit disposition separately from remote outcome; duplicate/recovered claim never appears as fresh authority. No optimistic success for approvals, kill switch or dispatch. Angular signals are a proposed choice; transport/version qualification pending.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
On reconnect reconcile pending commands by operation ID; clear scoped data on logout/project change; stale views disable effect-authorizing mutations; emergency stop must have a separately authenticated, scoped path independent of a fresh projection, with explicit unknown status until authoritative acknowledgement or reconciliation. Stop uses the server-resolved current guard revision, not cached expected_revision; authenticate and confirm exact scope. Never treat stale UI, network success or unknown acknowledgement as confirmed containment. Resume requires fresh authoritative state and explicit owner approval.

## Acceptance
Out-of-order responses, duplicate events, dropped connection and project switch tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
