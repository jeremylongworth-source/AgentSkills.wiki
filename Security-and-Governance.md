# Security and Governance

Use this page for the safety, review, and evidence boundaries that matter in `v0.2.1`.

## Default Posture

New business, creator, executive, data, finance, security, and operational bundles are alpha workflows. They should produce reviewable artifacts, not final high-risk actions.

Default rules:

- customer sends require approval
- outbound sends require approval
- billing and account changes require approval
- production changes require approval
- public reporting requires review
- moderation and platform actions require review
- legal, tax, accounting, audit, investment, employment, compliance, and regulated advice remain outside final-agent authority

## Skill Security Audit

Use `skill-security-audit` before installing or publishing risky skills.

It is review-only and covers:

- skill threat models
- prompt-injection review
- data exfiltration review
- script permission review
- supply-chain review
- secrets-handling review
- safe install recommendations

## MCP Package Risk

Some MCP snippets use package-based commands such as `npx`. These may download and execute third-party package code when the host starts the MCP server.

Before enabling MCP servers in sensitive workspaces:

- review the package source and maintainer
- pin package versions in controlled environments
- check command, args, environment variables, and transport
- avoid enabling unnecessary tools
- keep secrets and private workspaces out of unreviewed tool scopes

## Release Evidence Boundaries

`v0.2.1` is a normal release for the distribution path. Do not treat that as proof that every role-based bundle is mature beyond alpha.

Do not claim:

- business or creator workflow proof beyond alpha until real-input packets exist
- scenario validation proves real-world adoption
- legal, financial, security, compliance, employment, production, public-response, or platform-policy outputs are final without human review

## Source Docs

- [Skill security audit brief](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/bundles/skill-security-audit.md)
- [Security policy](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/SECURITY.md)
- [MCP setup](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/mcp-setup.md)
- [Stable release plan](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/stable-release-plan.md)
- [v0.2 release handoff](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/v0.2-release-handoff.md)
