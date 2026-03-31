# Feature Specification: Step 2 Portfolio Decomposition

**Feature Branch**: `001-portfolio-decomposition`  
**Created**: 2026-03-31  
**Status**: Draft  
**Input**: User description: "Create the Step 2 portfolio specification for decomposing the AIGovern Demo Program into child projects using the approved constitution."

## Project Metadata *(mandatory)*

- **Project Name**: PortfolioDecomposition
- **Subdirectory**: `AIGovernPortfolioDecomposition`
- **GitHub Repository**: `AIGovenDemoPortfolioDecomposition`
- **Project Purpose**: Define a bounded, implementation-ready child-project portfolio for the AIGovern Demo Program so Step 3 can execute each project through its own Spec-Driven Development lifecycle.
- **Out of Scope**: Product implementation, dashboard coding, Azure resource provisioning, deployment scripting beyond lightweight scaffolding, SOC operations scenarios, and production-grade HA or performance engineering.

## Clarifications

### Session 2026-03-31

- Q: What identity model should the portfolio assume for the privacy demonstration? → A: Create dedicated demo Entra users and groups for authorized and unauthorized privacy scenarios.
- Q: How should the governance dashboards be hosted in the portfolio design? → A: Use separate applications and separate endpoints for each dashboard project.
- Q: What should the portfolio assume about Sentinel, Defender, Purview, and M365 availability in the tenant? → A: All required services, permissions, and licensing are already available for the planned demo scenarios.
- Q: What news-retrieval model should the portfolio assume for CommercialScripting? → A: Use Azure AI Search to index an allowlisted internet news corpus and return only articles from the last 6 months with source URLs.
- Q: What should the portfolio require for ARM authoring? → A: Use native ARM JSON only.

### Executive Summary

The AIGovern Demo Program is intended to demonstrate a unified Microsoft-cloud-based AI security and governance environment for enterprise customer conversations. The program combines a governed AI application, Microsoft security and compliance platforms, and governance review experiences that show how AI usage can be monitored, assessed, and explained with real environment evidence.

Decomposition is required because the demo spans multiple governance domains with different evidence sources, review logic, and user journeys. A single monolithic project would hide dependencies, weaken testability, and make Step 3 delivery sequencing unclear. This specification breaks the program into seven primary child projects that are independently specifiable, independently testable, and independently demonstrable while still preserving shared contracts and portfolio traceability.

The portfolio assumes that each governance dashboard project remains its own application surface with its own endpoint so project boundaries stay explicit during Step 3 delivery.

### Program Scope

**In Scope**

- One unified demo environment spanning Azure, Entra ID, Defender, Purview, Sentinel, M365, Azure OpenAI, Azure AI Content Safety, Azure SQL, Azure Functions where appropriate, and HTML5 plus Python application patterns.
- One governed AI application named CommercialScripting.
- Six additional governance or portfolio projects aligned to the selected NIST AI 600-1 and AI RMF areas: Data Privacy, Information Security, Confabulation and Information Integrity, Value Chain and Component Integration, Harmful Bias or Homogenization, and NIST AI RMF coverage.
- Real, dynamically collected data for dashboards, evidence, metrics, alerts, and audit outputs.
- Child-project boundaries, dependencies, shared contracts, scaffold requirements, and planning-readiness gates.

**Out of Scope**

- A SOC operations demo.
- Separate dev, test, and prod environments.
- Production-scale resiliency engineering, quantified HA targets, or large-scale performance optimization beyond what a POC requires.
- Changes to existing database tables.
- Shared catch-all projects with vague ownership.

**Explicit Non-Goals**

- This step does not deliver business logic, dashboard pages, Azure resources, or deployment automation implementations.
- This step does not redesign CommercialScripting into a different application architecture.
- This step does not assert unsupported Microsoft capabilities; unsupported controls must remain documented gaps or compensating-control candidates in later child specs.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Approve Bounded Portfolio Decomposition (Priority: P1)

As a program sponsor, I need an approved portfolio decomposition so that each child project can proceed independently without hidden scope growth or unclear ownership.

**Why this priority**: Step 3 cannot begin until the child-project boundaries are stable, bounded, and demonstrably aligned to the approved constitution.

**Independent Test**: This can be fully tested by reviewing the child-project list, dependency model, and acceptance scenarios and confirming that every in-scope governance area and the CommercialScripting application are covered once without a misc bucket.

**Acceptance Scenarios**:

