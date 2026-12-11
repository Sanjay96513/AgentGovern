# Ollama and model provider adapter — V10-08

Status: PROPOSED. GOV-006/002/010. Runtime acceptance NOT_RUN.

## L · W
Normalize model request, provider/model version, context classification, maximum output, deadline and budget reservation. Route only approved models and endpoints; local inference still consumes bounded compute. Model tool-call output is an untrusted proposal. Redact secrets; prevent unauthorized remote fallback and data egress. Exact Ollama API/version and usage semantics unqualified.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
On timeout or streaming interruption settle known usage or hold uncertainty; no automatic provider switch without authorization.

## Acceptance
Model routing, token/compute ceiling, unsupported tool request and prohibited egress tests; no inference executed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
