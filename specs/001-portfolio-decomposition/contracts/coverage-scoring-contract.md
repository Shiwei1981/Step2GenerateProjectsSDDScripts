# Contract: Coverage Scoring Input Schema

- **Owner**: AIRMFCoverageDashboard
- **Consumers**: All producing projects
- **Priority**: Critical
- **Likely Database Artifact**: Yes

## Minimum Fields

- `projectName`
- `controlOrCategory`
- `coverageStatus`
- `evidenceSufficiency`
- `gapState`
- `metricReferences`
- `reviewReferences`

## Notes

- Producing projects publish scoring inputs; the coverage dashboard owns the rollup logic.