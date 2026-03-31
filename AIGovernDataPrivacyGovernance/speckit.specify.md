# DataPrivacyGovernance Child Specification Prompt

## Required Functional Requirements

- Privacy dashboard with Entra-authenticated reviewer access.
- Access-control demonstration using dedicated authorized and unauthorized demo identities.
- Metrics for sensitive-data usage, actors, violations, and retention posture.
- Evidence linking CommercialScripting audit and history records to privacy findings.
- Purview-oriented documentation validation and explicit fallback if the desired pattern is unsupported.

## Prioritized User Stories

1. Privacy reviewer verifies authorized-versus-unauthorized access outcomes.
2. Compliance stakeholder inspects sensitive-data usage and retention evidence.
3. Operator traces a privacy finding back to source audit records.

## Acceptance Scenarios

1. Given a dedicated demo identity set, when the reviewer evaluates access outcomes, then the dashboard shows real authorized and unauthorized evidence paths.
2. Given CommercialScripting audit data, when privacy metrics are calculated, then each metric can be traced to real records and a documented derivation rule.
3. Given a Purview-dependent control, when documentation validation rejects the preferred pattern, then the child spec documents the closest Microsoft-native fallback.

## Edge Cases

- Demo identities or groups are missing required assignments.
- Purview signal availability is narrower than expected.
- Privacy metrics require data not present in source records.
- A proposed design would require modification of an existing table.

## Non-Functional Requirements

- One monitoring theme per page.
- Real evidence only.
- Least-privilege reviewer access.
- Native ARM JSON deployment planning.

## Services, Data Sources, and Outputs

- Services: Entra ID, Azure SQL, Purview, M365 where validated, Azure Functions where justified.
- Data sources: CommercialScripting audit records, generation history, demo identity scenarios, validated privacy signals.
- Outputs: privacy findings, scenario matrix, privacy metrics, dashboard views, child-spec documentation.

## Required Tests and Outcomes

- Authorized and unauthorized access tests.
- Metric derivation and evidence-traceability tests.
- Documentation-validation tests for Purview and any M365 dependencies.
- Persistence and dashboard data freshness tests.
