# Product requirements — V00-02

Status: PROPOSED. Product: standalone governance control plane. Users configure policy, register scoped capabilities, submit tasks, monitor resource use, inspect evidence, approve high-impact requests and reconcile effects.

## Release scope
MVP: policy, identity and permission enforcement, atomic ownership and budgets, execution permit, durable audit and safe recovery. Later: responsibility engine, independent evidence, arbitration, collective evaluations, multiple adapters and optional dashboard. No unrestricted autonomy or domain-specific business logic.

## User flow
```mermaid
flowchart TD
 A[Register project and policy] --> B[Submit governed task]
 B --> C{Admission}
 C -->|deny or defer| D[Explain decision]
 C -->|permit| E[Bounded execution]
 E --> F[Verify and reconcile]
```

## Acceptance
GOV-001–012 and AC-001–012 are initial requirements; MVP prioritizes applicable safety invariants. Usability, latency, throughput and reliability thresholds remain unqualified and require workloads. Technical P/S/SM/D/R details deferred to V01–V19; W shown above and L in TRD. No product release approved. [Traceability](../../planning/REQUIREMENT_TRACEABILITY.md).

## P01 reconciliation
MVP keeps safety prerequisites: gateway enforcement, authority, ownership, budgets, audit and safe reconciliation. Advanced evidence aggregation may follow; baseline evidence required by high-impact policy cannot be deferred. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md). Status remains PROPOSED; independent review and runtime acceptance NOT_RUN.
