# Architecture decisions — V01-07
Status PROPOSED; GOV-006/012; NOT_RUN.
| ID | Proposed choice | Alternative | Tradeoff |
|---|---|---|---|
| ARCH-01 | Modular monolith and isolated gateway | Microservices | Lower complexity; credential boundary needed |
| ARCH-02 | MongoDB reference storage | Other transactional store | Qualify transaction topology |
| ARCH-03 | Deterministic policy | Prompt-only | Explicit contracts and reproducibility |
| ARCH-04 | Durable intent | Blind retry | Reconciliation overhead |
| ARCH-05 | Adapter ports | Framework-specific core | Portability versus adapter validation |
Canonical owner decisions in [decision log](../../planning/DECISION_LOG.md). L/P/W/S/SM/D/R consequences in [system design](SYSTEM_DESIGN.md). No choice adopted by this document.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
