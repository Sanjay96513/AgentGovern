# Coding agent guide — V14-05

Status: PROPOSED. GOV-001/008/011. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Domain-neutral coding workflow: inspect approved baseline, plan within authorized scope, request explicit write/test permissions, restrict paths, validate changes, report tests and stop on out-of-scope effects. Separate documentation mode from implementation mode. No hidden dependency install, network access, credential access, deployment or merge without applicable authority. Tool gateway must enforce actual limits.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
Unexpected changed files, failing invariant or uncertain command effect halts relevant workflow; preserve diff and evidence; rollback only authorized changes.

## Acceptance
Unauthorized write, dependency install and deployment denied; documentation-only run cannot mutate application code. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
