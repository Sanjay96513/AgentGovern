# Conflict resolution — V08-01

Status: PROPOSED. GOV-005. Runtime acceptance NOT_RUN.

## L · W
Classify conflicts as authority, resource, ownership, evidence or incompatible external effects. Record conflicting IDs, scope, versions and reason; block affected execution when unresolved. Apply hard constraints and policy precedence before considering scheduling alternatives. Arbitration never expands authority. Where mutual exclusion is required, admission and claim must atomically enforce an explicit scoped exclusion guard; competing operations conflict on that guard and unresolved exposure retains it. A recommendation or snapshot check alone cannot prevent concurrent incompatible effects. Exact domain exclusion keys and lifecycle require qualification.

## P · S · SM · D
Arbitration module owns versioned conflict and disposition records in governance API. Policy, task, resource and evidence services remain authoritative for their own data. Detect → classify → resolve eligible alternatives → revalidate admission or escalate. Conflict state OPEN → EVALUATING → RESOLVED or ESCALATED; changed snapshots reopen by recorded revision. Gateway does not consume arbitration as a permit. See [policy precedence](../V03-policy-governance/POLICY_PRECEDENCE.md), [ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [evidence](../V07-evidence-governance/EVIDENCE_PROTOCOL.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R
Persist unresolved conflict and affected holds; re-evaluate after authoritative change, not agent persuasion.

## Acceptance
Conflicting authorized requests cannot both proceed when mutual exclusion applies. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

Q07-B: approved capability contract derives canonical conflict keys on the server, using shared scope identity independent of requester. Acquire every required hold atomically in deterministic key order; claim conditionally touches owned holds and exclusion-policy guard. Contract/key migration must serialize on old/new keys or a common scope guard; otherwise contain scope until reconciled. Unknown effect retains hold; no expiry-only release. See [guard matrix](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md). Proposed; NOT_RUN.
