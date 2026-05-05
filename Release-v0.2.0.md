# v0.2.0 Release

This is a historical prerelease page. The current normal stable release is [v0.2.2](Release-v0.2.2).

Use this page to understand what changed in `v0.2.0` and how to describe the release accurately.

`v0.2.0` was published on April 30, 2026. It expands AgentSkills from the initial builder-focused library into a larger prerelease portfolio of scenario-tested alpha skillsets.

## Release State

Recommended GitHub release state: prerelease.

Reason: the release gate is green, but many new business, creator, executive, data, and engineering bundles still need real or anonymized input packets before they should be described as proven workflows.

## Scope

- 158 validated skill files
- 32 validated skillsets
- 113 routing scenarios
- 25 new role-based alpha bundles
- evaluation proof layer with packets, reports, quality rubric, and security review template
- release gate with all-skillset dry runs, fresh Codex home smoke tests, secret and local-path scans, and publish dry-run support
- GitHub Actions validation for push, pull request, and manual runs
- public collaboration docs, issue templates, pull request template, security policy, code of conduct, changelog, and release notes

## Major Additions

- Executive, founder, AI governance, owner-operator, and operating cadence bundles
- AgentOps evaluation and skill security audit bundles
- Technical documentation, backend API, DevOps, quality testing, and data analytics/BI bundles
- Eight creator workflow bundles across content, brand deals, analytics, monetization, ops, community, reputation, and AI production
- Bundle briefs, context templates, expansion mapping docs, and stronger release checks
- Real-input packet templates, before/after report templates, proof reports, and validation trackers

## Alpha Boundaries

Do not overstate what the release proves.

- Scenario validation proves routing and structure, not real-world adoption.
- Public-safe packets prove review workflow shape, not full domain proof.
- High-risk legal, financial, security, compliance, employment, production, public-response, and platform-policy decisions remain human-reviewed.
- Real-input packets are required before promoting high-risk bundles beyond alpha.
- Cross-platform claims require Windows, macOS, and Linux release-check runs.
- Fresh-home install claims require the fresh Codex home smoke test or equivalent manual evidence.

## Release Gate

The standard release gate is:

```powershell
.\scripts\release-check.ps1
```

Expected checks:

- `git diff --check`
- skill and skillset validation
- scenario validation
- docs consistency validation
- every skillset install dry run
- fresh Codex home smoke test for `game-dev` and `all`
- skillset Markdown listing
- secret scan
- local path scan
- `gh skill publish --dry-run`
- git status summary

## Source Docs

- [v0.2.0 release notes](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/release-notes/v0.2.0.md)
- [Changelog](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/CHANGELOG.md)
- [Release candidate checklist](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/release-candidate-v0.2.md)
- [Release handoff](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/v0.2-release-handoff.md)
- [Validation tracker](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/evaluation/v0.2-validation-tracker.md)
