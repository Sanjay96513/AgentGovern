# Research method — V21-01

Status: PROPOSED. GOV-009/011. All experiments and runtime acceptance NOT_RUN. Upstream reported findings are not AgentGovern results.

## L · W — Research design
Separate three tracks: upstream replication, synthetic governance invariant tests and domain transfer experiments. Primary source: [Anthropic research](https://www.anthropic.com/research/multi-agent-governance), [research artifact](https://github.com/anthropics/multi-agent-political-economy), checked 2026-12-11; exact upstream revision and dependency qualification pending. Pre-register unit of analysis (team/run), hypothesis, control/treatment, matched workload, seeds, model/prompt versions, sample-size rationale, outcome definitions, exclusions and analysis. Use isolated synthetic providers initially; compare interventions using equal task opportunity and resource caps. Report effect size, uncertainty, failures and limitations; no extrapolation to production.

## P · S · SM · D
Proposed isolated synthetic research runner, no production credentials or uncontrolled effects. Research owner specifies versioned scenario → reviewer checks method and budget → explicit authorization → bounded runner → independent oracle → analysis and review. Study state PLANNED/REVIEWED/AUTHORIZED/RUNNING/RECORDED/INCONCLUSIVE/ACCEPTED or REJECTED; no transition grants production authority. Research ledger owns manifests, seeds, raw trial results and analysis revisions; simulated ledgers own synthetic effects; source owner retains provenance and licensing. See [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [simulation harness](../V13-evaluation-and-simulation/SIMULATION_HARNESS.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [source record](../../references/ANTHROPIC_POLITICAL_ECONOMY.md).

## R — Recovery and validity
Stop on unauthorized external access, resource ceiling, invalid fixture or protocol deviation; retain run manifest and negative evidence.

## Acceptance
Independent reviewer can reconstruct protocol, distinguish replication from adaptation and audit all denominators. NOT_RUN.

```mermaid
flowchart TD
 A[Source and hypothesis] --> B[Preregister protocol]
 B --> C{Explicit study approval}
 C -->|No| D[Remain planned]
 C -->|Yes| E[Isolated bounded trials]
 E --> F[Independent oracle]
 F --> G[Analysis and limitations]
 G --> H[Independent review]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
