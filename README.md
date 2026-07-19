# SYPHEN

SYPHEN is Omar's personal AI operating assistant — Claude Code, configured with a persistent
persona, a set of connected tools/APIs, and documented workflows, running against his real
projects (Elevate WebWorks, Ingoplan, Waraqah) and business operations.

**What SYPHEN actually is, concretely:** there is no separate standalone app. SYPHEN is this
directory (`D:\SYPHEN`) plus a global instruction file at
`C:\Users\omare\.claude\CLAUDE.md` that tells every Claude Code session on this machine to
behave as SYPHEN — same rules, same safety boundaries, same knowledge of where things live —
regardless of which folder you launch it from. Talking to Claude Code (CLI, desktop app, or
IDE extension) *is* talking to SYPHEN.

## Read these in order

1. [`SYPHEN_SETUP.md`](SYPHEN_SETUP.md) — accounts, APIs, env vars, step-by-step connection guide
2. [`SAFETY_RULES.md`](SAFETY_RULES.md) — what SYPHEN will and won't do without asking
3. [`COMMANDS.md`](COMMANDS.md) — the day-to-day command list
4. [`PROJECTS.md`](PROJECTS.md) — registry of every real project/file location on this machine
5. [`TOOLS_AND_APIS.md`](TOOLS_AND_APIS.md) — what's connected today vs. what needs setup

## Workflow docs

- [`ELEVATE_WORKFLOW.md`](ELEVATE_WORKFLOW.md)
- [`CLIENT_WORKFLOW.md`](CLIENT_WORKFLOW.md) — proposals, contracts, Ingoplan & Waraqah client work
- [`EMAIL_DM_WORKFLOW.md`](EMAIL_DM_WORKFLOW.md)
- [`CONTENT_WORKFLOW.md`](CONTENT_WORKFLOW.md) — cross-platform content strategy
- [`YOUTUBE_WORKFLOW.md`](YOUTUBE_WORKFLOW.md)
- [`TIKTOK_WORKFLOW.md`](TIKTOK_WORKFLOW.md)
- [`FILE_ORGANIZATION.md`](FILE_ORGANIZATION.md)
- [`ROADMAP.md`](ROADMAP.md) — phased build-out plan and current status

## Quick facts (as of 2026-07-20)

| Thing | Status |
|---|---|
| Elevate WebWorks | Live codebase at `D:\Work\elevate-webworks`, GitHub-tracked, deployed on Hostinger |
| Ingoplan | Live codebase at `D:\Work\ingoplan full`, GitHub-tracked, deployed on Hostinger |
| Waraqah | Live codebase at `D:\Work\Waraqah`, GitHub-tracked, Supabase MCP already connected |
| GitHub CLI (`gh`) | Not authenticated — needed for PRs/issues from the terminal |
| Supabase MCP | Connected, but only sees Waraqah's project today |
| Gmail / Calendar / Drive | Not connected — no email or calendar tool exists yet |
| Instagram / TikTok / WhatsApp APIs | Not connected — manual for now |
| Higgsfield (video/image gen) | Already connected — usable today for content workflows |
| Canva | Already connected — usable today for proposals, thumbnails, decks |
