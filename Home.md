# AgentSkills Wiki

AgentSkills packages portable agent skills, skillsets, MCP presets, routing templates, evaluation artifacts, and host setup guidance for AI coding agents.

This wiki is the orientation layer for the published `v0.2.2` release. The repository tag remains the source of truth.

## v0.2.2 Snapshot

`v0.2.2` was published on May 5, 2026 as the current normal release for the expanded v0.2 portfolio.

| Area | Count |
|---|---:|
| Validated skill files | 166 |
| Validated skillsets | 33 |
| Routing scenarios | 123 |
| Role-based alpha bundles | 26 |

The release gate includes skill validation, skillset validation, scenario validation, docs validation, all-skillset dry runs, fresh Codex home smoke tests, secret and local-path scans, `gh skill publish --dry-run`, and cross-platform GitHub Actions gates on Windows, macOS, and Linux.

Start with [v0.2.2 Release](Release-v0.2.2) for stable release scope, bundle maturity boundaries, and evidence status.

`v0.2.2` adds `agentskills-project-onboarding` for focused setup in a new repository, `business-analysis` for guided discovery and BRD handoff, and `customer-health-review` for customer success, renewal risk, QBR, adoption, and success-plan workflows.

## Start Here

1. Read [Getting Started](Getting-Started) if you are installing AgentSkills for the first time.
2. Use [Choose a Skillset](Choose-a-Skillset) to pick a workflow family.
3. Use [Skillset Catalog](Skillset-Catalog) for the full `v0.2.2` catalog.
4. Use [Host Setup](Host-Setup) and [MCP Presets](MCP-Presets) for installation details.
5. Use [Evaluation Proof Layer](Evaluation-Proof-Layer) before claiming a bundle is proven beyond alpha.

## Workflow Families

- [Creator Workflows](Creator-Workflows): content, sponsorship, analytics, monetization, ops, community, reputation, and AI production.
- [Executive and Operator Workflows](Executive-and-Operator-Workflows): executive briefs, founder fundraising, AI governance, owner operations, operating cadence, and business analysis.
- [Engineering, Technical, and Data Workflows](Engineering-Technical-and-Data-Workflows): engineering delivery, backend API, DevOps, quality, documentation, data, and BI.
- [Security and Governance](Security-and-Governance): skill security, MCP package risk, bundle maturity boundaries, and approval gates.

## Common Installs

Install a discoverable skill with GitHub CLI:

```powershell
gh skill install jeremylongworth-source/AgentSkills
```

Install one pinned skill from `v0.2.2`:

```powershell
gh skill install jeremylongworth-source/AgentSkills game-threejs-development --pin v0.2.2
```

Install a local Codex skillset from a cloned repo:

```powershell
.\scripts\install-skillset.ps1 game-dev
```

Preview a local install first:

```powershell
.\scripts\install-skillset.ps1 game-dev -DryRun
```

## High-Use Skillsets

| Skillset | Best for |
|---|---|
| `game-dev` | Game design, implementation, QA, and launch |
| `html5-game-publishing` | Phaser, Three.js, itch.io, and browser QA |
| `executive-command-center` | Executive briefs, decisions, risks, and action tracking |
| `founder-fundraising-ir` | Investor updates, fundraising narrative, data rooms, and diligence |
| `ai-transformation-governance` | AI use cases, pilots, governance, vendors, and adoption |
| `engineering-delivery` | Issue planning, PR review, regression, and release risk |
| `agentops-evaluation` | Skill benchmarks, scenarios, before/after reports, and scoring |
| `skill-security-audit` | Review-only skill install and publish security checks |
| `technical-documentation` | READMEs, API docs, release notes, changelogs, and migrations |
| `business-analysis` | Guided discovery, BRDs, stakeholder requirements, and implementation handoff |
| `support-success` | Support, customer success, account health, KB, and escalation work |
| `revenue-growth` | Positioning, pipeline, outreach, conversion, lifecycle, and analytics |
| `creator-content-engine` | Content pillars, hooks, scripts, calendars, captions, and repurposing |
| `creator-reputation-risk` | Disclosure, rights, AI labeling, brand safety, and response review |
| `all` | Every included skill and MCP preset |

See [Skillset Catalog](Skillset-Catalog) for all 33 skillsets.

## Repository Map

- [`skills/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/skills): 166 atomic portable skills
- [`skillsets/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/skillsets): 33 curated multi-skill bundles
- [`mcp/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/mcp): MCP presets and server snippets
- [`agents/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/agents): routing templates for agent instruction files
- [`templates/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/templates): host, bundle, and context starter templates
- [`scripts/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/scripts): install, validation, listing, docs, and release helpers
- [`tests/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/tests): routing scenarios and expected-routing validation
- [`docs/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/docs): setup, compatibility, examples, authoring, evaluation, and release docs

## Key Source Docs

- [README](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/README.md)
- [Changelog](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/CHANGELOG.md)
- [v0.2.2 release notes](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/release-notes/v0.2.2.md)
- [Stable release plan](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/stable-release-plan.md)
- [Bundle briefs](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/docs/bundles)
- [Evaluation proof layer](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/docs/evaluation)
- [Release handoff](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/v0.2-release-handoff.md)
- [Release owner checklist](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/release-owner-checklist.md)

## Project Principles

AgentSkills keeps portable workflow logic in Markdown skills, references, scripts, skillset manifests, MCP presets, and routing templates. Host-specific setup belongs in adapter metadata, setup guides, templates, and installer scripts.
