# Implementation Plan: Step 2 Program Decomposition

**Branch**: `001-portfolio-decomposition` | **Date**: 2026-03-31 | **Spec**: [/home/shiwei/AIGovernDemoCode/Step2GenerateProjectsSDDScripts/specs/001-portfolio-decomposition/spec.md](/home/shiwei/AIGovernDemoCode/Step2GenerateProjectsSDDScripts/specs/001-portfolio-decomposition/spec.md)
**Input**: Feature specification from `/specs/001-portfolio-decomposition/spec.md`

## Summary

Turn the approved Step 2 portfolio decomposition into an execution-ready planning package for Step 3 by finalizing the seven child-project boundaries, defining shared contracts, sequencing portfolio work, and specifying the artifact set required to generate project-specific Speckit spec packs. The plan preserves clarified portfolio decisions: dedicated demo Entra users and groups for privacy scenarios, separate applications and endpoints for governance dashboards, Azure AI Search over an allowlisted internet-news corpus for CommercialScripting retrieval, native ARM JSON for IaC authoring, and a confirmed Azure SQL database name of `aigovernadvworksdb`.

## Technical Context

**Language/Version**: Markdown planning artifacts; downstream child projects default to Python 3.12.3-compatible backends and HTML5 clients  
**Primary Dependencies**: SpecKit command workflow, Microsoft Learn validation sources, Entra ID, Azure OpenAI, Azure AI Search, Azure SQL, Azure AI Content Safety, Defender, Sentinel, Purview, M365  
**Storage**: Markdown artifacts in `specs/001-portfolio-decomposition/`; shared-contract definitions assume Azure SQL-backed persistence for runtime evidence in later child projects  
**Testing**: Document review, checklist validation, contract review, scaffold-generation validation, later pytest-based child-project testing where applicable  
**Target Platform**: Linux-based repository workspace for planning; one combined Microsoft cloud demo environment for later child projects  
**Project Type**: Portfolio decomposition and child-project spec-pack planning  
**Performance Goals**: No quantified runtime target at Step 2; planning outputs must be specific enough to enable independent child-project acceptance tests  
**Constraints**: Spec-first only, no implementation code, no existing-table modification, native ARM JSON only, separate dashboard endpoints, per-service Entra app registrations, real-evidence dashboards, self-signed certificates on VMs, no SOC demo  
**Scale/Scope**: Seven approved child projects, one combined demo environment, one governed app, six governance/dashboard projects, one portfolio planning branch

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [x] Scope fidelity confirmed: this plan stays within Step 2 decomposition, child spec-pack generation, and planning artifacts only.
- [x] Spec-first confirmed: implementation is out of scope and all decisions are traceable to the approved spec, clarification log, and constitution.
- [x] Independent boundary confirmed: each child project has a discrete purpose, inputs, outputs, and dependency model.
- [x] Official documentation validation recorded: the plan creates a dedicated validation workstream for every external Microsoft dependency and labels preview dependencies.
- [x] Real-evidence rule satisfied: dashboard-producing child projects are constrained to real data sources, traceable metrics, and one monitoring theme per page.
- [x] Security and identity design defined: Entra authentication, per-service app registrations, dedicated privacy demo identities, and secret-delivery rules are explicitly planned.
- [x] Deployment and IaC design defined: automation-first deployment remains required and native ARM JSON is the approved authoring format for this portfolio.
- [x] Data-safety rule satisfied: existing database tables remain immutable and the confirmed database name `aigovernadvworksdb` is carried into the plan.
- [x] Testability confirmed: acceptance scenarios, non-functional constraints, test-design expectations, and child-spec test obligations are explicit.
- [x] Child-project standard confirmed: naming, command-file baseline, Git/GitHub rules, environment variable strategy, Entra requirements, and metric traceability are all in scope for the spec packs.

## Planning Basis

### Decided

- The approved child-project set is seven projects: CommercialScripting, DataPrivacyGovernance, InformationSecurityGovernance, InformationIntegrityReview, ValueChainIntegrationReview, BiasHomogenizationReview, and AIRMFCoverageDashboard.
- The Azure SQL database name is `aigovernadvworksdb`.
- Data Privacy scenarios require dedicated demo Entra users and groups for authorized-versus-unauthorized access demonstrations.
- Governance dashboards remain separate applications with separate endpoints.
- Sentinel, Defender, Purview, and M365 services, permissions, and licensing are available for the planned demo scenarios.
- CommercialScripting news retrieval uses Azure AI Search over an allowlisted internet-news corpus with source URLs and a six-month freshness rule.
- Native ARM JSON is the required IaC authoring format for the portfolio.

