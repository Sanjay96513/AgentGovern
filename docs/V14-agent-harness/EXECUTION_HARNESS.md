# Execution harness — V14-02

Status: PROPOSED. GOV-001/008. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Validate task and manifest, claim ownership, request admission, execute bounded steps, verify tool responses and checkpoint safe progress. Distinguish read-only steps from effectful dispatch. Proposed execution states READY, RUNNING, WAITING, STOPPED, UNCERTAIN, VERIFIED, ESCALATED; task and permit lifecycles remain authoritative in their own modules. No direct provider credentials.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
Crash recovery consults durable intent and outcome; prior checkpoints cannot authorize execution. Missing state fails closed.

## Acceptance
Step/time budget exhaustion, duplicate resume and stale fence tests; no bypass of gateway. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
