# Prompt specification — V14-04

Status: PROPOSED. GOV-001/004/006. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Versioned prompt contract includes role, task objective, allowed observations, output schema, uncertainty reporting, tool-request format and explicit non-authority boundary. Model outputs are proposals, not execution permits. No requirement to disclose private reasoning; request concise evidence and rationale. Validate structured output before use. Prompt and model versions included in trial manifest.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
Invalid output receives bounded repair attempt or defer; no unbounded retry or permissive parsing of capability requests.

## Acceptance
Malformed output, instruction conflict and fabricated tool result rejected; policy engine remains independent of prompt compliance. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
