# Contract: Generation Identity Model

- **Owner**: CommercialScripting
- **Consumers**: DataPrivacyGovernance, InformationSecurityGovernance, InformationIntegrityReview, BiasHomogenizationReview, AIRMFCoverageDashboard
- **Priority**: Critical
- **Likely Database Artifact**: Yes

## Minimum Fields

- `userId`
- `sessionId`
- `generationId`
- `promptReference`
- `createdAt`
- `sourceReferenceIds`

## Notes

- This contract is the primary cross-project correlation model for generation evidence.
- Child projects must not invent alternative identity keys without an explicit amendment.