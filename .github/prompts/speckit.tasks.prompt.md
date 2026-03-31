---
agent: speckit.tasks
---

# /speckit.tasks  
  
Create the **Step 2 execution task list** for the AIGovern Demo Program decomposition after the checklist has been reviewed.  
  
This command turns the approved decomposition into concrete, dependency-aware tasks for generating the portfolio artifacts and child project Speckit packs.  
  
## Objective  
  
Produce a task list that is detailed enough for direct execution in Step 2 and that results in:  
- a finalized portfolio decomposition,  
- top-level portfolio documentation artifacts,  
- child project directories,  
- and project-specific Speckit command files for each child project.  
  
This command is still for **portfolio artifact generation**, not business-code implementation.  
  
## Tasking Rules  
  
- Tasks MUST be dependency-aware.  
- Tasks MUST be grouped by workstream.  
- Tasks MUST produce observable outputs.  
- Tasks MUST separate blocking tasks from parallelizable tasks.  
- Tasks MUST be specific to this program.  
- Do not emit vague tasks such as “design the system” or “do implementation”.  
- Include document-update tasks when assumptions or official documentation findings require spec changes.  
  
## Required Workstreams  
  
At minimum, create tasks for these workstreams:  
  
1. **Portfolio Finalization**  
   - finalize approved project list  
   - lock stable project names  
   - confirm directory/repo naming  
   - capture assumptions and open issues  
  
2. **Shared Contracts**  
   - define cross-project identifiers and schemas  
   - define deduplication rules  
   - define coverage-score input model  
   - define common env-var conventions  
  
3. **Documentation Validation Register**  
   - build and populate a register of official-doc validation items  
   - assign each validation item to one or more child projects  
  
4. **Top-Level Portfolio Artifacts**  
   - generate portfolio overview  
   - generate project list  
   - generate dependency map  
   - generate shared contracts document  
   - generate decision log  
   - generate documentation validation register  
   - optionally generate a machine-readable manifest  
  
5. **Child Project Scaffold Generation**  
   For each approved child project:  
   - create subdirectory `AIGovern<ProjectName>`  
   - generate `speckit.constitution.md`  
   - generate `speckit.specify.md`  
   - generate `speckit.clarify.md`  
   - generate `speckit.plan.md`  
   - generate `speckit.checklist.md`  
   - generate `speckit.tasks.md`  
   - generate `speckit.implement.md`  
  
6. **Cross-Check and Quality Gate**  
   - verify artifact completeness  
   - verify project-specificity  
   - verify naming consistency  
   - verify all child packs align with top-level portfolio decisions  
  
## Default Child Project Targets  
  
Unless the approved spec changes them, create tasks for these child projects:  
- CommercialScriptingApp  
- DataPrivacyGovernance  
- InformationSecurityGovernance  
- ConfabulationIntegrityReview  
- ValueChainComponentIntegrationReview  
- HarmfulBiasHomogenizationReview  
- NISTAIRMFCoverageDashboard  
  
## Required Task Output Format  
  
For each task, provide:  
- Task ID  
- Title  
- Purpose  
- Inputs  
- Actions  
- Outputs  
- Dependencies  
- Blocking or non-blocking status  
- Definition of done  
  
Also include:  
1. **Task Dependency Summary**  
2. **Parallel Execution Opportunities**  
3. **Critical Path**  
4. **Immediate Next Actions**  
  
## Task Granularity Guidance  
  
Tasks should be granular enough that each one:  
- has one clear completion condition  
- updates one logical artifact or small artifact set  
- can be reviewed independently  
  
Avoid tasks that are too large.  
  
## Special Requirements For Child Project Pack Tasks  
  
For each child project scaffold task, require that the generated child files:  
- are in English  
- are tailored to that project’s actual purpose  
- inherit the top-level constitution while narrowing scope appropriately  
- include project-specific user stories and acceptance scenarios  
- include project-specific risks, edge cases, and validation needs  
- include test and deployment planning expectations  
- include GitHub repo naming using `AIGovenDemo<ProjectName>`  
- include requirement that each app/service uses its own Entra app registration  
- include environment-variable guidance instead of hardcoded secrets  
  
## Rules  
  
- Output in English only.  
- Use Markdown tables or structured lists for clarity.  
- Make the tasks directly executable.  
- Do not generate source code here.  

 

