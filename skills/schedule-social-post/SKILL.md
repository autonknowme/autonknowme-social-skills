---
name: schedule-social-post
description: Draft, schedule, reschedule, cancel, inspect social posts through autonknowme identity, with human review before publish.
---
# Schedule Social Post — autonknowme

Draft, schedule, reschedule, cancel, inspect social posts through autonknowme identity, with human review before publish.

Workflow: 1) draft via social_create_post (status=draft) 2) owner reviews in queue 3) approve -> schedule/publish via social_schedule_post 4) confirm result + audit id. Always show exact text/media/destinations/timezone before approval. Supported target platforms (as connectors are built): X, Instagram, YouTube, TikTok, Facebook, LinkedIn, Threads, Pinterest, Bluesky, Google Business Profile. Status: live in the unified 74-tool A-mail MCP. Dev.to is connected and publishing (two human-approved posts live 2026-12-29); personal/business account-type selector live, default business. Claim publishing only for platforms verified end-to-end with a real approved post.

## Identity and safety (all skills)
- Caller is an autonknowme identity (A-mail account / owner-bound agent). Every action is identity-bound, scoped, revocable, and hash-chain audited like LLM CONNX.
- OAuth tokens for social platforms are encrypted at rest, never returned to agents, never logged, never in chat. Agents see account handles/IDs only.
- Human-review queue: nothing publishes externally without explicit owner approval of exact content, destination, and timing, unless owner pre-authorizes a narrow rule.
- No vendor intermediary holding keys. Tokens belong to the account owner, held by autonknowme under owner control, disconnect deletes them.
- Respect platform terms, rate limits, and per-platform content rules. No spam, no impersonation, no automated engagement farming.
