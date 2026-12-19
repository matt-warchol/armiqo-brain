# Installing Armiqo Brain (for AI agents such as Cline)

Armiqo Brain is a hosted, remote MCP server. Nothing to download, build or run locally.

- URL: `https://armiqo.com/mcp/`
- Transport: Streamable HTTP
- Auth: none (no sign-in, no API key)
- Tools (all read-only): `consult_brain`, `list_modules`, `get_module`

## Config

Cline, Claude Desktop, Cursor (`mcpServers` key):

```json
{ "mcpServers": { "armiqo-brain": { "url": "https://armiqo.com/mcp/" } } }
```

VS Code (`.vscode/mcp.json`, `servers` key):

```json
{ "servers": { "armiqo-brain": { "type": "http", "url": "https://armiqo.com/mcp/" } } }
```

Claude Code:

```
claude mcp add --transport http armiqo-brain https://armiqo.com/mcp/
```

## Verify

Ask: "Use Armiqo Brain to list its modules." A correct answer lists nine modules, including account-plan, risk-radar and meeting-prep.