1. **Given** the approved Step 2 constitution, **When** the portfolio specification is reviewed, **Then** it defines exactly seven primary child projects, each with a stable name, clear objective, and independent delivery rationale.
2. **Given** the program scope, **When** each required governance area is traced to the portfolio, **Then** every area maps to one primary child project and no child project claims SOC operations scope.

---

### User Story 2 - Plan Independent Child-Project Delivery (Priority: P2)

As a delivery lead, I need each child project to have explicit dependencies and shared contracts so that Step 3 planning can proceed in parallel where possible and in sequence where necessary.

**Why this priority**: Portfolio independence is only useful if prerequisite relationships and integration contracts are explicit enough to avoid rework.

**Independent Test**: This can be fully tested by reviewing the dependency graph, shared contract candidates, and project tables and confirming that each project can enter its own spec workflow with known prerequisites.

**Acceptance Scenarios**:

1. **Given** the proposed child project list, **When** a reviewer inspects prerequisites and dependencies, **Then** every project has declared upstream dependencies and a reason it remains independently testable and deliverable.
2. **Given** a shared data or identity concern, **When** it spans multiple projects, **Then** the concern is represented as an explicit shared contract candidate instead of a hidden cross-project assumption.

---

### User Story 3 - Generate Consistent Child-Project Scaffolds (Priority: P3)

As a platform operator, I need consistent naming, repository conventions, and scaffold expectations so that each child project can be bootstrapped quickly and reviewed with the same quality gates.

**Why this priority**: Without standard naming and scaffold rules, the delivery portfolio becomes inconsistent and difficult to automate.

**Independent Test**: This can be fully tested by using the child-project table and artifact rules to generate directories and repository names and then verifying that each child project has the expected command and specification structure.

**Acceptance Scenarios**:

1. **Given** the project table, **When** scaffold generation is performed, **Then** every child project can be created with an `AIGovern<ProjectName>` directory and an `AIGovenDemo<ProjectName>` repository name.
2. **Given** a child project entering Step 3, **When** its specification set is reviewed, **Then** it is expected to include tests, tools, test cases, inputs and outputs, environment variable strategy, Entra app registration requirements, and ARM-compatible deployment rules.

---

### User Story 4 - Validate Portfolio Governance Outcomes (Priority: P4)

As a governance architect, I need the portfolio to preserve real-evidence, identity, data-safety, and documentation-validation requirements so that later child specs remain credible for Microsoft customer demos.

**Why this priority**: The portfolio only has value if it constrains later designs to use real evidence, official documentation, and least-privilege identity boundaries.

**Independent Test**: This can be fully tested by reviewing the functional requirements, non-functional requirements, and documentation validation sections and confirming that the mandatory safeguards are explicit and testable.

**Acceptance Scenarios**:

1. **Given** a dashboard-producing child project, **When** it is planned from this portfolio specification, **Then** it inherits real-data, one-theme-per-page, traceable-metric, and deduplicated-finding expectations.
2. **Given** a service that accesses another cloud resource, **When** the service is decomposed into a child project, **Then** the portfolio requires its own Entra app registration and secure runtime configuration path.

### Key Child-Project User Story Summary

| Child Project | Key Expected User Stories |
|---|---|
| CommercialScripting | End user signs in with Entra ID, submits a script-generation request with recent-news context retrieved through Azure AI Search over an allowlisted internet-news corpus, receives a governed response, and can search generation history by user ID, session ID, or generation ID. |
| DataPrivacyGovernance | Governance reviewer uses dedicated demo Entra users and groups to inspect privacy-relevant data flows, retention posture, authorized versus unauthorized access outcomes, sensitive-data touchpoints, and evidence-backed findings tied to the governed application. |
| InformationSecurityGovernance | Security reviewer inspects app, identity, and cloud-security posture signals without duplicate collection paths and can trace each finding to a real source system. |
| InformationIntegrityReview | Reviewer evaluates confabulation and information-integrity evidence for generated outputs, source grounding, recent-news usage, and remediation status. |
| ValueChainIntegrationReview | Reviewer assesses component provenance, service dependencies, integration trust boundaries, and third-party or Microsoft-service dependency risks. |
| BiasHomogenizationReview | Reviewer examines harmful bias or homogenization review evidence, uses Azure AI Content Safety where appropriate, and records review outcomes linked to real prompts and outputs. |
| AIRMFCoverageDashboard | Program stakeholder views a portfolio-wide AI RMF coverage dashboard showing mapped control coverage, evidence status, and gaps across the other six child projects. |

