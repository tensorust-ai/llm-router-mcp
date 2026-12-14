# LLM Router

Pick the model for a prompt that keeps answer quality at the lowest cost, with its id on common gateways, and check an LLM answer against its source for unsupported numbers, names and claims. Metered routing with measured savings needs a key.

A remote MCP server (streamable HTTP) run by Tensorust LLC, listed in the official MCP Registry as `com.tensorust/llm-router`. Nothing to install.

## Connect

Any MCP client (Claude, ChatGPT developer mode, Cursor, VS Code, Windsurf):

```json
{
  "mcpServers": {
    "tensorust-llm-router": {
      "type": "http",
      "url": "https://router.tensorust.com/api/mcp"
    }
  }
}
```

Antigravity: `agy plugin install https://github.com/tensorust-ai/llm-router-mcp`

Gemini CLI: `gemini extensions install https://github.com/tensorust-ai/llm-router-mcp`

Claude Code: `claude mcp add --transport http tensorust-llm-router https://router.tensorust.com/api/mcp`

## Try asking

- Which model should I use for this prompt at the lowest cost?
- Check this answer against its source for hallucinations
- Route this request cheaper than gpt-4o

## Free and paid

Free answers are previews. Full results need a Tensorust key: sign in with OAuth at `https://router.tensorust.com/api/mcp/oauth`, or send `Authorization: Bearer <key>`. Plans: https://router.tensorust.com/api/checkout?plan=pro&channel=github

## License

The configuration files in this repository are MIT licensed. The hosted service is provided by Tensorust LLC under its terms at https://tensorust.com.
