# Strands Agents adapter — V10-06

Status: PROPOSED. GOV-006/001. Runtime acceptance NOT_RUN.

## L · W
Proposed adapter maps framework task/run hooks, model requests and tool calls to AgentGovern envelopes and governed gateway. Register approved capability descriptors, bind framework run to task attempt and fence, mediate nested calls, and validate terminal result against authoritative state. Disable any raw tool path outside enforcement. Exact SDK version and hook coverage unverified; do not assume interception completeness.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
Adapter interruption checkpoints approved state; reconcile external calls before resumption. Unsupported hook or tool type fails closed.

## Acceptance
Qualification requires pinned SDK, negative direct-tool and nested-call tests, duplicate event and cancellation tests. No SDK installed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
