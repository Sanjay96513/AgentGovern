# Agent harness engineering

Proposed V14 contract: isolate execution, enforce permits at tool boundaries, bind identity/task/target/expiry, limit retries, record checkpoints, reconcile uncertain effects before replay. Treat agent messages as untrusted. Fail closed if evidence or authorization is absent. Candidate related source: [Anthropic engineering](https://www.anthropic.com/engineering); exact article selection and source qualification pending. GOV-001/GOV-008; AC-001/AC-008.
