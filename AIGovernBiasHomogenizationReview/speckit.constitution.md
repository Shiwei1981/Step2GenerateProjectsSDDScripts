# BiasHomogenizationReview Child Constitution

## Purpose

Define the governing rules for the BiasHomogenizationReview child project, which owns review workflows for harmful bias or homogenization risks in CommercialScripting outputs.

## Scope

- Separate bias review dashboard and reviewer workflow.
- Periodic or on-demand review of generation history for harmful bias and inappropriate segmentation.
- Azure AI Content Safety usage where appropriate and validated.
- Persistence of review inputs, logic, outputs, and trend data.

## Non-Scope

- Privacy authorization logic.
- Security posture dashboards.
- Portfolio-wide scoring ownership.

## Non-Negotiable Rules

- Review decisions must be evidence-backed and tied to real prompts and outputs.
- Azure AI Content Safety may assist review but must not replace documented reviewer accountability.
- Shared generation identity and review-result contracts remain authoritative.
- Existing tables remain unchanged.

## Security, Identity, and Deployment Principles

- Entra-authenticated reviewer access.
- Dedicated app registration and secure runtime configuration.
- Native ARM JSON planning and explicit deployment exceptions.

## Testing and Change Control

- Tests must cover review classification, trend generation, and evidence traceability.
- Any change to Content Safety assumptions or review criteria requires documentation updates before implementation.

## Naming and Artifact Conventions

- Directory: `AIGovernBiasHomogenizationReview`
- Repository: `AIGovenDemoBiasHomogenizationReview`
- Required seven-file Speckit baseline applies.
