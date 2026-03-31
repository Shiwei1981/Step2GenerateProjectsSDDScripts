---
agent: speckit.specify
---


# /speckit.specify  
  
Create the **Step 2 portfolio specification** for decomposing the **AIGovern Demo Program** into child projects using the approved constitution.  
  
If a constitution document already exists in the repository, treat it as authoritative. If not, infer from the program context below and still produce a portfolio-grade specification.  
  
## Objective  
  
Define a bounded, implementation-ready project decomposition for the full demo program so that Step 3 can execute each child project independently through its own Spec-Driven Development lifecycle.  
  
This command is for **program decomposition**, not product coding.  
  
## Program Context Summary  
  
The program is a Microsoft-cloud-based AI Security and Governance demo designed for enterprise customer demonstrations.  
  
It includes:  
- a unified demo environment across Azure, Entra ID, Defender, Purview, Sentinel, and M365  
- one governed AI application called **CommercialScripting**  
- several independent governance/security projects focused on selected NIST AI 600-1 / AI RMF aligned areas  
- custom HTML5 dashboards with Python backends  
- dynamic, real data collection from the demo environment  
- Entra ID login for dashboard access  
- Azure SQL as the persistent data store  
- Azure OpenAI via LangChain  
- Azure AI Content Safety for bias/safety review where appropriate  
- Azure Functions for periodic review workflows where appropriate  
- one environment only (dev/test/prod combined)  
- stateless application services over HTTPS with self-signed certificates on VMs  
- ARM-compatible IaC  
- Python 3.12.3 compatible components  
- no SOC demo  
  
## Decomposition Rules  
  
Produce a child-project decomposition that is:  
- independently specifiable  
- independently testable  
- independently demonstrable  
- simple enough for a POC  
- traceable to the stated business and governance goals  
  
Prefer a portfolio of approximately **7 primary child projects** aligned to:  
1. CommercialScripting application  
2. Data Privacy governance  
3. Information Security governance  
4. Confabulation & Information Integrity review  
5. Value Chain & Component Integration review  
6. Harmful Bias / Homogenization review  
7. NIST AI RMF coverage dashboard  
  
You MAY introduce one additional shared/foundation project only if it is clearly necessary and improves independence rather than increasing complexity. Do not create a catch-all “misc” project.  
  
## Mandatory Requirements To Preserve  
  
Your portfolio specification MUST preserve the following requirements:  
- Existing database tables must not be modified.  
- New tables may be added as needed.  
- Dashboard data must be real and dynamically collected, not mocked.  
- Each dashboard page must have one clear monitoring theme and relevant graphs/tables/filters.  
- Security findings should avoid duplicate collection from multiple signal paths.  
- Every application/service must use its own Entra application registration when accessing other cloud resources.  
- Secrets must come from OS environment variables or equivalent secure runtime configuration, not source code.  
- Child project designs must include tests, tools, test cases, and expected inputs/outputs.  
- Cloud deployment must be automation-first, ARM-compatible, and manual steps must be explicitly marked.  
- GitHub repository naming for each child project must follow `AIGovenDemo<ProjectName>`.  
- Each child project directory must follow `AIGovern<ProjectName>`.  
  
## Required Output  
  
Produce a portfolio specification with these sections:  
  
1. **Executive Summary**  
   - What this program is trying to demonstrate  
   - Why decomposition is needed  
  
2. **Program Scope**  
   - In scope  
   - Out of scope  
   - Explicit non-goals  
  
3. **Proposed Child Project List**  
   For each project, provide a table with:  
   - Canonical project name  
   - Directory name  
   - GitHub repo name  
   - Primary objective  
   - Primary NIST risk or business area  
   - Primary users  
   - Main deliverables  
   - Main Azure/Microsoft services  
   - Main dependencies  
   - Why it is independently testable/deliverable  
  
4. **Portfolio Dependency Model**  
   - dependency graph  
   - prerequisite relationships  
   - shared contracts that must be standardized early  
  
5. **Portfolio-Level User Stories**  
   Provide prioritized user stories for the decomposition itself and for the portfolio outcomes.  
   Also provide a short summary of the key user stories expected from each child project.  
  
6. **Acceptance Scenarios**  
   Use measurable Given/When/Then scenarios for:  
   - successful decomposition  
   - successful project boundary definition  
   - successful cross-project dependency handling  
   - successful generation of child project scaffolds  
  
7. **Edge Cases and Failure Modes**  
   Include contradictions, unavailable services, unsupported APIs, ambiguous ownership, missing user identities, and data-source limitations.  
  
8. **Non-Functional Requirements**  
   Capture only relevant non-functional constraints for this program.  
   Ignore quantified performance and HA targets unless directly required by a feature.  
  
9. **Initial Shared Contract Candidates**  
   Identify likely shared contracts such as:  
   - audit event structure  
   - generation history identifiers  
   - review result schema  
   - dashboard metric payloads  
   - deduplication keys  
   - coverage scoring inputs  
  
10. **Portfolio Risks and Open Questions**  
    Include unresolved items that must be clarified before planning.  
  
## Output Quality Rules  
  
- Output in English only.  
- Be concrete and portfolio-operational.  
- Make project names stable and reusable in later file generation.  
- Avoid generic project descriptions.  
- Every project must be demonstrably tied to the stated business need and selected NIST AI 600-1 areas.  

 

