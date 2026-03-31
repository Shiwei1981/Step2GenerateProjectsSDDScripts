# Contract: Audit Record Schema

- **Owner**: CommercialScripting
- **Consumers**: All governance projects, AIRMFCoverageDashboard
- **Priority**: Critical
- **Likely Database Artifact**: Yes

## Minimum Fields

- `auditRecordId`
- `actorId`
- `actorType`
- `actionType`
- `targetId`
- `sourceSystem`
- `timestamp`
- `outcome`
- `evidenceLink`

## Notes

- Audit records must support privacy, security, and portfolio traceability without relying on fabricated or manual-only evidence.