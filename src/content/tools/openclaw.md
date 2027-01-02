---
name: OpenClaw
maker: OpenClaw Foundation
category: personal-agents
status: open-weight
claim: 'The self-hosted personal agent that started the category; OpenClaw 2.0 (v2026.8.1,
  31 Aug 2026) added guided setup, shared multiplayer sessions, built-in memory and
  request-bound approvals.'
metrics:
- Latest stable 2026.12.27 (1 Jan 2027)
- OpenClaw 2.0 = v2026.8.1, 31 Aug 2026
- 16,000+ merged PRs in the 2.0 release
source: https://github.com/openclaw/openclaw/releases
updated: '2027-01-02'
reviewed: '2027-02-01'
---

OpenClaw is the MIT-licensed, self-hosted assistant Peter Steinberger released in November 2025; since he joined OpenAI it has been stewarded by an independent non-profit foundation with no paid tier. The August "2.0" release (v2026.8.1) was its biggest yet: setup that detects your existing model subscriptions and keys, a rebuilt browser app, shared cloud sessions with per-person access levels, consolidated memory, and approvals tied to the exact request and session, with sessions moved to SQLite. Critics, including The Register, noted the sandbox is still not on by default, so the security burden stays with whoever runs it. It remains the reference design the rest of the personal-agent field is measured against, and the obvious starting point if you want to own the machine, the models and the data. Releases now come almost daily: the latest stable build is 2026.12.27 (1 January 2027), and a 2027.1.1 beta adds offline chat on iPhone. Recent builds deprecate many plugin APIs in favour of async versions, so plugin authors should check their code.