### Portfolio Acceptance Scenarios

1. **Given** the full AIGovern Demo Program scope, **When** the portfolio spec is approved, **Then** seven primary child projects cover the governed app and all six selected governance areas with no overlap that requires a misc project.
2. **Given** the portfolio spec, **When** a delivery lead prepares Step 3 work, **Then** each child project has a stable directory name, repository name, objective, dependency set, and demonstration boundary.
3. **Given** two projects depend on the same shared data or identity concept, **When** the dependency model is reviewed, **Then** a named shared contract candidate is present and ownership remains explicit.
4. **Given** child-project scaffolding is generated from this specification, **When** the scaffolds are inspected, **Then** all projects can be created without guessing names, quality gates, required artifacts, or whether a dashboard shares another project's runtime endpoint.
5. **Given** a portfolio reviewer samples dashboard-producing projects, **When** the metrics and evidence design are checked, **Then** each dashboard page is assigned one monitoring theme and its graphs, tables, and filters are traceable to a real source.

### Edge Cases and Failure Modes

- A Microsoft service capability assumed by a proposed child project is unavailable in the tenant, region, SKU, or current API version.
- Azure SQL runtime-name ambiguity must not recur; SQL-dependent child projects must use the confirmed database name `aigovernadvworksdb` unless a later amendment explicitly changes it.
- A child project appears independent on paper but actually requires another project to define identifiers, schemas, or review outputs first.
- Security signals for the same finding arrive through multiple Microsoft paths, creating duplicate evidence unless deduplication keys are standardized.
- A reviewer requires identity-specific filtering, but the required demo Entra user, group, or correlation data is missing from the source system.
- A dashboard page tries to combine multiple monitoring themes, reducing clarity and violating the one-theme-per-page rule.
- A child project depends on preview APIs, unsupported services, or undocumented deployment patterns that must be labeled before planning can proceed safely.
- Data-source limitations can prevent certain governance metrics from being real-time or complete; those limits must be documented rather than masked with fabricated data.
- If an existing database table would need modification to support a child project, the design is invalid and must be redirected to new tables, views, schemas, or helper objects.
- If a shared contract is deferred too long, later child projects can drift in identifier design, metric payload shape, severity mapping, or deduplication logic.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The portfolio specification MUST decompose the AIGovern Demo Program into exactly seven primary child projects: CommercialScripting, DataPrivacyGovernance, InformationSecurityGovernance, InformationIntegrityReview, ValueChainIntegrationReview, BiasHomogenizationReview, and AIRMFCoverageDashboard.
- **FR-002**: Each child project MUST have a stable canonical project name, `AIGovern<ProjectName>` directory name, and `AIGovenDemo<ProjectName>` GitHub repository name.
- **FR-003**: Each child project MUST be independently specifiable, independently testable, and independently demonstrable, with explicit reasoning for that independence.
- **FR-004**: The portfolio MUST preserve the full in-scope program coverage across Azure, Entra ID, Defender, Purview, Sentinel, M365, CommercialScripting, governance dashboards, and the selected NIST AI 600-1 and AI RMF areas.
- **FR-005**: The portfolio MUST define a dependency model that identifies prerequisites, downstream relationships, and shared contracts that need early standardization.
- **FR-006**: The portfolio MUST preserve the constraint that existing database tables are not modified and that new tables or helper objects may be introduced where justified.
- **FR-007**: The portfolio MUST require real and dynamically collected dashboard data, audit evidence, findings, and metrics rather than mocked or fabricated evidence.
- **FR-008**: The portfolio MUST require each dashboard page to focus on one monitoring theme with only relevant graphs, tables, and filters.
- **FR-009**: The portfolio MUST require security-finding collection paths to avoid duplicate evidence for the same finding unless duplication is explicitly justified and normalized.
- **FR-010**: The portfolio MUST require every application or service to use its own Entra application registration when it accesses other cloud resources.
- **FR-011**: The portfolio MUST require secrets to be sourced from OS environment variables, managed identity, or equivalent secure runtime configuration rather than source code.
- **FR-012**: The portfolio MUST require each child project to include tests, tools, test cases, and expected inputs and outputs in its later specification set.
- **FR-013**: The portfolio MUST require cloud deployment design to be automation-first, ARM-compatible, and explicit about unavoidable manual steps.
- **FR-014**: The portfolio MUST define portfolio-level user stories, acceptance scenarios, edge cases, non-functional requirements, initial shared contract candidates, and open questions that are sufficient for later child-project planning.
- **FR-015**: The portfolio MUST avoid creating a catch-all misc project; shared concerns must instead be represented through explicit dependencies, shared contracts, or producer-consumer relationships.
- **FR-016**: The portfolio MUST assume a small set of dedicated demo Entra users and groups to support authorized-versus-unauthorized privacy scenarios and role-based dashboard validation.
- **FR-017**: Each governance dashboard child project MUST remain a separate application with its own endpoint and MUST NOT be collapsed into a shared portal runtime.
- **FR-018**: The portfolio MUST assume that Sentinel, Defender, Purview, and M365 services, permissions, and licensing required for the planned demo scenarios are already available in the tenant.
- **FR-019**: CommercialScripting MUST use Azure AI Search over an allowlisted internet-news corpus for news retrieval, and returned news items MUST include internet URLs and be limited to the last 6 months.
- **FR-020**: Child projects MUST author infrastructure definitions in native ARM JSON for this portfolio.

