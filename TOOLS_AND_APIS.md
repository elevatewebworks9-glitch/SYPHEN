# Tools & APIs

Status as of 2026-07-20. Split into what's already working vs. what needs setup.

## Already connected — usable right now

| Tool | What it's for | Notes |
|---|---|---|
| Claude Code (this) | The assistant itself — file access, code editing, git, terminal | Runs locally on this PC |
| Supabase MCP | Direct database inspection/queries | All three connected and authenticated (confirmed 2026-07-20 via `claude mcp list`): Waraqah (`hsylofkkkyuhtmnlqvvo`), Elevate (`vyjbfiuxjndnjlszmsqf`), Ingoplan (`haouhywekttejdppadqy`) |
| Higgsfield MCP | Image/video generation, faceless Shorts studio, virality prediction, clipping | Real, working tool for the YouTube/TikTok content pipeline — see `CONTENT_WORKFLOW.md` |
| Canva MCP | Designs, thumbnails, brand templates, exports | Useful for proposal covers, thumbnails, social graphics |
| Local git | Version control on all three projects | Works locally; pushing to GitHub needs `gh auth login` (see below) |
| Scheduled Tasks | Recurring reminders/automations inside Claude Code | Can drive daily/weekly planning nudges once you decide what to automate |

## Needs setup — not connected yet

| Tool | Why you need it | How to connect |
|---|---|---|
| GitHub CLI (`gh`) | Push, open PRs, manage issues from the terminal without a browser each time | Run `gh auth login` in a terminal, choose GitHub.com, HTTPS, authenticate via browser. One-time. |
| Elevate & Ingoplan Supabase access | So SYPHEN can inspect/query those databases like it already can for Waraqah | MCP config is wired (2026-07-20) — just needs `claude /mcp` run once per project to complete the OAuth sign-in (interactive, needs you) |
| Elevate `SUPABASE_SERVICE_ROLE_KEY` | So the Elevate **app itself** (not SYPHEN's MCP access) can write to the DB in production | Get it from Supabase dashboard → Project Settings → API → `service_role` secret, paste it and I'll add it to `D:\Work\elevate-webworks\.env` (gitignored). This is separate from the MCP auth above — MCP querying will work without it |
| Gmail (`omar.eldumairy@gmail.com`) | Drafting is possible without this; **sending** requires it | No one-click connector exists in this account (checked 2026-07-20) — needs the manual Google Cloud OAuth path, see "Email" below |
| Google Calendar | Schedule/task tracking with real reminders instead of just markdown plans | Needs a Google Cloud project + OAuth consent screen + calendar scope, or a simpler connector if one becomes available in your Claude account |
| Google Drive | If you want SYPHEN searching/organizing files that live in Drive, not just this PC | Needs Drive API OAuth, same Google Cloud project as Calendar |
| YouTube Data API | Upload/manage videos and read analytics directly | Needs a Google Cloud project, YouTube Data API v3 enabled, OAuth consent, channel verification |
| TikTok | Official Content Posting API exists but is invite/approval-gated and has strict content-review requirements for most developer accounts | Realistically: manual upload for now (see `TIKTOK_WORKFLOW.md`) |
| Instagram / WhatsApp Business DMs | Sending DMs programmatically | Needs Meta Business account, app review, and (for WhatsApp) Business API access — heavier lift, do this last if at all |
| Paymob / Bunny.net dashboards | Already integrated in Ingoplan's *code* — SYPHEN just doesn't have dashboard access | Only needed if you want SYPHEN checking payment/video status directly rather than just the code that talks to them |

## Email — pick one path

You don't need all of these. Pick based on what you already use:

1. **Resend** (already used in code for Elevate, Ingoplan, and Waraqah) — good for transactional
   email (receipts, notifications) but not really built for "send a one-off client email from
   chat." Keep using it for what it already does in those apps.
2. **Gmail via Google API** — best fit for "SYPHEN, send this follow-up email" from your actual
   inbox. Requires a Google Cloud project, Gmail API enabled, OAuth consent screen, and a
   connector or script that can call it with your authorization.
3. **SMTP** (Elevate already has `SMTP_*` env vars defined) — works but is the most manual to
   wire up for ad-hoc sending; fine for automated notifications, clunky for personal email.

Recommendation: connect Gmail for anything personal/ad-hoc ("send this to the client"), leave
Resend doing what it already does (app-generated transactional email). I will never send through
either without your explicit go-ahead — see `SAFETY_RULES.md`.

## GitHub — org note

All three repos are under the same GitHub account: `elevatewebworks9-glitch`. Your local git
identity is already set to `elevatewebworks9@gmail.com`, so commits will attribute correctly once
`gh auth login` is done (or your existing HTTPS credential cache is confirmed working — try a
`git push` on a low-stakes branch to check).
