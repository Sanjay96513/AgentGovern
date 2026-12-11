# LangGraph adapter — V10-07

Status: PROPOSED. GOV-006/001/008. Runtime acceptance NOT_RUN.

## L · W
Proposed graph adapter maps node execution to authorized task attempts; graph state/checkpoint references correlate to durable governance ledger. Conditional edge decisions are proposals until policy and dependency validation. Interrupt/resume and tool nodes must revalidate permit, current fence and budget; checkpoint is not authority. Exact version/API and interception semantics pending.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
Do not replay effectful node solely because checkpoint missing; reconcile durable intent/provider outcome first.

## Acceptance
Pinned version qualification, resume/replay, direct-tool bypass and checkpoint consistency tests required. No dependency installed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
