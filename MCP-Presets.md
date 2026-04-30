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

## Security Note

Package-based snippets that use `npx` may download and execute third-party package code when the host starts that MCP server.

Before enabling MCP servers in sensitive workspaces:

- review the server package
- pin package versions in controlled environments
- avoid enabling unnecessary servers
- keep secrets out of tool scopes
- document approval requirements for high-risk tools

## Codex Example

Codex snippets are TOML for `config.toml`.

```toml
[mcp_servers.context7]
command = "npx.cmd"
args = ["-y", "@upstash/context7-mcp"]
```

## Cursor Example

Cursor uses JSON.

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

## Gemini CLI Example

```powershell
gemini mcp add context7 npx -y @upstash/context7-mcp
```

## Claude Code on Windows

Claude Code on native Windows may need a command wrapper for `npx` based servers:

```powershell
claude mcp add context7 -- cmd /c npx -y @upstash/context7-mcp
```

## Verify MCP Setup

Ask the host to list configured MCP servers or run a prompt that requires the server, such as current framework documentation lookup or browser screenshot inspection.

If the host cannot load a server, check command paths, JSON/TOML format, environment variables, URLs, and Windows shell wrappers.

## Source Docs

- [MCP setup](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/mcp-setup.md)
- [MCP preset examples](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/examples/mcp-presets.md)
- [Security and governance](Security-and-Governance)
