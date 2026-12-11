# UI architecture — V17-02

Status: PROPOSED. GOV-006/010/011. Runtime acceptance NOT_RUN.

## L · W — UI contract
Optional Angular reference client with feature modules, typed API client, presentation components and project-scoped state. UI is not an authorization boundary; backend validates every request. No provider credentials or raw sensitive evidence in browser storage. Separate read projections from command responses, sanitize untrusted content; exact Angular version and authentication transport unqualified.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
API unavailable enters read-only stale mode with explicit stop-unavailable indication and authorized escalation path; never assume command succeeded; poll operation reference after reconnect.

## Acceptance
Role isolation, injection, logout and stale view tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
