# Human approval — V11-07

Status: PROPOSED. GOV-011. Runtime acceptance NOT_RUN.

## L · W — Contract
Approval request binds authenticated owner/reviewer, exact scope and digest, task, capability, target, risk, resource ceiling, expiry, policy version and decision rationale. Separation of duties where required; approve/deny/defer recorded durably. Approval is an input to admission, not direct permission to dispatch. Implementation G04 separately requires exact scope, budget, environment and rollback.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
Expired, changed or revoked approval returns to review; unresolved high-impact action remains blocked. Durable pending record on notification failure.

## Acceptance
Self-approval where prohibited, stale digest, wrong owner and expired approval rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
