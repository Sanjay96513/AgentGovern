# Context engineering — V14-03

Status: PROPOSED. GOV-001/004/010. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Assemble scoped context from approved task, policy snapshot, relevant evidence, tool descriptors and necessary memory. Label provenance, version, freshness, sensitivity and trust level. Separate instructions from untrusted retrieved content; limit token size and preserve required constraints. No cross-tenant context leakage. Context digest bound to applicable admission decisions. Eligibility-invalidating context revisions must participate in the applicable shared claim guards; context assembly is not authority.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
On missing/stale policy context or untrusted instruction conflict defer or deny; refresh context under new revision. Never let retrieved text override authority.

## Acceptance
Prompt injection, context truncation, stale evidence and cross-tenant retrieval tests; required constraints cannot disappear silently. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
