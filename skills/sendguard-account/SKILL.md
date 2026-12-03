---
name: sendguard-account
description: Set up a SendGuard API key, check credit balance, or top up credits. Use when connecting SendGuard beyond the free daily trial, checking plans and pricing, or resolving insufficient_credits errors.
---

Manage SendGuard API keys, pricing, and prepaid credits through the `sendguard` MCP server while keeping human approval in the loop.

1. **Inspect plans and top-up packages (no API key required):**
   - Call `get_pricing` to view monthly subscription tiers and one-time top-up packages (including the `$1` `pilot` package with 100 preflight checks).
2. **Request an API key via device signup (no API key required):**
   - Call `start_signup`, optionally specifying `scopes` (`preflight:read`, `verify:create`, `billing:topup`, `billing:autorecharge`) and `monthly_spend_cap_usd`.
   - Share the returned `verification_url` and `user_code` with the user so they can sign in at `https://app.sendguard.ai` and approve the request.
   - Poll `poll_signup` with `device_code` at the returned `interval` until `status` becomes `approved` (stop if `denied` or `expired`).
   - The `api_key` (`sk_live_...`) is returned once. Ask the user to configure it on the installed MCP server: in Rakazo, open **Integrations** → **+** → **Manage MCP servers**, edit **sendguard**, expand **Advanced**, and paste the key into **Access token (optional)** (or set header `X-API-Key`).
3. **Check balance and top up credits (API key required):**
   - Call `get_account` to check the active plan, remaining credits, and auto-recharge status.
   - To add prepaid credits, call `create_topup_link` (defaults to `package_id: "pilot"`, requires `billing:topup` scope; pass an `idempotency_key` on retries) and give `checkout_url` to the user. No payment occurs until a human completes checkout in the browser.
