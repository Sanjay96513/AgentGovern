# Constitution validation — V02-06
Status PROPOSED; GOV-001/011. NOT_RUN.

```mermaid
flowchart TD
 A[Candidate] --> B[Schema scope]
 B --> C[Authority provenance]
 C --> D[Conflict invariants]
 D --> E[Independent review]
 E --> F{Owner approval}
 F -->|No| G[Reject or defer]
 F -->|Yes| H[Eligible for activation]
```

Validate unique IDs, supported schema, scope containment, expiry, delegation monotonicity, deny precedence, non-waivable invariants and policy compatibility. Unknown rule types fail closed. Approval does not activate.
L/P/W/S/SM/D/R: deterministic validator; authority service owns snapshots and audit; lifecycle in [amendment](CONSTITUTION_AMENDMENT.md); dispatch recovery in [system design](../V01-system-architecture/SYSTEM_DESIGN.md).
Cases CV-01 malformed snapshot; CV-02 privilege expansion; CV-03 conflicting constraint; CV-04 revoked snapshot; CV-05 missing review; CV-06 uncertain activation. Expected denial or reconciliation; all NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
