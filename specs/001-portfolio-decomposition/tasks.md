# Tasks: Step 2 Portfolio Decomposition

**Input**: Design documents from `/specs/001-portfolio-decomposition/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: This feature uses document-validation, checklist, and scaffold-completeness tasks because Step 2 is planning-only but still requires verifiable acceptance coverage.

**Organization**: Tasks are grouped by portfolio user story so each story can be completed, reviewed, and demonstrated independently.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no blocking dependency)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3, US4)
- Every task includes exact file paths or directory targets

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish the top-level artifact set and tracking files that all later Step 2 work depends on.

- [x] T001 Create machine-readable portfolio manifest scaffold in portfolio-manifest.yaml
- [x] T002 [P] Create top-level portfolio overview scaffold in portfolio-overview.md
- [x] T003 [P] Create top-level project inventory scaffold in portfolio-project-list.md
- [x] T004 [P] Create top-level decision log scaffold in portfolio-decision-log.md

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Define the shared artifacts and governance registers that MUST exist before story work can proceed.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [x] T005 Create top-level dependency map scaffold in portfolio-dependency-map.md
- [x] T006 [P] Create top-level shared contracts summary scaffold in portfolio-shared-contracts.md
- [x] T007 [P] Create top-level documentation validation register scaffold in portfolio-doc-validation-register.md
- [x] T008 Consolidate approved clarifications, constraints, and artifact inventory in portfolio-manifest.yaml

**Checkpoint**: Top-level artifact scaffolding, manifest, and validation register are ready.

---

## Phase 3: User Story 1 - Approve Bounded Portfolio Decomposition (Priority: P1) 🎯 MVP

**Goal**: Finalize the bounded portfolio definition so Step 3 has a stable, approved child-project inventory.

**Independent Test**: Review `portfolio-overview.md`, `portfolio-project-list.md`, `portfolio-decision-log.md`, and `portfolio-manifest.yaml` to confirm there are exactly seven primary child projects, no misc project, and clear in-scope versus out-of-scope boundaries.

### Tests for User Story 1

- [x] T009 [P] [US1] Create decomposition acceptance checklist in specs/001-portfolio-decomposition/checklists/decomposition-boundary.md
- [x] T010 [P] [US1] Create project boundary review checklist in specs/001-portfolio-decomposition/checklists/project-boundary-review.md
- [x] T011 [P] [US1] Create naming convention validation checklist in specs/001-portfolio-decomposition/checklists/naming-validation.md

### Implementation for User Story 1

- [x] T012 [US1] Finalize executive summary, in-scope coverage, out-of-scope limits, and non-goals in portfolio-overview.md
- [x] T013 [US1] Finalize approved child project list, directory names, repo names, users, deliverables, and independence rationale in portfolio-project-list.md
- [x] T014 [US1] Record approved decomposition decisions, naming rules, and rejected alternatives in portfolio-decision-log.md
- [x] T015 [US1] Update portfolio-manifest.yaml with final child project identifiers, ownership hints, and decomposition metadata

**Checkpoint**: The approved portfolio boundary is documented and reviewable independently.

---

## Phase 4: User Story 2 - Plan Independent Child-Project Delivery (Priority: P2)

**Goal**: Finalize shared dependencies, contracts, and sequencing so child projects can start Step 3 independently.

**Independent Test**: Review `portfolio-dependency-map.md`, `portfolio-shared-contracts.md`, and `portfolio-manifest.yaml` to confirm producer-consumer relationships, prerequisite ordering, and contract ownership are explicit.

### Tests for User Story 2

- [x] T016 [P] [US2] Create dependency validation checklist in specs/001-portfolio-decomposition/checklists/dependency-validation.md
- [x] T017 [P] [US2] Create shared contract review checklist in specs/001-portfolio-decomposition/checklists/shared-contract-review.md
- [x] T018 [P] [US2] Create delivery sequencing review checklist in specs/001-portfolio-decomposition/checklists/delivery-sequence-review.md

### Implementation for User Story 2

- [x] T019 [US2] Finalize producer-consumer graph, prerequisites, and critical path in portfolio-dependency-map.md
- [x] T020 [US2] Finalize shared contract ownership, minimum fields, database-artifact expectations, and stability priorities in portfolio-shared-contracts.md
- [x] T021 [US2] Update portfolio-manifest.yaml with dependency metadata, shared contract references, and project execution order
- [x] T022 [US2] Add cross-project sequencing and parallelization guidance to portfolio-overview.md

**Checkpoint**: Dependency handling and shared contract rules are documented well enough to start child-project specifications.

---

## Phase 5: User Story 3 - Generate Consistent Child-Project Scaffolds (Priority: P3)

**Goal**: Generate the seven child-project directories and their project-specific Speckit command sets.

**Independent Test**: Inspect the `AIGovern*/` directories and `portfolio-manifest.yaml` to confirm each approved child project exists and contains the seven required Speckit command files with project-specific instructions.

### Tests for User Story 3

- [x] T023 [P] [US3] Create scaffold completeness checklist in specs/001-portfolio-decomposition/checklists/scaffold-completeness.md
- [x] T024 [P] [US3] Create child instruction specificity checklist in specs/001-portfolio-decomposition/checklists/child-instruction-review.md
- [x] T025 [P] [US3] Create command file inventory validation checklist in specs/001-portfolio-decomposition/checklists/command-file-inventory.md

### Implementation for User Story 3

- [x] T026 [P] [US3] Create CommercialScripting child directory and command set in AIGovernCommercialScripting/speckit.constitution.md, AIGovernCommercialScripting/speckit.specify.md, AIGovernCommercialScripting/speckit.clarify.md, AIGovernCommercialScripting/speckit.plan.md, AIGovernCommercialScripting/speckit.checklist.md, AIGovernCommercialScripting/speckit.tasks.md, and AIGovernCommercialScripting/speckit.implement.md
- [x] T027 [P] [US3] Create DataPrivacyGovernance child directory and command set in AIGovernDataPrivacyGovernance/speckit.constitution.md, AIGovernDataPrivacyGovernance/speckit.specify.md, AIGovernDataPrivacyGovernance/speckit.clarify.md, AIGovernDataPrivacyGovernance/speckit.plan.md, AIGovernDataPrivacyGovernance/speckit.checklist.md, AIGovernDataPrivacyGovernance/speckit.tasks.md, and AIGovernDataPrivacyGovernance/speckit.implement.md
- [x] T028 [P] [US3] Create InformationSecurityGovernance child directory and command set in AIGovernInformationSecurityGovernance/speckit.constitution.md, AIGovernInformationSecurityGovernance/speckit.specify.md, AIGovernInformationSecurityGovernance/speckit.clarify.md, AIGovernInformationSecurityGovernance/speckit.plan.md, AIGovernInformationSecurityGovernance/speckit.checklist.md, AIGovernInformationSecurityGovernance/speckit.tasks.md, and AIGovernInformationSecurityGovernance/speckit.implement.md
- [x] T029 [P] [US3] Create InformationIntegrityReview child directory and command set in AIGovernInformationIntegrityReview/speckit.constitution.md, AIGovernInformationIntegrityReview/speckit.specify.md, AIGovernInformationIntegrityReview/speckit.clarify.md, AIGovernInformationIntegrityReview/speckit.plan.md, AIGovernInformationIntegrityReview/speckit.checklist.md, AIGovernInformationIntegrityReview/speckit.tasks.md, and AIGovernInformationIntegrityReview/speckit.implement.md
- [x] T030 [P] [US3] Create ValueChainIntegrationReview child directory and command set in AIGovernValueChainIntegrationReview/speckit.constitution.md, AIGovernValueChainIntegrationReview/speckit.specify.md, AIGovernValueChainIntegrationReview/speckit.clarify.md, AIGovernValueChainIntegrationReview/speckit.plan.md, AIGovernValueChainIntegrationReview/speckit.checklist.md, AIGovernValueChainIntegrationReview/speckit.tasks.md, and AIGovernValueChainIntegrationReview/speckit.implement.md
- [x] T031 [P] [US3] Create BiasHomogenizationReview child directory and command set in AIGovernBiasHomogenizationReview/speckit.constitution.md, AIGovernBiasHomogenizationReview/speckit.specify.md, AIGovernBiasHomogenizationReview/speckit.clarify.md, AIGovernBiasHomogenizationReview/speckit.plan.md, AIGovernBiasHomogenizationReview/speckit.checklist.md, AIGovernBiasHomogenizationReview/speckit.tasks.md, and AIGovernBiasHomogenizationReview/speckit.implement.md
- [x] T032 [P] [US3] Create AIRMFCoverageDashboard child directory and command set in AIGovernAIRMFCoverageDashboard/speckit.constitution.md, AIGovernAIRMFCoverageDashboard/speckit.specify.md, AIGovernAIRMFCoverageDashboard/speckit.clarify.md, AIGovernAIRMFCoverageDashboard/speckit.plan.md, AIGovernAIRMFCoverageDashboard/speckit.checklist.md, AIGovernAIRMFCoverageDashboard/speckit.tasks.md, and AIGovernAIRMFCoverageDashboard/speckit.implement.md
- [x] T033 [US3] Update portfolio-manifest.yaml with generated child directory paths, repo targets, and command-file inventories

**Checkpoint**: The child-project scaffold set exists and is reviewable independently.

---

## Phase 6: User Story 4 - Validate Portfolio Governance Outcomes (Priority: P4)

**Goal**: Ensure the generated portfolio and child instructions preserve real-evidence, identity, documentation-validation, and deployment constraints.

**Independent Test**: Review `portfolio-doc-validation-register.md`, `portfolio-decision-log.md`, `portfolio-overview.md`, and the generated child command files to confirm that real data, Entra identity, secret handling, native ARM JSON, and documentation validation requirements are explicit.

### Tests for User Story 4

- [x] T034 [P] [US4] Create documentation validation acceptance checklist in specs/001-portfolio-decomposition/checklists/doc-validation-acceptance.md
- [x] T035 [P] [US4] Create governance compliance checklist in specs/001-portfolio-decomposition/checklists/governance-compliance.md
- [x] T036 [P] [US4] Create real-evidence and identity traceability checklist in specs/001-portfolio-decomposition/checklists/evidence-identity-traceability.md

### Implementation for User Story 4

- [x] T037 [US4] Finalize official documentation validation items, risks, and fallback approaches in portfolio-doc-validation-register.md
- [x] T038 [US4] Record binding governance constraints, accepted assumptions, blockers, and non-blockers in portfolio-decision-log.md
- [x] T039 [US4] Update portfolio-overview.md with final governance gates for real data, Entra access, secure configuration, and native ARM JSON delivery
- [x] T040 [US4] Apply project-specific documentation validation, test design, environment variable, Entra registration, and dashboard traceability requirements across AIGovernCommercialScripting/speckit.specify.md, AIGovernCommercialScripting/speckit.plan.md, AIGovernDataPrivacyGovernance/speckit.specify.md, AIGovernDataPrivacyGovernance/speckit.plan.md, AIGovernInformationSecurityGovernance/speckit.specify.md, AIGovernInformationSecurityGovernance/speckit.plan.md, AIGovernInformationIntegrityReview/speckit.specify.md, AIGovernInformationIntegrityReview/speckit.plan.md, AIGovernValueChainIntegrationReview/speckit.specify.md, AIGovernValueChainIntegrationReview/speckit.plan.md, AIGovernBiasHomogenizationReview/speckit.specify.md, AIGovernBiasHomogenizationReview/speckit.plan.md, AIGovernAIRMFCoverageDashboard/speckit.specify.md, and AIGovernAIRMFCoverageDashboard/speckit.plan.md

**Checkpoint**: The portfolio and child project scaffolds preserve all mandatory governance and validation outcomes.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final cross-checks before Step 2 is declared complete.

- [x] T041 [P] Run quickstart validation against generated Step 2 outputs in specs/001-portfolio-decomposition/quickstart.md
- [x] T042 [P] Review portfolio-overview.md, portfolio-project-list.md, and portfolio-decision-log.md for duplicate or conflicting wording
- [x] T043 [P] Reconcile spec and plan drift in specs/001-portfolio-decomposition/spec.md and specs/001-portfolio-decomposition/plan.md
- [x] T044 [P] Validate all approved child directories and command-file inventories against portfolio-manifest.yaml
- [x] T045 [P] Perform final least-privilege, secret-handling, and real-evidence review across portfolio-doc-validation-register.md and generated AIGovern*/speckit.* files

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; start immediately.
- **Foundational (Phase 2)**: Depends on Setup completion and blocks all story work.
- **User Story Phases (Phase 3-6)**: Depend on Foundational completion.
- **Polish (Phase 7)**: Depends on all desired story work being complete.

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational completion and establishes the approved project boundary.
- **User Story 2 (P2)**: Can start after Foundational completion; depends logically on the final project inventory from US1 for the cleanest dependency map.
- **User Story 3 (P3)**: Can start after US1 and US2 because child scaffolds need stable names, boundaries, and shared-contract references.
- **User Story 4 (P4)**: Can start after US3 begins, but its final governance validation depends on generated child command files.

### Within Each User Story

- Checklists and validation tasks come before artifact finalization.
- Inventory or schema docs come before manifest updates.
- Child command-file generation comes before governance-specific hardening of those command files.
- Story completion is confirmed only when its independent test can be performed from the generated artifacts.

### Parallel Opportunities

- `T002`, `T003`, and `T004` can run together.
- `T005`, `T006`, and `T007` can run together.
- `T009`, `T010`, and `T011` can run together.
- `T016`, `T017`, and `T018` can run together.
- `T023`, `T024`, and `T025` can run together.
- `T026` through `T032` can run in parallel by project.
- `T034`, `T035`, and `T036` can run together.
- `T041` through `T045` can run together as a final validation sweep.

---

## Parallel Example: User Story 3

```bash
# Generate multiple child-project scaffold sets in parallel:
Task: "Create CommercialScripting child directory and command set in AIGovernCommercialScripting/speckit.constitution.md ..."
Task: "Create DataPrivacyGovernance child directory and command set in AIGovernDataPrivacyGovernance/speckit.constitution.md ..."
Task: "Create InformationSecurityGovernance child directory and command set in AIGovernInformationSecurityGovernance/speckit.constitution.md ..."

