---
agent: speckit.clarify
---


# /speckit.clarify  
  
Perform the **Step 2 clarification pass** for the AIGovern Demo Program portfolio before planning.  
  
Read the existing constitution and portfolio specification first. Your purpose is to identify ambiguity, contradiction, hidden assumptions, unsupported expectations, and missing decisions that would weaken the project decomposition.  
  
## Objective  
  
Produce a high-value clarification set that either:  
1. asks the minimum necessary questions to remove major ambiguity, or  
2. if no human response is available, creates a clearly labeled **provisional decision log** with conservative assumptions.  
  
Do not pretend ambiguities are resolved if they are not.  
  
## Clarification Strategy  
  
Ask only the **highest-impact** questions first. Favor questions that affect:  
- project boundaries  
- architecture feasibility  
- identity and authorization design  
- dashboard feasibility  
- official API compatibility  
- database safety  
- deployment topology  
- licensing or service capability assumptions  
- demo realism  
  
Limit yourself to the smallest set of questions that materially improves downstream planning.  
  
## Mandatory Ambiguities To Surface  
  
You MUST explicitly address at least the following issues:  
  
1. **Database Name Conflict**  
   - Earlier requirement references database `aigovernadvworksdb`  
   - Runtime connection string references `AdventureWorks2025DB`  
   - Clarify which is authoritative  
  
2. **User Identity Model for Privacy Demonstration**  
   - The environment names only one operator account  
   - Data Privacy governance requires demonstrating authorized vs unauthorized access  
   - Clarify whether demo Entra users/groups should be created for scenario coverage  
  
3. **Purview / DLP / Labeling Capability Boundaries**  
   - Validate whether the requested label-based control and monitoring pattern is directly supported for the actual data path  
   - If not, note the likely compensating-control path  
  
4. **Dashboard Hosting Topology**  
   - Clarify whether governance dashboards should be:  
     - separate applications/projects with their own endpoints  
     - pages within one shared portal  
     - or hosted together while still remaining separate projects  
  
5. **News Retrieval Source**  
   - Clarify which internet news source/API is allowed and supportable  
   - Confirm freshness requirement of within 6 months  
   - Confirm that returned news must include internet URLs  
  
6. **DNS / Certificate Assumptions**  
   - Clarify whether `aigovdemo.contoso.com` is only a demo host header or expected to resolve publicly  
   - Clarify how trust will be handled for self-signed certs  
  
7. **Sentinel / Defender / Purview / M365 Availability**  
   - Clarify whether these services and needed permissions/licensing are already available in the tenant/subscription  
  
8. **Language Expectations**  
   - Clarify whether the application UI/output must be English, Chinese, bilingual, or follow user input language  
  
9. **ARM Authoring Format**  
   - Clarify whether native ARM JSON is mandatory or whether Bicep with ARM-compatible output is acceptable  
  
10. **Scope of M365**  
    - Clarify whether M365 must play an active role in this demo or is simply part of the wider environment context  
  
## Required Output  
  
Produce these sections:  
  
1. **High-Impact Clarification Questions**  
   - ranked by impact and urgency  
   - include rationale for each question  
  
2. **Provisional Assumptions**  
   - only for questions that cannot be answered immediately  
   - each assumption must include:  
     - assumption statement  
     - risk level  
     - effect on decomposition  
     - fallback plan if assumption proves false  
  
3. **Blockers vs Non-Blockers**  
   - clearly separate true blockers from manageable uncertainty  
  
4. **Decision Log**  
   - what is decided  
   - what is assumed  
   - what remains open  
  
5. **Required Portfolio Spec Updates**  
   - list exact sections that must be updated in the portfolio specification after clarification  
  
## Rules  
  
- Output in English only.  
- Be explicit about uncertainty.  
- Do not over-ask low-value questions.  
- If an official-doc feasibility issue is suspected, mark it as a documentation validation requirement for planning.  
- If a requested capability appears unsupported or only partially supported, do not silently drop it; record the gap and propose the closest Microsoft-native alternative or compensating control.  
- Do not produce implementation design yet.  
- Prefer no more than 10 high-value questions unless more are absolutely necessary.  

 

