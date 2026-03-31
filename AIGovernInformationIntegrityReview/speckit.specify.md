# InformationIntegrityReview Child Specification Prompt

## Required Functional Requirements

- Separate integrity review dashboard with Entra-authenticated access.
- Review workflow for hallucination, invalid-link, irrelevant-news, time-window, and SQL semantic issues.
- Persistence of review inputs, logic, classifications, and remediation state.
- Explicit use of CommercialScripting prompts, outputs, source references, and generation identifiers.
- Periodic automated review through Azure Functions timer triggers only if documentation validation supports it.

## Prioritized User Stories

1. Reviewer inspects generated outputs for information-integrity issues.
2. Operator traces an integrity finding back to prompts, output text, and source references.
3. Stakeholder reviews remediation status and repeated issue patterns.

## Acceptance Scenarios

1. Given a stored generation, when the reviewer opens the review workflow, then the project can show prompt, output, source references, and review classification together.
2. Given a source-link or freshness issue, when the review runs, then the result captures rationale and remediation state in the shared schema.
3. Given scheduled review requirements, when timer-trigger automation is unsupported, then the project documents a supported fallback execution model.

## Edge Cases

- Missing or incomplete source references.
- Azure AI Search freshness constraints are not met.
- Azure Function timers are unsuitable for the required workflow.
- Review logic attempts to infer unsupported behavior without evidence.

## Non-Functional Requirements

- Real evidence only.
- Review outcomes must remain traceable and reproducible.
- Native ARM JSON deployment planning.
- Least-privilege access and secure runtime configuration.

## Services, Data Sources, and Outputs

- Services: Azure OpenAI, Azure SQL, Entra ID, Azure Functions where validated.
- Data sources: CommercialScripting prompts, outputs, source references, review criteria.
- Outputs: integrity review results, reviewer rationale, remediation state, dashboard metrics.

## Required Tests and Outcomes

- Review classification tests.
- Source-reference and freshness validation tests.
- Persistence tests for review states.
- Documentation-validation tasks for Azure OpenAI, Azure Functions, and Azure SQL.
