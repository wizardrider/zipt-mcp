# Zipt MCP

[![mcptry](https://mcptry.com/badge/io.github.wizardrider/zipt)](https://mcptry.com/servers/io.github.wizardrider/zipt)

[![Listed on chen.media/mcp](https://chen.media/mcp/badge/github-wizardrider-zipt.svg)](https://chen.media/mcp/github-wizardrider-zipt)

Find us on the [Chen Media MCP Directory](https://chen.media/mcp)

Zipt is a hosted remote MCP server for short links and link-safety checks. It is a public endpoint your MCP client connects to, not a package you install. Guest tools work without an account or API key. With a Zipt API key, the same endpoint also exposes account tools for your own links and analytics.

- **Endpoint:** `https://www.ziptsystems.com/mcp`
- **Transport:** Streamable HTTP (`POST`; `GET` returns `405`)
- **Authentication:** none for guest tools; `Authorization: Bearer <your Zipt API key>` for account tools
- **Website:** https://www.ziptsystems.com
- **MCP docs:** https://www.ziptsystems.com/mcp/docs
- **ChatGPT guide:** https://www.ziptsystems.com/integrations/chatgpt

## Tools

### Guest tools (no API key)

| Tool | What it does |
| --- | --- |
| `create_short_link` | Creates a temporary guest short link for a public HTTP or HTTPS URL after Zipt's link-safety screening. Returns `short_url`, `destination_host`, `link_type: "guest"`, `expires_at`, and `safety_status: "passed"`. |
| `check_url_safety` | Checks whether a public HTTP or HTTPS address passes Zipt's link-safety rules without creating a link. Returns `status: "safe"`, `"blocked"` with a public `category`, or `"unknown"`. It checks the destination URL and any redirects against Zipt's current link-safety rules. It does not inspect page content or verify that a page works; if the destination cannot be checked, it returns `unknown`. |
| `expand_zipt_link` | Resolves a Zipt-owned short link. Returns the destination for an active link, or a status such as `expired` or `disabled`. It refuses other shorteners and exposes no analytics. |

An anonymous caller sees exactly these three tools. The guest tools do not return click analytics. `create_short_link` is idempotent for the same URL from the same caller context, so a retry does not create a duplicate link.

### Account tools (Zipt API key)

Send a Zipt API key in the `Authorization: Bearer <key>` header. The tools returned depend on the key's scopes.

| Tool | Scope | What it does |
| --- | --- | --- |
| `create_account_link` | `mcp:links:create` | Creates a short link for your account. Idempotent by URL and owner, and subject to your plan limits. |
| `list_links` | `mcp:links:read` | Lists your short links. |
| `get_link` | `mcp:links:read` | Gets one of your short links. |
| `list_tags` | `mcp:links:read` | Lists your link tags with per-tag link counts. |
| `get_link_stats` | `mcp:analytics:read` | Returns analytics for an owned short link: clicks, top countries, browsers, referrers, UTM campaigns and clicks over time. `uniqueVisitors` is null (unavailable). |
| `check_link_safety` | `mcp:security:check` | Checks a URL against Zipt's local threat blocklist with no outbound network requests. Returns `clean`, `malicious`, or `pending`. |
| `update_link` | `mcp:links:update` | Updates one area of an owned link per call: target URL, expiry or max visits, or tags. Opt-in scope; clearing an expiry is not supported yet. |

No delete, billing or domain tools are exposed. See the MCP docs for scopes and setup.

## Connect

For guest tools, add the endpoint as a remote MCP server with Streamable HTTP transport and no authentication. Exact menu names vary by client and plan; check your client's documentation.

**Claude Desktop or Claude Code:** the MCP docs show this native HTTP transport config. For guest tools, omit the `headers` block:

```json
{
  "mcpServers": {
    "zipt": {
      "type": "http",
      "url": "https://www.ziptsystems.com/mcp"
    }
  }
}
```

For account tools, add this `headers` fragment inside the `zipt` object in the config above (it is a fragment, not a standalone JSON document):

```json
"headers": {
  "Authorization": "Bearer zipt_mcp_YOUR_KEY_HERE"
}
```

**ChatGPT:** open Settings, then Connectors (developer mode may be required), choose Create, and enter the endpoint URL. Guest tools need no sign-in or API key. For your own links and analytics inside ChatGPT, use the Custom GPT Action with an API key as described in the ChatGPT guide: https://www.ziptsystems.com/integrations/chatgpt. The MCP connector is guest-only for now.

## Limits

- Guest tools allow up to 3 temporary guest links per guest identity.
- Each guest link lasts 7 days or 100 visits, whichever comes first.
- Guest links created through MCP are not attached to a Zipt account and cannot be claimed the way a browser guest link can. For a longer-lived link, use the Zipt website with a free account.
- Account tools follow your plan's link quota and the scopes on your API key.

## Data

Read the current privacy policy at https://www.ziptsystems.com/privacy for collection and retention details.