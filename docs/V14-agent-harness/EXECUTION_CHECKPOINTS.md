# Execution checkpoints — V14-08

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Checkpoint records task/run ID, manifest and graph version, completed verified steps, evidence refs, current fence, resource disposition and outstanding operation IDs. Conditional version writes; checkpoint is orchestration aid, not authority for external outcome. Resume checks current policy, ownership, permits, required evidence/approval revisions, reservations, exclusion guards and provider state before next step. No checkpoint or recovered claim grants invocation authority. Reconcile outstanding operations before any conflicting new attempt.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
Corrupt checkpoint recover from authoritative durable task/intent records or escalate. Uncertain operation blocks replay; new generation cannot reuse stale permit.

## Acceptance
Crash before/after intent, duplicate checkpoint, changed policy and stale ownership tests preserve safe resume. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
