---
name: sendguard-account
description: Check SendGuard plans, credit balance, or top up credits. Use when connecting SendGuard, checking plans and pricing, or resolving insufficient_credits errors.
---

Manage SendGuard plans, balances, and prepaid credits through the `sendguard` MCP server while keeping human approval in the loop.

1. **Authenticate via OAuth 2.1 (Recommended):**
   - If the client is not yet connected, ask the user to click **Sign in / Connect** on the `sendguard` MCP server and approve access on `app.sendguard.ai/oauth/consent`.
   - For headless agents without browser OAuth, use `start_signup` and `poll_signup` (RFC 8628 device flow).
2. **Inspect plans and top-up packages:**
   - Call `get_pricing` to view monthly subscription tiers and one-time top-up packages (including the `$1` `pilot` package with 100 preflight checks).
3. **Check balance and top up credits:**
   - Call `get_account` to check the active plan, remaining credits, and auto-recharge status.
   - To add prepaid credits, call `create_topup_link` (defaults to `package_id: "pilot"`, requires `billing:topup` scope; pass an `idempotency_key` on retries) and give `checkout_url` to the user. No payment occurs until a human completes checkout in the browser.
