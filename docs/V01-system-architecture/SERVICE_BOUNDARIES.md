# Service boundaries — V01-04
Status PROPOSED; GOV-006/012; NOT_RUN.
| Boundary | Owns | Excludes |
|---|---|---|
| Admission and permit authority | Admission decision, permit issuance and authorized revocation | Domain decisions and provider invocation |
| Policy | Constitution and policy snapshots | Provider credentials |
| Coordination | Task lease and fence | External outcome claims |
| Resource | Budget ledger and reservations | Authority grants |
| Gateway | Conditional claim transition, intent and outcome | Policy edits and permit issuance |
| Transaction coordinator | Scoped cross-owner atomic command execution | Independent authority and arbitrary writes |
| Evidence | Provenance and contradictions | Execution authority |
| Audit recovery | Correlation reconciliation | Unverified success |
| Domain adapter | Intent translation business state | Governance override |
W/S: adapter requests admission; gateway revalidates before effect; versioned tenant-scoped messages and idempotent handlers. No direct agent writes. See [canonical data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md). P/SM/R and canonical L/D in [system design](SYSTEM_DESIGN.md). Acceptance: dependency, compatibility and cross-tenant tests.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
