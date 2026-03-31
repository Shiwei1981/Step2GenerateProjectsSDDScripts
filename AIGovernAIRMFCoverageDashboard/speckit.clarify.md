# AIRMFCoverageDashboard Clarification Prompt

## Highest-Value Questions

- Which exact NIST AI RMF and AI 600-1 areas are in scope for the rollup?
- What refresh cadence best balances daily reporting with upstream producer freshness?
- How should local severity or risk scales be normalized for cross-project scoring?
- Which payload fields are mandatory from each producing project before scoring can begin?

## Assumptions If Unanswered

- Daily coverage reporting remains the default cadence.
- Shared contracts provide enough fields to compute explainable rollups.
- Producer-owned evidence remains authoritative; this project does not recreate it.

## Blockers vs Non-Blockers

- Blocker: no stable producer payload contract.
- Blocker: no explainable mapping from producer outputs to coverage status.
- Non-blocker: exact chart selection for score presentation.

## Documentation-Validation Concerns

- Scheduling model for daily rollups.
- SQL persistence approach for coverage reports.
- Any Microsoft-specific reporting or hosting assumptions used in the dashboard.
