# BiasHomogenizationReview Planning Prompt

## Planning Approach

Plan a bias and homogenization review child project that processes real CommercialScripting history, uses assistive review signals where supported, and publishes stable review outputs for portfolio consumption.

## Architecture Direction

- Separate dashboard application and endpoint.
- Review workflow with optional scheduled execution.
- Persistence for findings, rationale, mitigations, and trend metrics.

## Service Interactions

- Consume CommercialScripting generation identity and outputs.
- Use Azure AI Content Safety only where documentation validation confirms fit.
- Publish review results and metrics for AIRMFCoverageDashboard.

## Deployment and Testing

- Native ARM JSON planning.
- Tests for review logic, assistive-signal usage, and trend traceability.
- Environment-variable planning for tenant, app, SQL, Content Safety, and scheduling configuration.

## Repo and Delivery Planning

- Repository: `AIGovenDemoBiasHomogenizationReview`.
- Preserve database immutability, separate endpoint rules, and reviewer-accountability constraints.
