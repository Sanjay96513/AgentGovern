# Tool access control — V11-05

Status: PROPOSED. GOV-001/010. Runtime acceptance NOT_RUN.

## L · W — Contract
All effectful tools traverse isolated gateway with scoped credential; no direct agent egress to protected provider. Validate request digest, principal, capability, target, permit, fence, budget, expiry, revocation and kill-switch generation. Record durable dispatch intent conditionally before provider invocation. Provider-specific atomicity and time-of-check/time-of-use gap require explicit qualification.

## P · S · SM · D
Authority service owns identity, authorization snapshots, approval and revocation records; coordination owns leases and budgets; isolated gateway owns conditional permit consumption, intent and outcome. Agent submits scoped request → admission checks authority and reserves resources → permit issued → gateway revalidates current state and records intent → provider effect → reconcile. No credentials in orchestration or collective intelligence modules. Canonical request lifecycle and topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority in [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md); [fencing](../V05-task-ownership/FENCING_TOKENS.md) and [reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Exact transaction and dispatch concurrency semantics remain qualification requirements.

## R — Recovery
On dispatch uncertainty hold exposure and reconcile; never assume local revocation cancels already-sent request. Deny if state unavailable.

## Acceptance
Attempt direct bypass, mutated payload, stale fence, expired permit and missing ledger; all denied before dispatch. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