### Proposed Child Project List

| Canonical Project Name | Directory Name | GitHub Repo Name | Primary Objective | Primary NIST Risk or Business Area | Primary Users | Main Deliverables | Main Azure/Microsoft Services | Main Dependencies | Why Independently Testable/Deliverable |
|---|---|---|---|---|---|---|---|---|---|
| CommercialScripting | AIGovernCommercialScripting | AIGovenDemoCommercialScripting | Deliver the governed AI application that demonstrates Entra-authenticated script generation, history search, audit persistence, and recent-news-assisted output generation. | Governed AI business application target | Demo end users, operators, governance reviewers | HTML5 client, stateless Python backend, history and audit persistence design, app-specific dashboards or views, child-project spec set | Entra ID, Azure OpenAI, Azure AI Search, Azure SQL, Azure VM hosting, HTTPS with self-signed certificates, allowlisted internet news retrieval | Shared identifiers, review result schema, security and privacy evidence consumers, indexed news corpus | User sign-in, prompt submission, news-grounded response generation, history retrieval, and audit persistence can be validated directly against the app without requiring governance dashboards to be built first. |
| DataPrivacyGovernance | AIGovernDataPrivacyGovernance | AIGovenDemoDataPrivacyGovernance | Demonstrate privacy governance over CommercialScripting data flows, retention, auditability, sensitive-data handling, and authorized-versus-unauthorized access behavior. | Data Privacy | Privacy reviewers, compliance stakeholders, demo operators | Privacy review dashboard application, privacy evidence model, privacy finding schema, retention and data-flow trace documentation, demo identity and group scenario matrix | Azure SQL, Entra ID, Purview, M365 where relevant, Azure Functions where scheduled review collection is needed | CommercialScripting audit and history outputs, shared audit event schema, identity correlation, dedicated demo Entra users and groups | Privacy evidence can be collected and reviewed independently through its own application endpoint once the input audit and history records and demo identity scenarios are available, without needing security or bias dashboards to exist. |
| InformationSecurityGovernance | AIGovernInformationSecurityGovernance | AIGovenDemoInformationSecurityGovernance | Demonstrate information-security governance for the governed app and its supporting cloud footprint with deduplicated findings. | Information Security | Security reviewers, cloud operators, demo stakeholders | Security dashboard application, normalized finding schema, deduplication rules, security evidence trace map | Defender, Sentinel, Entra ID, Azure SQL, Azure VM telemetry, M365 security signals where applicable | Shared deduplication keys, identity boundary definitions, CommercialScripting and environment telemetry | Security findings can be validated through a dedicated security endpoint by comparing normalized source evidence against dashboard outputs without requiring privacy or bias logic. |
| InformationIntegrityReview | AIGovernInformationIntegrityReview | AIGovenDemoInformationIntegrityReview | Demonstrate review workflows for confabulation and information integrity in generated responses, including source-grounding evidence and review outcomes. | Confabulation and Information Integrity | Responsible AI reviewers, demo operators | Integrity review dashboard application, review workflow design, review result schema, traceability from output to evidence | Azure OpenAI, Azure SQL, Azure Functions for periodic review where appropriate, Entra ID | CommercialScripting prompts, outputs, source references, shared review result schema | Integrity assessments can be executed and demonstrated through their own review endpoint independently of privacy or security dashboards. |
| ValueChainIntegrationReview | AIGovernValueChainIntegrationReview | AIGovenDemoValueChainIntegrationReview | Demonstrate governance over component provenance, upstream dependencies, integration boundaries, and supplier or service trust assumptions. | Value Chain and Component Integration | Architecture reviewers, governance stakeholders, operators | Component-integration review dashboard application, dependency inventory, trust-boundary map, compensating-control notes | Entra ID, Azure OpenAI, Azure AI Content Safety, Azure SQL, Purview, Azure Functions where periodic inventory refresh is needed | Shared dependency inventory schema, official documentation validation outputs, app and environment component list | Integration boundaries and documented dependencies can be reviewed through their own application endpoint without needing live integrity scoring logic. |
| BiasHomogenizationReview | AIGovernBiasHomogenizationReview | AIGovenDemoBiasHomogenizationReview | Demonstrate review of harmful bias or homogenization risks in governed AI outputs and store reviewer evidence for later audit. | Harmful Bias or Homogenization | Responsible AI reviewers, compliance stakeholders | Bias review dashboard application, review workflow, reviewer evidence store, bias outcome schema | Azure OpenAI, Azure AI Content Safety where appropriate, Azure SQL, Entra ID, Azure Functions where review scheduling is useful | CommercialScripting generations, shared review result schema, shared identifiers | Bias review can be tested through its own dedicated endpoint using stored prompts, outputs, and reviewer decisions without requiring security or privacy project completion. |
| AIRMFCoverageDashboard | AIGovernAIRMFCoverageDashboard | AIGovenDemoAIRMFCoverageDashboard | Demonstrate portfolio-wide AI RMF coverage by aggregating evidence status, review results, and control coverage from the other six projects. | NIST AI RMF coverage dashboard | Program sponsors, customer-facing stakeholders, governance leads | Portfolio coverage dashboard application, coverage scoring inputs, cross-project rollup model, gap visualization | Entra ID, Azure SQL, HTML5 dashboard surfaces, Azure Functions for periodic rollups where appropriate | All six producing projects, shared coverage scoring inputs, shared metric payloads | The dashboard can be tested through its own endpoint as a consumer of standardized upstream payloads, with pass or fail based on complete rollup traceability rather than implementation coupling. |

