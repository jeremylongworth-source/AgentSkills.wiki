# Troubleshooting

Use this page when setup, MCP loading, skill triggering, or validation fails.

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

If needed, pass the explicit path to scripts that support it.

## MCP Server Does Not Load

Likely causes:

- Codex TOML was pasted into a host that expects JSON.
- `npx` or `npx.cmd` is not available on `PATH`.
- A native Windows host needs a `cmd /c npx ...` wrapper.
- environment variables or server arguments were not translated.

See [MCP Presets](MCP-Presets).

## Skill Does Not Trigger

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

## Source Docs

- [Troubleshooting doc](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/troubleshooting.md)
- [Host setup](Host-Setup)
- [Validation and release](Validation-and-Release)