### Assumed

- DNS and self-signed certificate trust remain demo-environment acceptance topics rather than public-production requirements.
- Purview and DLP label-driven controls may need compensating controls if direct support for the exact data path is not validated in documentation.
- Language behavior for user-facing experiences remains to be specified at child-project level.
- Exact M365 signal selection and Azure Functions scheduling boundaries are planning-time validation items, not decomposition blockers.

### Binding Constraints

- Step 2 remains planning-only; no application code, Azure resources, or production scripts are created.
- Existing database tables must not be modified.
- All user-facing applications and dashboards require Entra ID authentication.
- Each resource-consuming application or service requires its own Entra app registration.
- Dashboard evidence must be real, dynamically collected, deduplicated where needed, and not fabricated.
- Child spec packs must be project-specific and sufficient to drive Step 3 independently.

## Approved Child Project Boundaries

### 1. CommercialScripting

- **Purpose**: Define the governed AI application that produces the primary user journeys, generation records, and audit evidence consumed by the governance portfolio.
- **Scope**: HTML5 client, stateless Python backend over HTTPS, Entra login, Azure OpenAI via LangChain, Azure AI Search-backed allowlisted news retrieval, SQL-backed generation history and audit data, and search by user ID, session ID, and generation ID.
- **Explicit Non-Scope**: No admin UI, no SOC workflow, no shared hosting for governance dashboards, no production HA redesign.
- **Primary Inputs**: User identity, prompt content, Azure OpenAI deployment, indexed allowlisted news corpus, SQL configuration, approved endpoint and certificate assumptions.
- **Primary Outputs**: Generation records, audit events, source-grounding references, search results, and application-specific runtime evidence.
- **Key Dependencies**: Shared identifier model, audit schema, review-result references, Azure OpenAI validation, Azure AI Search validation, SQL auth validation.
- **Why Separate**: It is the evidence-producing business application and must be specifiable and testable independently before downstream governance projects can consume its records.

### 2. DataPrivacyGovernance

- **Purpose**: Define how privacy risks, retention, access boundaries, and sensitive-data handling are demonstrated using real CommercialScripting evidence.
- **Scope**: Privacy dashboard application, privacy evidence model, retention logic, access-scenario matrix, identity-based filtering, and privacy-specific findings.
- **Explicit Non-Scope**: No security signal normalization, no AI integrity scoring, no portfolio-wide coverage aggregation.
- **Primary Inputs**: CommercialScripting audit events, generation history, demo Entra users and groups, Purview and M365 signals where validated.
- **Primary Outputs**: Privacy findings, privacy metrics, scenario evidence, and review results.
- **Key Dependencies**: Audit schema, identity model, review-result schema, Purview and DLP feasibility validation.
- **Why Separate**: Privacy governance has distinct users, acceptance criteria, and identity-scenario requirements that must not be diluted into a generic governance portal.

### 3. InformationSecurityGovernance

- **Purpose**: Define how security posture and findings for the governed app and environment are collected, deduplicated, and presented.
- **Scope**: Security dashboard application, normalized finding model, severity conventions, deduplication keys, and source-traceable security metrics.
- **Explicit Non-Scope**: No incident response workflow, no SOC operations, no privacy policy modeling.
- **Primary Inputs**: CommercialScripting runtime evidence, Defender signals, Sentinel signals, Entra security-related signals, M365 security signals where applicable.
- **Primary Outputs**: Security findings, deduplicated metrics, evidence trace maps, severity-rated outputs.
- **Key Dependencies**: Deduplication contract, severity contract, source-signal validation, app and environment identity boundaries.
- **Why Separate**: Security signal handling requires its own source-validation and deduplication logic that would overcomplicate unrelated governance projects.

### 4. InformationIntegrityReview

- **Purpose**: Define review workflows for confabulation and information-integrity evidence in CommercialScripting outputs.
- **Scope**: Integrity review dashboard application, review queue, evidence links from prompts to sources, review outcomes, and remediation states.
- **Explicit Non-Scope**: No privacy retention modeling, no security finding aggregation, no portfolio coverage rollup.
- **Primary Inputs**: CommercialScripting prompts, outputs, source references, generation identifiers, Azure OpenAI behavior, review criteria.
- **Primary Outputs**: Integrity review results, evidence-backed classifications, reviewer rationale, remediation status.
- **Key Dependencies**: Generation identity contract, review-result schema, Azure OpenAI validation, LangChain compatibility validation.
- **Why Separate**: Integrity review has unique reviewer workflows and evidence semantics that must remain isolated from other governance functions.

