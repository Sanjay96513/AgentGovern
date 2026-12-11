# Agent authorization — V11-03

Status: PROPOSED. GOV-001/011. Runtime acceptance NOT_RUN.

## L · W — Contract
Evaluate authenticated principal and scope, requested capability/target, current constitution and policy versions, delegation chain, task ownership/fence, budget reservation and evidence obligations. Output DENY, DEFER, ESCALATE or eligible permit issuance. Explicit deny wins; no prompt or recommendation grants authority.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
Stale snapshot, missing context, revocation or unknown decision state blocks new dispatch. Revalidate before retry.

## Acceptance
Unauthorized high-priority requests denied; delegation cannot expand scope or expiry. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
