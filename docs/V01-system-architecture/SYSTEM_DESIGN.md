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
Proposed modular monolith API with scoped transaction coordinator plus isolated credential-bearing gateway worker; coordinator alone holds authoritative runtime database write credentials; MongoDB replica-set transaction capability subject to qualification; no Redis. Separate deployment only when justified by isolation or scale.

```mermaid
flowchart LR
 A[Agent runtime] --> B[API trust zone]
 B --> K[Scoped transaction coordinator]
 K --> C[(MongoDB)]
 B --> D[Gateway trust zone]
 D --> K
 D --> E[Provider]
```

## W — Workflow

```mermaid
flowchart TD
 A[Request] --> B{Eligible}
 B -->|No| C[Deny defer escalate]
 B -->|Yes| D[Reserve and permit]
 D --> E{Durable dispatch claim}
 E -->|Denied or unknown| J[No invocation reconcile if unknown]
 E -->|Fresh confirmed claim| F[Dispatch]
 F --> G{Known outcome}
 G -->|Yes| H[Settle]
 G -->|No| I[Reconcile]
```

## S — Sequence

```mermaid
sequenceDiagram
 participant A as Adapter
 participant G as Governance
 participant D as Scoped transaction coordinator and ledger
 participant T as Gateway
 participant P as Provider
 A->>G: Intent and identity
 G->>D: Atomic admission
 alt Admission denied or deferred
 D-->>G: Denial or defer
 G-->>A: Reason and disposition
 else Admission commit unknown
 D-->>G: Unknown commit
 G-->>A: No permit delivery; reconcile operation
 else Admission committed
 D-->>G: Reservation fence and permit
 G-->>A: Scoped permit
 A->>T: Invoke with permit
 T->>D: Conditional claim and intent
 alt Claim denied or unknown
 D-->>T: Denial or uncertainty
 T-->>A: No invocation; reconcile if unknown
 else Fresh confirmed claim
 D-->>T: Durable claim
 T->>P: Scoped operation
 P-->>T: Outcome or uncertainty
 T->>D: Settle or mark uncertain
 end
 end
```

## SM — State machine

```mermaid
stateDiagram-v2
 [*] --> RECEIVED
 RECEIVED --> DENIED
 RECEIVED --> DEFERRED
 RECEIVED --> PERMITTED
 RECEIVED --> UNCERTAIN: unknown admission commit
 PERMITTED --> EXPIRED
 PERMITTED --> DENIED: authoritative revocation
 PERMITTED --> EXECUTING: confirmed claim
 PERMITTED --> UNCERTAIN: unknown claim commit
 EXECUTING --> VERIFIED
 EXECUTING --> UNCERTAIN
 UNCERTAIN --> VERIFIED: authoritative verified outcome
 UNCERTAIN --> PERMITTED: issuance confirmed and no claim
 UNCERTAIN --> DENIED: authoritative denial or revocation
 UNCERTAIN --> EXPIRED: authoritative expiry
 UNCERTAIN --> DEFERRED: no committed admission and retry eligible
 UNCERTAIN --> ESCALATED
 DEFERRED --> RECEIVED
```

Request states are a coarse view, not independent authorization. PERMITTED corresponds to permit ISSUED; EXECUTING begins only after confirmed DISPATCH_CLAIMED, which is not proof of remote invocation. UNCERTAIN may represent unknown admission commit, unknown local claim commit or unknown remote outcome; retain distinct operation and effect dispositions. VERIFIED requires authoritative outcome and applicable verification, not necessarily business success. Permit SETTLED means accounting complete, not necessarily VERIFIED task success. EXPIRED and DENIED cannot permit invocation. A rejected claim does not automatically revoke an otherwise valid permit; projection must reflect actual authoritative state. Recovery transitions to PERMITTED or DEFERRED require proof no dispatch claim committed and no possible effect. If a prior claim exists, do not return to effectful execution merely because it was recovered; reconcile or escalate. See [permit lifecycle](../V11-security-and-authority/EXECUTION_PERMITS.md). Expiry blocks new local claims, not reconciliation of in-flight effects. Version/fence conditional transitions; uncertainty never means failure.
## D — Data ownership

```mermaid
flowchart LR
 A[Authority] --> K[Scoped transaction coordinator]
 C[Governance admission] --> K
 E[Gateway] --> K
 K --> B[(Policy versions)]
 K --> D[(Lease budget permit ledger)]
 K --> F[(Intent outcome audit)]
 G[Domain owner] --> H[(Business state)]
```

Permit authority service owns issuance and revocation; gateway owns claim transition and intent/outcome through restricted transactional commands. V15 coordinator owns atomic execution of cross-owner commands, not policy or permit authority. See [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md). Tenant/project keys mandatory. Audit append-oriented and redacted; storage immutability guarantees require qualification.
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

External effects cannot be atomic with MongoDB transactions. Under proposed Q07-D, no replacement invocation during unresolved original effect or exposure, even with provider idempotency. Definitive no-effect and delayed-send exclusion, reconciled accounting and fresh admission are required; terminal partial effect requires distinct residual intent. See [provider adapters](../V16-api-and-integration/PROVIDER_ADAPTERS.md).
## Acceptance
AC-001–012; negative authorization, concurrency, isolation and fault injection. Provider semantics, capacity and independent acceptance pending.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