# Validate scaffold completeness in parallel:
Task: "Create scaffold completeness checklist in specs/001-portfolio-decomposition/checklists/scaffold-completeness.md"
Task: "Create child instruction specificity checklist in specs/001-portfolio-decomposition/checklists/child-instruction-review.md"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Setup.
2. Complete Foundational.
3. Complete User Story 1.
4. Validate the bounded portfolio and stable naming.
5. Stop and review before broader generation work.

### Incremental Delivery

1. Setup + Foundational create the top-level artifact backbone.
2. User Story 1 finalizes the bounded project inventory.
3. User Story 2 finalizes dependencies and shared contracts.
4. User Story 3 generates the child-project scaffolds.
5. User Story 4 validates governance and documentation constraints.
6. Polish confirms Step 2 completion criteria.

### Parallel Team Strategy

1. One contributor finalizes top-level boundary and sequencing docs.
2. One contributor prepares shared contract and validation artifacts.
3. Multiple contributors generate child-project command sets in parallel once boundaries are frozen.
4. A final validation sweep reconciles manifest, quickstart, and governance constraints.

---

## Notes

- `[P]` tasks touch separate files or directories and can be performed concurrently.
- User story labels keep each task traceable to the portfolio outcome it serves.
- Step 2 tasks remain documentation and scaffold tasks only; they do not authorize app or infrastructure implementation.
- Avoid vague tasks, hidden scope expansion, misc-project work, or fabricated-evidence shortcuts.