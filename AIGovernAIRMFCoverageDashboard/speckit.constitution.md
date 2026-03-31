# AIRMFCoverageDashboard Child Constitution

## Purpose

Define the governing rules for the AIRMFCoverageDashboard child project, which owns portfolio-wide AI RMF coverage calculation, evidence rollup, and dashboard presentation.

## Scope

- Separate portfolio coverage dashboard and endpoint.
- Ingestion of results from all six producing projects.
- Daily or documented periodic coverage calculation.
- Quantitative score display with explanation of scoring logic and traceability to selected NIST AI RMF and AI 600-1 areas.
- Persistence of daily coverage reports and rollup evidence.

## Non-Scope

- Raw evidence collection already owned by producing projects.
- Reinterpretation of source findings without traceability to producer outputs.

## Non-Negotiable Rules

- Coverage scores must be derived from documented producer contracts, not from fabricated status.
- Scoring logic must be explainable and reproducible.
- Shared coverage scoring input schema is owned by this child project.
- Existing tables remain unchanged.

## Security, Identity, and Deployment Principles

- Entra-authenticated stakeholder access.
- Dedicated app registration and secure runtime configuration.
- Native ARM JSON planning and explicit deployment exceptions.

## Testing and Change Control

- Tests must cover producer-input ingestion, scoring logic, daily rollup persistence, and dashboard traceability.
- Changes to producer contracts or scoring assumptions must update this child pack before implementation proceeds.

## Naming and Artifact Conventions

- Directory: `AIGovernAIRMFCoverageDashboard`
- Repository: `AIGovenDemoAIRMFCoverageDashboard`
- Required seven-file Speckit baseline applies.
