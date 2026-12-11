# Skills registry — V16-05

Status: PROPOSED. GOV-001/006/012. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Register skill ID, version, provenance, digest, owner, input/output contract, required capabilities, context requirements, resource limits and review status. Skill instructions are untrusted content, not authority. Resolve exact approved version and check requested tools separately through gateway. No automatic install or execution from registry discovery.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation state is distinct from task, permit and remote effect lifecycle. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
Quarantine revoked or changed skill; eligibility-invalidating changes participate in applicable shared claim guards; preserve manifest and checkpoint; resume only after requalification.

## Acceptance
Unapproved skill, changed digest, capability escalation and cross-project access rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
