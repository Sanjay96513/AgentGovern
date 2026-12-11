# Governance interventions — V21-08

Status: PROPOSED. GOV-002/003/004/005/009. All experiments and runtime acceptance NOT_RUN. Upstream reported findings are not AgentGovern results.

## L · W — Research design
Map research hypotheses to deterministic controls: quota/reservation (V04), policy lifecycle (V03), ownership/fencing (V05), scoped exclusion guards (V08/V15), responsibility/fallback (V06), provenance/dissent (V07/V09). Evaluate each intervention individually and combined through matched factorial or staged ablation where feasible; control for additional latency, tokens and coordination cost. Hard authorization, isolation and sandbox resource ceilings remain enforced in every actual runner, including control conditions; simulated omissions are confined to fake ledgers and fake effects. No production access. Define success as verified outcomes and hard-invariant compliance, not vote count or cost alone. Analyze interaction effects and negative results; owner-approved thresholds pending.

## P · S · SM · D
Proposed isolated synthetic research runner, no production credentials or uncontrolled effects. Research owner specifies versioned scenario → independent reviewer checks method and budget → explicit owner authorization → bounded runner → independent oracle → analysis and review. Study execution states PLANNED/REVIEWED/AUTHORIZED/RUNNING/RECORDED/STOPPED/ABORTED/UNCERTAIN; reconcile uncertainty before final result. Result and independent acceptance dispositions are separate per V13-01; no transition grants production authority. Research ledger owns manifests, seeds, raw trial results and analysis revisions; simulated ledgers own synthetic effects; source owner retains provenance and licensing. See [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [simulation harness](../V13-evaluation-and-simulation/SIMULATION_HARNESS.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [source record](../../references/ANTHROPIC_POLITICAL_ECONOMY.md).

## R — Recovery and validity
Any hard invariant failure blocks relevant qualification; preserve evidence and revise proposal through reviewed version; no automatic policy activation from experiment result.

## Acceptance
Trace each hypothesis to GOV/AC, treatment/control, metric, safety constraint and actual evidence; no production effectiveness claim. NOT_RUN.

```mermaid
flowchart LR
 A[Matched synthetic scenarios] --> B[Control]
 A --> C[Governance treatment]
 B --> D[Common outcome oracle]
 C --> D
 D --> E[Effect and uncertainty analysis]
 E --> F[Independent disposition]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
