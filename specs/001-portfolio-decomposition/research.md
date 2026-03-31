# Phase 0 Research: Step 2 Program Decomposition

## Decision 1: Keep seven primary child projects with no foundation catch-all

- **Decision**: Preserve exactly seven primary child projects and model shared concerns as contracts rather than as a foundation or misc project.
- **Rationale**: The approved portfolio already covers the required business and governance areas cleanly. A shared bucket would weaken independence and blur acceptance boundaries.
- **Alternatives considered**:
  - Add a foundation project: rejected because it would become a catch-all for unresolved shared concerns.
  - Collapse dashboard projects into one portal project: rejected because separate endpoints were explicitly chosen.

## Decision 2: Use dedicated demo Entra users and groups for privacy scenarios

- **Decision**: Create or assign a small dedicated set of demo Entra users and groups for authorized-versus-unauthorized access demonstrations.
- **Rationale**: The Data Privacy project needs real identity variance to produce credible access-control evidence.
- **Alternatives considered**:
  - Use one operator account only: rejected because it would force simulated privacy outcomes.
  - Use application-local roles only: rejected because it would weaken the Entra-centered identity story.

## Decision 3: Keep governance dashboards as separate applications and endpoints

- **Decision**: Treat each governance dashboard as its own application surface with its own endpoint.
- **Rationale**: Separate endpoints make project boundaries, app registrations, deployment ownership, and acceptance tests explicit.
- **Alternatives considered**:
  - One shared portal: rejected because it would hide project boundaries.
  - Shared infrastructure with separate routes: rejected because the clarified decision was stronger endpoint separation.

## Decision 4: Confirm Azure SQL database name `aigovernadvworksdb`

- **Decision**: Use `aigovernadvworksdb` as the authoritative runtime database name for planning.
- **Rationale**: The conflict was explicitly resolved and the constitution was amended to version `1.0.1` accordingly.
- **Alternatives considered**:
  - Keep the ambiguity open: rejected because the user resolved it.
  - Switch to `AdventureWorks2025DB`: rejected because it conflicts with the accepted clarification.

## Decision 5: Use Azure AI Search for allowlisted internet news retrieval

- **Decision**: CommercialScripting uses Azure AI Search over an allowlisted internet-news corpus, with returned articles limited to the last six months and including source URLs.
- **Rationale**: This supports a controlled, supportable news-grounding story while preserving internet provenance.
- **Alternatives considered**:
  - Third-party news API: rejected because it would add licensing and capability drift.
  - Unrestricted web retrieval: rejected because it weakens control, repeatability, and demo safety.

## Decision 6: Require native ARM JSON as the IaC authoring format

- **Decision**: Child-project deployment artifacts will be authored in native ARM JSON.
- **Rationale**: The clarified decision removes ambiguity and keeps deployment outputs consistent across Step 3 projects.
- **Alternatives considered**:
  - Bicep with ARM output: rejected by clarification.
  - Mixed formats: rejected because it would complicate governance and review.

## Decision 7: Treat Sentinel, Defender, Purview, and M365 availability as established

- **Decision**: The plan assumes required services, permissions, and licensing are already present in the tenant.
- **Rationale**: This removes a major feasibility blocker from Step 2 and allows planning to focus on validated signal selection rather than environment entitlement.
- **Alternatives considered**:
  - Treat availability as unverified: rejected by clarification.
  - Build compensating demo-only paths now: rejected as premature complexity.

## Decision 8: Defer signal-selection detail to child planning while standardizing contracts now

- **Decision**: Freeze shared schemas and ownership now, but keep exact signal selection for Defender, Sentinel, Purview, and M365 as child-planning work.
- **Rationale**: The portfolio can proceed without pinning every data path as long as contract expectations and documentation-validation work are explicit.
- **Alternatives considered**:
  - Select every signal path now: rejected because it would turn Step 2 into implementation-level design.
  - Leave contracts undefined until child planning: rejected because it would block parallel work.

## Decision 9: Keep Purview / DLP / labeling feasibility as a required documentation-validation workstream

- **Decision**: Treat exact label-based control feasibility as a formal validation item rather than an assumed capability.
- **Rationale**: The portfolio must not claim unsupported Microsoft behavior. This keeps the project credible while preserving a compensating-control path if needed.
- **Alternatives considered**:
  - Assume direct support: rejected because the actual data path remains unverified.
  - Remove Purview-related scope: rejected because it would weaken the demo's governance story.

## Decision 10: Keep language expectations and certificate/DNS behavior as explicit planning assumptions

- **Decision**: Defer UI language policy and exact hostname/certificate trust behavior to child-project planning while keeping them visible as assumptions.
- **Rationale**: They affect user-facing acceptance details, but they do not change the approved child-project decomposition.
- **Alternatives considered**:
  - Force a language policy now: rejected because no user clarification was provided.
  - Treat DNS/cert trust as a public-production requirement: rejected because the environment is demo-only.