# Step 2 Portfolio Decision Log

## Confirmed Decisions

| Decision | Status | Impact |
|---|---|---|
| Preserve exactly seven primary child projects | Confirmed | Prevents misc-project scope creep and preserves independent delivery |
| Use dedicated demo Entra users and groups for privacy scenarios | Confirmed | Enables real authorization and privacy demonstrations |
| Keep each governance dashboard as a separate application and endpoint | Confirmed | Preserves app-registration boundaries and endpoint ownership |
| Use `aigovernadvworksdb` as the authoritative SQL database name | Confirmed | Removes runtime ambiguity for child-project planning |
| Use Azure AI Search over an allowlisted internet-news corpus for CommercialScripting retrieval | Confirmed | Supports controlled, source-linked, six-month news grounding |
| Use native ARM JSON as the IaC authoring format | Confirmed | Standardizes deployment expectations across child packs |
| Treat Sentinel, Defender, Purview, and M365 availability as established | Confirmed | Allows Step 2 to focus on validated signal selection rather than licensing uncertainty |

## Accepted Assumptions

| Assumption | Why It Is Acceptable Now | Revisit Trigger |
|---|---|---|
| Self-signed certificates remain acceptable for demo endpoints | Demo environment, not production deployment | Child deployment plan requires different trust model |
| DNS and hostname trust are child-planning details | Does not change the decomposition itself | Endpoint binding or cross-origin constraints appear |
| Exact Purview or DLP implementation path may require compensating controls | Documentation validation is still pending | Official docs reject the intended pattern |
| Exact security signal selection is child-planning work | Contract freezing can happen before signal-path pinning | Duplicate or unusable signal sources are discovered |
| Azure Functions scheduling boundaries may vary by child project | Portfolio only needs explicit validation ownership at Step 2 | Child plan shows timer triggers are unsupported or unnecessary |

## Unresolved Items

| Item | Blocking? | Affected Projects | Impact If It Changes Later |
|---|---|---|---|
| Azure AI Search corpus indexing and refresh strategy | No | CommercialScripting, InformationIntegrityReview | May tighten freshness guarantees or require an explicit manual refresh workflow |
| Purview label-driven governance feasibility for the exact demo path | No | DataPrivacyGovernance, ValueChainIntegrationReview | May require a compensating-control design instead of a direct label-based path |
| Final security signal selection across Defender, Sentinel, Entra, and M365 | No | InformationSecurityGovernance, AIRMFCoverageDashboard | May refine deduplication logic and metric derivation rules |

## Change-Control Rule

If later documentation validation or environment inspection changes one of these decisions, the affected spec, plan, checklist, tasks, manifest, and child command files must be updated before implementation proceeds.
