# Complete ordered documentation map

Status: proposed canonical inventory. 23 modules; 162 technical documents; six V00 foundation drafts included in this PR. V01–V22 paths are planned, not existing links. IDs remain stable on renames; changes require a decision record. Dependencies indicate design review order, not runtime coupling; cross-module contracts require later reconciliation. No empty placeholder files.

## Module order

| Module | Scope | Count | Predecessor | Initial requirements |
|---|---|---:|---|---|
| V00 | project-foundation | 6 | none | GOV-012 |
| V01 | system-architecture | 7 | V00 | GOV-006 GOV-012 |
| V02 | agent-constitution | 6 | V01 | GOV-001 GOV-011 |
| V03 | policy-governance | 7 | V02 | GOV-001 GOV-005 |
| V04 | resource-governance | 8 | V01 V03 | GOV-002 |
| V05 | task-ownership | 7 | V01 V03 | GOV-003 GOV-008 |
| V06 | responsibility-governance | 6 | V05 | GOV-003 |
| V07 | evidence-governance | 7 | V02 V03 | GOV-004 |
| V08 | conflict-arbitration | 5 | V03 V05 V07 | GOV-005 |
| V09 | collective-intelligence | 6 | V07 V08 | GOV-004 GOV-009 |
| V10 | agent-orchestration | 8 | V05 V06 V09 | GOV-006 |
| V11 | security-and-authority | 8 | V02 V03 V10 | GOV-001 GOV-010 GOV-011 |
| V12 | agent-reliability | 8 | V09 V11 | GOV-009 |
| V13 | evaluation-and-simulation | 8 | V12 | GOV-009 |
| V14 | agent-harness | 8 | V10 V11 V13 | GOV-001 GOV-008 |
| V15 | data-and-persistence | 7 | V04 V05 V11 V14 | GOV-002 GOV-003 GOV-010 |
| V16 | api-and-integration | 7 | V10 V11 V15 | GOV-006 GOV-010 GOV-012 |
| V17 | governance-dashboard | 8 | V16 | GOV-011 |
| V18 | observability-and-audit | 7 | V14 V15 V16 | GOV-007 |
| V19 | recovery-and-resilience | 6 | V15 V18 | GOV-007 GOV-008 |
| V20 | deployment-and-operations | 7 | V16 V18 V19 | GOV-008 GOV-010 |
| V21 | research-and-experiments | 8 | V13 V20 | GOV-009 |
| V22 | final-qualification | 7 | V00–V21 | GOV-011 |

## Canonical inventory

