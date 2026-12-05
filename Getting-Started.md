# Getting Started

Pick one job, one agent host, and the narrowest install scope that fits. Use
the [published v0.2.2 tag](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2)
unless you have a specific reason to use unreleased changes.

## 1. Try a single skill

Use a GitHub CLI version that supports `gh skill`. From the repository where
you want to test AgentSkills, first read the
[pinned skill instructions](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/skills/concise-technical-writing/SKILL.md).
This example installs one writing skill for Codex in the current project:

```powershell
gh skill install jeremylongworth-source/AgentSkills concise-technical-writing --agent codex --scope project --pin v0.2.2
```

Use [Host Setup](Host-Setup) and the [Compatibility Matrix](Compatibility-Matrix)
before changing hosts or scope. Use personal scope only for workflows you
intend to make available across projects.

## 2. Review a bundle if the job spans several skills

Compare the [published manifests](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/skillsets)
and the [selection guide](Choose-a-Skillset). Each manifest tells you which
skills and optional MCP presets a bundle brings together.

The v0.2.2 PowerShell adapter is for Codex. With PowerShell and Python on PATH,
you can dry-run the published installer against a disposable Codex home:

```powershell
git clone --branch v0.2.2 --depth 1 https://github.com/jeremylongworth-source/AgentSkills.git
cd AgentSkills
$previewHome = Join-Path ([System.IO.Path]::GetTempPath()) ("agentskills-preview-" + [guid]::NewGuid())
.\scripts\install-skillset.ps1 game-dev -CodexHome $previewHome -DryRun
```

Review the proposed paths and settings before a real install. The newer
`-Scope` and `-ProjectRoot` installer flags are documented for the
[main-branch Codex adapter](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/codex.md);
they are not available in the pinned v0.2.2 PowerShell script. For other
hosts, use the manifest to select individual skills and follow [Host Setup](Host-Setup).

## 3. Verify it on an actual task

1. Start a new agent session in the intended project.
2. Ask for a small task that should activate the selected skill. For the
   example above: “Use concise technical writing to tighten this PR description.”
3. Check whether the agent identifies the skill and produces a useful
   result. Finding the skill files or retrieving their docs is not enough.
4. If you enabled routing or a tool connection separately, test only the
   relevant path with non-sensitive inputs. See [Troubleshooting](Troubleshooting)
   and [Security and Governance](Security-and-Governance).

Avoid installing the entire catalog just to solve one task. Add the next
skill only when you can name the job it should do.

## Watch a worked example

[How to Turn a Messy Idea Into a Real Project Plan](https://www.youtube.com/watch?v=xKEa0rocFUI) takes a fictional repair-shop request through requirements, acceptance criteria, and scheduling. AgentSkills informs the method; the reference implementation computes the schedule and PMGate Narrate produces the report. It is an illustration, not an installation tutorial or independent performance benchmark.
