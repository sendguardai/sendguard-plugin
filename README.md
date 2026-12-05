# SendGuard Plugin

Official [Agent Plugins](https://agent-plugins.org) package for **[SendGuard](https://sendguard.ai)** — the pre-send email decision firewall for AI agents. Compatible with **Rakazo**, **Claude Code**, **Claude**, **ChatGPT / Codex**, **Cursor**, **GitHub Copilot**, **VS Code**, and **Cline**.

Check any outbound email before your AI agent or bot sends it. SendGuard evaluates recipient deliverability, sender SPF/DKIM/DMARC signals, content risk patterns, recipient cooldowns, and outbound policy, returning `allow`, `delay`, `requires_approval`, or `block` with structured reason codes and recommendations. SendGuard never sends email itself; your existing email integration enforces the decision.

## Included Components

### Hosted MCP Server (`mcp.json`)

Connects over `streamable-http` to `https://api.sendguard.ai/mcp` with automatic **OAuth 2.1 + PKCE (`S256`)** discovery (RFC 9728 / RFC 8414, supporting both CIMD and RFC 7591 Dynamic Client Registration) and exposes six tools:

| Tool | Description |
| --- | --- |
| `preflight_email` | Evaluate an outbound email and return `allow`, `delay`, `requires_approval`, or `block` with risk score, reasons, and recommendations. |
| `get_pricing` | List subscription plans and prepaid credit top-up packages (starts at the $1 Pilot for 100 checks). |
| `get_account` | Check the connected account's plan, remaining credits, and auto-recharge status. |
| `create_topup_link` | Generate a hosted Stripe checkout link for a human to purchase prepaid credits (`billing:topup` scope). |
| `start_signup` | Start RFC 8628 OAuth device authorization for headless agents without a browser. |
| `poll_signup` | Poll for human approval from `start_signup` and receive the issued `sk_live_...` API key once. |

### Companion Skills (`skills/`)

- **`email-preflight`** — Teaches bots to preflight outbound emails and multi-step sequences before sending, and how to act on `allow`, `delay`, `requires_approval`, and `block`.
- **`sendguard-account`** — Guides bots through checking pricing, checking credit balances, requesting a human-approved API key, and creating top-up links.

## Installation

### Rakazo
1. Open **Integrations** → **+** → **From GitHub**.
2. Paste `https://github.com/sendguardai/sendguard-plugin` and choose **Preview**.
3. Choose **Connect** to install the `sendguard` MCP connector, and **Add skills** under **Skills** to install `email-preflight` and `sendguard-account`.
4. Click **Sign in** on the installed server to authorize via OAuth 2.1 in your browser (new accounts receive free signup bonus credits immediately).

### Claude Code
```bash
/plugin marketplace add sendguardai/sendguard-plugin
/plugin install sendguard@sendguard-marketplace
```
Or connect the MCP server directly:
```bash
claude mcp add --transport http sendguard https://api.sendguard.ai/mcp
```

### GitHub Copilot CLI / VS Code
```bash
copilot plugin marketplace add sendguardai/sendguard-plugin
copilot plugin install sendguard
```

### Cursor
Install from the Cursor Marketplace or add `https://api.sendguard.ai/mcp` as a remote `streamable-http` MCP server and sign in via OAuth.

## Authentication

SendGuard supports **OAuth 2.1 + PKCE (`S256`)** auto-discovered from `https://api.sendguard.ai/mcp`:

- **Browser Sign-In (Recommended)**: Choose **Sign in / Connect** in your MCP client, log in with Google or GitHub on `app.sendguard.ai`, choose scopes and an optional monthly spend cap, and click **Approve Connection**. You can revoke the issued token anytime under **API Keys**.
- **Manual API Key (Headless / CI)**: Create an API key at [app.sendguard.ai](https://app.sendguard.ai) and pass `Authorization: Bearer sk_live_...` (or `X-API-Key: sk_live_...`).

Never commit API keys into `mcp.json` or repository files.

## Links

- Website: [https://sendguard.ai](https://sendguard.ai)
- Documentation: [https://sendguard.ai/docs/](https://sendguard.ai/docs/)
- Dashboard: [https://app.sendguard.ai](https://app.sendguard.ai)
- $1 Pilot (100 checks): [https://sendguard.ai/pilot/](https://sendguard.ai/pilot/)
- Support: [hi@sendguard.ai](mailto:hi@sendguard.ai) / [support@sendguard.ai](mailto:support@sendguard.ai)
