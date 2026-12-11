# Workflow graph — V10-04

Status: PROPOSED. GOV-006/008. Runtime acceptance NOT_RUN.

## L · W
Versioned graph defines node IDs, typed inputs/outputs, required dependencies, conditional edges, termination and failure dispositions. Validate cycles unless bounded explicit loop construct approved; set step, depth, fan-out, wall-time and resource limits. Model-proposed graph remains untrusted until validated. Branch predicates use qualified outputs and deterministic rules.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
Checkpoint completed node references and workflow version; on restart re-read authoritative task state, never replay unknown effect. Graph migrations require review.

## Acceptance
Unbounded loop and missing predecessor output rejected; restarted workflow does not duplicate effectful node. NOT_RUN.

```mermaid
stateDiagram-v2
 [*] --> PROPOSED
 PROPOSED --> VALIDATED
 VALIDATED --> RUNNING
 RUNNING --> COMPLETED
 RUNNING --> BLOCKED
 RUNNING --> UNCERTAIN
 BLOCKED --> RUNNING
 UNCERTAIN --> RUNNING: reconciled and readmitted
 UNCERTAIN --> ESCALATED
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
