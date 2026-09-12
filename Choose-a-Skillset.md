# Choose a Skillset

Use this page when you know the kind of work you want an agent to do, but you are not sure which AgentSkills bundle to install.

A skillset is a curated group of atomic skills, MCP presets, and routing instructions. Choose the smallest skillset that matches the work.

For the full table, see [Skillset Catalog](Skillset-Catalog).

## Quick Recommendation

- Games: `game-dev` or `html5-game-publishing`
- Frontend product: `frontend-product`
- Executive operating work: `executive-command-center`
- Fundraising and investor relations: `founder-fundraising-ir`
- AI governance and adoption: `ai-transformation-governance`
- Owner-operator business work: `owner-operator-os`
- Leadership cadence: `operating-cadence`
- Engineering delivery: `engineering-delivery`
- Backend/API design: `backend-api`
- DevOps and release: `devops-cloud-release`
- QA and testing: `quality-testing`
- Technical docs: `technical-documentation`
- Data and BI: `data-analytics-bi`
- Product research: `product-research`
- Business analysis: `business-analysis`
- Revenue growth: `revenue-growth`
- Support success: `support-success`
- Analytics and finance reporting: `analytics-finance`
- Skill evaluation: `agentops-evaluation`
- Skill security review: `skill-security-audit`
- Creator workflows: choose one of the eight published `creator-*` bundles, or
  the development-preview `creator-youtube-local-production` bundle
- Broad legacy sales and marketing: `sales-marketing`
- Broad validation: `research-validation`
- Skill authoring: `llm-skill-authoring`
- Full catalog testing: `all`

## Core Builder Bundles

Use these when the work is mostly software, product, or game delivery.

| Skillset | Use when |
|---|---|
| `game-dev` | You need broad game design, implementation, assets, audio, playtesting, QA, and launch support. |
| `html5-game-publishing` | You are building or publishing browser games with Phaser, Three.js, itch.io, and browser QA. |
| `frontend-product` | You are shaping or shipping frontend product work with UX, accessibility, analytics, QA, and release concerns. |
| `engineering-delivery` | You need issue planning, PR review, regression checks, release risk, QA, and launch readiness. |
| `backend-api` | You need API contracts, schemas, auth flows, service boundaries, error contracts, rate limits, API docs, or backend test plans. |
| `devops-cloud-release` | You need deployment, CI, containers, config, rollback, cloud cost, production readiness, or release gates. |
| `quality-testing` | You need unit, integration, E2E, bug reproduction, QA matrices, accessibility tests, performance tests, or regression checks. |
| `technical-documentation` | You need READMEs, API docs, release notes, changelogs, architecture docs, migration guides, onboarding, or tutorials. |
| `data-analytics-bi` | You need metric definitions, dashboards, cohorts, funnels, retention, SQL analysis plans, experiments, or analytics instrumentation. |

## Business and Operator Bundles

Use these when the work is business-facing and should usually stay draft-first or read-first.

| Skillset | Use when |
|---|---|
| `executive-command-center` | You need weekly executive briefs, decision memos, risk registers, action tracking, metrics, and follow-through. |
| `founder-fundraising-ir` | You need investor updates, fundraising narrative, pitch deck structure, data room readiness, or diligence responses. |
| `ai-transformation-governance` | You need AI use-case portfolios, pilot selection, AI risk registers, vendor evaluation, governance, adoption, or pilot-to-scale planning. |
| `owner-operator-os` | You need owner dashboards, cash-flow triage, pricing and margin review, vendor negotiation, or operations bottleneck review. |
| `operating-cadence` | You need weekly leadership meetings, OKR reviews, decision registers, escalation tracking, MBRs, or quarterly planning. |
| `support-success` | You need ticket triage, safe reply drafts, escalation packs, KB drafts, account health, retention, customer evidence, or support metrics. |
| `product-research` | You need feedback synthesis, PRDs, customer evidence, competitive research, experiments, analytics, or product decisions. |
| `business-analysis` | You need guided discovery, BRDs, stakeholder requirements, scope, process impacts, traceability, validation, or implementation handoff. |
| `revenue-growth` | You need positioning, account research, pipeline management, approved outreach, sales conversion, campaigns, lifecycle, pricing, analytics, or experiments. |
| `analytics-finance` | You need KPI narratives, variance commentary, close checklists, metric definitions, data quality, or reviewed reporting. |
| `sales-marketing` | You want the broader legacy sales, marketing, research, growth, lifecycle, analytics, pricing, and launch bundle. |
| `research-validation` | You need broad customer research, competitive research, experimentation, analytics, playtesting, or validation. |

## Proof, Trust, and Skill Authoring

Use these when the object of work is an agent skill, an evaluation, or an install/publish review.

| Skillset | Use when |
|---|---|
| `agentops-evaluation` | You need skill benchmarks, route scenarios, before/after reports, acceptance criteria mapping, prompt regression testing, output scoring, or context overhead review. |
| `skill-security-audit` | You need review-only security checks before installing or publishing a skill, including threat models, prompt injection, data exfiltration, scripts, supply chain, secrets, and safe install recommendations. |
| `llm-skill-authoring` | You are creating or improving reusable agent skills. |

## Creator Bundles

Start with the bundle that matches the actual creator job.

| Skillset | Use when |
|---|---|
| `creator-content-engine` | You need content pillars, short-form hooks, video scripts, thumbnail/title briefs, captions, calendars, repurposing, newsletters, podcasts, or publishing checks. |
| `creator-brand-deals` | You need brand pitches, media kits, sponsorship packages, rate cards, campaign proposals, usage-rights review, negotiation prep, deliverable tracking, recaps, or renewals. |
| `creator-analytics-reporting` | You need sponsor performance reports, content performance reviews, audience growth, affiliate reporting, content experiments, dashboards, attribution, or instrumentation. |
| `creator-monetization` | You need offer ladders, owned-product launches, pricing, merch margin review, memberships, paid communities, affiliates, dashboards, or validation. |
| `creator-business-ops` | You need weekly ops reviews, sponsor pipeline hygiene, invoice readiness, production ops, contractor handoffs, asset checklists, SOPs, or operating dashboards. |
| `creator-community` | You need comment and DM triage, moderation review, audience feedback synthesis, polls, engagement planning, event prompts, or reviewed replies. |
| `creator-reputation-risk` | You need sponsored disclosure checks, AI labeling, rights and copyright risk, platform-policy uncertainty, brand safety, controversy response briefs, or hold/revise/go recommendations. |
| `creator-ai-production` | You need provider-neutral AI content briefs, image/video/audio prompt packs, synthetic character bibles, voiceover planning, provenance, disclosure, rights, or human-review gates. |
| `creator-youtube-local-production` | You need a development-preview workflow for recurring narrated YouTube explainers, local FFMPEG assembly, export validation, and publishing QA. |

## Install Examples

Install a local Codex skillset:

```powershell
.\scripts\install-skillset.ps1 executive-command-center
```

Preview before writing:

```powershell
.\scripts\install-skillset.ps1 creator-reputation-risk -DryRun
```

Install one skill for another host:

```powershell
gh skill install jeremylongworth-source/AgentSkills concise-technical-writing --agent github-copilot --scope project --pin v0.2.2
```

## If You Are Still Unsure

Start with the smallest likely match and run a task that clearly fits it. If the agent needs another domain, install that additional skill or choose a broader skillset.
