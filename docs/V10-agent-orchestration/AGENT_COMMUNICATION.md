# Agent communication — V10-05

Status: PROPOSED. GOV-006/010. Runtime acceptance NOT_RUN.

## L · W
Envelope: tenant/project, workflow/task, sender principal, recipient role, message ID, correlation/causation IDs, schema version, type, payload reference, digest, sequence and expiry. Distinguish observation, proposal, assignment, status and escalation. Messages never confer capability; enforce sender/recipient scope and payload classification. Deduplicate at consumer.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
Durable outbox/inbox candidate; redelivery and out-of-order events use message ID, version and authoritative state. Quarantine unknown schema and unauthorized recipients.

## Acceptance
Spoofed assignment, cross-tenant message and duplicated completion do not alter authority or task state. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
