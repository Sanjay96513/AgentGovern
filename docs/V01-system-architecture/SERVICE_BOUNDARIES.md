# Service boundaries — V01-04
Status PROPOSED; GOV-006/012; NOT_RUN.
| Boundary | Owns | Excludes |
|---|---|---|
| Admission | Decision and permit | Domain decisions |
| Policy | Constitution and policy snapshots | Provider credentials |
| Coordination | Lease fence budget | External outcome claims |
| Gateway | Intent dispatch outcome | Policy edits |
| Evidence | Provenance and contradictions | Execution authority |
| Audit recovery | Correlation reconciliation | Unverified success |
| Domain adapter | Intent translation business state | Governance override |
W/S: adapter requests admission; gateway revalidates before effect; versioned tenant-scoped messages and idempotent handlers. No direct agent writes. P/SM/R and canonical L/D in [system design](SYSTEM_DESIGN.md). Acceptance: dependency, compatibility and cross-tenant tests.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
