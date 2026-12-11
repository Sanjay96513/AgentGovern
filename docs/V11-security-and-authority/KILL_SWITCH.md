# Kill switch — V11-08

Status: PROPOSED. GOV-001/008/011. Runtime acceptance NOT_RUN.

## L · W — Contract
Scoped emergency stop owned by authorized human/service; state ACTIVE → STOPPED → RECOVERY_REVIEW → ACTIVE via explicit approved rearm. Monotonic stop generation checked at permit issuance and dispatch intent. Stop denies new effects and fences queued permits; preserve read-only recovery channel and audit. Physical provider cancellation is separate and cannot be guaranteed.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
On uncertain stop state fail closed. Reconcile in-flight requests and reserved resources before approved rearm; never reset automatically after restart.

## Acceptance
Concurrent stop/dispatch race documented and tested at linearization boundary; stale permits denied; in-flight effects reconciled. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
