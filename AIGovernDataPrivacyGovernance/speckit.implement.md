# DataPrivacyGovernance Implementation Prompt

## Step 3 Execution Goal

Implement the privacy-governance dashboard and evidence workflow using real CommercialScripting data, dedicated demo identities, and documented Microsoft-native controls.

## Create

- Privacy dashboard application files.
- Privacy evidence and findings persistence objects that avoid existing-table changes.
- Native ARM JSON deployment artifacts.
- Tests and validation scripts for access control, metrics, and documentation-based fallbacks.

## Secrets and Identity

- Use OS environment variables or equivalent secure runtime configuration.
- Register a dedicated Entra app for the privacy dashboard and any supporting service path.

## Validation Requirements

- Confirm Purview and M365 integrations against official docs before implementation is locked.
- Confirm all privacy outcomes are evidence-backed and not simulated.