### Portfolio Dependency Model

**Dependency Graph**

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

**Prerequisite Relationships**

- CommercialScripting is the primary evidence producer and should be specified first because the downstream governance projects depend on its identifiers, generation history, audit events, and output records.
- DataPrivacyGovernance, InformationSecurityGovernance, InformationIntegrityReview, ValueChainIntegrationReview, and BiasHomogenizationReview can be specified in parallel once shared identifiers, audit event structure, and review result ownership are standardized.
- AIRMFCoverageDashboard should be specified after the initial producer contracts are agreed because it consumes evidence and coverage payloads from the other six projects.

**Shared Contracts That Must Be Standardized Early**

- Audit event structure for user, session, generation, action, source system, and timestamp correlation.
- Generation history identifiers for user ID, session ID, generation ID, prompt reference, and review linkage.
- Review result schema for privacy, security, integrity, value-chain, and bias review outcomes.
- Dashboard metric payload structure, including metric owner, evidence source, calculation rule, freshness, and filter set.
- Deduplication key structure for security findings and any other multi-source findings.
- Coverage scoring inputs for the AI RMF rollup project.

### Acceptance Scenarios

1. **Given** the approved constitution and the program scope, **When** the portfolio decomposition is reviewed, **Then** seven primary child projects cover the full approved scope and no child project exceeds its assigned boundary.
2. **Given** the proposed child project list, **When** each project is checked for independence, **Then** every project includes explicit objective, deliverables, dependencies, and a reason it is independently testable and deliverable.
3. **Given** shared identifiers, schemas, or metric payloads, **When** cross-project dependency handling is reviewed, **Then** shared contracts are named explicitly and upstream or downstream ownership is clear.
4. **Given** the child project table, **When** scaffolds are generated, **Then** all seven projects can be created with stable directory names, repository names, and later Step 3 artifact expectations without manual reinterpretation.
5. **Given** the portfolio constraints, **When** a governance dashboard project is reviewed, **Then** its design is required to use real data, one monitoring theme per page, and explicit metric traceability.

### Initial Shared Contract Candidates

