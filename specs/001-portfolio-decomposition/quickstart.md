# Quickstart: Execute Step 2 Program Decomposition Outputs

## Goal

Use the approved Step 2 planning package to create the child-project spec-pack workspace for Step 3.

## Prerequisites

- The approved constitution exists at `.specify/memory/constitution.md`.
- The approved portfolio specification exists at `specs/001-portfolio-decomposition/spec.md`.
- The approved plan exists at `specs/001-portfolio-decomposition/plan.md`.
- Shared-contract definitions and documentation-validation register are accepted.

## Execution Order

1. Review `research.md` to confirm the planning decisions and provisional assumptions.
2. Review `data-model.md` and the contract files under `contracts/`.
3. Create the top-level portfolio artifact set defined in the plan.
4. Create the seven child-project directories using the approved names.
5. Create the seven required Speckit command files in each child-project directory.
6. Tailor each child-project command file to the project boundary defined in the plan.
7. Run Step 3 `/speckit.specify` for `CommercialScripting` first.
8. Run Step 3 `/speckit.specify` for the five governance producer projects in parallel once shared contracts are fixed.
9. Run Step 3 `/speckit.specify` for `AIRMFCoverageDashboard` after producer output contracts are stable.

## Required Child Directories

- `AIGovernCommercialScripting`
- `AIGovernDataPrivacyGovernance`
- `AIGovernInformationSecurityGovernance`
- `AIGovernInformationIntegrityReview`
- `AIGovernValueChainIntegrationReview`
- `AIGovernBiasHomogenizationReview`
- `AIGovernAIRMFCoverageDashboard`

## Required Speckit Files Per Child Project

- `speckit.constitution.md`
- `speckit.specify.md`
- `speckit.clarify.md`
- `speckit.plan.md`
- `speckit.checklist.md`
- `speckit.tasks.md`
- `speckit.implement.md`

## Minimum Review Gates Before Step 3

- Shared contracts are accepted at minimum-field level.
- Official-doc validation items have owners.
- Dedicated privacy demo identities are planned.
- Dashboard endpoint isolation is preserved.
- Native ARM JSON requirement is preserved in child-project instructions.
- CommercialScripting news retrieval rules are preserved.

## Expected Result

At the end of Step 2, the repository contains the portfolio planning artifacts plus seven child-project directories, each with a project-specific Speckit command set that is ready to drive independent Step 3 work.