### 5. ValueChainIntegrationReview

- **Purpose**: Define governance over upstream dependencies, service trust boundaries, component provenance, and integration assumptions.
- **Scope**: Component inventory, dependency map, trust-boundary dashboard application, compensating-control notes, and integration-specific findings.
- **Explicit Non-Scope**: No application runtime prompt review, no security alert normalization, no portfolio scoring.
- **Primary Inputs**: Approved component list, service dependencies, official documentation validation outcomes, CommercialScripting architecture references.
- **Primary Outputs**: Dependency inventory records, integration findings, trust-boundary visuals, capability-gap notes.
- **Key Dependencies**: Dependency inventory contract, official-doc validation register, Purview and service-capability validation.
- **Why Separate**: Value-chain analysis depends on architecture and vendor-service relationships rather than on the user-facing flows owned by other projects.

### 6. BiasHomogenizationReview

- **Purpose**: Define review of harmful bias or homogenization risks using real prompts, outputs, and review evidence.
- **Scope**: Bias review dashboard application, review workflow, reviewer evidence storage, bias outcome schema, Azure AI Content Safety usage where appropriate.
- **Explicit Non-Scope**: No privacy role matrix, no security alert rollup, no AI RMF portfolio scoring.
- **Primary Inputs**: CommercialScripting prompts and outputs, generation identifiers, Azure AI Content Safety outputs where validated, reviewer annotations.
- **Primary Outputs**: Bias review results, evidence links, reviewer notes, mitigations and status.
- **Key Dependencies**: Review-result schema, generation identity contract, Azure AI Content Safety validation, Content Safety coverage limitations.
- **Why Separate**: Bias and homogenization review requires distinct review criteria and evidence paths that should not be hidden under a generic integrity review umbrella.

### 7. AIRMFCoverageDashboard

- **Purpose**: Define the portfolio-wide AI RMF coverage dashboard that consumes evidence from the other six projects.
- **Scope**: Coverage dashboard application, scoring inputs, rollup model, project-to-control mapping, gap views, and portfolio evidence status.
- **Explicit Non-Scope**: No direct source collection from raw application telemetry where producing projects already own the evidence contract.
- **Primary Inputs**: Review results, metrics, findings, and evidence status payloads from all six producing projects.
- **Primary Outputs**: Portfolio coverage scores, coverage gap views, evidence sufficiency summaries, cross-project rollups.
- **Key Dependencies**: Coverage scoring contract, dashboard metric payload contract, stable upstream producer outputs.
- **Why Separate**: It is a pure aggregation and reporting consumer with a distinct stakeholder audience and must remain independent from producing projects.

## Shared Architecture and Contract Plan

| Shared Contract | Owning Project | Consumers | Stability Priority | Likely Database Artifact | Planning Notes |
|---|---|---|---|---|---|
| Generation record identity model | CommercialScripting | All governance projects, AIRMFCoverageDashboard | Critical | Yes | Standardize user ID, session ID, generation ID, prompt reference, and cross-project correlation keys before child specs proceed in parallel. |
| Audit record schema | CommercialScripting | All governance projects, AIRMFCoverageDashboard | Critical | Yes | Include actor, action, timestamp, source system, evidence reference, and outcome fields. |
| Review result schema | Shared ownership: DataPrivacyGovernance, InformationIntegrityReview, BiasHomogenizationReview, InformationSecurityGovernance, ValueChainIntegrationReview | AIRMFCoverageDashboard | Critical | Yes | Use a common minimum schema with project-specific extensions to avoid incompatible review payloads. |
| Dashboard metric payload conventions | Shared ownership: all dashboard projects | AIRMFCoverageDashboard | High | Maybe | Normalize metric name, source, derivation rule, filters, freshness, and visualization-friendly payload structure. |
| Finding severity conventions | InformationSecurityGovernance | AIRMFCoverageDashboard, DataPrivacyGovernance, ValueChainIntegrationReview | High | Maybe | Security owns the base severity taxonomy; other projects may map local risk levels into it when useful. |
| Deduplication rules for security signals | InformationSecurityGovernance | AIRMFCoverageDashboard | Critical | Maybe | Deduplicate by source signal identity, affected asset, time window, and normalized finding type. |
| Coverage scoring input schema | AIRMFCoverageDashboard | All producing projects | Critical | Yes | Define required rollup inputs early so producing projects know what evidence status to publish. |
| Common environment variable naming rules | Shared ownership: all child projects | All child projects | High | No | Publish a naming convention for tenant IDs, client IDs, endpoints, SQL settings, AI Search settings, and certificate paths. |

