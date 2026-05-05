# v0.2.2 Release

Use this page to understand what changed in `v0.2.2` and how to describe the current published release accurately.

`v0.2.2` was published on May 5, 2026 as a normal release.

## Release State

Recommended GitHub release state: normal release.

Reason: `v0.2.2` adds small, scenario-tested package functionality on top of the stable `v0.2.1` distribution path. Existing role bundles remain alpha unless separately promoted with real-input evidence.

## What Changed

- Added `agentskills-project-onboarding` for focused AgentSkills setup in new and existing repositories.
- Added a forward-test report and before/after example for project onboarding.
- Added `business-analysis` for guided discovery, BRDs, stakeholder requirements, process scope, traceability, validation, and implementation handoff.
- Added `customer-health-review` for account health, renewal risk, QBR, adoption, and success-plan workflows.
- Added support and revenue routing scenarios for customer health and pipeline review.
- Updated `all`, `support-success`, and `revenue-growth` skillsets.
- Added a lean-company operating model note for the first-five-hires expansion lens.

## Current Counts

- 166 validated skill files.
- 33 validated skillsets.
- 123 routing scenarios.

## New Skillset

### `business-analysis`

Use this when stakeholder notes, process problems, customer evidence, or discovery material need to become clear business requirements before implementation starts. It covers guided intake, BRDs, scope, process impacts, traceability, acceptance criteria, analytics needs, decision memos, and implementation-ready handoff.

## New Skills

### `agentskills-project-onboarding`

Use this first when setting up AgentSkills in a new or unfamiliar repository. It inspects the repo, recommends the smallest useful skillset or atomic skill list, plans project instruction updates, evaluates MCP needs, and defines verification steps before install commands run.

### `customer-health-review`

Use this for customer success account health, renewal risk, onboarding/adoption plans, QBR briefs, expansion signals, and success-plan drafts. It is draft-first and keeps customer-facing claims tied to supplied evidence.

## Validation

Before publishing this release, local validation passed with:

- skill, skillset, scenario, and docs validation
- fresh Codex home install smoke for `game-dev` and `all`
- `gh skill publish --dry-run`
- `gh skill publish --tag v0.2.2`
- pinned install verification for `agentskills-project-onboarding@v0.2.2`

## Maturity Boundary

This release keeps the distribution path stable, but it does not promote all business workflows beyond alpha. Customer success, revenue, owner-operator, and other business bundles still need reviewer packets or real/anonymized operating evidence before they should be described as proven workflows.

## Source Links

- [v0.2.2 release notes](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/release-notes/v0.2.2.md)
- [Changelog](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/CHANGELOG.md)
- [Validation tracker](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/v0.2-validation-tracker.md)
- [Business analysis skillset](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/skillsets/business-analysis.yaml)
- [Business analysis bundle brief](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/bundles/business-analysis.md)
- [AgentSkills project onboarding skill](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/skills/agentskills-project-onboarding)
- [Customer health review skill](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/skills/customer-health-review)
