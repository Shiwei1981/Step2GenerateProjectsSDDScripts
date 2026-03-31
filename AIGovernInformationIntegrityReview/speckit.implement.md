# InformationIntegrityReview Implementation Prompt

## Step 3 Execution Goal

Implement the information-integrity review dashboard and workflow using real CommercialScripting evidence and a stable shared review-result schema.

## Create

- Review dashboard application files.
- Review orchestration logic and persistence objects.
- Native ARM JSON deployment artifacts.
- Tests for evidence linkage, classification, and workflow execution.

## Secrets and Identity

- Use OS environment variables or equivalent secure runtime configuration.
- Register a dedicated Entra app for reviewers and any background execution path.

## Validation Requirements

- Confirm Functions timer support and Azure OpenAI dependencies before locking the implementation.
- Require passing tests for review-state persistence and evidence-backed classification.
