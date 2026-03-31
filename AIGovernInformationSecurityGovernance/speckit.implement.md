# InformationSecurityGovernance Implementation Prompt

## Step 3 Execution Goal

Implement the security-governance dashboard and evidence pipeline with validated Microsoft signal sources, stable deduplication rules, and reusable severity outputs.

## Create

- Security dashboard application files.
- Signal normalization and deduplication logic.
- Persistence objects for findings, reasoning, and metric outputs.
- Native ARM JSON deployment artifacts.
- Tests and validation scripts.

## Secrets and Identity

- Use OS environment variables or equivalent secure runtime configuration.
- Register a dedicated Entra app for the dashboard and any supporting service access path.

## Validation Requirements

- Confirm selected signal sources and scopes against official docs before coding them.
- Require passing tests for deduplication, severity mapping, source traceability, and dashboard output.