| Contract Candidate | Producer | Consumers | Purpose |
|---|---|---|---|
| Generation record identity model | CommercialScripting | All governance projects and AIRMFCoverageDashboard | Standardize user ID, session ID, generation ID, prompt reference, and correlation keys used across the portfolio. |
| Audit record schema | CommercialScripting | All governance projects and AIRMFCoverageDashboard | Normalize actor, action, timestamp, source system, evidence reference, and outcome fields for traceability. |
| Review result schema | Governance review projects | AIRMFCoverageDashboard and portfolio reporting consumers | Standardize review status, reviewer identity, evidence reference, severity, rationale, and remediation state. |
| Dashboard metric payload conventions | Each producing dashboard project | AIRMFCoverageDashboard | Normalize metric name, evidence source, derivation rule, filter metadata, freshness, and display-ready payload structure. |
| Finding severity conventions | InformationSecurityGovernance | AIRMFCoverageDashboard, DataPrivacyGovernance, and ValueChainIntegrationReview | Define a shared severity taxonomy that other projects can map local risk levels into when needed. |
| Deduplication rules for security signals | InformationSecurityGovernance | AIRMFCoverageDashboard and any downstream finding consumers | Prevent duplicate collection and duplicate display of materially identical security findings. |
| Coverage scoring input schema | AIRMFCoverageDashboard | All producing projects | Standardize how evidence sufficiency, control coverage, gap state, and ownership roll up to portfolio status. |
| Common environment variable naming rules | Shared ownership: all child projects | All child projects | Publish a consistent naming convention for tenant IDs, client IDs, endpoints, SQL settings, Azure AI Search settings, and certificate paths. |

### Key Entities *(include if feature involves data)*

- **Child Project**: A bounded project unit with a stable name, owner-facing objective, dependencies, deliverables, and acceptance boundary.
- **Shared Contract**: A portfolio-standardized interface or schema used by multiple child projects, such as audit events, review results, identifiers, or metric payloads.
- **Evidence Source**: A real environment system or record stream that supplies dashboard data, findings, audit records, or review inputs.
- **Portfolio Dependency**: A prerequisite or producer-consumer relationship that constrains ordering but does not collapse project independence.
- **Coverage Indicator**: A structured signal showing whether a governance area has evidence, review status, and gap status suitable for AI RMF rollup.

## Non-Functional Requirements *(mandatory)*

- **NFR-001**: The portfolio decomposition MUST favor POC simplicity by limiting the design to seven primary child projects and avoiding any catch-all shared project that obscures ownership.
- **NFR-002**: The portfolio MUST preserve stateless service assumptions for application and dashboard backends unless a later child spec documents an explicit exception.
- **NFR-003**: The portfolio MUST require all user-facing applications and dashboards to use Entra ID authentication and least-privilege downstream access boundaries.
- **NFR-004**: The portfolio MUST require portfolio evidence, dashboard metrics, and findings to be traceable to real source systems and to include freshness expectations.
- **NFR-005**: The portfolio MUST require ARM-compatible IaC planning and explicit marking of any unavoidable manual deployment or configuration step.
- **NFR-006**: The portfolio MUST remain compatible with one combined environment and MUST avoid assumptions that require isolated dev, test, and prod stacks.
- **NFR-007**: The portfolio MUST require Python 3.12.3 compatibility and HTML5-friendly delivery patterns for later child-project defaults unless a child spec documents a justified exception.

## Documentation Validation *(mandatory)*

### Official Documentation Sources

- Microsoft Learn documentation for Azure OpenAI in Azure AI Foundry, including the REST and deployment guidance relevant to preview API usage.
- Microsoft Learn documentation for Azure AI Content Safety capabilities and review scenarios.
- Microsoft Learn documentation for Microsoft identity platform application registrations and Entra ID authentication flows.
- Microsoft Learn documentation for Azure SQL Database connectivity and platform behavior.
- Microsoft Learn documentation for Azure Functions timer-trigger and scheduled execution patterns.
- Microsoft Learn documentation for native ARM JSON deployment guidance and, where useful for interoperability context only, Bicep-to-ARM compatibility.
- Microsoft Learn overview documentation for Microsoft Defender, Microsoft Sentinel, Microsoft Purview, and Microsoft 365 service integration points.

### Validation Notes

- The portfolio explicitly preserves the approved Azure OpenAI endpoint, deployment name, and preview API version, and later child specs must label that API dependency as preview where it appears.
- The portfolio constrains identity design to Entra-backed authentication and per-service application registrations, consistent with Microsoft identity platform guidance.
- The portfolio constrains deployment design to ARM-compatible automation-first approaches and does not assume unsupported deployment tooling.
- If a desired governance control lacks direct Microsoft-native support, later child specs must document the gap and identify the closest Microsoft-native compensating control rather than inventing unsupported behavior.
- Azure SQL database name is confirmed as `aigovernadvworksdb`; each child project that depends on SQL must use that name unless a later amendment supersedes it.

