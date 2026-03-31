# Contract: Environment Variable Naming Rules

- **Owner**: Shared ownership across all child projects
- **Consumers**: All child projects
- **Priority**: High
- **Likely Database Artifact**: No

## Required Naming Areas

- Tenant and Entra settings
- Client and app-registration settings
- Azure OpenAI endpoint, deployment, and API version settings
- Azure AI Search endpoint and index settings
- Azure SQL server and database settings
- Certificate path or trust-related settings
- Feature-specific non-secret runtime settings

## Notes

- Secrets must remain external to source control.
- Names should be consistent enough that Step 3 projects can share operational conventions without sharing runtime identities.