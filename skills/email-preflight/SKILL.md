---
name: email-preflight
description: Check outbound emails before sending (allow, delay, approval, or block). Use before sending cold outreach, follow-up sequences, or automated emails, or when the user asks to verify an email draft or recipient.
---

Run a SendGuard preflight check before handing an outbound email to any email sender (Gmail, Outlook, SMTP, or workflow tool). SendGuard evaluates recipient validity, sender authentication signals, message risk patterns, suppression, and outbound policy — it never sends email itself.

1. Call `preflight_email` on the `sendguard` MCP server right before sending:
   - Required: `from_email` and `to_email`.
   - Include available context: `subject`, `body` (plain text), `recipient_company`, `recipient_industry`, `recipient_country` (ISO 3166-1 alpha-2), `recipient_source`, `intent` (e.g. `cold_outbound`, `follow_up`), `relationship` (e.g. `new_prospect`, `existing_customer`), and `policy` (`default`, `balanced`, `strict`, `growth`, `enterprise`, `healthcare`, or `recruiting`).
   - For multi-step sequences, pass a consistent `campaign_id` across every touch and increment `sequence_step` (`1` for first touch, `2`, `3`, ... for follow-ups) so spacing and step caps are evaluated instead of flagging follow-ups as duplicates.
2. Enforce the returned `decision` strictly:
   - `allow`: Proceed to send. If `suggested_email` is returned (domain typo detected), confirm or correct the address before sending.
   - `requires_approval`: Hold the email and ask a human to review and approve it, citing `reasons` and `recommendations`.
   - `delay`: Do not send now. Wait `delay_seconds` and run `preflight_email` again when ready to send.
   - `block`: Do not send. Report the `reasons` (such as undeliverable address, disposable domain, cooldown/duplicate contact, or policy block) and `suggested_email` if provided.
3. Preflight each message once immediately before sending. An `allow` decision counts as a contact toward recipient cooldown and duplicate-contact rules.
4. If the server requires authentication, ask the user to click **Sign in / Connect** on the SendGuard MCP integration. If `preflight_email` returns `insufficient_credits`, follow `next_action` (`create_topup_link` or `human_topup`).
