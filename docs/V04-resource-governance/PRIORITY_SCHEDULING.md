# Priority scheduling — V04-07

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W
Authorized priority classes and separate emergency pool. Queue by class then age and stable ID; apply bounded aging and per-scope fairness. No priority escalation by agent prompt. Scheduler cannot bypass admission.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Expired queued request removed with reason; overload defers low priority and protects recovery capacity.

## Acceptance
Critical task receives eligible capacity without allowing unauthorized reserve borrowing. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
