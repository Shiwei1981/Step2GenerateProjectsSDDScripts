# ValueChainIntegrationReview Child Constitution

## Purpose

Define the governing rules for the ValueChainIntegrationReview child project, which owns component provenance, dependency usage, trust-boundary review, and integration finding workflows.

## Scope

- Review of project READMEs, design docs, dependency declarations, and approved component inventories.
- Periodic or on-demand workflow for capturing versions, component relationships, and internet-reported issues affecting used components.
- Dashboarding of trust boundaries, integration findings, and evidence quality limits.

## Non-Scope

- Runtime prompt integrity review.
- Security alert normalization.
- AI RMF rollup ownership.

## Non-Negotiable Rules

- Findings must cite real component or documentation evidence.
- Unsupported internet-sourced issue claims must be labeled with evidence-quality limits.
- Shared contracts and dependency inventory assumptions must remain explicit.
- Existing database tables remain immutable.

## Security, Identity, and Deployment Principles

- Entra-authenticated reviewer access.
- Dedicated app registration and secure runtime configuration.
- Native ARM JSON planning and explicit deployment exceptions.

## Testing and Change Control

- Tests must cover dependency ingestion, version capture, issue evidence linkage, and dashboard traceability.
- Changes to component-scan or documentation-validation assumptions require doc updates before implementation.

## Naming and Artifact Conventions

- Directory: `AIGovernValueChainIntegrationReview`
- Repository: `AIGovenDemoValueChainIntegrationReview`
- Required seven-file Speckit baseline applies.
