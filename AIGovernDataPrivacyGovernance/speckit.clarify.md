# DataPrivacyGovernance Clarification Prompt

## Highest-Value Questions

- Which Purview and M365 signals are actually available and useful for the chosen privacy demonstrations?
- What exact identity and group layout best supports authorized-versus-unauthorized scenarios?
- Which privacy metrics are feasible from CommercialScripting records without inventing unsupported data paths?
- When should Azure Functions be used for scheduled privacy reviews versus on-demand queries?

## Assumptions If Unanswered

- A small dedicated demo identity set will be provisioned.
- CommercialScripting audit records provide sufficient actor and outcome context.
- Purview gaps are acceptable if documented with a Microsoft-native fallback.

## Blockers vs Non-Blockers

- Blocker: inability to prove real authorized and unauthorized access outcomes.
- Blocker: no compliant privacy evidence path from CommercialScripting records.
- Non-blocker: exact dashboard visual layout.
- Non-blocker: whether scheduled processing is timer-based or manually triggered.

## Documentation-Validation Concerns

- Purview labeling and audit feasibility.
- Entra group-based authorization patterns.
- Azure SQL secure access for privacy evidence storage.
