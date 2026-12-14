# Install LLM Router

One click adds the hosted LLM Router MCP server (streamable HTTP, `https://router.tensorust.com/api/mcp`) to your editor. Nothing to install or run locally.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=tensorust-llm-router&config=eyJ1cmwiOiJodHRwczovL3JvdXRlci50ZW5zb3J1c3QuY29tL2FwaS9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=tensorust-llm-router&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Frouter.tensorust.com%2Fapi%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=tensorust-llm-router&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Frouter.tensorust.com%2Fapi%2Fmcp%22%7D&quality=insiders)

Signed-in edition (your client opens Tensorust sign-in on first use, and your plan's full results come back with no key to paste):

[![Add to Cursor (signed in)](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=tensorust-llm-router&config=eyJ1cmwiOiJodHRwczovL3JvdXRlci50ZW5zb3J1c3QuY29tL2FwaS9tY3Avb2F1dGgifQ%3D%3D)
[![Install in VS Code (signed in)](https://img.shields.io/badge/VS_Code-Install_Signed_In-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=tensorust-llm-router&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Frouter.tensorust.com%2Fapi%2Fmcp%2Foauth%22%7D)

## Other clients

**Claude Code**

```sh
claude mcp add --transport http tensorust-llm-router https://router.tensorust.com/api/mcp
```

**Zed** (`settings.json`)

```json
{ "context_servers": { "tensorust-llm-router": { "url": "https://router.tensorust.com/api/mcp" } } }
```

**Windsurf / Devin Desktop** (`~/.codeium/windsurf/mcp_config.json`)

```json
{ "mcpServers": { "tensorust-llm-router": { "serverUrl": "https://router.tensorust.com/api/mcp" } } }
```

**JetBrains AI Assistant** (Settings > Tools > AI Assistant > Model Context Protocol > Add, "As JSON")

```json
{ "mcpServers": { "tensorust-llm-router": { "url": "https://router.tensorust.com/api/mcp" } } }
```

**Continue** (`config.yaml`)

```yaml
mcpServers:
  - name: tensorust-llm-router
    type: streamable-http
    url: https://router.tensorust.com/api/mcp
```

**Goose**

```sh
goose session --with-streamable-http-extension "https://router.tensorust.com/api/mcp"
```

## Plans

Free answers are previews. Full results need a Tensorust plan:
[Cursor users](https://router.tensorust.com/api/checkout?plan=pro&channel=cursor) · [VS Code users](https://router.tensorust.com/api/checkout?plan=pro&channel=vscode) · [Zed users](https://router.tensorust.com/api/checkout?plan=pro&channel=zed) · [JetBrains users](https://router.tensorust.com/api/checkout?plan=pro&channel=jetbrains) · [Windsurf users](https://router.tensorust.com/api/checkout?plan=pro&channel=windsurf) · [Continue users](https://router.tensorust.com/api/checkout?plan=pro&channel=continue) · [Goose users](https://router.tensorust.com/api/checkout?plan=pro&channel=goose)