| Document ID | Canonical path | Status |
|---|---|---|
| V00-01 | `docs/V00-project-foundation/BRD.md` | DRAFTED |
| V00-02 | `docs/V00-project-foundation/PRD.md` | DRAFTED |
| V00-03 | `docs/V00-project-foundation/TRD.md` | DRAFTED |
| V00-04 | `docs/V00-project-foundation/PROJECT_CHARTER.md` | DRAFTED |
| V00-05 | `docs/V00-project-foundation/GLOSSARY.md` | DRAFTED |
| V00-06 | `docs/V00-project-foundation/FEASIBILITY_ASSESSMENT.md` | DRAFTED |
| V01-01 | `docs/V01-system-architecture/SYSTEM_DESIGN.md` | PLANNED |
| V01-02 | `docs/V01-system-architecture/LOGICAL_ARCHITECTURE.md` | PLANNED |
| V01-03 | `docs/V01-system-architecture/PHYSICAL_ARCHITECTURE.md` | PLANNED |
| V01-04 | `docs/V01-system-architecture/SERVICE_BOUNDARIES.md` | PLANNED |
| V01-05 | `docs/V01-system-architecture/CODE_PATTERNS.md` | PLANNED |
| V01-06 | `docs/V01-system-architecture/DESIGN_PATTERNS.md` | PLANNED |
| V01-07 | `docs/V01-system-architecture/ARCHITECTURE_DECISIONS.md` | PLANNED |
| V02-01 | `docs/V02-agent-constitution/AGENT_CONSTITUTION.md` | PLANNED |
| V02-02 | `docs/V02-agent-constitution/GOVERNANCE_PRINCIPLES.md` | PLANNED |
| V02-03 | `docs/V02-agent-constitution/AUTHORITY_HIERARCHY.md` | PLANNED |
| V02-04 | `docs/V02-agent-constitution/AGENT_RIGHTS_AND_DUTIES.md` | PLANNED |
| V02-05 | `docs/V02-agent-constitution/CONSTITUTION_AMENDMENT.md` | PLANNED |
| V02-06 | `docs/V02-agent-constitution/CONSTITUTION_VALIDATION.md` | PLANNED |
| V03-01 | `docs/V03-policy-governance/POLICY_ENGINE.md` | PLANNED |
| V03-02 | `docs/V03-policy-governance/POLICY_SCHEMA.md` | PLANNED |
| V03-03 | `docs/V03-policy-governance/POLICY_LIFECYCLE.md` | PLANNED |
| V03-04 | `docs/V03-policy-governance/POLICY_PRECEDENCE.md` | PLANNED |
| V03-05 | `docs/V03-policy-governance/POLICY_CONFLICT_DETECTION.md` | PLANNED |
| V03-06 | `docs/V03-policy-governance/POLICY_APPROVAL.md` | PLANNED |
| V03-07 | `docs/V03-policy-governance/POLICY_RETIREMENT.md` | PLANNED |
| V04-01 | `docs/V04-resource-governance/RESOURCE_GOVERNANCE.md` | PLANNED |
| V04-02 | `docs/V04-resource-governance/RESOURCE_BUDGETS.md` | PLANNED |
| V04-03 | `docs/V04-resource-governance/API_QUOTA_MANAGEMENT.md` | PLANNED |
| V04-04 | `docs/V04-resource-governance/TOKEN_BUDGET_MANAGEMENT.md` | PLANNED |
| V04-05 | `docs/V04-resource-governance/COMPUTE_ALLOCATION.md` | PLANNED |
| V04-06 | `docs/V04-resource-governance/RESOURCE_RESERVATION.md` | PLANNED |
| V04-07 | `docs/V04-resource-governance/PRIORITY_SCHEDULING.md` | PLANNED |
| V04-08 | `docs/V04-resource-governance/RESOURCE_EXHAUSTION_RECOVERY.md` | PLANNED |
| V05-01 | `docs/V05-task-ownership/TASK_OWNERSHIP.md` | PLANNED |
| V05-02 | `docs/V05-task-ownership/TASK_STATE_MACHINE.md` | PLANNED |
| V05-03 | `docs/V05-task-ownership/ATOMIC_TASK_CLAIMS.md` | PLANNED |
| V05-04 | `docs/V05-task-ownership/OWNERSHIP_LEASES.md` | PLANNED |
| V05-05 | `docs/V05-task-ownership/FENCING_TOKENS.md` | PLANNED |
| V05-06 | `docs/V05-task-ownership/IDEMPOTENCY.md` | PLANNED |
| V05-07 | `docs/V05-task-ownership/TASK_DEPENDENCIES.md` | PLANNED |
| V06-01 | `docs/V06-responsibility-governance/RESPONSIBILITY_MODEL.md` | PLANNED |
| V06-02 | `docs/V06-responsibility-governance/AGENT_ACCOUNTABILITY.md` | PLANNED |
| V06-03 | `docs/V06-responsibility-governance/RESPONSIBILITY_ASSIGNMENT.md` | PLANNED |
| V06-04 | `docs/V06-responsibility-governance/ROTATING_RESPONSIBILITY.md` | PLANNED |
| V06-05 | `docs/V06-responsibility-governance/FALLBACK_OWNERSHIP.md` | PLANNED |
| V06-06 | `docs/V06-responsibility-governance/ESCALATION_PROTOCOL.md` | PLANNED |
| V07-01 | `docs/V07-evidence-governance/EVIDENCE_PROTOCOL.md` | PLANNED |
| V07-02 | `docs/V07-evidence-governance/EVIDENCE_SCHEMA.md` | PLANNED |
| V07-03 | `docs/V07-evidence-governance/SOURCE_PROVENANCE.md` | PLANNED |
| V07-04 | `docs/V07-evidence-governance/INDEPENDENT_OBSERVATION.md` | PLANNED |
| V07-05 | `docs/V07-evidence-governance/CONTRADICTION_DETECTION.md` | PLANNED |
| V07-06 | `docs/V07-evidence-governance/CONFIDENCE_CALIBRATION.md` | PLANNED |
| V07-07 | `docs/V07-evidence-governance/EVIDENCE_VALIDATION.md` | PLANNED |
| V08-01 | `docs/V08-conflict-arbitration/CONFLICT_RESOLUTION.md` | PLANNED |
| V08-02 | `docs/V08-conflict-arbitration/ARBITRATION_ENGINE.md` | PLANNED |
| V08-03 | `docs/V08-conflict-arbitration/DEADLOCK_DETECTION.md` | PLANNED |
| V08-04 | `docs/V08-conflict-arbitration/PRIORITY_PRECEDENCE.md` | PLANNED |
| V08-05 | `docs/V08-conflict-arbitration/DISPUTE_ESCALATION.md` | PLANNED |
| V09-01 | `docs/V09-collective-intelligence/COLLECTIVE_INTELLIGENCE.md` | PLANNED |
| V09-02 | `docs/V09-collective-intelligence/CONSENSUS_PROTOCOL.md` | PLANNED |
| V09-03 | `docs/V09-collective-intelligence/EVIDENCE_AGGREGATION.md` | PLANNED |
| V09-04 | `docs/V09-collective-intelligence/COLLECTIVE_DECISION_MODEL.md` | PLANNED |
| V09-05 | `docs/V09-collective-intelligence/CORRELATED_FAILURES.md` | PLANNED |
| V09-06 | `docs/V09-collective-intelligence/DISSENT_PROTOCOL.md` | PLANNED |
| V10-01 | `docs/V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md` | PLANNED |
| V10-02 | `docs/V10-agent-orchestration/AGENT_REGISTRY.md` | PLANNED |
| V10-03 | `docs/V10-agent-orchestration/AGENT_ROUTER.md` | PLANNED |
| V10-04 | `docs/V10-agent-orchestration/WORKFLOW_GRAPH.md` | PLANNED |
| V10-05 | `docs/V10-agent-orchestration/AGENT_COMMUNICATION.md` | PLANNED |
| V10-06 | `docs/V10-agent-orchestration/STRANDS_INTEGRATION.md` | PLANNED |
| V10-07 | `docs/V10-agent-orchestration/LANGGRAPH_INTEGRATION.md` | PLANNED |
| V10-08 | `docs/V10-agent-orchestration/OLLAMA_INTEGRATION.md` | PLANNED |
| V11-01 | `docs/V11-security-and-authority/SECURITY_ARCHITECTURE.md` | PLANNED |
| V11-02 | `docs/V11-security-and-authority/IDENTITY_AND_ACCESS.md` | PLANNED |
| V11-03 | `docs/V11-security-and-authority/AGENT_AUTHORIZATION.md` | PLANNED |
| V11-04 | `docs/V11-security-and-authority/CAPABILITY_PERMISSIONS.md` | PLANNED |
| V11-05 | `docs/V11-security-and-authority/TOOL_ACCESS_CONTROL.md` | PLANNED |
| V11-06 | `docs/V11-security-and-authority/EXECUTION_PERMITS.md` | PLANNED |
| V11-07 | `docs/V11-security-and-authority/HUMAN_APPROVAL.md` | PLANNED |
| V11-08 | `docs/V11-security-and-authority/KILL_SWITCH.md` | PLANNED |
| V12-01 | `docs/V12-agent-reliability/AI_AGENT_RELIABILITY.md` | PLANNED |
| V12-02 | `docs/V12-agent-reliability/CONSISTENCY.md` | PLANNED |
| V12-03 | `docs/V12-agent-reliability/ROBUSTNESS.md` | PLANNED |
| V12-04 | `docs/V12-agent-reliability/PREDICTABILITY.md` | PLANNED |
| V12-05 | `docs/V12-agent-reliability/AGENT_SAFETY.md` | PLANNED |
| V12-06 | `docs/V12-agent-reliability/COLLECTIVE_FAILURES.md` | PLANNED |
| V12-07 | `docs/V12-agent-reliability/RELIABILITY_METRICS.md` | PLANNED |
| V12-08 | `docs/V12-agent-reliability/RELIABILITY_ACCEPTANCE.md` | PLANNED |
| V13-01 | `docs/V13-evaluation-and-simulation/EVALS_AI_AGENTS.md` | PLANNED |
| V13-02 | `docs/V13-evaluation-and-simulation/DEEPEVAL_INTEGRATION.md` | PLANNED |
| V13-03 | `docs/V13-evaluation-and-simulation/GOVERNANCE_EVALS.md` | PLANNED |
| V13-04 | `docs/V13-evaluation-and-simulation/COLLECTIVE_EVALS.md` | PLANNED |
| V13-05 | `docs/V13-evaluation-and-simulation/SIMULATION_HARNESS.md` | PLANNED |
| V13-06 | `docs/V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md` | PLANNED |
| V13-07 | `docs/V13-evaluation-and-simulation/EVALUATION_DATASETS.md` | PLANNED |
| V13-08 | `docs/V13-evaluation-and-simulation/FAILURE_INJECTION.md` | PLANNED |
| V14-01 | `docs/V14-agent-harness/PROJECT_HARNESS_AI_AGENTS.md` | PLANNED |
| V14-02 | `docs/V14-agent-harness/EXECUTION_HARNESS.md` | PLANNED |
| V14-03 | `docs/V14-agent-harness/CONTEXT_ENGINEERING.md` | PLANNED |
| V14-04 | `docs/V14-agent-harness/PROMPT_SPEC.md` | PLANNED |
| V14-05 | `docs/V14-agent-harness/CODING_AGENT_GUIDE.md` | PLANNED |
| V14-06 | `docs/V14-agent-harness/TOOL_EXECUTION.md` | PLANNED |
| V14-07 | `docs/V14-agent-harness/RETRY_AND_TIMEOUT.md` | PLANNED |
| V14-08 | `docs/V14-agent-harness/EXECUTION_CHECKPOINTS.md` | PLANNED |
| V15-01 | `docs/V15-data-and-persistence/DATA_MODEL.md` | PLANNED |
| V15-02 | `docs/V15-data-and-persistence/MONGODB_ARCHITECTURE.md` | PLANNED |
| V15-03 | `docs/V15-data-and-persistence/COLLECTION_SCHEMAS.md` | PLANNED |
| V15-04 | `docs/V15-data-and-persistence/TRANSACTION_SEMANTICS.md` | PLANNED |
| V15-05 | `docs/V15-data-and-persistence/DATA_OWNERSHIP.md` | PLANNED |
| V15-06 | `docs/V15-data-and-persistence/EVENT_LEDGER.md` | PLANNED |
| V15-07 | `docs/V15-data-and-persistence/RETENTION_POLICY.md` | PLANNED |
| V16-01 | `docs/V16-api-and-integration/API_SPEC.md` | PLANNED |
| V16-02 | `docs/V16-api-and-integration/API_CONTRACT.md` | PLANNED |
| V16-03 | `docs/V16-api-and-integration/REASON_CODES.md` | PLANNED |
| V16-04 | `docs/V16-api-and-integration/MCP_REGISTRY.md` | PLANNED |
| V16-05 | `docs/V16-api-and-integration/SKILLS_REGISTRY.md` | PLANNED |
| V16-06 | `docs/V16-api-and-integration/PROVIDER_ADAPTERS.md` | PLANNED |
| V16-07 | `docs/V16-api-and-integration/INTEGRATION_TESTS.md` | PLANNED |
| V17-01 | `docs/V17-governance-dashboard/UI_WIREFRAME.md` | PLANNED |
| V17-02 | `docs/V17-governance-dashboard/UI_ARCHITECTURE.md` | PLANNED |
| V17-03 | `docs/V17-governance-dashboard/ROUTING_SPEC.md` | PLANNED |
| V17-04 | `docs/V17-governance-dashboard/STATE_MANAGEMENT.md` | PLANNED |
| V17-05 | `docs/V17-governance-dashboard/RESOURCE_DASHBOARD.md` | PLANNED |
| V17-06 | `docs/V17-governance-dashboard/POLICY_DASHBOARD.md` | PLANNED |
| V17-07 | `docs/V17-governance-dashboard/AGENT_MONITOR.md` | PLANNED |
| V17-08 | `docs/V17-governance-dashboard/APPROVAL_CENTER.md` | PLANNED |
| V18-01 | `docs/V18-observability-and-audit/OBSERVABILITY.md` | PLANNED |
| V18-02 | `docs/V18-observability-and-audit/AUDIT_TRAIL.md` | PLANNED |
| V18-03 | `docs/V18-observability-and-audit/STRUCTURED_LOGGING.md` | PLANNED |
| V18-04 | `docs/V18-observability-and-audit/DISTRIBUTED_TRACING.md` | PLANNED |
| V18-05 | `docs/V18-observability-and-audit/GOVERNANCE_METRICS.md` | PLANNED |
| V18-06 | `docs/V18-observability-and-audit/ALERTING.md` | PLANNED |
| V18-07 | `docs/V18-observability-and-audit/AUDIT_EVIDENCE.md` | PLANNED |
| V19-01 | `docs/V19-recovery-and-resilience/RECOVERY_PROTOCOL.md` | PLANNED |
| V19-02 | `docs/V19-recovery-and-resilience/DISASTER_RECOVERY.md` | PLANNED |
| V19-03 | `docs/V19-recovery-and-resilience/STATE_RECONCILIATION.md` | PLANNED |
| V19-04 | `docs/V19-recovery-and-resilience/ORPHANED_TASK_RECOVERY.md` | PLANNED |
| V19-05 | `docs/V19-recovery-and-resilience/UNCERTAIN_EXECUTION.md` | PLANNED |
| V19-06 | `docs/V19-recovery-and-resilience/CIRCUIT_BREAKER.md` | PLANNED |
| V20-01 | `docs/V20-deployment-and-operations/DEPLOYMENT.md` | PLANNED |
| V20-02 | `docs/V20-deployment-and-operations/OPERATIONS.md` | PLANNED |
| V20-03 | `docs/V20-deployment-and-operations/CI_CD.md` | PLANNED |
| V20-04 | `docs/V20-deployment-and-operations/INFRASTRUCTURE.md` | PLANNED |
| V20-05 | `docs/V20-deployment-and-operations/CONFIGURATION.md` | PLANNED |
| V20-06 | `docs/V20-deployment-and-operations/SOP.md` | PLANNED |
| V20-07 | `docs/V20-deployment-and-operations/BACKUP_AND_RESTORE.md` | PLANNED |
| V21-01 | `docs/V21-research-and-experiments/RESEARCH_METHOD.md` | PLANNED |
| V21-02 | `docs/V21-research-and-experiments/TRAGEDY_OF_COMMONS.md` | PLANNED |
| V21-03 | `docs/V21-research-and-experiments/RULE_PROLIFERATION.md` | PLANNED |
| V21-04 | `docs/V21-research-and-experiments/COORDINATION_FAILURE.md` | PLANNED |
| V21-05 | `docs/V21-research-and-experiments/FREE_RIDING.md` | PLANNED |
| V21-06 | `docs/V21-research-and-experiments/INFORMATION_CASCADES.md` | PLANNED |
| V21-07 | `docs/V21-research-and-experiments/EXPERIMENT_REPRODUCTION.md` | PLANNED |
| V21-08 | `docs/V21-research-and-experiments/GOVERNANCE_INTERVENTIONS.md` | PLANNED |
| V22-01 | `docs/V22-final-qualification/ACCEPTANCE_CRITERIA.md` | PLANNED |
| V22-02 | `docs/V22-final-qualification/ARCHITECTURE_REVIEW.md` | PLANNED |
| V22-03 | `docs/V22-final-qualification/DOCUMENTATION_INTEGRITY.md` | PLANNED |
| V22-04 | `docs/V22-final-qualification/SECURITY_QUALIFICATION.md` | PLANNED |
| V22-05 | `docs/V22-final-qualification/RELIABILITY_QUALIFICATION.md` | PLANNED |
| V22-06 | `docs/V22-final-qualification/IMPLEMENTATION_READINESS.md` | PLANNED |
| V22-07 | `docs/V22-final-qualification/OWNER_APPROVAL_PACKET.md` | PLANNED |

## Foundation navigation

[Standards](DOCUMENTATION_STANDARDS.md) · [Traceability](REQUIREMENT_TRACEABILITY.md) · [Gates](IMPLEMENTATION_GATES.md) · [Qualification](FOUNDATION_QUALIFICATION.md)
