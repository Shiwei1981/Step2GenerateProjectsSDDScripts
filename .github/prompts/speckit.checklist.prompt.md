---
agent: speckit.checklist
---


# /speckit.checklist  
  
Create the **Step 2 quality-gate checklist** for the AIGovern Demo Program decomposition.  
  
This checklist will be used before task generation and before Step 2 implementation/scaffolding begins.  
  
## Objective  
  
Produce a practical, auditable checklist that verifies whether the portfolio decomposition is ready to be materialized into child project directories and project-specific Speckit command packs.  
  
The checklist is for **quality gating**, not for implementation.  
  
## Required Output Structure  
  
Produce the checklist in Markdown using checkbox format (`[ ]`) and organize it into the sections below.  
  
For every section:  
- include a short purpose statement  
- identify any **critical blockers**  
- include a pass/fail summary line  
  
## Checklist Sections  
  
### 1. Constitution Alignment  
Verify that:  
- the portfolio decomposition follows the approved constitution  
- scope and non-scope are respected  
- no child project expands into SOC demo scope  
- no production-grade HA/performance engineering has been introduced without explicit requirement  
- spec-first sequencing is preserved  
  
### 2. Portfolio Decomposition Quality  
Verify that:  
- each child project has a clear purpose  
- each child project is independently testable and demonstrable  
- there is no vague catch-all project  
- project boundaries are not excessively overlapping  
- cross-project dependencies are explicit  
- the child project naming is stable and reusable  
  
### 3. Requirement Preservation  
Verify that the decomposition preserves all mandatory requirements, including:  
- Entra ID login for dashboards  
- stateless services over HTTPS  
- self-signed certificate assumption  
- domain `aigovdemo.contoso.com`  
- Python 3.12.3 compatibility direction  
- HTML5 frontend direction  
- Azure SQL persistence  
- no modification of existing database tables  
- environment variables for secrets  
- ARM-compatible IaC  
- explicit test design requirements  
- GitHub naming conventions  
- per-app Entra application registration requirements  
  
### 4. Clarification Sufficiency  
Verify that:  
- major ambiguities were identified  
- blockers are clearly separated from non-blockers  
- assumptions are labeled as assumptions  
- high-risk unknowns have fallback paths  
- database name conflict has been addressed  
- identity model for privacy scenarios has been addressed  
- official-doc validation needs are listed  
  
### 5. Shared Contracts Readiness  
Verify that the portfolio has defined or identified:  
- generation history identifiers  
- audit record structures  
- review result structures  
- dashboard metric structures  
- deduplication keys or rules  
- coverage scoring inputs  
- common severity model  
- shared environment variable naming conventions  
  
### 6. Official Documentation Validation Readiness  
Verify that the plan includes validation work for:  
- Azure OpenAI API version and usage  
- LangChain compatibility  
- Entra ID auth flows and application registrations  
- Azure SQL auth method  
- Purview capability fit  
- Defender / Sentinel / Monitor / Policy signal sources  
- Content Safety API  
- Azure Functions timer design  
- ARM/Bicep deployment approach  
- chosen news retrieval source/API  
  
### 7. Dashboard and Real-Data Integrity  
Verify that:  
- every dashboard-oriented child project has a clear monitoring theme  
- metrics are tied to real data sources  
- fabricated or manually invented data is prohibited  
- filter needs are identified where relevant  
- duplicate security signals are addressed  
- alert semantics are defined or planned  
  
### 8. Security and Identity Readiness  
Verify that:  
- every user-facing app/dashboard requires Entra ID authentication  
- each service has a plan for its own app registration  
- secrets are never planned to be hardcoded  
- environment variable strategy is planned  
- access-control demonstration needs are covered for privacy scenarios  
  
### 9. Testability Readiness  
Verify that every child project spec pack will be required to include:  
- prioritized user stories  
- measurable Given/When/Then scenarios  
- edge cases  
- non-functional requirements  
- test approach  
- test tools  
- test cases with inputs and outputs  
- deployment verification approach  
  
### 10. Artifact Completeness for Step 2  
Verify that Step 2 is ready to generate:  
- top-level portfolio documents  
- final child project list  
- dependency map  
- shared contracts document  
- decision log  
- documentation validation register  
- one child directory per approved project  
- seven Speckit command files per child project  
  
### 11. Final Go / No-Go Gate  
Provide a final summary with:  
- overall status: GO / GO WITH ASSUMPTIONS / NO-GO  
- critical blockers  
- assumptions accepted  
- exact items that must be fixed before implementation of Step 2 artifacts  
  
## Rules  
  
- Output in English only.  
- Make the checklist strict and useful.  
- Prefer pass/fail criteria that are observable.  
- Do not include implementation tasks here.  

 

