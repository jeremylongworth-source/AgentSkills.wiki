# Bundle Briefs

Bundle briefs define the user, workflow, safety rules, context templates, pilot metrics, and acceptance criteria for expanded role-based bundles.

The published `v0.2.2` release includes 26 expanded role-based alpha
bundle briefs. The current default branch adds the development-preview
`creator-youtube-local-production` brief, for 27 in the working tree.

## Brief Index

| Bundle | Primary user or workflow |
|---|---|
| [`executive-command-center`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/executive-command-center.md) | Executive briefs, decisions, risks, actions, and signals |
| [`founder-fundraising-ir`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/founder-fundraising-ir.md) | Investor updates, fundraising, data rooms, and diligence |
| [`ai-transformation-governance`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/ai-transformation-governance.md) | AI use cases, pilots, risk, vendors, governance, and adoption |
| [`owner-operator-os`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/owner-operator-os.md) | Owner dashboards, cash flow, pricing, vendors, and bottlenecks |
| [`operating-cadence`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/operating-cadence.md) | Leadership meetings, OKRs, decisions, escalations, and MBRs |
| [`support-success`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/support-success.md) | Support triage, safe replies, escalations, KB drafts, account health, retention, and metrics |
| [`engineering-delivery`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/engineering-delivery.md) | Issue planning, PR review, regression, and release risk |
| [`product-research`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/product-research.md) | Feedback, PRDs, customer evidence, experiments, and decisions |
| [`business-analysis`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/business-analysis.md) | Guided discovery, BRDs, stakeholder requirements, process scope, and implementation handoff |
| [`revenue-growth`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/revenue-growth.md) | Positioning, accounts, pipeline, outreach, campaigns, lifecycle, and funnel work |
| [`analytics-finance`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/analytics-finance.md) | KPI narratives, variance, close checklists, metrics, and reporting |
| [`agentops-evaluation`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/agentops-evaluation.md) | Skill benchmarks, scenarios, before/after reports, and scoring |
| [`skill-security-audit`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/skill-security-audit.md) | Skill install and publish security review |
| [`technical-documentation`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/technical-documentation.md) | READMEs, API docs, release notes, changelogs, architecture, and tutorials |
| [`backend-api`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/backend-api.md) | API contracts, schemas, auth, service boundaries, and backend tests |
| [`devops-cloud-release`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/devops-cloud-release.md) | Deployment, CI, containers, config, rollback, cost, and readiness |
| [`quality-testing`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/quality-testing.md) | Unit, integration, E2E, bug reproduction, QA, accessibility, and performance |
| [`data-analytics-bi`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/data-analytics-bi.md) | Metrics, dashboards, funnels, cohorts, retention, SQL, and experiments |
| [`creator-content-engine`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-content-engine.md) | Content pillars, hooks, scripts, calendars, captions, and repurposing |
| [`creator-brand-deals`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-brand-deals.md) | Media kits, pitches, sponsorships, rate cards, rights, and recaps |
| [`creator-analytics-reporting`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-analytics-reporting.md) | Sponsor reports, content analytics, affiliates, dashboards, and experiments |
| [`creator-monetization`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-monetization.md) | Offer ladders, owned products, pricing, memberships, affiliates, and dashboards |
| [`creator-business-ops`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-business-ops.md) | Ops reviews, sponsor pipeline, invoices, production handoffs, and assets |
| [`creator-community`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-community.md) | Comment and DM triage, moderation, feedback, polls, and engagement |
| [`creator-reputation-risk`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-reputation-risk.md) | Disclosure, AI labeling, rights, platform risk, brand safety, and response review |
| [`creator-ai-production`](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/creator-ai-production.md) | AI media prompt briefs, synthetic characters, provenance, rights, and review gates |
| [`creator-youtube-local-production`](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/bundles/creator-youtube-local-production.md) | Topic backlogs, narrated explainers, local FFMPEG assembly, export validation, and publishing QA |

## How to Use a Brief

1. Confirm the target user and recurring job.
2. Check the included skills and routing intent.
3. Review safety rules before using the bundle on real work.
4. Add or adapt context templates when the workflow needs project-specific facts.
5. Use pilot metrics and acceptance criteria to decide whether the bundle is working.

## Source Docs

- [Bundle brief index](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/README.md)
- [Bundle authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundle-authoring-guide.md)
- [Bundle expansion map](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundle-expansion-map.md)
- [Bundle expansion decisions](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundle-expansion-decisions.md)
