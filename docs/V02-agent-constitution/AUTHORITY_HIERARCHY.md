# Authority hierarchy — V02-03
Status PROPOSED; GOV-001/011. NOT_RUN.
## L/W

```mermaid
flowchart TD
 A[Legal safety and system invariants] --> B[Approved constitution]
 B --> C[Owner project policies]
 C --> D[Delegated authority]
 D --> E[Task permit]
 E --> F[Agent request]
```

Higher constraints cannot be relaxed by lower authority. Applicable explicit deny wins; unresolved ambiguity denies or escalates. Delegation cannot expand rights, expiry or budget.
## S/SM
Authenticate principal, resolve chain and snapshot, verify scope; PERMIT, DENY, DEFER or ESCALATE. Revocation fences new local dispatch claims through applicable shared authority guards; previously committed claims remain in-flight and must reconcile.
## P/D/R
Authorized service owns authority ledger; agents cannot write. Gateway validates current revocation and fence. Unavailable authority fails closed. Restore verified snapshots only with approval. [Physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md).
Acceptance: escalation, cross-project delegation, expiry, revocation and conflicts.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
