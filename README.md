# autonknowme Social Skills

Agent skills for social posting **through your autonknowme identity** — not through a vendor holding your social keys.

Five skills: `schedule-social-post`, `connect-social-accounts`, `analytics-report`, `webhook-notifications`, `autonknowme-api`.

Design principles:
- Identity-bound: every post is attributable to an autonknowme account/agent, scoped and audited.
- Human review before publish by default.
- OAuth tokens encrypted, owner-controlled, never exposed to agents.
- MCP-first (extends A-mail MCP), REST mirror.

Status: **live in A-mail (2026-12-29)**. Social posting runs in the unified 74-tool A-mail MCP/REST with a human-review queue, encrypted credential vault, scheduler, and HMAC-signed lifecycle webhooks. Adapters: Dev.to (API key, connected and publishing — see Live proof), Bluesky (app password), X (API keys), manual/web-only ready-to-post packages, and generic webhook. Each additional platform is verified with a real, human-approved post before it is announced as publishing.

**Personal / business account-type selector (live):** connect a personal account, a business account, or both side by side on the same platform, and choose the destination per post. Business is the default. On Dev.to, business posts publish under the autonknowme organization (verified 2026-12-29 via an unpublished draft returned under the organization); personal posts carry no organization.

## Live proof (2026-12-29)

Dev.to is connected, and two human-approved posts were published through this system:

- [Temporary email, on your terms](https://dev.to/autonknowme/temporary-email-on-your-terms-3eb8)
- [Agent identity you control](https://dev.to/autonknowme/agent-identity-you-control-2gin)

autonknowme is written A-U-T-O-N-K-N-O-W-M-E and pronounced "autonomy".

The same MCP endpoint also carries the impromp2 resident library (ten indexes, read-only, license flags preserved), the autonknowme Directory, and a connector catalog whose invoke routing reaches only allowlisted read/draft tools — one comprehensive, diverse, unified MCP for mail, identity, agents, knowledge, discovery, community, and social posting.

Tool count note: the allocation doc's enumerated list is 14 social tools (10 + 4 webhook tools), not 12 as its header stated; with 10 library/directory/connector tools the verified live total is 74 MCP tools (50 + 14 + 10).

Install (once published): skills directory / MCP client pointing at autonknowme MCP with an owner-issued scoped token. Never paste tokens in chat.

## Attribution
Skill-set pattern inspired by PostPeer Agent Skills (MIT, Copyright (c) 2026 PostPeer contributors, github.com/PostPeer-API/skills). This is an independent autonknowme-native implementation; no PostPeer code, endpoints, or keys are used.
