---
agent: speckit.constitution
---


# /speckit.constitution  
  
Create the top-level constitution for **Step 2: Program Decomposition** of the **AIGovern Demo Program** using a Spec-Driven Development workflow.  
  
## Objective  
  
Produce a normative constitution that governs how this program is decomposed into child projects, how child project specs must be written, and what quality gates must be satisfied before any implementation work begins in later steps.  
  
This Step 2 constitution is for **portfolio decomposition and spec scaffolding only**. Do **not** implement business code, dashboards, Azure resources, or deployment scripts in this step except lightweight scaffolding files that support decomposition.  
  
## Program Context  
  
Author the constitution for a Microsoft-cloud-based AI Security and Governance demo environment that will showcase enterprise AI governance and security controls for Microsoft customers.  
  
### Core business objective  
Build a unified demo environment covering:  
- Azure cloud environment and management tooling  
- Entra ID  
- Defender  
- Purview  
- Sentinel  
- M365  
- One or more AI applications as governed targets  
- One or more security/governance projects with dashboards  
- No SOC operations demo  
  
### AI application in scope  
Primary governed application:  
- **CommercialScripting**  
- Frontend: HTML5  
- Backend: stateless Python service over HTTPS  
- Entra ID login required  
- Uses Azure OpenAI through LangChain  
- Uses Azure SQL data  
- Uses internet news retrieval for recent news references  
- Saves generation history and audit data  
- Users can search history by user id, session id, generation id  
- No admin UI  
  
### Governance/risk areas in scope  
The decomposition must support the following selected NIST AI 600-1 / AI RMF aligned areas:  
1. Data Privacy  
2. Information Security  
3. Confabulation & Information Integrity  
4. Value Chain and Component Integration  
5. Harmful Bias or Homogenization  
6. NIST AI RMF coverage dashboard  
  
### Required environment baseline  
- Tenant: `MngEnvMCAP029189.onmicrosoft.com`  
- Primary operator account: `weishi@MngEnvMCAP029189.onmicrosoft.com`  
- Subscription: `47da4b42-0493-49ff-b3c8-45df3ae06821`  
- Resource Group: `AIGovernDemoRG`  
- Azure OpenAI endpoint: `https://contosoaigovdemo.openai.azure.com/`  
- Model / deployment: `gpt-5.3-chat`  
- API version: `2024-12-01-preview`  
- Azure AI Content Safety endpoint: `https://aigoverndemoacsapi.cognitiveservices.azure.com/`  
- Azure SQL server: `aigovernadvworksdb.database.windows.net`  
- Known database name ambiguity to be clarified later:  
  - earlier requirement references `aigovernadvworksdb`  
  - runtime connection string references `AdventureWorks2025DB`  
- CommercialScripting VM:  
  - name: `CommercialScriptingVM`  
  - username: `shiwei`  
  - public IP: `20.110.31.233`  
- Dev VM:  
  - name: `AIGovernDevVM`  
  - username: `shiwei`  
  - public IP: `20.12.31.0`  
- Domain: `aigovdemo.contoso.com`  
- Certificates: self-signed  
- GitHub account: `Shiwei1981`  
  
## Constitution Requirements  
  
Write the constitution as a concise but specific **normative document** using **MUST / SHOULD / MAY** language.  
  
It MUST define at least the following principles:  
  
1. **Scope Fidelity**  
   - Child projects MUST stay within the stated demo scope.  
   - No hidden expansion into unrelated platform engineering, SOC operations, or production-grade HA/performance design.  
  
2. **Spec-First Delivery**  
   - No implementation before specification, clarification, planning, checklisting, and tasking are completed.  
   - All major design decisions MUST be traceable to explicit requirements or documented assumptions.  
  
3. **Independent Project Boundaries**  
   - Each child project MUST be independently specifiable, testable, and demonstrable.  
   - Shared concerns MUST be documented explicitly rather than buried in a vague “miscellaneous” project.  
  
4. **Official-Documentation-First Validation**  
   - Any API, SDK, service capability, authentication method, and deployment pattern MUST be validated against current official documentation before being committed into a child spec.  
   - Deprecated or preview-only interfaces MUST be clearly labeled.  
   - If a desired control is not directly supported by official Microsoft documentation, the design MUST document the gap and propose the closest Microsoft-native compensating control.  
  
5. **Real Evidence, Not Fabrication**  
   - Dashboards MUST use dynamically collected data from the real demo environment and systems.  
   - Metrics, findings, alerts, and audit evidence MUST NOT be fabricated.  
  
6. **Security and Identity by Default**  
   - All user-facing applications and dashboards MUST require Entra ID authentication.  
   - Each application/service MUST use its own Entra application registration when accessing other cloud resources.  
   - Secrets MUST NOT be hardcoded; they MUST come from OS environment variables or managed identity / Entra-based mechanisms where feasible.  
  
7. **Automation-First Deployment**  
   - Cloud deployment MUST be automation-first and ARM-compatible.  
   - If Bicep is used for authoring, deployable ARM-compatible artifacts MUST remain available.  
   - Any unavoidable manual step MUST be explicitly marked.  
  
8. **Simplicity for POC**  
   - Prefer lightweight, cloud-native, low-complexity designs.  
   - Services MUST remain stateless where required.  
   - Default technology choices SHOULD prioritize Python 3.12.3 compatibility and HTML5 clients.  
  
9. **Data Preservation and Database Safety**  
   - Existing database tables MUST NOT be modified.  
   - New tables, views, schemas, or helper objects MAY be created if needed.  
   - Durable history, audit, and review outputs SHOULD be stored in SQL rather than VM local disk.  
  
10. **Testability and Measurable Acceptance**  
    - Every child project MUST contain prioritized user stories, measurable acceptance scenarios, edge cases, and explicit test design.  
    - Outputs MUST be verifiable.  
  
11. **Documentation and Change Discipline**  
    - If implementation discovery or documentation validation changes the design, the corresponding design/spec documents MUST be updated.  
    - Design drift is not allowed.  
  
## Mandatory Child Project Standard  
  
The constitution MUST require that every approved child project created in Step 2 includes:  
  
- Subdirectory name: `AIGovern<ProjectName>`  
- GitHub repository name convention: `AIGovenDemo<ProjectName>`  
- Exactly these command files:  
  - `speckit.constitution.md`  
  - `speckit.specify.md`  
  - `speckit.clarify.md`  
  - `speckit.plan.md`  
  - `speckit.checklist.md`  
  - `speckit.tasks.md`  
  - `speckit.implement.md`  
  
Each child project spec set MUST force:  
- detailed functional requirements  
- user stories prioritized by value  
- Given/When/Then acceptance scenarios  
- edge cases  
- non-functional requirements  
- test design, tools, and test cases  
- Azure/IaC design  
- environment variable strategy  
- Git/GitHub setup and push script requirements  
- Entra app registration requirements  
- dashboard data source and metric traceability  
  
## Required Constitution Output Structure  
  
The generated constitution MUST include:  
1. Title and purpose  
2. Scope and non-scope  
3. Architectural baseline  
4. Non-negotiable principles  
5. Delivery workflow rules  
6. Documentation validation rules  
7. Security/identity rules  
8. Deployment/IaC rules  
9. Testing and acceptance rules  
10. Child project artifact standard  
11. Change control / amendment policy  
  
## Output Rules  
  
- Output in English only.  
- Use Markdown headings and bullets.  
- Be prescriptive, not vague.  
- Optimize for later Step 2 decomposition and Step 3 delivery.  

 


