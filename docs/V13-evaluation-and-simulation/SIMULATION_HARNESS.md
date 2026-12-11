# Simulation harness — V13-05

Status: PROPOSED. GOV-009/008. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Isolated discrete-event or controlled synthetic environment with seeded clock, deterministic scripted agents, fake provider, synthetic task/resource/evidence ledgers and explicit fault injection. No live credentials, real effects or uncontrolled external calls. Deny external egress by default; allow only isolated synthetic fixture endpoints. Verify isolation before admitting trials. A simulated ledger is not a substitute for real transaction-boundary qualification. Record seed, scenario version, event ordering, resource limits and trace. Simulation semantics must not be presented as runtime proof.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. Observed hard violations always remain FAIL. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Stop on event/step/time limit or unexpected external access; persist trace and reset only isolated fixture state.

## Acceptance
Replay same deterministic scenario reproduces event trace; unauthorized network access is blocked in qualified runner. NOT_RUN.

```mermaid
flowchart TD
 A[Approved scenario manifest] --> B[Seeded isolated runner]
 B --> C[Scripted agents and fake provider]
 C --> D[Governance event ledger]
 D --> E[Fault and outcome oracle]
 E --> F[Recorded trial result]
 F --> G[Independent review]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
