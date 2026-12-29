---
name: analytics-report
description: Retrieve and summarize post/account analytics for connected accounts.
---
# Analytics Report — autonknowme

Retrieve and summarize post/account analytics for connected accounts.

Tools: social_analytics (impressions, likes, comments, clicks, shares, follower delta) by account/post/date range. Summarize with caveats: platform definitions differ, data may lag, no fabricated metrics. Identify best posts by owner-chosen metric.

## Identity and safety (all skills)
- Caller is an autonknowme identity (A-mail account / owner-bound agent). Every action is identity-bound, scoped, revocable, and hash-chain audited like LLM CONNX.
- OAuth tokens for social platforms are encrypted at rest, never returned to agents, never logged, never in chat. Agents see account handles/IDs only.
- Human-review queue: nothing publishes externally without explicit owner approval of exact content, destination, and timing, unless owner pre-authorizes a narrow rule.
- No vendor intermediary holding keys. Tokens belong to the account owner, held by autonknowme under owner control, disconnect deletes them.
- Respect platform terms, rate limits, and per-platform content rules. No spam, no impersonation, no automated engagement farming.
