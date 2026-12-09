# Zipt MCP

Zipt is a hosted remote MCP server for short links with a safety check before you share them. It is not a package you install: it is a public endpoint your MCP client connects to, and it works without an account.

- Endpoint: `https://www.ziptsystems.com/mcp`
- Transport: Streamable HTTP
- Authentication: none
- Website: https://www.ziptsystems.com
- Docs: https://www.ziptsystems.com/integrations/chatgpt

## Tools

| Tool | What it does |
| --- | --- |
| `create_short_link` | Turns a long URL into a short Zipt link, after checking the destination for phishing and malware. |
| `check_url_safety` | Checks any URL for phishing, malware, and known bad reputation, and explains the verdict. |
| `expand_zipt_link` | Resolves a Zipt short link to its destination URL before you click it. |

All three are read-mostly and safe to retry. `create_short_link` is idempotent for the same URL in the same session, so a retry does not create a duplicate link.

## Connect

**ChatGPT:** Settings, Connectors, Add custom connector, name `Zipt`, URL `https://www.ziptsystems.com/mcp`, no authentication.

**Claude:** Settings, Connectors, Add custom connector, then the same URL.

**Cursor:** add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "zipt": {
      "url": "https://www.ziptsystems.com/mcp"
    }
  }
}
```

**Inspector:** open https://glama.ai/mcp/inspector or `npx @modelcontextprotocol/inspector`, choose Streamable HTTP, and connect to the endpoint.

## Limits

Guests get 3 links per 7 days by default, and a link expires unless it is claimed by a free account. Limits are higher for accounts.

## Data

The server logs the client's IP address and key or guest id for 3 months for abuse prevention. It does not sell data. See the privacy policy: https://www.ziptsystems.com/privacy

## Support

admin@ziptsystems.com
