# Validation and Release

Use this page before publishing changes to skills, skillsets, routing templates, MCP presets, docs, or release artifacts.

Validation should prove that the repository is internally consistent, safe to publish, and accurately described.

## Standard Release Gate

Run:

```powershell
.\scripts\release-check.ps1
```

Useful options:

- `-RepoRoot <path>`: run against an explicit repository root
- `-GhPath <path>`: use a specific GitHub CLI executable
- `-SkipPublishDryRun`: skip `gh skill publish --dry-run`, mainly for CI

## v0.2 Gate Coverage

`release-check.ps1` should run:

- `git diff --check`
- skill and skillset validation
- every skillset install dry run
- fresh Codex home install smoke test
- skillset Markdown listing
- secret scan
- local path scan
- `gh skill publish --dry-run`
- git status summary

GitHub Actions runs the release gate on push, pull request, and manual runs with publish dry-run skipped in CI.

In `v0.2.2`, CI runs the release gate on:

- Windows
- macOS
- Linux

## Skill Validation

`validate-skills.ps1` should check:

- official skill validator checks when available
- repo-local structural checks when the official validator is unavailable
- `SKILL.md` exists
- frontmatter has `name`, `description`, and `license: MIT`
- `agents/openai.yaml` exists
- `references/` exists and is non-empty
- `SKILL.md` includes references
- `SKILL.md` includes a deliverable shape or output contract
- scaffold placeholders are removed
- skillset manifests validate
- scenario routing expectations validate

## Docs Validation

`validate-docs.py` checks that public docs stay synchronized.

Expected checks include:

- README and release docs have current validation counts
- bundle brief index links resolve
- evaluation packet and report links resolve
- release-gate language is present
- GitHub issue and pull request templates exist
- CI workflow runs `scripts\release-check.ps1 -SkipPublishDryRun`

## Scenario Checks

`v0.2.2` includes 123 routing scenarios.

Scenario groups cover AgentOps, AI governance, backend, business analysis, creator workflows, data, DevOps, docs, executive, founder, operating cadence, owner-operator, quality, skill security, support, revenue, product, game/browser, and frontend performance.

Scenario routing must match `tests/expected-routing.yaml` exactly.

## Release Owner Checks

Before tagging or publishing:

1. Review the final diff and release notes.
2. Confirm latest CI passed, or record why local validation is being used instead.
3. Run `scripts/release-check.ps1`.
4. Confirm `gh skill publish --dry-run` returns `ok`.
5. Confirm the validation tracker reflects the latest gate.
6. Confirm no private packets, customer data, secrets, local paths, logs, caches, or generated temp output are included.
7. For a normal release, confirm stable distribution is not being confused with alpha bundle promotion.

Do not rewrite a bad protected `v*` tag. Fix forward with a patch release.

## Evidence Claims

- Real-input packets are required before promoting high-risk bundles beyond alpha.
- Cross-platform claims require macOS, Linux, and Windows runs.
- Fresh-home install claims require smoke-test evidence.
- Scenario validation does not prove real-world adoption.
- Normal release status can describe stable install, validation, and documentation paths while role-based bundles remain alpha.

## Source Docs

- [Release process](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/release-process.md)
- [Release owner checklist](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/release-owner-checklist.md)
- [Stable release plan](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/stable-release-plan.md)
- [v0.2 validation tracker](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/v0.2-validation-tracker.md)
- [Release-v0.2.2](Release-v0.2.2)
