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

## Q07-E — Proposed negative security qualification matrix
| Scenario family | Required negative fixture | Authoritative evidence |
|---|---|---|
| AC-001.03 / AC-010.01 | Forged actor/workload, stale delegation, wrong issuer/audience/scope, membership revocation race | Identity decision, common guard ordering, zero unauthorized claims |
| AC-006.02 | Direct provider socket, nested MCP bypass, unsupported adapter hook, proxy/redirect or subprocess escape | Network denial and provider invocation oracle |
| AC-010.01 | Direct database connection, forbidden collection/action, arbitrary filter/update, tenant crossover | Authenticated role/grant snapshot, denied operations, ledger comparison |
| AC-010.02 | Obsolete session response and unauthorized cached/exported data | Scoped API results, session generation and redacted projection evidence |
| AC-001.02 / AC-006.02 | Secret access from agent/API, leaked synthetic canary, hidden retry after claim | Secret access audit, redacted outputs, transport/provider invocation log |
| AC-011.01/.02 | Maintenance or recovery identity attempts grant, replay, rearm or effectful call | Scoped command denial, epoch/permit state and effect oracle |

Independently verify role grants and actual negative operations, workload isolation and egress, credential namespace and rotation/revocation, redaction across logs/errors/prompts, dependency provenance and synthetic adversarial fixtures. Required positive-path tests confirm legitimate scoped commands still function without widening privileges. No live credentials, production penetration test, database or network provisioning authorized. Q07-E is a proposed design, not verified enforcement; coordinator/gateway and privileged platform compromise remain explicit residual threats. All cases NOT_RUN.
