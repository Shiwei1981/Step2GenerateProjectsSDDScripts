---
agent: speckit.implement
---

# /speckit.implement  
  
Execute **Step 2: Program Decomposition Materialization** for the AIGovern Demo Program.  
  
Read and honor, in order:  
1. the approved Step 2 constitution  
2. the approved portfolio specification  
3. the clarification log / decision log  
4. the approved plan  
5. the checklist results  
6. the approved task list  
  
If the checklist result is `NO-GO`, stop and report the blockers instead of generating artifacts.  
  
## Objective  
  
Materialize the approved Step 2 decomposition into a complete portfolio scaffold that can drive Step 3 execution.  
  
This command MUST generate:  
- top-level portfolio documentation artifacts  
- one subdirectory per approved child project  
- seven project-specific Speckit command files inside each child project subdirectory  
  
This command is **not** allowed to implement business services, dashboards, Azure resources, or deployment scripts yet, except for minimal artifact scaffolding needed to support the project decomposition.  
  
## Required Top-Level Outputs  
  
Generate these top-level files in the current repository (or current Step 2 working directory):  
  
- `portfolio-overview.md`  
- `portfolio-project-list.md`  
- `portfolio-dependency-map.md`  
- `portfolio-shared-contracts.md`  
- `portfolio-decision-log.md`  
- `portfolio-doc-validation-register.md`  
  
You MAY also generate one machine-readable manifest:  
- `portfolio-manifest.yaml` or `portfolio-manifest.json`  
  
## Required Child Project Directories  
  
For each approved child project, create a subdirectory named:  
  
- `AIGovernCommercialScriptingApp`  
- `AIGovernDataPrivacyGovernance`  
- `AIGovernInformationSecurityGovernance`  
- `AIGovernConfabulationIntegrityReview`  
- `AIGovernValueChainComponentIntegrationReview`  
- `AIGovernHarmfulBiasHomogenizationReview`  
- `AIGovernNISTAIRMFCoverageDashboard`  
  
If the approved project list differs, create directories using the final approved naming convention:  
- `AIGovern<ProjectName>`  
  
## Required Files In Each Child Project Directory  
  
Inside each child project directory, create exactly these files:  
  
- `speckit.constitution.md`  
- `speckit.specify.md`  
- `speckit.clarify.md`  
- `speckit.plan.md`  
- `speckit.checklist.md`  
- `speckit.tasks.md`  
- `speckit.implement.md`  
  
## Child File Content Requirements  
  
Every child project file MUST be project-specific and must align with the portfolio-level decisions.  
  
### Child `speckit.constitution.md`  
Must define:  
- the child project purpose  
- project-specific scope and non-scope  
- non-negotiable engineering and documentation rules  
- security, identity, and deployment principles  
- testing and change-control rules  
- required naming and artifact conventions for that child project  
  
### Child `speckit.specify.md`  
Must define:  
- detailed functional requirements  
- prioritized user stories  
- measurable Given/When/Then acceptance scenarios  
- edge cases  
- non-functional requirements  
- required Azure/Microsoft service usage  
- data sources and output artifacts  
- dashboard requirements if relevant  
- DB usage boundaries  
- required tests and verifiable outcomes  
  
### Child `speckit.clarify.md`  
Must define:  
- the highest-value unresolved questions specific to that child project  
- assumptions if answers are unavailable  
- blockers vs non-blockers  
- official-doc validation concerns specific to that child project  
  
### Child `speckit.plan.md`  
Must define:  
- implementation planning approach for that child project  
- architecture direction  
- service interactions  
- deployment model  
- testing strategy  
- official documentation validation tasks  
- required IaC planning  
- environment variable planning  
- repo and delivery planning  
  
### Child `speckit.checklist.md`  
Must define:  
- quality gates before implementation  
- requirement preservation checks  
- security/identity checks  
- test-readiness checks  
- documentation-validation readiness checks  
- artifact completeness checks  
  
### Child `speckit.tasks.md`  
Must define:  
- dependency-ordered implementation tasks for that child project  
- spec update tasks if later doc validation changes the design  
- IaC, app code, tests, deployment, and verification tasks  
- GitHub repo preparation tasks using `AIGovenDemo<ProjectName>`  
  
### Child `speckit.implement.md`  
Must define:  
- how to execute that child project in Step 3  
- what files/code/infrastructure/scripts to create  
- how to handle secrets via environment variables  
- how to register the child app in Entra ID  
- how to validate APIs against official docs before locking integrations  
- what tests must pass before the child project is considered complete  
  
## Project-Specific Minimum Expectations  
  