## Security, Identity, and Secrets *(mandatory)*

- **Authentication Flow**: All user-facing child projects, including CommercialScripting and every dashboard project, must authenticate users with Entra ID before any governed application or dashboard interaction occurs.
- **Service Identity Boundary**: Each child project that calls Azure SQL, Azure OpenAI, Azure AI Content Safety, Microsoft security platforms, or other cloud resources must have its own Entra application registration and must not reuse another child project's registration.
- **Authorization Scope**: Later child specs must define least-privilege access for demo users, operators, privacy reviewers, security reviewers, Responsible AI reviewers, and portfolio stakeholders, with access limited to the project's own surfaces and required downstream resources. The privacy demonstration must include dedicated demo Entra users and groups that can show authorized versus unauthorized access outcomes.
- **Secrets Strategy**: Secrets must be supplied through OS environment variables, managed identity where feasible, or equivalent secure runtime configuration; secrets must never be stored in source code, static config committed to source control, or child-spec examples as live values.
- **Endpoint Isolation**: Each governance dashboard project must define and own its own application endpoint rather than assuming a shared portal runtime.

## Azure and IaC Design *(mandatory)*

- **Azure Services**: The portfolio assumes Azure OpenAI, Azure AI Content Safety where appropriate, Azure AI Search for allowlisted news retrieval, Azure SQL, Azure Functions where periodic review workflows are useful, Azure VM hosting, Entra ID, Defender, Sentinel, Purview, M365, and HTTPS with self-signed certificates on VMs. Sentinel, Defender, Purview, and M365 are treated as currently available for the planned demo scenarios.
- **IaC Approach**: Each child project must plan native ARM JSON infrastructure definitions for deployable artifacts in this portfolio.
- **Manual Steps**: Any unavoidable manual steps, such as tenant consent, self-signed certificate installation, endpoint binding, or VM-bound configuration prerequisites, must be named explicitly in later child specs and may not remain implicit assumptions.
- **Environment Dependencies**: The portfolio depends on one combined environment with tenant `MngEnvMCAP029189.onmicrosoft.com`, subscription `47da4b42-0493-49ff-b3c8-45df3ae06821`, resource group `AIGovernDemoRG`, the approved Azure OpenAI and Content Safety endpoints, the existing VM hosts, and the Contoso demo domain.

## Environment Variable Strategy *(mandatory)*

- **Required Variables**: Child projects should follow a common naming convention for runtime configuration, including variables for tenant ID, client ID, endpoint URIs, deployment names, API version, SQL server name, SQL database name, Azure AI Search settings, certificate paths, and feature-specific non-secret settings.
- **Secret Variables**: Any client secret, SQL credential, signing secret, or other sensitive runtime input must be treated as secret and sourced securely at runtime rather than committed.
- **Non-Secret Variables**: Environment-specific values such as endpoint URIs, deployment names, tenant names, resource group names, and dashboard feature toggles may be treated as non-secret when safe to do so, but must still be documented and versioned deliberately.

## Git and GitHub Setup *(mandatory)*

- **Repository Convention**: Every child project must use `AIGovenDemo<ProjectName>` as its repository name and `AIGovern<ProjectName>` as its directory name.
- **Branching / Protection Assumptions**: Each child project should use branch naming and review rules consistent with Spec-Driven Development so that specification, clarification, plan, checklist, tasks, and implementation can be reviewed in order.
- **Push Script Requirements**: Each child project should include a lightweight push or bootstrap script requirement in its later spec so repository initialization, remote creation, and baseline validation can be repeated consistently.

## Entra Application Registration Requirements *(mandatory)*

- **Application Registrations**: The portfolio expects one primary Entra application registration per child project that exposes a user-facing surface or consumes protected cloud resources.
- **Delegated / Application Permissions**: Later child specs must list only the delegated or application permissions required for their own scope and justify them against the project objective.
- **Redirect URIs / Audience**: User-facing child projects must define their own redirect URI and audience requirements, while non-user-facing service components must define resource access expectations without inheriting another project's client identity.

## Dashboard Data Sources and Metric Traceability *(mandatory when dashboards, metrics, or evidence are in scope)*

