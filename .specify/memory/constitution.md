<!--
Sync Impact Report
Version change: 1.0.0 -> 1.0.1
Modified principles:
- Template principle slot 1 -> I. Scope Fidelity
- Template principle slot 2 -> II. Spec-First Delivery
- Template principle slot 3 -> III. Independent Project Boundaries
- Template principle slot 4 -> IV. Official-Documentation-First Validation
- Template principle slot 5 -> V. Real Evidence, Not Fabrication
Added sections:
- Title and Purpose
- Scope and Non-Scope
- Architectural Baseline
- Delivery Workflow Rules
- Documentation Validation Rules
- Security and Identity Rules
- Deployment and IaC Rules
- Testing and Acceptance Rules
- Child Project Artifact Standard
- Governance
Removed sections:
- None
Templates requiring updates:
- ✅ .specify/templates/plan-template.md
- ✅ .specify/templates/spec-template.md
- ✅ .specify/templates/tasks-template.md
- ✅ .specify/templates/checklist-template.md
- ✅ .specify/scripts/bash/update-agent-context.sh
Follow-up TODOs:
- None
-->

# AIGovern Demo Program Step 2 Constitution

## Title and Purpose

This constitution governs Step 2, Program Decomposition, for the AIGovern Demo Program.
It defines the non-negotiable rules for decomposing the demo into child projects,
writing child project specifications, and enforcing pre-implementation quality gates.
This step authorizes portfolio decomposition and specification scaffolding only.
It MUST NOT be used to justify business-code delivery, dashboards, Azure resource buildout,
or deployment scripting beyond lightweight scaffolding files that directly support decomposition.

## Scope and Non-Scope

- Step 2 scope MUST cover portfolio decomposition for a Microsoft-cloud-based AI security
	and governance demo environment that demonstrates enterprise controls for Microsoft customers.
- The decomposition MUST support these in-scope domains: Azure environment and management
	tooling, Entra ID, Defender, Purview, Sentinel, M365, one or more governed AI applications,
	one or more security or governance projects with dashboards, and a NIST AI RMF coverage
	dashboard.
- The decomposition MUST support these selected governance and risk areas: Data Privacy,
	Information Security, Confabulation and Information Integrity, Value Chain and Component
	Integration, Harmful Bias or Homogenization, and NIST AI RMF coverage.
- The primary governed AI application in scope is CommercialScripting. Child projects that
	decompose this application MUST preserve the baseline characteristics already chosen:
	HTML5 frontend, stateless Python backend over HTTPS, Entra ID login, Azure OpenAI through
	LangChain, Azure SQL data access, internet news retrieval, durable generation history and
	audit data, and user search by user ID, session ID, and generation ID.
- No child project MAY expand the program into a SOC operations demo.
- No child project MAY introduce unrelated platform engineering, production-grade high
	availability design, production-scale performance engineering, or generic modernization work
	unless the parent requirement explicitly requires it.
- Step 2 outputs MUST be specifications, plans, checklists, tasks, and lightweight scaffolding
	files only.

## Architectural Baseline

- Child specs MUST treat the following environment baseline as authoritative input unless an
	amendment explicitly changes it: tenant `MngEnvMCAP029189.onmicrosoft.com`, primary operator
	account `weishi@MngEnvMCAP029189.onmicrosoft.com`, subscription
	`47da4b42-0493-49ff-b3c8-45df3ae06821`, and resource group `AIGovernDemoRG`.
- Azure OpenAI integrations MUST assume endpoint
	`https://contosoaigovdemo.openai.azure.com/`, deployment `gpt-5.3-chat`, and API version
	`2024-12-01-preview` until validated otherwise. Because this API version is preview, child
	specs MUST label that dependency as preview and record the validation source.
- Azure AI Content Safety integrations MUST assume endpoint
	`https://aigoverndemoacsapi.cognitiveservices.azure.com/`.
- Child specs that use Azure SQL MUST assume logical server
	`aigovernadvworksdb.database.windows.net` and database name `aigovernadvworksdb` unless a
	later amendment explicitly changes that baseline.
- Infrastructure and access assumptions MUST preserve the existing VM, domain, certificate, and
	GitHub baseline: `CommercialScriptingVM`, `AIGovernDevVM`, domain `aigovdemo.contoso.com`,
	self-signed certificates, and GitHub account `Shiwei1981`.

## Non-Negotiable Principles

### I. Scope Fidelity

Child projects MUST stay within the stated demo scope and within the specific decomposition
boundary assigned to them. Child projects MUST NOT hide scope expansion inside generic platform,
operations, or shared-services work. A child project that needs additional scope MUST document
the dependency explicitly and request a constitution-compliant amendment instead of expanding
silently.

