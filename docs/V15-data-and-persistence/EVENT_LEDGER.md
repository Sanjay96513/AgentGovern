# Event ledger — V15-06

Status: PROPOSED. GOV-007/008. Runtime acceptance NOT_RUN.

## L · W — Persistence contract
Append-oriented events bind event ID, operation ID, tenant/project, aggregate ID/version, event type, actor, policy/fence/epoch, correlation, timestamps and redacted payload digest. Persist invariant-changing event within corresponding local transaction. Include applicable guard revision changes, exclusion acquisition/release, reservation settlement and overrun, durable claim disposition and authoritative outcome reference; never log secret material. Client-observed unknown commit acknowledgement is separate from the durable transaction event; persist an independently correlated observation when available, without rewriting the original commit event or asserting a commit occurred. Recovery reconciles the operation ID against authoritative records. Consumers deduplicate by event ID and track aggregate sequence gaps; delivery may be at least once. Append-only application policy is not tamper-proof storage; stronger evidence requires separate controls.

## P · S · SM · D
Reference MongoDB persistence inside governance trust boundary; logical owners use narrow authorized operations. Request → validate scope/version → conditional transaction → durable commit → projection or external dispatch only when eligible. Durable command disposition, caller-observed acknowledgement, reconciliation status and external effect outcome are separate axes; UNKNOWN acknowledgement is not a durable commit state. See the canonical operation contract in V15-04. Canonical task, permit and resource lifecycles remain in respective modules. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [atomic task claims](../V05-task-ownership/ATOMIC_TASK_CLAIMS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md).

## R — Recovery
Replay projections only, not external effects; missing sequence or conflicting digest quarantines projection and triggers reconciliation.

## Acceptance
Duplicate/out-of-order events, transaction rollback and audit linkage tested. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
