# CodePDF Plugin for OpenAI Codex (Agent Plugins 1.0)

Distributable **Agent Plugins 1.0** bundle for **OpenAI Codex** (complementary to [`../chatgpt/`](../chatgpt/), which handles ChatGPT Web Apps SDK widgets and Custom GPT OpenAPI Actions).

## Structure

```text
integrations/plugins/openai-codex/
├── plugin.json                    # Agent Plugins 1.0 manifest
├── .codex-plugin/
│   └── plugin.json                # Legacy Codex compatibility manifest
├── mcp.json                       # Streamable HTTP MCP server (https://codepdf.dev/api/mcp)
└── skills/
    └── codepdf/
        └── SKILL.md               # 1-Call Fast Path skill
```

## Setup

- Install this directory as a Codex plugin, or copy `skills/codepdf/` into `~/.codex/skills/codepdf/` (or `.agents/skills/codepdf/`) and register the remote MCP server in `~/.codex/config.toml`:

```toml
[mcp_servers.codepdf]
url = "https://codepdf.dev/api/mcp"
```
