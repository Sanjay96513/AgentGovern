# Dissent protocol — V09-06

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W
Every eligible principal may record scoped dissent with counter-evidence, uncertainty and materiality. Preserve minority reports and require disposition for policy-material contradictions before qualification. Do not suppress dissent to meet quorum; unresolved issue escalates. Human adjudication must remain within authority.

## P · S · SM · D
Collective decision module runs in proposed governance API; independent agent runtime submits scoped observations through authenticated ingress. Round coordinator seals submissions; evidence service validates; aggregator evaluates policy-permitted alternatives; admission consumes qualified recommendation reference. Round owns membership, cutoff, revisions and recommendation; evidence service owns observations and qualification; authorization service owns permits. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md). No new deployment commitment.

## R
Retain original dissent through round supersession; restrict sensitive payload access and retain reason/audit references.

## Acceptance
Material unresolved dissent blocks every gate requiring contradiction disposition, regardless of impact class; malicious or unsupported dissent is labeled, not silently deleted. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
