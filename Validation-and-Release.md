# Validation and Release

Use this page before publishing changes to skills, skillsets, routing templates, MCP presets, or release docs.

Validation should prove that the repository is internally consistent and safe to publish.

## Standard Checks

Run the standard release gate:

```powershell
.\scripts\release-check.ps1
```

For focused checks, use:

```powershell
.\scripts\validate-skills.ps1
.\scripts\install-skillset.ps1 example-bundle -DryRun
```

When README or docs tables need the current skillset list:

```powershell
.\scripts\list-skillsets.ps1 -Markdown
```

## Skill Validation

`validate-skills.ps1` should check the skill catalog and related repository contracts.

Expected checks include:

- official skill validator checks for each skill
- every skill has `SKILL.md`
- every skill has `agents/openai.yaml`
- every skill has `references/`
- `SKILL.md` includes references
- `SKILL.md` includes a deliverable shape or output contract
- scaffold placeholders are removed
- skillset manifests validate
- scenario routing expectations validate

## What Validation Should Catch

Checks should catch:

- invalid or missing `SKILL.md` files
- broken skillset manifest references
- missing MCP presets or server snippets
- missing routing templates
- local paths that should not be published
- secrets, auth files, caches, logs, and generated build output

## Release Gate

`release-check.ps1` is the standard release gate.

It should run or summarize:

- whitespace checks from `git diff --check`
- skill validation
- skillset validation
- a representative skillset dry run
- Markdown skillset listing
- secret scanning
- local path scanning
- `gh skill publish --dry-run`
- git status

If GitHub CLI is not on `PATH`, pass the supported `-GhPath` option where available.

## Scenario Checks

Run scenario checks for affected skillsets when behavior changes.

Examples:

- game and browser-game scenarios for `game-dev` or `html5-game-publishing`
- support scenarios for `support-success`
- engineering scenarios for `engineering-delivery`
- product scenarios for `product-research`
- revenue scenarios for `revenue-growth` or `sales-marketing`
- analytics and finance scenarios for `analytics-finance`

## Release Checklist

Before publishing:

1. Update or add skills.
2. Update bundle manifests if skills were added or renamed.
3. Update routing templates when globally relevant.
4. Check vendor neutrality for host-specific commands and paths.
5. Run validation and scenario checks.
6. Smoke-test at least one representative install into a temporary Codex home.
7. Confirm README, docs, and repository structure match the files.
8. Tag the release with a semver tag such as `v0.1.0`.
9. Publish the GitHub release from the intended tag.
10. Verify the release page, tag, and default branch point at the intended commit.

## Source Docs

- [Release process](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/release-process.md)
- [Skill quality bar](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/skill-quality-bar.md)
- [Portability](Portability)
- [Troubleshooting](Troubleshooting)
