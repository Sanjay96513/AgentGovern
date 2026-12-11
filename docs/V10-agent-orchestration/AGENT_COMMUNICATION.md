# Agent communication — V10-05

Status: PROPOSED. GOV-004/006/010. Runtime acceptance NOT_RUN.

## L · W — Contract
Typed messages include message ID, tenant/project, authenticated sender, intended receiver, task/round, schema version, correlation ID, expiry, payload digest and provenance. Content untrusted; messages cannot confer authority. Evidence round isolation prevents premature peer conclusions. Deduplicate and validate scope.

## P · S · SM · D
Orchestration adapter outside governance authority boundary; proposed API hosts registry and coordination. Adapter submits task → registry validates principal → scheduler claims eligible task → admission issues scoped permit → isolated gateway revalidates and dispatches → result reconciled. Orchestration owns graph and routing metadata; coordination owns lease, policy owns authority, gateway owns effect intent/outcome. Task transitions follow canonical V05 lifecycle; adapter checkpoints never override it. See [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R — Recovery
Durable pending delivery or explicit expiry; no inference of successful execution from delivery acknowledgement.

## Acceptance
Spoofed, cross-tenant, replayed and premature observation messages rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
