---
agent: speckit.plan
---


# /speckit.plan  
  
Create the **Step 2 program decomposition plan** for the AIGovern Demo Program after specification and clarification are available.  
  
This command plans how the approved portfolio decomposition will be turned into concrete child-project spec packs for Step 3.  
  
## Objective  
  
Produce an execution-ready plan that:  
1. finalizes the approved child project boundaries,  
2. defines shared contracts and dependency rules,  
3. identifies official-documentation validation work,  
4. sequences the portfolio work,  
5. and prepares the generation of child project directories and their Speckit command files.  
  
This is still a **specification/planning activity**. Do **not** implement application code, Azure resources, or production scripts in this step.  
  
## Inputs  
  
Use the following as mandatory inputs:  
- the approved Step 2 constitution  
- the approved portfolio specification  
- the clarification log and provisional decisions  
- the stated environment and platform constraints  
- the business and governance goals  
  
## Planning Principles  
  
The plan MUST follow these principles:  
- spec-first, implementation-later  
- official documentation before final API commitment  
- independent child projects with explicit dependencies  
- real-data dashboards only  
- minimal complexity for POC  
- automation-first deployment design  
- no modification of existing database tables  
- explicit identity and secret handling rules  
- measurable acceptance and test design required in every child project  
  
## Default Approved Child Project Set  
  
Unless clarification changes the boundaries, plan for these seven child projects:  
  
1. **CommercialScriptingApp**  
2. **DataPrivacyGovernance**  
3. **InformationSecurityGovernance**  
4. **ConfabulationIntegrityReview**  
5. **ValueChainComponentIntegrationReview**  
6. **HarmfulBiasHomogenizationReview**  
7. **NISTAIRMFCoverageDashboard**  
  
Directory naming convention:  
- `AIGovernCommercialScriptingApp`  
- `AIGovernDataPrivacyGovernance`  
- `AIGovernInformationSecurityGovernance`  
- `AIGovernConfabulationIntegrityReview`  
- `AIGovernValueChainComponentIntegrationReview`  
- `AIGovernHarmfulBiasHomogenizationReview`  
- `AIGovernNISTAIRMFCoverageDashboard`  
  
GitHub repo naming convention:  
- `AIGovenDemoCommercialScriptingApp`  
- `AIGovenDemoDataPrivacyGovernance`  
- `AIGovenDemoInformationSecurityGovernance`  
- `AIGovenDemoConfabulationIntegrityReview`  
- `AIGovenDemoValueChainComponentIntegrationReview`  
- `AIGovenDemoHarmfulBiasHomogenizationReview`  
- `AIGovenDemoNISTAIRMFCoverageDashboard`  
  
If the approved specification uses different but equivalent names, preserve the approved names consistently across all generated artifacts.  
  
## Required Planning Output  
  
Produce the plan with the following sections:  
  
### 1. Planning Basis  
Summarize:  
- what has been decided  
- what remains assumed  
- what constraints are binding  
  
### 2. Approved Child Project Boundaries  
For each child project, define:  
- purpose  
- scope  
- explicit non-scope  
- primary inputs  
- primary outputs  
- key dependencies  
- why it must be a separate project  
  
### 3. Shared Architecture and Contract Plan  
Define the shared contracts that must be standardized early, such as:  
- generation record identity model  
- audit record schema  
- review result schema  
- dashboard metric payload conventions  
- finding severity conventions  
- deduplication rules for security signals  
- coverage scoring input schema  
- common environment variable naming rules  
  
For each shared contract, identify:  
- owning child project or shared ownership  
- consumers  
- stability priority  
- whether a database artifact is likely needed  
  
### 4. Documentation Validation Plan  
Create a validation workstream that lists, at minimum:  
- Azure OpenAI API usage and version validation  
- LangChain compatibility validation  
- Azure SQL authentication pattern validation  
- Entra ID application registration and token flow validation  
- Purview labeling/access/audit feasibility validation  
- Defender / Sentinel / Monitor / Policy signal-source validation  
- Azure AI Content Safety API validation  
- Azure Functions timer-trigger patterns  
- ARM/Bicep deployment validation  
- any chosen news retrieval API/source validation  
  
For each item, capture:  
- service / capability  
- intended use in this demo  
- official documentation to verify  
- risk if unsupported  
- fallback approach  
  
### 5. Delivery Sequence  
Provide:  
- portfolio-wide sequencing  
- prerequisites  
- parallelizable work  
- critical path  
- recommended order for Step 3 execution  
  
The plan SHOULD usually place `CommercialScriptingApp` early because the governance projects need real runtime data, but it may also require foundational shared-contract decisions first.  
  
### 6. Child Project Spec Pack Generation Plan  
Define exactly what Step 2 must generate for each child project:  
- child `speckit.constitution.md`  
- child `speckit.specify.md`  
- child `speckit.clarify.md`  
- child `speckit.plan.md`  
- child `speckit.checklist.md`  
- child `speckit.tasks.md`  
- child `speckit.implement.md`  
  
Each child project spec pack MUST be project-specific, not boilerplate. It MUST include:  
- functional requirements  
- prioritized user stories  
- Given/When/Then acceptance scenarios  
- edge cases  
- non-functional requirements  
- architecture notes  
- official-doc validation requirements  
- test design, tools, and cases  
- IaC and deployment expectations  
- environment variable strategy  
- GitHub repo details  
- Entra app registration requirements  
- dashboard data-source traceability requirements if applicable  
  
### 7. Output Artifact Plan  
Specify the Step 2 artifact set to be created at the top level. At minimum include:  
- `portfolio-overview.md`  
- `portfolio-project-list.md`  
- `portfolio-dependency-map.md`  
- `portfolio-shared-contracts.md`  
- `portfolio-decision-log.md`  
- `portfolio-doc-validation-register.md`  
- one subdirectory per approved child project  
- seven Speckit command files inside each child project subdirectory  
  
You MAY additionally define a machine-readable manifest such as:  
- `portfolio-manifest.yaml` or `portfolio-manifest.json`  
  
### 8. Risks and Mitigations  
Identify risks to Step 2 success, such as:  
- unsupported Microsoft feature assumptions  
- missing tenant capabilities  
- insufficient demo identities  
- ambiguous data boundaries  
- dashboard signal duplication  
- internet-source instability  
- certificate and hostname trust issues  
  
### 9. Exit Criteria  
Define exactly what must be true for Step 2 to be considered complete.  
  
At minimum, Step 2 is complete only when:  
- the child project list is final  
- dependencies are documented  
- shared contracts are defined enough to begin child specs  
- major blockers are either resolved or explicitly accepted as assumptions  
- child project directories exist  
- all required Speckit files exist for each child project  
- the generated child instructions are specific enough to drive Step 3 independently  
  
## Output Rules  
  
- Output in English only.  
- Use Markdown.  
- Be operational and execution-oriented.  
- Avoid generic planning language.  
- Do not produce code.  

 



