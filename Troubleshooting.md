# Troubleshooting

Use this page when setup, MCP loading, skill triggering, validation, or release checks fail.

Start with the symptom. Then check the smallest likely cause.

## Scripts Are Blocked on Windows

Symptom:

```text
running scripts is disabled on this system
```

Run the script with a process-local execution policy bypass:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\validate-skills.ps1
```

This does not change the machine's permanent execution policy.

## `gh` Is Not Found

Symptom:

```text
gh is not recognized
```

Check the common Windows install path:

```powershell
& 'C:\Program Files\GitHub CLI\gh.exe' --version
```

Pass the explicit path to the release check:

```powershell
.\scripts\release-check.ps1 -GhPath 'C:\Program Files\GitHub CLI\gh.exe'
```

## Windows `npx` MCP Servers Fail

Codex snippets use `npx.cmd` on Windows to avoid PowerShell execution-policy issues with `.ps1` shims.

Claude Code on native Windows usually needs a command wrapper:

```powershell
claude mcp add context7 -- cmd /c npx -y @upstash/context7-mcp
```

Other hosts may prefer `npx` or a full executable path depending on how they start subprocesses.

## MCP Config Does Not Load

Likely causes:

- Codex TOML was pasted into Cursor, Claude Code, or Gemini CLI config.
- JSON shape differs from the target host's MCP schema.
- `npx` or `npx.cmd` is not available on `PATH`.
- environment variables or server arguments were not translated.
- a native Windows host needs a `cmd /c npx ...` wrapper.

See [MCP Presets](MCP-Presets).

## A Skill Does Not Trigger

Check:

- the skill is installed in the host's expected user or project directory
- the skill has a clear `description` in `SKILL.md`
- the prompt uses words that match the skill's scope
- the host reloaded skills or restarted after installation
- project routing points to the installed skills

When the host supports it, invoke the skill directly by name for a focused test.

## Skillset Install Looks Risky

Preview before writing:

```powershell
.\scripts\install-skillset.ps1 frontend-product -DryRun
```

For isolated testing, install into a temporary Codex home:

```powershell
$tempHome = Join-Path $env:TEMP "agentskills-codex-home"
.\scripts\install-skillset.ps1 frontend-product -CodexHome $tempHome
```

## Release Check Fails on Local Paths

Replace machine-specific paths with placeholders such as:

- `%USERPROFILE%`
- `$HOME`
- `/path/to/repo`
- `C:\path\to\repo`

Do not publish API keys, tokens, passwords, private keys, local auth files, caches, logs, databases, or build output.

## Scenario Routing Fails

Check:

- every affected scenario exists under `tests/scenarios/`
- `tests/expected-routing.yaml` uses the exact scenario filename
- expected skill names match actual skill directory names
- broad scenarios route through the intended orchestration skill first

Scenario checks are strict by design. They protect routing behavior from drift.

## Release Gate Fails

Use the failure name from `release-check.ps1`.

Common causes:

- a skillset references a missing skill
- a bundle brief index is stale
- README or release counts drifted
- `all` does not include every skill
- a secret or local path scan found a match
- GitHub CLI is missing or not on `PATH`
- `gh skill publish --dry-run` failed

## Source Docs

- [Troubleshooting doc](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/troubleshooting.md)
- [Validation and release](Validation-and-Release)
- [MCP presets](MCP-Presets)
