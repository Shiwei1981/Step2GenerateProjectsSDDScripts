# InformationSecurityGovernance Child Constitution

## Purpose

Define the governing rules for the InformationSecurityGovernance child project, which owns security finding collection, normalization, deduplication, and security-oriented evidence presentation.

## Scope

- Security dashboard application and reviewer surfaces.
- Attack-surface-aware monitoring model.
- Integration with Defender, Sentinel, Azure Monitor, Azure Policy, Entra security signals, and M365 where validated.
- Deduplication of overlapping signals and shared severity conventions.
- Persistence of checks, reasoning, and results.

## Non-Scope

- SOC workflows or incident response orchestration.
- Privacy or bias review logic.
- Portfolio-wide coverage scoring owned by AIRMFCoverageDashboard.

## Non-Negotiable Rules

- Security findings must be based on real validated signal sources.
- Deduplication rules and severity conventions are portfolio contracts that this child project owns.
- Duplicate counting across Microsoft signal paths is prohibited.
- Secrets and credentials must remain outside source control.

## Security, Identity, and Deployment Principles

- Reviewer access uses Entra ID.
- The project owns its own app registration and least-privilege access to security data sources.
- Deployment planning remains native ARM JSON-compatible.
- Existing tables remain unchanged.

## Testing and Change Control

- Tests must prove deduplication behavior, severity mapping, evidence traceability, and dashboard correctness.
- Any change to signal assumptions must update the child docs before implementation continues.

## Naming and Artifact Conventions

- Directory: `AIGovernInformationSecurityGovernance`
- Repository: `AIGovenDemoInformationSecurityGovernance`
- Use the required seven-file Speckit baseline.
