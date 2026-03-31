# ValueChainIntegrationReview Implementation Prompt

## Step 3 Execution Goal

Implement the value-chain review dashboard and evidence pipeline using approved design sources, explicit dependency capture, and documented evidence-quality limits.

## Create

- Dashboard application files.
- Dependency inventory and finding persistence objects.
- Native ARM JSON deployment artifacts.
- Tests for version capture, issue linkage, and output traceability.

## Secrets and Identity

- Use OS environment variables or equivalent secure runtime configuration.
- Register a dedicated Entra app for reviewers and any supporting service path.

## Validation Requirements

- Confirm internet-sourced issue usage and any Microsoft-service assumptions against approved documentation before locking the implementation.
- Require passing tests for inventory correctness and evidence-quality labeling.
