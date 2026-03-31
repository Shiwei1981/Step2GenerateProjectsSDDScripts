# Step 2 Portfolio Shared Contracts

## Contract Summary

| Shared Contract | Owner | Consumers | Stability | Likely Database Artifact |
|---|---|---|---|---|
| Generation record identity model | CommercialScripting | All governance projects, AIRMFCoverageDashboard | Critical | Yes |
| Audit record schema | CommercialScripting | All governance projects, AIRMFCoverageDashboard | Critical | Yes |
| Review result schema | Shared ownership across governance review projects | AIRMFCoverageDashboard | Critical | Yes |
| Dashboard metric payload conventions | Shared ownership across dashboard-producing projects | AIRMFCoverageDashboard | High | Maybe |
| Finding severity conventions | InformationSecurityGovernance | AIRMFCoverageDashboard, DataPrivacyGovernance, ValueChainIntegrationReview | High | Maybe |
| Deduplication rules for security signals | InformationSecurityGovernance | AIRMFCoverageDashboard | Critical | Maybe |
| Coverage scoring input schema | AIRMFCoverageDashboard | All producing projects | Critical | Yes |
| Common environment variable naming rules | Shared ownership across all child projects | All child projects | High | No |

## Minimum Fields

### Generation record identity model

- `userId`
- `sessionId`
- `generationId`
- `promptReference`
- `createdAt`
- `sourceReferenceIds`

### Audit record schema

- `auditRecordId`
- `actorId`
- `actorType`
- `actionType`
- `targetId`
- `sourceSystem`
- `timestamp`
- `outcome`
- `evidenceLink`

### Review result schema

- `reviewResultId`
- `projectName`
- `subjectReference`
- `reviewType`
- `status`
- `severityOrRisk`
- `reviewerIdentity`
- `rationale`
- `evidenceLink`
- `remediationState`

### Dashboard metric payload conventions

- `metricName`
- `projectName`
- `sourceSystem`
- `calculationRule`
- `filters`
- `freshness`
- `displayType`
- `value`
- `evidenceReference`

### Finding severity conventions

- Base severity taxonomy owned by InformationSecurityGovernance
- Mapping rule for non-security projects when they need cross-project rollup comparability
- Documentation requirement for any local-to-shared risk translation

### Deduplication rules for security signals

- `normalizedFindingType`
- `affectedAsset`
- `sourceSignals`
- `timeWindow`
- `deduplicationKey`
- `severity`

### Coverage scoring input schema

- `projectName`
- `controlOrCategory`
- `coverageStatus`
- `evidenceSufficiency`
- `gapState`
- `metricReferences`
- `reviewReferences`

### Common environment variable naming rules

- Tenant and Entra settings
- Client and app-registration settings
- Azure OpenAI endpoint, deployment, and API version settings
- Azure AI Search endpoint and index settings
- Azure SQL server and database settings
- Certificate path or trust-related settings
- Feature-specific non-secret runtime settings

## Governance Notes

- Child projects must not invent incompatible variants of these contracts without an explicit amendment.
- Metrics and findings must stay traceable to real source systems and a single monitoring theme per dashboard page.
- Secrets remain external to source control and are not part of the environment-variable naming contract itself.
