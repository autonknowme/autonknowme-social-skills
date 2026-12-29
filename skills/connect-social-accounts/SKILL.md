---
name: connect-social-accounts
description: Connect, inspect, group, disconnect owner social accounts via OAuth in owner's browser.
---
# Connect Social Accounts — autonknowme

Connect, inspect, group, disconnect owner social accounts via OAuth in owner's browser.

Owner completes OAuth in their own browser; agent never sees password/token. Tools: social_list_accounts, social_connect_start (returns owner-only link), social_disconnect (deletes encrypted token). Group accounts by brand/project. Disconnect is immediate and audited.

## Identity and safety (all skills)
- Caller is an autonknowme identity (A-mail account / owner-bound agent). Every action is identity-bound, scoped, revocable, and hash-chain audited like LLM CONNX.
- OAuth tokens for social platforms are encrypted at rest, never returned to agents, never logged, never in chat. Agents see account handles/IDs only.
- Human-review queue: nothing publishes externally without explicit owner approval of exact content, destination, and timing, unless owner pre-authorizes a narrow rule.
- No vendor intermediary holding keys. Tokens belong to the account owner, held by autonknowme under owner control, disconnect deletes them.
- Respect platform terms, rate limits, and per-platform content rules. No spam, no impersonation, no automated engagement farming.
