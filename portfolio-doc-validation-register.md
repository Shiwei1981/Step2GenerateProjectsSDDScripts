# Step 2 Documentation Validation Register

| Service or Capability | Intended Use | Official Docs To Confirm | Affected Child Projects | Risk If Invalid | Fallback Plan |
|---|---|---|---|---|---|
| Azure OpenAI API version `2024-12-01-preview` | Generation and downstream review evidence | Azure OpenAI REST and API-version docs | CommercialScripting, InformationIntegrityReview, BiasHomogenizationReview | Preview mismatch could break planned integrations | Pin to a supported API version and update child specs |
| LangChain compatibility with Azure OpenAI | CommercialScripting orchestration | LangChain and Azure OpenAI integration docs | CommercialScripting | SDK mismatch could invalidate backend assumptions | Use direct Azure OpenAI SDK or REST integration |
| Azure AI Search indexing and retrieval | News retrieval with source URLs and six-month freshness | Azure AI Search indexing and retrieval docs | CommercialScripting, InformationIntegrityReview | Freshness or URL retrieval may be harder than expected | Reduce to a smaller allowlisted corpus and document refresh steps |
| Azure SQL authentication pattern | Secure runtime access for apps and dashboards | Azure SQL auth and connectivity docs | All SQL-dependent child projects | Incorrect auth model could block data-backed demos | Use the nearest documented Entra or secure credential pattern |
| Entra ID app registrations and token flows | User sign-in and service-to-service access | Microsoft identity platform docs | All child projects | Unsupported or over-privileged flow would weaken the design | Reduce scope and document the supported auth flow |
| Purview labeling, access, and audit feasibility | Privacy governance and value-chain evidence | Purview labeling, audit, and DLP docs | DataPrivacyGovernance, ValueChainIntegrationReview | Desired control path may not be directly supported | Document gap and use the closest Microsoft-native compensating control |
| Defender, Sentinel, Azure Monitor, and Azure Policy signal availability | Security evidence collection and deduplication | Microsoft Learn docs for each signal source | InformationSecurityGovernance, AIRMFCoverageDashboard | Duplicate or low-value signals could distort findings | Narrow to validated source systems and deduplicate at contract level |
| Azure AI Content Safety API | Bias and harmful-content review assistance | Content Safety API docs | BiasHomogenizationReview | Unsupported operation modes could weaken the review story | Keep Content Safety as an assistive signal under human review ownership |
| Azure Functions timer triggers | Scheduled review refresh and daily rollups | Azure Functions timer-trigger docs | DataPrivacyGovernance, InformationIntegrityReview, ValueChainIntegrationReview, BiasHomogenizationReview, AIRMFCoverageDashboard | Unsupported scheduling assumptions could complicate plans | Use on-demand retrieval or VM-scheduled jobs |
| Native ARM JSON deployment patterns | Child-project IaC delivery | ARM JSON deployment docs | All child projects | Deployment authoring may be harder than expected | Narrow deployment scope while keeping ARM JSON authoritative |

## Ownership Notes

- Each child project must carry only the validation items relevant to its service surface.
- Unsupported capability claims must be documented as gaps or fallback paths rather than silently dropped.
- This register is the portfolio-level source for Step 3 documentation-validation tasks.
