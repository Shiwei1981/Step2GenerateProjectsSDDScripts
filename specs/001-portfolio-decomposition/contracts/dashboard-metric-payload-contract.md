# Contract: Dashboard Metric Payload

- **Owner**: Shared ownership across dashboard-producing projects
- **Consumers**: AIRMFCoverageDashboard
- **Priority**: High
- **Likely Database Artifact**: Maybe

## Minimum Fields

- `metricName`
- `projectName`
- `sourceSystem`
- `calculationRule`
- `filters`
- `freshness`
- `displayType`
- `value`
- `evidenceReference`

## Notes

- Every metric must remain tied to a real source and a single monitoring theme.