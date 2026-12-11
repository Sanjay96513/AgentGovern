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

Q07-D: distinguish verified usage from unresolved liability. Record partial measured usage monotonically with stable component/settlement operation IDs and avoid double counting; retain sufficient unresolved exposure and exclusion holds, never treating partial observation as terminal settlement. Release unused only with conditional fencing and authoritative safe disposition. Terminal no-effect may still consume resources; account actual usage. Unknown settlement acknowledgement requires original operation reconciliation before replacement or release. Under initial conservative profile no replacement reservation/claim is permitted for unresolved business effect; any future atomic exposure-transfer continuity design requires separate approval and proof. See [uncertain execution](../V19-recovery-and-resilience/UNCERTAIN_EXECUTION.md). AC-002.02/.03 and AC-007.01 NOT_RUN.
