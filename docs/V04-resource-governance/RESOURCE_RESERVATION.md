# Atomic resource reservation — V04-06

Status: PROPOSED. GOV-002/008. Runtime acceptance NOT_RUN.

## L · W
Reservation key tenant/project/task/attempt plus idempotency key; state HELD → CONSUMED or RELEASED; UNCERTAIN retains exposure. Conditional transaction checks all ledgers and persists reservation/audit. Duplicate requests return same compatible result; mismatched digest denied.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Release unused capacity only after an atomic conditional transition that prevents any new claim on the reservation and proves no claim committed or establishes authoritative final usage. Lease expiry, absent provider response or elapsed TTL alone is insufficient. Reconcile partial usage and unknown commits first; hold unknown exposure. Settlement records stable operation ID, measured usage, unused remainder and terminal disposition exactly once locally. If actual usage exceeds the reserved bound, record full usage, block further admission and escalate; never hide the overrun.

## Acceptance
Duplicate, concurrent, partial settlement and lost commit acknowledgement preserve accounting. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
