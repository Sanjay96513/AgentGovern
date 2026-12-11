# Multi-agent orchestration — V10-01

Status: PROPOSED. GOV-006/003/008. Runtime acceptance NOT_RUN.

## L · W
Framework-independent coordinator schedules DAG tasks and roles, not permissions. Task submission includes tenant/project, workflow/version, intent digest, dependencies, candidate capability and deadline. Scheduler obtains authorized claim and budget before dispatch. External calls only through governed gateway; recommendations from V09 are input, not authority. No agent may create unlimited subtasks; bound depth, fan-out and attempts.

## P · S · SM · D
Orchestration adapter is outside the authoritative governance boundary; API owns workflow registration/routing metadata, coordination owns task/lease/fence, resource service owns reservations and gateway owns intent/outcome. Adapter submits typed request; scheduler proposes; admission authorizes; gateway revalidates; verifier reports evidence; orchestration advances only after valid transition. Workflow and task/permit lifecycles are distinct. Framework checkpoints are non-authoritative for external effects. No new deployment commitment. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [task ownership](../V05-task-ownership/TASK_OWNERSHIP.md), [responsibility](../V06-responsibility-governance/RESPONSIBILITY_MODEL.md), [collective intelligence](../V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md).

## R
Resume from durable task/attempt state; unknown provider effects require reconciliation before scheduling replacement. Authorized cancellation blocks new local claims via applicable shared guards. Previously committed claims may still reach the provider and require reconciliation; cancellation is not a remote-effect guarantee.

## Acceptance
Two adapter implementations preserve same admission semantics; duplicate delivery cannot create a second active claim. NOT_RUN.

```mermaid
flowchart TD
 A[Workflow proposal] --> B[Validate graph and limits]
 B --> C[Eligible routing]
 C --> D[Claim and admission]
 D --> Q{Fresh confirmed claim}
 Q -->|Denied or unknown| J[Block invocation and reconcile if unknown]
 Q -->|Yes| E[Governed node execution]
 E --> F[Verify checkpoint]
 F --> G{More eligible nodes}
 G -->|Yes| C
 G -->|No| H[Finalize or escalate]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