Rationale: Step 2 exists to decompose the demo cleanly, not to invent new program scope.

### II. Spec-First Delivery

No implementation work MAY begin until specification, clarification, planning, checklisting,
and task generation are complete for the relevant child project. Major design decisions MUST be
traceable to explicit requirements, validated constraints, or documented assumptions. Assumptions
MUST be marked so they can be reviewed and resolved instead of becoming hidden design facts.

Rationale: The Step 2 output is the decision record that constrains later delivery.

### III. Independent Project Boundaries

Each child project MUST be independently specifiable, testable, and demonstrable. Shared
concerns MUST be documented as explicit interfaces, dependencies, or shared standards; they MUST
NOT be buried inside a vague miscellaneous project. If a proposed child project cannot be
demonstrated or accepted independently, it MUST be decomposed again.

Rationale: Independent boundaries reduce ambiguity and make later implementation measurable.

### IV. Official-Documentation-First Validation

Any API, SDK, service capability, authentication method, deployment pattern, or security
control committed into a child spec MUST be validated against current official documentation
before the child spec is approved. Deprecated, retired, preview-only, or region-limited
interfaces MUST be labeled explicitly. If official Microsoft documentation does not directly
support a desired control, the spec MUST document the gap and MUST propose the closest
Microsoft-native compensating control.

Rationale: This demo is for Microsoft customers, so design claims must be defensible.

### V. Real Evidence, Not Fabrication

Dashboards, findings, alerts, metrics, audit records, and governance evidence MUST trace to
real data collected from the demo environment or real generated records. Child specs MUST define
the system of record, collection path, refresh behavior, and metric derivation for every
dashboard or evidence surface they introduce. Fabricated metrics, seeded findings represented as
real findings, or synthetic audit history presented as live evidence are prohibited.

Rationale: Governance claims lose value if the evidence pipeline is fictional.

### VI. Security and Identity by Default

All user-facing applications and dashboards MUST require Entra ID authentication. Each
application or service MUST use its own Entra application registration when it accesses other
cloud resources. Secrets MUST NOT be hardcoded. Child specs MUST define how secrets come from OS
environment variables, managed identity, or other Entra-based mechanisms where feasible, along
with least-privilege permission boundaries.

Rationale: Identity and secret handling are core parts of the demo, not optional hardening.

### VII. Automation-First Deployment

Cloud deployment design MUST be automation-first and ARM-compatible. If Bicep is used for
authoring, deployable ARM-compatible artifacts or build outputs MUST remain available. Any
unavoidable manual step MUST be marked explicitly, justified, and placed behind an acceptance
gate so that manual work is visible rather than implicit.

Rationale: Repeatable Microsoft-cloud demos require reproducible environment setup.

### VIII. Simplicity for POC

Child designs SHOULD prefer lightweight, cloud-native, low-complexity approaches. Services that
the parent requirements define as stateless MUST remain stateless. Unless a requirement or
validated constraint says otherwise, default technology choices SHOULD favor Python 3.12.3
compatibility for backend logic and HTML5 clients for user-facing web experiences.

Rationale: The goal is a credible proof of concept, not maximal architecture.

### IX. Data Preservation and Database Safety

Existing database tables MUST NOT be modified by Step 2-approved designs. New tables, views,
schemas, or helper objects MAY be proposed when justified by the child spec. Durable history,
audit, review outputs, and governance evidence SHOULD be stored in SQL-backed persistence rather
than VM local disk unless a documented exception is approved.

Rationale: The environment must remain stable while still supporting durable demo evidence.

### X. Testability and Measurable Acceptance

Every child project MUST include prioritized user stories, Given/When/Then acceptance scenarios,
edge cases, non-functional requirements, explicit test design, test tools, and concrete test
cases. Every promised outcome MUST be verifiable through observable behavior, inspectable data,
or documented evidence. Vague claims such as secure, scalable, or production-ready are invalid
unless paired with measurable acceptance criteria.

Rationale: If a child project cannot be verified, it is not decomposed well enough.

### XI. Documentation and Change Discipline

If implementation discovery, documentation validation, or environment inspection changes the
design, the relevant spec, plan, checklist, tasks, and supporting documentation MUST be updated
before implementation continues. Design drift is not allowed. Superseded assumptions MUST be
replaced or retired explicitly.

Rationale: The documents produced in Step 2 are control artifacts and must stay current.

## Delivery Workflow Rules

- Step 2 work MUST follow this order for each approved child project: decomposition decision,
	specification, clarification, implementation plan, checklist, task generation, and only then
	later-step implementation.
- A child project MUST NOT enter implementation planning until its scope boundary, interfaces,
	and dependencies are explicit.
