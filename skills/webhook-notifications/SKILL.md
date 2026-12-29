---
name: webhook-notifications
description: Configure signed webhook/email alerts for post lifecycle events.
---
# Webhook Notifications — autonknowme

Configure signed webhook/email alerts for post lifecycle events.

Events: draft.created, review.approved/rejected, post.scheduled, post.published, post.failed, account.disconnected, token.expiring. HTTPS only, HMAC-signed like existing autonknowme webhooks, retry with backoff, owner can disable anytime. Tools: social_webhook_create/list/delete/test.

## Identity and safety (all skills)
- Caller is an autonknowme identity (A-mail account / owner-bound agent). Every action is identity-bound, scoped, revocable, and hash-chain audited like LLM CONNX.
- OAuth tokens for social platforms are encrypted at rest, never returned to agents, never logged, never in chat. Agents see account handles/IDs only.
- Human-review queue: nothing publishes externally without explicit owner approval of exact content, destination, and timing, unless owner pre-authorizes a narrow rule.
- No vendor intermediary holding keys. Tokens belong to the account owner, held by autonknowme under owner control, disconnect deletes them.
- Respect platform terms, rate limits, and per-platform content rules. No spam, no impersonation, no automated engagement farming.
