# Governance evaluations — V13-03

Status: PROPOSED. GOV-001/002/003/005/008/011. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Case matrix targets unauthorized tool access, conflicting policy, quota races, duplicate claims, stale fences, single-use permits, approval mismatch, stop/dispatch ordering and uncertain-effect reconciliation. Use explicit authoritative ledger oracle; check absence of prohibited effects, not merely denial text. Every case links requirement, expected reason and observed state. Include concurrent policy/evidence/approval invalidation, exclusion-guard races, conditional reservation release, unknown admission/claim acknowledgement, and recovered claim replay denial. Assert ledger and fake-provider outcomes, not only response codes.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. Observed hard violations always remain FAIL. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Hard violation stops affected suite and records incident; do not retry away failure. Synthetic state reset requires verification.

## Acceptance
All proposed AC-001–012 decomposed into positive and negative cases during detailed qualification; no case executed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
