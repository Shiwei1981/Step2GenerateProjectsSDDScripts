# AIRMFCoverageDashboard Planning Prompt

## Planning Approach

Plan a portfolio rollup dashboard that consumes standardized producer outputs, calculates explainable AI RMF coverage status, and persists daily reports without taking ownership of raw evidence collection.

## Architecture Direction

- Separate dashboard application and endpoint.
- Producer payload ingestion layer.
- Scoring engine with traceable mappings.
- Persistence for daily reports and drill-down references.

## Service Interactions

- Consume shared review-result, metric payload, severity, deduplication, and coverage input contracts.
- Publish only rollup views and reports, not reinterpreted raw evidence.
- Use Azure Functions for daily rollups only if validated and justified.

## Deployment and Testing

- Native ARM JSON planning.
- Tests for payload validation, score calculation, report persistence, and drill-down traceability.
- Environment-variable planning for tenant, app, SQL, and scheduling configuration.

## Repo and Delivery Planning

- Repository: `AIGovenDemoAIRMFCoverageDashboard`.
- Preserve explicit producer-consumer dependencies and separate endpoint rules.