- **Data Source**: CommercialScripting application records, Azure SQL persistence, Defender signals, Sentinel signals, Purview metadata, M365 records where relevant, Azure AI review outputs, and other approved real environment sources.
- **Collection Method**: Each dashboard-producing child project must define a direct collection path, scheduled collection workflow, or query-based retrieval pattern from real source systems.
- **Metric Derivation**: Every metric, graph, table, status indicator, or finding must document the source records, calculation rule, filters, deduplication logic, and ownership of the metric.
- **Freshness / Update Rule**: Each child dashboard must declare whether data is near-real-time, on-demand, or periodic and what refresh behavior the demo promises.
- **Evidence Integrity Constraint**: Metrics, findings, alerts, and audit evidence MUST NOT be fabricated. Security findings should avoid duplicate collection from multiple signal paths, and each dashboard page must focus on one monitoring theme.

## Test Design *(mandatory)*

### Test Strategy

- **Levels**: Portfolio review, document validation, naming-convention validation, dependency-model validation, scaffold-generation validation, and downstream child-project traceability validation.
- **Tools**: Markdown review, checklist validation, branch and scaffold generation scripts, schema review artifacts, and later child-project test frameworks chosen per project.
- **Traceability**: Portfolio tests must map to user stories, functional requirements, and success criteria so the decomposition can be approved before any child-project planning begins.

### Test Cases

- **TC-001**: Validate that the portfolio contains exactly seven primary child projects with stable names, approved repository and directory conventions, and no misc project.
- **TC-002**: Validate that each child project lists objective, users, deliverables, services, dependencies, and an explicit reason it is independently testable and deliverable.
- **TC-003**: Validate that shared contracts, dependency graph, and prerequisite ordering are explicit enough for Step 3 planning.
- **TC-004**: Validate that mandatory constraints for real data, Entra identity boundaries, secret handling, database safety, and ARM-compatible deployment are preserved in the portfolio requirements.
- **TC-005**: Validate that child-project scaffolds can be generated from the naming rules and artifact expectations without guessing missing metadata.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The approved portfolio specification defines seven primary child projects, and 100% of the required governance areas and the CommercialScripting application map to one of those projects.
- **SC-002**: 100% of child projects have stable canonical names, repository names, directory names, objectives, dependencies, and independent delivery rationales.
- **SC-003**: 100% of shared cross-project dependencies that are required for Step 3 planning are represented as named shared contract candidates or explicit prerequisite relationships.
- **SC-004**: Child-project scaffolds can be generated for all seven projects without introducing naming ambiguity, missing artifact expectations, or undocumented dependency assumptions.
- **SC-005**: A reviewer can confirm from the portfolio alone that later child specs must preserve real-evidence rules, database safety, per-service Entra app registrations, secure runtime configuration, and automation-first ARM-compatible deployment.

## Assumptions

- The single combined demo environment is sufficient for portfolio decomposition and later child-project delivery planning.
- CommercialScripting remains the sole primary governed AI application in the Step 2 scope.
- HTML5 user-facing experiences and Python 3.12.3-compatible backend services remain the default implementation pattern for later child projects unless justified otherwise.
- Existing database tables are immutable, but new tables, views, schemas, and helper objects are allowed when child projects need durable review or audit persistence.
- Self-signed certificates on the existing VMs are acceptable for the demo environment even though they would not be suitable for production-grade deployment.
- A small, dedicated set of demo Entra users and groups will be created or assigned so privacy and authorization scenarios can be demonstrated with real identities.
- Required Sentinel, Defender, Purview, and M365 services, permissions, and licensing are already present for the planned demo scope.
- Native ARM JSON is the required IaC authoring format for this portfolio.

### Portfolio Risks and Open Questions

- Azure SQL-dependent child plans should treat `aigovernadvworksdb` as the confirmed database name and align connection and persistence design accordingly.
- The exact Microsoft signal sources that will provide deduplicated security findings across Defender, Sentinel, Entra, and M365 need to be fixed early to prevent duplicate-collection drift.
- The minimum shared identifier set for linking prompt, output, review result, and coverage scoring across all projects must be standardized before parallel child-project planning begins.
- The exact signal-selection strategy for Purview, Sentinel, Defender, and M365 still needs to be fixed early so downstream projects avoid redundant or low-value evidence paths.
- The criteria for when Azure Functions should be used for scheduled review workflows versus on-demand retrieval should be decided at child-project planning time to avoid unnecessary complexity.
- The indexing and refresh strategy for the allowlisted Azure AI Search news corpus still needs to be standardized so CommercialScripting can meet the 6-month freshness and source-URL requirements consistently.
