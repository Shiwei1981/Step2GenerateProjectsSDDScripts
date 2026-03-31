# InformationSecurityGovernance Child Specification Prompt

## Required Functional Requirements

- Security dashboard for app, identity, and cloud-security posture findings.
- Attack-surface-aware monitoring model.
- Integration with Defender, Sentinel, Azure Monitor, Azure Policy, Entra, and M365 where documentation validation confirms fit.
- Deduplication rules for overlapping signals.
- Shared severity conventions and traceability to source systems.
- Persistence of checks, reasoning, and results in approved new data objects only.

## Prioritized User Stories

1. Security reviewer inspects normalized and deduplicated findings.
2. Cloud operator traces each finding to its source systems and reasoning.
3. Portfolio consumer reuses shared severity and deduplication outputs for coverage rollup.

## Acceptance Scenarios

1. Given overlapping source signals, when findings are normalized, then materially identical issues are not counted twice.
2. Given a displayed security finding, when a reviewer inspects it, then the source system, reasoning path, and severity are explicit.
3. Given a downstream consumer, when it reads project outputs, then severity and deduplication contracts are stable and reusable.

## Edge Cases

- Source signals conflict or overlap ambiguously.
- A desired Microsoft signal source is unavailable or unsuitable.
- Severity mapping is inconsistent across signal families.
- A design implies modification of an existing table.

## Non-Functional Requirements

- Real evidence only.
- One-theme-per-page dashboard guidance.
- Least-privilege data access.
- Native ARM JSON planning.

## Services, Data Sources, and Outputs

- Services: Defender, Sentinel, Azure Monitor, Azure Policy, Entra ID, Azure SQL, M365 where validated.
- Data sources: CommercialScripting evidence, validated Microsoft security signals.
- Outputs: deduplicated security findings, severity mapping, dashboard metrics, trace maps.

## Required Tests and Outcomes

- Deduplication rule tests.
- Severity mapping tests.
- Source-traceability tests.
- Documentation-validation tests for each selected signal source.
