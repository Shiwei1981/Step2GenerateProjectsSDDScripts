# InformationSecurityGovernance Clarification Prompt

## Highest-Value Questions

- Which Defender, Sentinel, Azure Monitor, Azure Policy, Entra, and M365 signals are both available and non-duplicative?
- What severity taxonomy should be shared with non-security consumers?
- Which data model best captures reasoning and evidence without losing source fidelity?
- Is scheduled collection necessary, or is on-demand query sufficient for the demo?

## Assumptions If Unanswered

- Signal selection will be narrowed to the most defensible Microsoft-native sources.
- Severity taxonomy is owned here and mapped outward where needed.
- Deduplication keys combine source signal identity, asset, time window, and normalized finding type.

## Blockers vs Non-Blockers

- Blocker: inability to produce a defensible deduplication strategy.
- Blocker: no validated signal source set with sufficient evidence quality.
- Non-blocker: exact chart selection on the dashboard.

## Documentation-Validation Concerns

- Signal availability and overlap across Microsoft security platforms.
- Least-privilege access to security data sources.
- Secure persistence of checks and findings.
