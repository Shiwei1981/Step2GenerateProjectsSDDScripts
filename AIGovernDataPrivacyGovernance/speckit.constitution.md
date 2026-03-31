# DataPrivacyGovernance Child Constitution

## Purpose

Define the governing rules for the DataPrivacyGovernance child project, which demonstrates privacy evidence, access-control scenarios, and sensitive-data handling using real CommercialScripting records and dedicated demo identities.

## Scope

- Privacy dashboard application and review surfaces.
- Authorized-versus-unauthorized access demonstrations using dedicated demo Entra users and groups.
- Privacy evidence model, sensitive-data usage metrics, and privacy finding records.
- Purview-related documentation validation and compensating-control planning.

## Non-Scope

- Security signal normalization.
- Confabulation or bias review logic.
- Portfolio-wide AI RMF scoring.
- Changes to existing database tables.

## Non-Negotiable Rules

- Privacy outcomes must use real identities and real evidence rather than simulated findings.
- The project must consume CommercialScripting generation identity and audit contracts without redefining them.
- Secrets remain external to source control.
- Unsupported Purview or DLP patterns must be documented with fallback controls.

## Security, Identity, and Deployment Principles

- Entra ID is required for reviewers and operators.
- The project owns its own app registration and least-privilege resource access.
- Deployment planning remains native ARM JSON-compatible.
- Database persistence may add new objects only when justified.

## Testing and Change Control

- The child pack must define measurable tests for authorized and unauthorized access scenarios.
- Changes to privacy evidence or Purview assumptions must update the spec, plan, checklist, and tasks.
- Dashboard metrics must remain traceable to source evidence and one monitoring theme per page.

## Naming and Artifact Conventions

- Directory: `AIGovernDataPrivacyGovernance`
- Repository: `AIGovenDemoDataPrivacyGovernance`
- Required seven-file Speckit baseline applies without omission.
