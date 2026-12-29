---
name: autonknowme-api
description: Route social operations to autonknowme MCP/REST and answer developer-reference questions.
---
# autonknowme API Routing — autonknowme

Route social operations to autonknowme MCP/REST and answer developer-reference questions.

MCP is primary execution path (A-mail MCP, extending existing 50 tools). REST mirrors MCP under /api/v1/social/*. Auth: owner-bound agent token, scoped (social:read, social:draft, social:publish-with-approval, social:admin), shown once, hashed at rest. Never paste tokens/keys in chat.

## Identity and safety (all skills)
- Caller is an autonknowme identity (A-mail account / owner-bound agent). Every action is identity-bound, scoped, revocable, and hash-chain audited like LLM CONNX.
- OAuth tokens for social platforms are encrypted at rest, never returned to agents, never logged, never in chat. Agents see account handles/IDs only.
- Human-review queue: nothing publishes externally without explicit owner approval of exact content, destination, and timing, unless owner pre-authorizes a narrow rule.
- No vendor intermediary holding keys. Tokens belong to the account owner, held by autonknowme under owner control, disconnect deletes them.
- Respect platform terms, rate limits, and per-platform content rules. No spam, no impersonation, no automated engagement farming.
