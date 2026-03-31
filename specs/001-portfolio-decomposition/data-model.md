# Data Model: Step 2 Program Decomposition

## Entities

### ChildProject

- **Purpose**: Represents one approved Step 3 delivery unit.
- **Fields**:
  - `canonicalName`
  - `directoryName`
  - `githubRepoName`
  - `purpose`
  - `scope`
  - `nonScope`
  - `primaryInputs`
  - `primaryOutputs`
  - `dependencies`
  - `separateProjectRationale`
  - `dashboardEndpointRequired`

### SharedContract

- **Purpose**: Represents a normalized interface or schema required by multiple child projects.
- **Fields**:
  - `contractName`
  - `owner`
  - `consumers`
  - `stabilityPriority`
  - `databaseArtifactLikely`
  - `minimumFields`
  - `versioningExpectation`

### GenerationRecordIdentity

- **Purpose**: Represents the cross-project identity keys for generated content and related evidence.
- **Fields**:
  - `userId`
  - `sessionId`
  - `generationId`
  - `promptReference`
  - `createdAt`
  - `sourceReferenceIds`

### AuditRecord

- **Purpose**: Represents a normalized event emitted by CommercialScripting and consumed by governance projects.
- **Fields**:
  - `auditRecordId`
  - `actorId`
  - `actorType`
  - `actionType`
  - `targetId`
  - `sourceSystem`
  - `timestamp`
  - `outcome`
  - `evidenceLink`

### ReviewResult

- **Purpose**: Represents a normalized reviewer decision across privacy, integrity, value-chain, bias, and security workflows.
- **Fields**:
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

### DashboardMetricPayload

- **Purpose**: Represents a normalized metric payload published by producing dashboard projects.
- **Fields**:
  - `metricName`
  - `projectName`
  - `sourceSystem`
  - `calculationRule`
  - `filters`
  - `freshness`
  - `displayType`
  - `value`
  - `evidenceReference`

### SecurityFinding

- **Purpose**: Represents a normalized security finding after deduplication.
- **Fields**:
  - `findingId`
  - `normalizedFindingType`
  - `severity`
  - `affectedAsset`
  - `sourceSignals`
  - `deduplicationKey`
  - `status`
  - `evidenceLink`

### CoverageScoringInput

- **Purpose**: Represents the minimum data required by the AI RMF coverage dashboard.
- **Fields**:
  - `projectName`
  - `controlOrCategory`
  - `coverageStatus`
  - `evidenceSufficiency`
  - `gapState`
  - `metricReferences`
  - `reviewReferences`

### DemoIdentityScenario

- **Purpose**: Represents a privacy or authorization scenario using dedicated Entra identities.
- **Fields**:
  - `scenarioName`
  - `authorizedGroup`
  - `unauthorizedGroup`
  - `expectedAccessOutcome`
  - `evidenceRequired`

### NewsCorpusReference

- **Purpose**: Represents a retrievable news item inside the allowlisted Azure AI Search corpus.
- **Fields**:
  - `documentId`
  - `publisher`
  - `publishDate`
  - `internetUrl`
  - `indexSource`
  - `freshnessEligible`

## Relationships

- `ChildProject` produces or consumes zero or more `SharedContract` records.
- `CommercialScripting` produces `GenerationRecordIdentity` and `AuditRecord` entities consumed by five governance projects and the coverage dashboard.
- Governance projects produce `ReviewResult` and `DashboardMetricPayload` entities consumed by `AIRMFCoverageDashboard`.
- `InformationSecurityGovernance` produces `SecurityFinding` records that use the shared deduplication key contract.
- `AIRMFCoverageDashboard` consumes `CoverageScoringInput`, `ReviewResult`, and `DashboardMetricPayload` entities from the other six child projects.
- `DataPrivacyGovernance` uses `DemoIdentityScenario` to link identity assumptions to measurable access-control evidence.
- `CommercialScripting` uses `NewsCorpusReference` for grounded news retrieval.

## Validation Rules

- Every `ChildProject` must have a unique `canonicalName`, `directoryName`, and `githubRepoName`.
- Every `GenerationRecordIdentity` must include `userId`, `sessionId`, and `generationId`.
- Every `AuditRecord` must include `sourceSystem`, `timestamp`, and `outcome`.
- Every `ReviewResult` must include `projectName`, `status`, and an `evidenceLink`.
- Every `DashboardMetricPayload` must include a `sourceSystem`, `calculationRule`, and `freshness` value.
- Every `SecurityFinding` must include a stable `deduplicationKey`.
- Every `CoverageScoringInput` must identify the originating `projectName`.
- Every `NewsCorpusReference` must include an `internetUrl` and be within the allowed freshness window when used for generation grounding.