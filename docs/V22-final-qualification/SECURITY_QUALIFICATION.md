# Security qualification — V22-04

Status: PROPOSED. Runtime tests NOT_RUN; security admission closed.

Threat-to-test matrix: tool bypass → gateway isolation and credential access tests; prompt injection → untrusted content and structured capability validation; cross-tenant access → negative reads/writes/cache and registry tests; stale authority → shared guard race tests; replay → digest/idempotency and conditional claim tests; budget breach → concurrent reservation tests; secret leakage → redaction canaries; uncertain effect → provider oracle and reconciliation tests; restore → old-worker fencing and epoch monotonicity.

Additional negative cases: shared-scope exclusion races, evidence/approval/recommendation guard invalidation, unknown versus recovered claim, clock uncertainty, conditional release and post-restore fence/epoch high-water reconstruction. Unknown stop acknowledgement is not confirmed containment. All NOT_RUN.

## Required evidence
Qualified identity and transport contracts, exact permission model, network/credential isolation, transaction guard coverage, provider effect semantics, dependency review and independent adversarial assessment. Hard-invariant failures block relevant admission; finite passing tests do not establish universal safety.

## Recovery
Contain, revoke scoped authority, retain exposure, preserve redacted evidence, reconcile in-flight effects and require explicit rearm. No production penetration testing authorized.

See [security architecture](../V11-security-and-authority/SECURITY_ARCHITECTURE.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