Ensure each child project pack addresses the following:  
  
### 1. CommercialScriptingApp  
Must cover:  
- HTML5 frontend  
- Entra ID login  
- stateless Python HTTPS backend  
- Azure OpenAI through LangChain  
- Azure SQL integration  
- news retrieval within the last 6 months with URLs  
- generation history persistence  
- auditability and history search  
- VM deployment on `CommercialScriptingVM`  
- self-signed certificate and `aigovdemo.contoso.com`  
- environment variable strategy  
- tests and measurable acceptance outcomes  
  
### 2. DataPrivacyGovernance  
Must cover:  
- data labeling / classification governance approach  
- access-control demonstration strategy  
- authorized vs unauthorized access detection  
- dashboard metrics for sensitive data usage, actors, and violations  
- Purview-related official-doc validation  
- fallback plan if requested Purview pattern is not directly supported  
  
### 3. InformationSecurityGovernance  
Must cover:  
- attack-surface-aware monitoring model  
- integration with Defender / Azure Monitor / Policy / Sentinel where appropriate  
- deduplication of overlapping signals  
- dashboard design for security findings  
- database persistence of checks, reasoning, and results  
  
### 4. ConfabulationIntegrityReview  
Must cover:  
- periodic automated review workflow  
- Azure Function timer approach  
- hallucination / invalid-link / irrelevant-news / time-window / SQL-semantic issue detection  
- persistence of review inputs, logic, and outputs  
- dashboarding of review results and alerts  
  
### 5. ValueChainComponentIntegrationReview  
Must cover:  
- periodic automated review of component and dependency usage  
- reading project READMEs / design docs / dependency declarations  
- capturing versions  
- checking internet-reported security issues affecting used components  
- persistence and dashboarding of findings  
- limitations and evidence-quality constraints  
  
### 6. HarmfulBiasHomogenizationReview  
Must cover:  
- periodic review of generation history for harmful bias / inappropriate segmentation  
- Azure AI Content Safety usage where appropriate  
- persistence of review inputs, logic, and outputs  
- dashboarding of findings and trends  
  
### 7. NISTAIRMFCoverageDashboard  
Must cover:  
- ingestion of results from all other governance projects  
- daily coverage calculation model  
- quantitative score display  
- explanation of scoring logic  
- persistence of daily coverage reports  
- traceability to NIST AI RMF / AI 600-1 selected coverage areas  
  
## Top-Level Portfolio Artifact Content Requirements  
  
### `portfolio-overview.md`  
Must summarize:  
- program goal  
- environment  
- selected NIST risk areas  
- decomposition rationale  
- final project list  
  
### `portfolio-project-list.md`  
Must include a table with:  
- project name  
- directory  
- repo name  
- objective  
- dependencies  
- main services  
- main deliverables  
  
### `portfolio-dependency-map.md`  
Must describe:  
- dependency graph  
- critical path  
- shared contracts  
- which project produces data consumed by which other project  
  
### `portfolio-shared-contracts.md`  
Must define initial shared contracts such as:  
- generation history keys  
- audit event format  
- review result format  
- metric payload conventions  
- severity model  
- deduplication rules  
- coverage scoring inputs  
- common env-var naming patterns  
  
### `portfolio-decision-log.md`  
Must capture:  
- confirmed decisions  
- assumptions  
- unresolved items  
- impact if unresolved items change later  
  
### `portfolio-doc-validation-register.md`  
Must list, for each relevant integration:  
- service/capability  
- intended use  
- official docs to confirm  
- child projects affected  
- risk if invalid  
- fallback plan  
  
## Implementation Rules  
  
- Output all content in English.  
- Preserve consistency across all artifacts.  
- Do not leave child files as empty placeholders.  
- Do not use generic boilerplate if project-specific detail is required.  
- If an assumption is necessary, label it clearly.  
- If a requested capability looks unsupported, document the gap and the fallback path rather than silently omitting it.  
- If top-level and child-level requirements conflict, preserve the constitution and document the conflict in the decision log.  
- Do not generate secrets.  
- Do not hardcode credentials.  
- When a child project later requires secrets, instruct that they must be sourced from OS environment variables or equivalent secure runtime configuration.  
  
## Completion Criteria  
  
Step 2 implementation is complete only when:  
- all required top-level portfolio artifacts exist  
- every approved child project directory exists  
- every child directory contains all seven required Speckit files  
- each child file is meaningfully customized  
- naming is consistent across directory names, project names, and repo names  
- the artifacts are sufficient for an independent Step 3 Spec-Driven Development cycle per child project  






