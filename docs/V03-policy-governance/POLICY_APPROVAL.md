# Separation of duties — V03-06

Status: PROPOSED. GOV-001/011. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
Approval binds candidate digest, scope, reviewer, owner, expiry and required migration. Author cannot satisfy independent review. Activation rechecks current base and approval authority; high-impact changes require owner.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Expired/revoked approval or changed digest returns to review; no effect on prior version unless explicitly revoked.

## Acceptance
Self-approval, digest mismatch and stale approval rejected. All cases NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
