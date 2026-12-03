# SendGuard Plugin

Official [Agent Plugins](https://agent-plugins.org) package for **[SendGuard](https://sendguard.ai)** — the pre-send email decision firewall for AI agents.

Check any outbound email before your AI agent or bot sends it. SendGuard evaluates recipient deliverability, sender SPF/DKIM/DMARC signals, content risk patterns, recipient cooldowns, and outbound policy, returning `allow`, `delay`, `requires_approval`, or `block` with structured reason codes and recommendations. SendGuard never sends email itself; your existing email integration enforces the decision.

## Included Components

### Hosted MCP Server (`mcp.json`)

Connects over `streamable-http` to `https://api.sendguard.ai/mcp` and exposes six tools:

| Tool | Auth Required | Description |
| --- | --- | --- |
| `preflight_email` | Optional (3 free checks/day per IP without a key) | Evaluate an outbound email and return `allow`, `delay`, `requires_approval`, or `block` with risk score, reasons, and recommendations. |
| `get_pricing` | No | List subscription plans and prepaid credit top-up packages (starts at the $1 Pilot for 100 checks). |
| `start_signup` | No | Start RFC 8628 OAuth device authorization so a human can approve a scoped API key with an optional monthly USD spend cap. |
| `poll_signup` | No | Poll for human approval from `start_signup` and receive the issued `sk_live_...` API key once. |
| `get_account` | Yes (`Bearer sk_...` or `X-API-Key`) | Check the connected account's plan, remaining credits, and auto-recharge status. |
| `create_topup_link` | Yes (`billing:topup` scope) | Generate a hosted Stripe checkout link for a human to purchase prepaid credits. |

### Companion Skills (`skills/`)

- **`email-preflight`** — Teaches bots to preflight outbound emails and multi-step sequences before sending, and how to act on `allow`, `delay`, `requires_approval`, and `block`.
- **`sendguard-account`** — Guides bots through checking pricing, requesting a human-approved API key (`start_signup` / `poll_signup`), checking credit balances, and creating top-up links.

## Install in Rakazo

1. Open **Integrations** → **+** → **From GitHub**.
2. Paste `https://github.com/sendguardai/sendguard-plugin` and choose **Preview**.
3. Choose **Connect** to install the `sendguard` MCP connector, and **Add skills** under **Skills** to install `email-preflight` and `sendguard-account`.
4. Select a bot, choose **Use in this bot**, and ask it to preflight an email (works immediately with 3 free anonymous checks per day).

## Authentication (Optional for Free Trial, Required for Production Credits)

SendGuard works out of the box without credentials for up to **3 free `preflight_email` checks per day per IP**, plus `get_pricing`, `start_signup`, and `poll_signup`.

For production volume or account tools (`get_account`, `create_topup_link`):

1. Create an API key at [app.sendguard.ai](https://app.sendguard.ai) or ask your bot to run `start_signup` and approve the code in your browser.
2. In Rakazo, open **Integrations** → **+** → **Manage MCP servers**, edit **sendguard**, and expand **Advanced**.
3. Paste your `sk_live_...` API key into **Access token (optional)** (sends `Authorization: Bearer sk_live_...`), or set custom header `X-API-Key` to `sk_live_...`.

Never commit API keys into `mcp.json` or repository files.

## Links

- Website: [https://sendguard.ai](https://sendguard.ai)
- Documentation: [https://sendguard.ai/docs/](https://sendguard.ai/docs/)
- Dashboard: [https://app.sendguard.ai](https://app.sendguard.ai)
- $1 Pilot (100 checks): [https://sendguard.ai/pilot/](https://sendguard.ai/pilot/)
- Support: [hi@sendguard.ai](mailto:hi@sendguard.ai) / [support@sendguard.ai](mailto:support@sendguard.ai)
