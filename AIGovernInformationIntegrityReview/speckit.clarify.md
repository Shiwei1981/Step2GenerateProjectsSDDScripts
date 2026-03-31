# InformationIntegrityReview Clarification Prompt

## Highest-Value Questions

- Which review issues should be fully automated versus reviewer-assisted?
- Does Azure Functions timer-based review provide a supported and simple scheduling model?
- What evidence threshold is required to mark a result as confabulation versus low-confidence or unsupported?
- Which SQL semantic issues must be detected as part of integrity review rather than as app validation?

## Assumptions If Unanswered

- Timer-trigger review remains provisional until validated.
- Shared review-result schema is sufficient with project-specific extensions.
- Integrity review focuses on evidence-backed classifications, not speculative scoring.

## Blockers vs Non-Blockers

- Blocker: no reliable linkage from output to source references.
- Blocker: no supported storage path for review state.
- Non-blocker: exact visualization pattern for alert presentation.

## Documentation-Validation Concerns

- Azure Functions timer triggers.
- Azure OpenAI behaviors needed for review support.
- Azure SQL persistence guidance.
