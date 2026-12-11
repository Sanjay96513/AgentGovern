# Logical architecture — V01-02
Status PROPOSED; GOV-006/012; NOT_RUN.

```mermaid
flowchart LR
 A[Adapter] --> B[Admission facade]
 B --> C[Policy evaluator]
 B --> D[Ownership resources]
 B --> E[Evidence verifier]
 B --> F[Permit issuer]
 F --> G[Gateway]
 G --> H[Provider adapter]
 G --> I[Audit recovery]
```

L: domain adapters depend on public contracts, not persistence; application services use narrow ports; policy evaluation pure given snapshot and input; effects only through gateway. P/W/S/SM/D/R canonical in [system design](SYSTEM_DESIGN.md). Acceptance: two domain adapters use identical admission semantics; bypass denied.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