## Documentation Validation Plan

| Service / Capability | Intended Use in This Demo | Official Documentation to Verify | Risk if Unsupported | Fallback Approach |
|---|---|---|---|---|
| Azure OpenAI API version `2024-12-01-preview` | CommercialScripting generation and downstream review evidence | Microsoft Learn Azure OpenAI REST and API-version documentation | Preview mismatch or unsupported fields could break child-spec assumptions | Pin to a supported API version documented in validation and update specs before implementation |
| LangChain compatibility | CommercialScripting backend orchestration | LangChain and Azure OpenAI integration documentation | SDK mismatch could invalidate app/backend assumptions | Use direct Azure OpenAI SDK or REST integration in child spec if compatibility is insufficient |
| Azure SQL authentication pattern | Runtime access for app and dashboards | Microsoft Learn Azure SQL auth and connection guidance | Auth or connectivity constraints could block data-backed dashboards | Use the closest documented Entra or secure-credential pattern and update the child spec |
| Entra ID app registration and token flow | User-facing auth and service-to-service access | Microsoft identity platform and Entra ID app registration docs | Incorrect flow choice could block auth or over-privilege design | Document the supported flow and reduce scope rather than invent unsupported auth behavior |
| Purview labeling, access, and audit feasibility | DataPrivacyGovernance and ValueChainIntegrationReview | Microsoft Learn Purview labeling, audit, and DLP guidance | Direct label-based controls may not support the actual demo data path | Use the closest Microsoft-native compensating control and document the gap explicitly |
| Defender / Sentinel / Monitor / Policy signal sources | InformationSecurityGovernance evidence collection | Microsoft Learn docs for Defender, Sentinel, Azure Monitor, and Azure Policy signal availability | Duplicate or unusable signals could make the dashboard misleading | Narrow to validated source systems and deduplicate at contract level |
| Azure AI Content Safety API | BiasHomogenizationReview evidence and review aids | Microsoft Learn Content Safety API docs | Coverage gaps or unsupported operation modes could weaken review claims | Keep Content Safety as an assistive signal and preserve human review ownership |
| Azure Functions timer-trigger patterns | Scheduled review refreshes and coverage rollups | Microsoft Learn Azure Functions timer-trigger docs | Unsupported scheduling assumptions could complicate later child plans | Use on-demand retrieval or VM-scheduled jobs if timer triggers do not fit |
| Native ARM JSON deployment patterns | Child-project IaC delivery | Microsoft Learn ARM JSON deployment docs | Authoring friction or capability mismatch could slow Step 3 | Keep ARM JSON authoritative and narrow child-project deployment scope if needed |
| Azure AI Search corpus indexing and retrieval | CommercialScripting news retrieval | Microsoft Learn Azure AI Search indexing and retrieval docs | Freshness or URL retrieval may be harder than assumed | Reduce to a smaller allowlisted corpus with explicit refresh steps and documented limitations |

## Delivery Sequence

### Portfolio-Wide Sequencing

1. Finalize shared contracts and documentation-validation register.
2. Generate the child-project directories and project-specific Speckit command files.
3. Run Step 3 `/speckit.specify` for CommercialScripting first.
4. Run Step 3 `/speckit.specify` in parallel for DataPrivacyGovernance, InformationSecurityGovernance, InformationIntegrityReview, ValueChainIntegrationReview, and BiasHomogenizationReview once shared contracts are stable.
5. Run Step 3 `/speckit.specify` for AIRMFCoverageDashboard after producer contracts are fixed.

### Prerequisites

- Confirm stable project names and top-level artifact inventory.
- Confirm shared contracts at least at minimum-field level.
- Confirm official-doc validation register ownership.
- Confirm environment-variable naming convention and Entra app-registration rule.

### Parallelizable Work

- Documentation validation tasks can start in parallel once the register exists.
- The five governance producer projects can begin child-spec drafting in parallel after shared contracts are frozen enough for independent work.
- Child command-file generation can be parallelized because the baseline set is identical even though content is project-specific.

### Critical Path

Shared contracts -> CommercialScripting spec pack -> producer governance spec packs -> coverage-dashboard spec pack

### Recommended Order for Step 3 Execution

1. CommercialScripting
2. DataPrivacyGovernance
3. InformationSecurityGovernance
4. InformationIntegrityReview
5. ValueChainIntegrationReview
6. BiasHomogenizationReview
7. AIRMFCoverageDashboard

## Child Project Spec Pack Generation Plan

Each approved child project receives these seven command files:

