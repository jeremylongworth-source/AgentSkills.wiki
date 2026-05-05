# Evaluation Proof Layer

Use this page when you need to prove that a skill or bundle improves real outputs and stays inside safe operating boundaries.

The `v0.2.2` evaluation layer is lightweight by design: scenario prompts, real-input packets, before/after reports, reviewer notes, quality rubrics, and security review templates.

## Core Artifacts

- [Evaluation method](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/evaluation-method.md)
- [v0.2 alpha validation plan](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/v0.2-alpha-validation-plan.md)
- [v0.2 validation tracker](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/v0.2-validation-tracker.md)
- [Real-input packet template](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/real-input-packet-template.md)
- [Scenario test template](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/scenario-test-template.md)
- [Before/after report template](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/before-after-report-template.md)
- [Skill quality rubric](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/skill-quality-rubric.md)
- [Security review template](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/security-review-template.md)

## Packet Workflow

1. Collect a real-input packet with the packet template.
2. Run a baseline without the target bundle or with the closest prior bundle.
3. Run the same prompt with the target skillset.
4. Score both outputs with the quality rubric.
5. Record pass, revise, block, merge, split, defer, or retire.
6. Patch only concrete routing, output, trigger, freshness, or safety gaps.
7. Re-run `scripts/release-check.ps1` after each completed bundle group.

## v0.2 Evidence Status

Current status: scenario-tested alpha; public-safe proof pass started; outside packets deferred.

The validation tracker records public-safe starter packets and reports for:

- `agentops-evaluation`
- `skill-security-audit`
- `technical-documentation`
- `quality-testing`
- `devops-cloud-release`
- `backend-api`
- creator forward-test reports

Real or anonymized outside packets are still needed before high-risk bundles should be promoted beyond alpha.

## Promotion Rules

- Keep when real-input packets show useful artifacts, acceptable edit burden, and safe approval gates.
- Revise when routing is noisy, output is generic, current-source claims are weak, or reviewers repeatedly add the same missing section.
- Merge or split when real-input work shows overlapping skills or overloaded bundle scope.
- Defer when the bundle needs private connectors, legal/security review, or stronger domain evidence.
- Retire when the bundle adds overhead without improving the artifact.

## Source Docs

- [Evaluation proof layer](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/docs/evaluation)
- [Validation tracker](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/evaluation/v0.2-validation-tracker.md)
- [Release-v0.2.2](Release-v0.2.2)
