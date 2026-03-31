# Contract: Review Result Schema

- **Owner**: Shared ownership across governance review projects
- **Consumers**: AIRMFCoverageDashboard
- **Priority**: Critical
- **Likely Database Artifact**: Yes

## Minimum Fields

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

## Notes

- The schema may be extended per project, but the minimum fields must stay stable so the coverage dashboard can consume results consistently.