- `speckit.constitution.md`
- `speckit.specify.md`
- `speckit.clarify.md`
- `speckit.plan.md`
- `speckit.checklist.md`
- `speckit.tasks.md`
- `speckit.implement.md`

Project-specific tailoring applies to all seven files; generating a baseline file set without project-boundary-specific content does not satisfy Step 2 completion criteria.

Each child spec pack must be tailored to its project boundary and must include:

- Functional requirements tied to the project objective.
- Prioritized user stories for that project's primary users.
- Given/When/Then acceptance scenarios with measurable pass conditions.
- Edge cases relevant to the project's evidence sources and constraints.
- Non-functional requirements tied to identity, evidence, and POC simplicity.
- Architecture notes, including upstream and downstream contract dependencies.
- Official-doc validation requirements specific to that project's Microsoft services.
- Test design, tools, named test cases, and expected inputs and outputs.
- IaC and deployment expectations using native ARM JSON and explicit manual exceptions.
- Environment-variable strategy and secret-handling rules.
- GitHub repo details and push/bootstrap expectations.
- Entra app registration requirements and least-privilege permission boundaries.
- Dashboard data-source and metric-traceability rules for dashboard-producing projects.

## Output Artifact Plan

Step 2 should produce these top-level artifacts:

- `portfolio-overview.md`
- `portfolio-project-list.md`
- `portfolio-dependency-map.md`
- `portfolio-shared-contracts.md`
- `portfolio-decision-log.md`
- `portfolio-doc-validation-register.md`
- `portfolio-manifest.yaml`
- One subdirectory per approved child project:
  - `AIGovernCommercialScripting`
  - `AIGovernDataPrivacyGovernance`
  - `AIGovernInformationSecurityGovernance`
  - `AIGovernInformationIntegrityReview`
  - `AIGovernValueChainIntegrationReview`
  - `AIGovernBiasHomogenizationReview`
  - `AIGovernAIRMFCoverageDashboard`
- Seven Speckit command files inside each child project subdirectory.

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Unsupported Microsoft feature assumptions | Child specs could promise unsupported controls | Keep a mandatory documentation-validation register and require explicit fallback or compensating controls |
| Missing or misconfigured demo identities | Privacy and authorization scenarios become untestable | Create dedicated demo Entra users and groups before child planning proceeds |
| Ambiguous shared contracts | Parallel child-spec work drifts into incompatible schemas | Freeze minimum-field contracts before Step 3 spec generation begins |
| Dashboard signal duplication | Security dashboards become misleading | Standardize deduplication keys and validated source lists early |
| Internet-source instability | CommercialScripting news grounding becomes inconsistent | Keep an allowlisted AI Search corpus and explicitly validate indexing and refresh strategy |
| Certificate and hostname trust issues | Dashboard and app access may fail in demos | Document manual trust steps and endpoint assumptions explicitly in child plans |

## Exit Criteria

Step 2 is complete only when:

- The child project list is final and stable.
- Dependencies and shared contracts are documented sufficiently for independent child specs.
- Major blockers are resolved or explicitly accepted as assumptions.
- The top-level portfolio artifacts are created.
- The approved child project directories exist.
- All required Speckit command files exist in each child project directory.
- The child instructions are project-specific enough to drive Step 3 independently.

## Project Structure

### Documentation (this feature)

```text
specs/001-portfolio-decomposition/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── audit-record-contract.md
│   ├── coverage-scoring-contract.md
│   ├── dashboard-metric-payload-contract.md
│   ├── environment-variable-convention-contract.md
│   ├── generation-identity-contract.md
│   ├── review-result-contract.md
│   └── security-deduplication-contract.md
└── tasks.md
```

### Source Code (repository root)

```text
.specify/
specs/
└── 001-portfolio-decomposition/

# Planned Step 2 outputs after portfolio generation
portfolio-overview.md
portfolio-project-list.md
portfolio-dependency-map.md
portfolio-shared-contracts.md
portfolio-decision-log.md
portfolio-doc-validation-register.md
portfolio-manifest.yaml
AIGovernCommercialScripting/
AIGovernDataPrivacyGovernance/
AIGovernInformationSecurityGovernance/
AIGovernInformationIntegrityReview/
AIGovernValueChainIntegrationReview/
AIGovernBiasHomogenizationReview/
AIGovernAIRMFCoverageDashboard/
```

**Structure Decision**: This feature is documentation-first. The active repository holds the portfolio planning artifacts under `specs/001-portfolio-decomposition/`, and the plan defines the top-level artifact set plus the future child-project directories to be generated as the Step 2 deliverable.

## Complexity Tracking

No constitution violations require justification in this plan.
