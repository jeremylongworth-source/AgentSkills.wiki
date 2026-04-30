# MCP Presets

Use this page when you need to decide whether a skillset should install MCP tools.

MCP presets are portable tool-group definitions. They name which MCP server snippets a host should configure.

## Included Presets

| Preset | Servers | Use when |
|---|---|---|
| `docs-research` | `context7`, `openaiDeveloperDocs` | The agent needs current library, framework, or OpenAI documentation. |
| `browser-qa` | `playwright`, `chrome-devtools` | The agent needs browser automation, screenshots, local UI inspection, or visual QA. |
| `full` | all included servers | The workflow needs both documentation research and browser QA. |

## Included Servers

- `context7`: current library and framework documentation
- `openaiDeveloperDocs`: official OpenAI documentation
- `playwright`: browser automation and screenshots
- `chrome-devtools`: Chrome DevTools inspection

## Codex vs Other Hosts

The server snippets under `mcp/servers/` are currently Codex TOML.

Use them directly for Codex `config.toml`. For Cursor, Claude Code, Gemini CLI, and other hosts, translate the same server name, command, args, environment variables, and URL into that host's MCP format.

Do not paste Codex TOML directly into another host's JSON or CLI-based MCP config.

## Windows Notes

Codex snippets use `npx.cmd` on Windows for package-based MCP servers. This avoids PowerShell execution-policy problems with `.ps1` shims.

Claude Code on native Windows may need a command wrapper such as:

```powershell
claude mcp add context7 -- cmd /c npx -y @upstash/context7-mcp
```

## Verify MCP Setup

Verification depends on the host:

- In Codex, check the configured MCP servers in `config.toml` and run a task that needs the tool.
- In Cursor, use the host's MCP server list or status command.
- In Claude Code and Gemini CLI, use the host's MCP command or settings view.

If the host cannot load a server, check command paths, JSON/TOML format, environment variables, and Windows shell wrappers.

## Source Docs

- [MCP setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/mcp-setup.md)
- [MCP preset examples](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/examples/mcp-presets.md)
- [Troubleshooting](Troubleshooting)
