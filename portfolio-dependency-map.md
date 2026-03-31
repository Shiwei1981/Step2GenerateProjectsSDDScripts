# Step 2 Portfolio Dependency Map

## Dependency Graph

```text
CommercialScripting -> DataPrivacyGovernance
CommercialScripting -> InformationSecurityGovernance
CommercialScripting -> InformationIntegrityReview
CommercialScripting -> ValueChainIntegrationReview
CommercialScripting -> BiasHomogenizationReview
CommercialScripting -> AIRMFCoverageDashboard

DataPrivacyGovernance -> AIRMFCoverageDashboard
InformationSecurityGovernance -> AIRMFCoverageDashboard
InformationIntegrityReview -> AIRMFCoverageDashboard
ValueChainIntegrationReview -> AIRMFCoverageDashboard
BiasHomogenizationReview -> AIRMFCoverageDashboard
```

## Critical Path

1. Freeze shared contracts and documentation-validation ownership.
2. Finalize CommercialScripting child project pack.
3. Finalize the five governance producer child packs in parallel.
4. Finalize AIRMFCoverageDashboard after producer contracts are stable.

## Producer-Consumer Summary

| Producer | Consumer | Data or Contract |
|---|---|---|
| CommercialScripting | DataPrivacyGovernance | Generation identity model, audit record schema |
| CommercialScripting | InformationSecurityGovernance | Runtime evidence, audit record schema |
| CommercialScripting | InformationIntegrityReview | Generation identity model, source references, outputs |
| CommercialScripting | ValueChainIntegrationReview | Architecture references, dependency inventory inputs |
| CommercialScripting | BiasHomogenizationReview | Generation identity model, prompts, outputs |
| CommercialScripting | AIRMFCoverageDashboard | Audit record schema, generation identity model |
| Governance producer projects | AIRMFCoverageDashboard | Review result schema, dashboard metric payload conventions, coverage scoring inputs |
| InformationSecurityGovernance | AIRMFCoverageDashboard | Security deduplication rules and severity conventions |

## Shared Contracts

- Generation record identity model
- Audit record schema
- Review result schema
- Dashboard metric payload conventions
- Finding severity conventions
- Deduplication rules for security signals
- Coverage scoring input schema
- Common environment variable naming rules

## Parallelization Guidance

- Child command-file generation can run in parallel by project after names and contracts are frozen.
- Official documentation validation can run in parallel once the register exists.
- The five governance producer projects can start Step 3 in parallel after CommercialScripting contract outputs are fixed.
