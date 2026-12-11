# Routing specification — V17-03

Status: PROPOSED. GOV-010/011. Runtime acceptance NOT_RUN.

## L · W — UI contract
Proposed routes /projects/:projectId/overview, /resources, /policies, /agents, /approvals/:approvalId, /audit, /recovery under project prefix. Route guards improve UX only; server enforces access. Reject mismatched project/object scope; deep links re-fetch authority and state. Navigation never triggers mutation.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
Invalid or unauthorized route shows scoped safe error; clear previous project data on switch.

## Acceptance
Deep-link unauthorized access and cross-project navigation do not expose cached data. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
