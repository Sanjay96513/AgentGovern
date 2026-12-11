# Infrastructure design — V20-04

Status: PROPOSED. GOV-002/008/010. Runtime acceptance NOT_RUN.

## L · W — Operations contract
Candidate topology: authenticated ingress, API, isolated gateway, private MongoDB replica-set candidate and optional UI/collector. Restrict network egress to qualified providers; deny direct agent access to credentials and databases. Define capacity envelope, disk/backup needs, TLS, service identities, firewall and failure domains before procurement. No Redis; no cloud vendor, sizing or budget committed. Single-host deployment may lack high availability and must not be represented as resilient multi-node infrastructure.

## P · S · SM · D
Proposed deployment boundary separates agent runtime, API, gateway and persistence; operations control plane never grants business execution authority. Owner authorizes exact change → operator checks preconditions → isolated verification → approved bounded change → observe and reconcile → explicit acceptance or containment. Change lifecycle PROPOSED/REVIEWED/AUTHORIZED/EXECUTING/VERIFIED/FAILED/ESCALATED is separate from task and permit state. Operations owns release/configuration manifests and runbooks; authoritative governance modules retain data and effect ownership. See [physical architecture](../V01-system-architecture/PHYSICAL_ARCHITECTURE.md), [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md).

## R — Recovery
On host/network loss fence unavailable gateway, block new local claims via authoritative guards and recover isolated state; prior committed claims remain uncertain until reconciled. If fencing cannot be confirmed, do not enable replacement effectful workers; assess split-brain risk before failover.

## Acceptance
Network policy, resource ceilings, disk exhaustion, failover and recovery qualification. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