- A child project MUST NOT enter implementation until all blocking clarifications are resolved or
	explicitly accepted as documented assumptions by the responsible reviewer.
- Portfolio decomposition MUST separate governed applications, governance controls, dashboards,
	and shared foundations into independently reviewable units.
- Lightweight scaffolding files MAY be created in Step 2 only when they directly support
	decomposition, specification quality, or later automation.

## Documentation Validation Rules

- Every child spec MUST include official documentation references for Microsoft services, SDKs,
	authentication models, deployment patterns, and governance controls that the design depends on.
- Each official reference MUST support a concrete design claim; citation dumping without a design
	link is not sufficient.
- Preview, deprecated, or unsupported interfaces MUST be labeled where they appear in the spec,
	plan, and acceptance constraints.
- Documentation gaps, capability mismatches, or ambiguous runtime facts MUST be captured as open
	clarifications or documented assumptions. They MUST NOT be hidden by invented detail.
- Child specs that depend on Azure SQL MUST use database name `aigovernadvworksdb` and MUST NOT
	reintroduce the previously ambiguous runtime name without new evidence and an explicit
	amendment.

## Security and Identity Rules

- Child specs MUST define the Entra ID authentication path for every user-facing application,
	dashboard, or API surface.
- Child specs MUST define the Entra application registration boundary for each application or
	service that calls Azure resources or Microsoft SaaS services.
- Secrets handling MUST specify environment variables, managed identity, or other
	Entra-compatible secret delivery paths. Plaintext secrets in source, specs, scripts, or sample
	code are prohibited.
- Permission requirements MUST be least-privilege and MUST be explicit enough to review before
	implementation begins.

## Deployment and IaC Rules

- Child specs MUST describe the Azure and IaC design needed for their scope, including resource
	dependencies, deployment order, and manual exceptions.
- IaC design MUST remain ARM-compatible. Bicep MAY be the authoring language, but the deployable
	artifact path MUST stay available.
- Deployment design MUST distinguish between reusable platform scaffolding and child-project
	resources so that ownership and testing remain clear.
- Manual deployment or configuration steps MUST be enumerated as exceptions, not implied defaults.

## Testing and Acceptance Rules

- Before any implementation begins in later steps, each child project MUST have an approved spec,
	an implementation plan with a passing constitution check, a checklist with no unresolved
	blocking items, and a task list traceable to stories and requirements.
- Every child spec MUST define measurable success criteria, acceptance scenarios, edge cases,
	non-functional requirements, test tools, and named test cases.
- Acceptance criteria MUST be framed so reviewers can determine pass or fail without interpreting
	intent.
- Dashboard and evidence-producing projects MUST define how reviewers validate data source
	correctness, metric derivation, and freshness using real environment evidence.

## Child Project Artifact Standard

- Each approved child project MUST use a subdirectory named `AIGovern<ProjectName>`.
- Each approved child project MUST use a GitHub repository name that follows the convention
	`AIGovenDemo<ProjectName>`.
- The required command-file baseline MUST be exactly these seven files, with no renaming,
	merging, or omission:
	- `speckit.constitution.md`
	- `speckit.specify.md`
	- `speckit.clarify.md`
	- `speckit.plan.md`
	- `speckit.checklist.md`
	- `speckit.tasks.md`
	- `speckit.implement.md`
- Additional command or guidance files MAY be added only if they do not weaken, replace, or
	obscure the required baseline set.
- Each child project specification set MUST force the following content before implementation is
	approved:
	- Detailed functional requirements
	- User stories prioritized by value
	- Given/When/Then acceptance scenarios
	- Edge cases
	- Non-functional requirements
	- Test design, test tools, and test cases
	- Azure and IaC design
	- Environment variable strategy
	- Git and GitHub setup requirements, including push-script requirements
	- Entra application registration requirements
	- Dashboard data-source definition and metric traceability

## Governance

- This constitution is the highest-priority working agreement for Step 2 decomposition and spec
	scaffolding in this repository. Specs, plans, checklists, tasks, prompts, and supporting
	scripts MUST comply with it.
- Every child-project review MUST include an explicit constitution compliance check before the
	child project is approved for later implementation.
- Amendments MUST document the reason for change, the impacted principles or sections, affected
	templates or guidance files, and any migration work needed for existing child specs.
- Versioning policy MUST follow semantic versioning for the constitution itself: MAJOR for
	incompatible governance changes or principle removals, MINOR for new principles or materially
	expanded obligations, and PATCH for clarifications that do not change obligations.
- Ratification occurs when this document is adopted into `.specify/memory/constitution.md`.
	Later amendments MUST update the Sync Impact Report and `Last Amended` date.

**Version**: 1.0.1 | **Ratified**: 2026-03-31 | **Last Amended**: 2026-03-31
