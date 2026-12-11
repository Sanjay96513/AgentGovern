# Initial requirement traceability

Status: initial planning mapping; exact document/test IDs to be reconciled in P00-07. All runtime verification NOT_RUN. Module identifiers refer to proposed architecture, not existing files.

| Requirement | Normative intent | Proposed modules | Acceptance evidence |
|---|---|---|---|
| GOV-001 | Deny unauthorized capability requests | V02,V03,V11,V14 | Negative authorization tests |
| GOV-002 | Enforce resource limits atomically | V04,V15 | Concurrent reservation tests |
| GOV-003 | Single accountable owner and fencing | V05,V06,V15 | Lease/race tests |
| GOV-004 | Independent provenance before aggregation | V07,V09 | Cascade and contradiction evals |
| GOV-005 | Resolve policy conflicts deterministically | V03,V08 | Precedence and ambiguity tests |
| GOV-006 | Separate governance from orchestration | V01,V10,V16 | Adapter boundary tests |
| GOV-007 | Audit decisions and external effects | V18,V19 | Trace and reconciliation tests |
| GOV-008 | Bound and recover execution | V14,V19 | Failure injection |
| GOV-009 | Evaluate collective reliability | V12,V13,V21 | Reproducible evaluation protocol |
| GOV-010 | Isolate tenants and projects | V11,V15,V16 | Cross-tenant negative tests |
| GOV-011 | Preserve explicit human admission | V02,V11,V22 | Approval and gate tests |
| GOV-012 | Domain-independent integration contracts | V00,V01,V16 | Multiple representative adapter designs |

Maintain bidirectional links from requirement to design, contract, acceptance test and actual evidence; record gaps and rejected mappings. No acceptance without exact baseline and independently reviewed evidence.
