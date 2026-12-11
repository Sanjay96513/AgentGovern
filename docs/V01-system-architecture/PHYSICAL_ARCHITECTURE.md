# Physical architecture — V01-03
Status PROPOSED; GOV-006/010; NOT_RUN.

```mermaid
flowchart LR
 A[Agent process no secrets] --> B[API]
 B --> K[Scoped transaction coordinator]
 K --> C[(MongoDB replica set candidate)]
 B --> D[Gateway worker scoped secrets]
 D --> E[Allowlisted provider]
 D --> K
 F[Owner UI] --> B
```

P: TLS, authenticated service identities, restricted egress, gateway-only provider credentials; coordinator-only authoritative runtime database write credentials; API and gateway use scoped commands, not direct database writes. Separate process is a credential boundary, not a commitment to microservices. Topology, durability, backup, capacity and cost TBD. Fail closed when authoritative state unavailable. L/W/S/SM/D/R in [system design](SYSTEM_DESIGN.md). Acceptance: network isolation, secret non-exposure, failover and restart tests.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
