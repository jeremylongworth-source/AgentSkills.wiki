# v0.2.1 Release

Use this page to understand what changed in `v0.2.1` and how to describe the stable release accurately.

This is a historical stable-distribution patch. The current release is [v0.2.2](Release-v0.2.2).

`v0.2.1` was published on April 30, 2026 as the normal stable release for the expanded v0.2 portfolio.

## Release State

Recommended GitHub release state: normal release.

Reason: `v0.2.1` stabilizes the public distribution path without claiming that every expanded role-based workflow is proven beyond alpha.

## What Changed

- Added `docs/stable-release-plan.md` to separate release stability from bundle maturity.
- Expanded GitHub Actions validation from Windows-only to a Windows, macOS, and Linux matrix.
- Updated release-gate scripts to use whichever PowerShell host is available instead of assuming Windows PowerShell.
- Updated release process, release owner checklist, release handoff, changelog, README, and validation tracker for normal-release readiness.

## Stable Distribution Claim

The distribution and validation path is stable when:

- `scripts/release-check.ps1` passes locally with publish dry-run enabled.
- GitHub Actions release gates pass on Windows, macOS, and Linux.
- Published-tag install smoke passes for at least one representative skill.
- README, changelog, release notes, validation tracker, and bundle counts match the repository.
- Secret and local-path scans pass.

## Bundle Maturity Boundary

The expanded role-based bundles remain alpha unless separately promoted.

Scenario validation proves routing and structure. It does not prove real-world adoption, legal/compliance readiness, financial correctness, or domain-specific business outcomes.

Before promoting bundles beyond alpha, collect:

- real or anonymized creator and sponsor packets
- real application API contract packets
- third-party scripted skill audit packets
- source-grounded data and finance packets
- leadership-review packets for executive bundles
- reviewer packets for owner, operating, product, revenue, engineering, and support bundles

## Validation

Before publishing this release:

```powershell
.\scripts\release-check.ps1
```

Expected result:

- 158 skill files validate
- 32 skillsets validate
- 113 routing scenarios validate
- docs consistency validation passes
- every skillset install dry-run passes
- fresh Codex home install smoke passes
- secret and local-path scans pass
- `gh skill publish --dry-run` returns `ok`
- GitHub Actions release gates pass on Windows, macOS, and Linux

## Source Docs

- [v0.2.1 release notes](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/release-notes/v0.2.1.md)
- [Stable release plan](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/stable-release-plan.md)
- [Changelog](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/CHANGELOG.md)
- [Release owner checklist](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/release-owner-checklist.md)
- [Validation tracker](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/evaluation/v0.2-validation-tracker.md)
