# DataPrivacyGovernance Planning Prompt

## Planning Approach

Plan a privacy-governance dashboard and review workflow that consumes CommercialScripting evidence and demonstrates real identity-based privacy outcomes.

## Architecture Direction

- Separate privacy dashboard application and endpoint.
- Consumption of CommercialScripting identity and audit contracts.
- Storage of privacy findings and scenario evidence in new SQL objects where justified.

## Service Interactions

- Entra-authenticated reviewer access.
- Read-only or controlled reads from CommercialScripting-owned evidence sources.
- Optional scheduled collection or review refresh through Azure Functions if validated.

## Deployment and Testing

- Use native ARM JSON planning.
- Define privacy scenario tests, metric traceability tests, and documentation-validation tasks.
- Plan environment variables for tenant, app, SQL, Purview, and any scheduling configuration.

## Repo and Delivery Planning

- Repository: `AIGovenDemoDataPrivacyGovernance`.
- Preserve project-specific documentation, checklist, tasks, and implementation guidance.
