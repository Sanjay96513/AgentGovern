# System design — V01-01
Status: PROPOSED. GOV-001–012. Runtime tests NOT_RUN.
## L — Logical
Admission evaluates authenticated tenant/project identity, task, capability, target, immutable policy version, ownership fence and resource reservation. Orchestration schedules; governance decides; gateway alone dispatches with scoped credentials. Domain systems own business state. LLM output is untrusted input.

```mermaid
flowchart TD
 A[Domain adapter] --> B[Admission]
 B --> C[Policy authority]
 B --> D[Ownership budget]
 B --> E[Permit]
 E --> F[Gateway]
 F --> G[Domain provider]
 F --> H[Audit recovery]
```

## P — Physical
Proposed modular monolith API plus isolated credential-bearing gateway worker; MongoDB replica-set transaction capability subject to qualification; no Redis. Separate deployment only when justified by isolation or scale.

```mermaid
flowchart LR
 A[Agent runtime] --> B[API trust zone]
 B --> C[(MongoDB)]
 B --> D[Gateway trust zone]
 D --> E[Provider]
```

## W — Workflow

```mermaid
flowchart TD
 A[Request] --> B{Eligible}
 B -->|No| C[Deny defer escalate]
 B -->|Yes| D[Reserve and permit]
 D --> E[Record intent]
 E --> F[Dispatch]
 F --> G{Known outcome}
 G -->|Yes| H[Settle]
 G -->|No| I[Reconcile]
```

## S — Sequence

```mermaid
sequenceDiagram
 participant A as Adapter
 participant G as Governance
 participant D as Ledger
 participant T as Gateway
 participant P as Provider
 A->>G: Intent and identity
 G->>D: Atomic admission
 D-->>G: Reservation and fence
 G-->>A: Scoped permit
 A->>T: Invoke with permit
 T->>D: Revalidate and record intent
 T->>P: Scoped operation
 P-->>T: Outcome or uncertainty
 T->>D: Settle or mark uncertain
```

## SM — State machine

```mermaid
stateDiagram-v2
 [*] --> RECEIVED
 RECEIVED --> DENIED
 RECEIVED --> DEFERRED
 RECEIVED --> PERMITTED
 PERMITTED --> EXPIRED
 PERMITTED --> EXECUTING
 EXECUTING --> VERIFIED
 EXECUTING --> UNCERTAIN
 UNCERTAIN --> VERIFIED
 UNCERTAIN --> ESCALATED
 DEFERRED --> RECEIVED
```

Expiry blocks new dispatch, not reconciliation of in-flight effects. Version/fence conditional transitions; uncertainty never means failure.
## D — Data ownership

```mermaid
flowchart LR
 A[Authority] --> B[(Policy versions)]
 C[Governance] --> D[(Lease budget permit ledger)]
 E[Gateway] --> F[(Intent outcome audit)]
 G[Domain owner] --> H[(Business state)]
```

Tenant/project keys mandatory. Audit append-oriented and redacted; storage immutability guarantees require qualification.
## R — Recovery

```mermaid
flowchart TD
 A[Crash or timeout] --> B{Dispatch possible}
 B -->|No| C[Release proven unused capacity]
 B -->|Yes| D[Query authoritative outcome]
 D --> E{Known}
 E -->|Yes| F[Settle once]
 E -->|No| G[Hold exposure and escalate]
```

External effects cannot be atomic with MongoDB transactions. No replay absent proven provider idempotency and authorization.
## Acceptance
AC-001–012; negative authorization, concurrency, isolation and fault injection. Provider semantics, capacity and independent acceptance pending.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
