# AIRMFCoverageDashboard Child Specification Prompt

## Required Functional Requirements

- Separate portfolio coverage dashboard with Entra-authenticated access.
- Ingestion of review results, metrics, findings, and evidence status from the other six projects.
- Daily or documented periodic coverage calculation model.
- Quantitative score display with explanation of scoring logic.
- Persistence of daily coverage reports and traceability to selected NIST AI RMF and AI 600-1 areas.

## Prioritized User Stories

1. Program sponsor views portfolio-wide coverage scores and gaps.
2. Governance lead drills from a score to the underlying producer evidence.
3. Stakeholder reviews daily rollup history without losing traceability to upstream projects.

## Acceptance Scenarios

1. Given producer outputs published in the shared contracts, when the coverage rollup runs, then each score can be traced to specific producer inputs and evidence status.
2. Given a gap in one governance area, when the dashboard is reviewed, then the affected project, control area, and missing evidence are explicit.
3. Given a daily rollup schedule, when a report is stored, then the project preserves both the numeric result and the supporting evidence references.

## Edge Cases

- One or more producer projects are missing required payload fields.
- Different producers map local risk or severity differently.
- Daily rollup timing conflicts with producer refresh timing.
- Planned persistence would require modifying existing tables.

## Non-Functional Requirements

- Scoring logic must be explainable.
- Real evidence only.
- One monitoring theme per page.
- Native ARM JSON planning and secure runtime configuration.

## Services, Data Sources, and Outputs

- Services: Entra ID, Azure SQL, HTML5 dashboard surfaces, Azure Functions where justified.
- Data sources: producer review results, metrics, findings, evidence status payloads.
- Outputs: coverage scores, gap views, daily reports, scoring explanations.

## Required Tests and Outcomes

- Producer contract-ingestion tests.
- Scoring-model tests.
- Daily rollup persistence tests.
- Traceability tests from dashboard score to producer evidence.
