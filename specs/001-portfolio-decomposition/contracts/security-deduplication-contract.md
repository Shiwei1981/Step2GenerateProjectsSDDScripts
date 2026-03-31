# Contract: Security Deduplication Rules

- **Owner**: InformationSecurityGovernance
- **Consumers**: AIRMFCoverageDashboard
- **Priority**: Critical
- **Likely Database Artifact**: Maybe

## Minimum Fields

- `normalizedFindingType`
- `affectedAsset`
- `sourceSignals`
- `timeWindow`
- `deduplicationKey`
- `severity`

## Notes

- Deduplication must prevent materially identical findings from being counted multiple times across Microsoft signal paths.