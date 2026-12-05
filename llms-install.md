# Installing SendGuard MCP Server in Cline

SendGuard is a hosted remote MCP server (`streamable-http`). No local build, Node/Python runtime, or binary installation is required.

## Configuration

Add the following server entry to Cline's `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "sendguard": {
      "url": "https://api.sendguard.ai/mcp",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": ["get_pricing", "get_account"]
    }
  }
}
```

## Authentication

1. **OAuth 2.1 + PKCE (Recommended)**: When Cline connects to `https://api.sendguard.ai/mcp`, the server responds with `401 Unauthorized` and `WWW-Authenticate: Bearer resource_metadata="https://api.sendguard.ai/.well-known/oauth-protected-resource/mcp"`. Follow the browser sign-in prompt to authorize on `https://app.sendguard.ai/oauth/consent` (new accounts include free signup bonus credits).
2. **Manual API Key**: Alternatively, create an API key at `https://app.sendguard.ai/api-keys` and add `"headers": { "Authorization": "Bearer sk_live_..." }` (or `"X-API-Key": "sk_live_..."`) to the `sendguard` entry above.

## Verification

Ask Cline to call `get_pricing` or `preflight_email` with `from_email` and `to_email`. SendGuard returns `allow`, `delay`, `requires_approval`, or `block` with reasons and never sends email itself.
