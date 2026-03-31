# Step 2 Portfolio Overview

## Program Goal

The AIGovern Demo Program demonstrates a governed AI application and a set of Microsoft-cloud governance experiences that use real environment evidence to explain privacy, security, integrity, value-chain, bias, and AI RMF coverage outcomes.

## Environment Baseline

- Tenant: `MngEnvMCAP029189.onmicrosoft.com`
- Subscription: `47da4b42-0493-49ff-b3c8-45df3ae06821`
- Resource Group: `AIGovernDemoRG`
- Azure SQL server: `aigovernadvworksdb.database.windows.net`
- Azure SQL database: `aigovernadvworksdb`
- Azure OpenAI endpoint: `https://contosoaigovdemo.openai.azure.com/`
- Azure AI Content Safety endpoint: `https://aigoverndemoacsapi.cognitiveservices.azure.com/`
- VM baseline: `CommercialScriptingVM`, `AIGovernDevVM`
- Demo domain: `aigovdemo.contoso.com`

## Selected Governance Areas

- Data Privacy
- Information Security
- Confabulation and Information Integrity
- Value Chain and Component Integration
- Harmful Bias or Homogenization
- NIST AI RMF coverage

## Decomposition Rationale

The program is decomposed into seven child projects so each bounded area can be specified, planned, tested, and demonstrated independently. Shared concerns are handled through explicit contracts rather than through a misc or foundation project. Separate dashboard endpoints preserve identity boundaries, deployment ownership, and reviewer-oriented acceptance criteria.

## Final Project List

1. CommercialScripting
2. DataPrivacyGovernance
3. InformationSecurityGovernance
4. InformationIntegrityReview
5. ValueChainIntegrationReview
6. BiasHomogenizationReview
7. AIRMFCoverageDashboard

## Cross-Project Sequencing

- Finalize shared contracts and the documentation-validation register first.
- Generate all child-project command packs with project-specific content.
- Run Step 3 `speckit.specify` for CommercialScripting first.
- Run the five governance producer projects in parallel after contracts are stable.
- Run AIRMFCoverageDashboard after producer payload contracts are stable.

## Governance Gates

- Real data only: metrics, findings, alerts, and audit evidence must trace to real sources.
- Entra-first identity: every user-facing app or dashboard authenticates with Entra ID.
- Per-service app registration: each resource-consuming service owns its own app registration.
- Database safety: existing database tables are immutable; new tables, views, schemas, or helper objects are allowed when justified.
- Deployment discipline: child projects must plan native ARM JSON and document any unavoidable manual steps.
- Dashboard clarity: each dashboard page must focus on one monitoring theme and document metric traceability.

## Step 2 Deliverables

- Top-level portfolio artifacts in the repository root.
- One subdirectory for each approved child project.
- Seven project-specific Speckit command files inside each child directory.
