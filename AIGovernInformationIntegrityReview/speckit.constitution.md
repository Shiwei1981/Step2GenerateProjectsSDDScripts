# InformationIntegrityReview Child Constitution

## Purpose

Define the governing rules for the InformationIntegrityReview child project, which owns review workflows for confabulation and information-integrity issues in CommercialScripting outputs.

## Scope

- Integrity review dashboard application and reviewer queue.
- Review of hallucination, invalid-link, irrelevant-news, time-window, and SQL semantic issues where applicable.
- Periodic or on-demand review workflow with documented scheduling rationale.
- Persistence of review inputs, logic, outputs, and remediation states.

## Non-Scope

- Privacy controls.
- Security signal normalization.
- Portfolio-wide scoring logic.

## Non-Negotiable Rules

- Reviews must be based on real prompts, outputs, and source references.
- The project must consume the CommercialScripting generation identity contract and shared review-result schema.
- Unsupported automation or review heuristics must be documented rather than implied.
- Database safety and secure secret handling are mandatory.

## Security, Identity, and Deployment Principles

- Entra-authenticated reviewer access.
- Dedicated app registration and least-privilege access.
- Native ARM JSON planning and explicit manual deployment exceptions.

## Testing and Change Control

- Tests must cover review classification, evidence linkage, remediation status handling, and scheduling behavior.
- Changes to review logic or source validation assumptions require documentation updates before implementation.

## Naming and Artifact Conventions

- Directory: `AIGovernInformationIntegrityReview`
- Repository: `AIGovenDemoInformationIntegrityReview`
- Required seven-file Speckit baseline applies.
