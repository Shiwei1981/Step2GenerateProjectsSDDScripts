# InformationSecurityGovernance Planning Prompt

## Planning Approach

Plan a security-governance dashboard and evidence workflow that normalizes and deduplicates Microsoft security signals while preserving source traceability and shared portfolio contracts.

## Architecture Direction

- Separate security dashboard application and endpoint.
- Security finding ingestion or query layer.
- Deduplication and severity mapping logic.
- Persistence for normalized findings, reasoning, and display-oriented metrics.

## Service Interactions

- Entra-authenticated reviewer access.
- Ingestion or retrieval from validated Microsoft security sources.
- Publication of shared severity and deduplication outputs for AIRMFCoverageDashboard.

## Deployment and Testing

- Native ARM JSON planning.
- Tests for deduplication, severity mapping, evidence traceability, and dashboard freshness.
- Documentation-validation tasks for each chosen signal source.

## Planning Requirements

- Preserve database immutability.
- Define environment variables for tenant, app, SQL, and chosen security-service endpoints or scopes.
- Define repo bootstrap for `AIGovenDemoInformationSecurityGovernance`.
