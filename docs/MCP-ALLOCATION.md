# MCP Allocation — Social Posting

Extends A-mail MCP (existing 50 tools) with a `social_*` namespace. The enumerated list below is 14 tools (10 + 4 webhook tools), so social alone is 50 -> 64; the header's earlier +12/62 figure was a miscount. Deployed 2026-12-29 together with 10 library/directory/connector tools for a verified live total of 74.

| Tool | Scope | Purpose |
|---|---|---|
| social_list_accounts | social:read | Connected accounts (handle/platform/status, no tokens) |
| social_connect_start | social:admin | Owner-only OAuth link |
| social_disconnect | social:admin | Delete encrypted token, audit |
| social_create_post | social:draft | Create draft (text/media/destinations) |
| social_list_posts | social:read | Drafts/scheduled/published/failed |
| social_get_post | social:read | Inspect one post + audit trail |
| social_schedule_post | social:publish* | Schedule approved post |
| social_publish_post | social:publish* | Publish approved post now |
| social_cancel_post | social:draft | Cancel scheduled/draft |
| social_analytics | social:read | Metrics by account/post/range |
| social_webhook_create/list/delete/test (4) | social:admin | Signed lifecycle webhooks |

*publish requires human-review approval record unless owner rule pre-authorizes narrow scope.

## Data model
- social_accounts(id, owner_uid_internal, platform, handle, token_ciphertext, scopes, status, connected_at) — token AES-GCM, key outside DB, never serialized.
- social_posts(id, owner, agent_id, content, media_refs, destinations, status[draft|in_review|approved|scheduled|published|failed|cancelled], scheduled_at, approved_by, approved_at, platform_post_ids, audit_hash)
- social_webhooks(id, owner, url, events, secret_hash, status)

## Integration plan
1. Schema + token vault in A-mail service; scopes in agent token system.
2. Review queue UI in A-mail (approve/reject/edit), notifications via A-mail.
3. First connector: Bluesky (app-password/OAuth simple) or X — verify end-to-end with sir's own account, human-approved test post.
4. Add platforms one at a time; each needs developer app approval (gate), terms review, rate-limit handling.
5. Publish skills repo + directory entry; announce only live-verified platforms.

## Gates
- Sir approval: GitHub push (autonknowme org), each platform developer app, any spend, first live post.
- No real social account connection without owner OAuth in own browser.
- Platform app reviews (Meta/TikTok/LinkedIn) may require business verification — sir gate.
