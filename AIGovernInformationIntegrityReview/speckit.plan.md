# InformationIntegrityReview Planning Prompt

## Planning Approach

Plan a review-oriented child project that classifies and tracks information-integrity issues using CommercialScripting evidence and a stable review-result contract.

## Architecture Direction

- Separate integrity dashboard application and endpoint.
- Review orchestration path with scheduled or on-demand execution.
- Persistence for review inputs, outputs, rationale, and remediation state.

## Service Interactions

- Read CommercialScripting outputs and source references.
- Publish review results for AIRMFCoverageDashboard consumption.
- Use Azure Functions only if validated for the chosen scheduling pattern.

## Deployment and Testing

- Native ARM JSON planning.
- Tests for evidence linkage, review classification, and scheduling fallback behavior.
- Environment-variable planning for tenant, app, SQL, and scheduling configuration.

## Repo and Delivery Planning

- Repository: `AIGovenDemoInformationIntegrityReview`.
- Preserve Step 2 decisions for separate endpoint, secure config, and database immutability.
