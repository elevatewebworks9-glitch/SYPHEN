# SYPHEN Setup Guide

A practical, beginner-friendly walkthrough. Do the steps in order — later steps assume earlier
ones are done. Nothing here requires you to already be a developer.

## 0. What you already have (nothing to do)

- Claude Code is installed and running (v2.1.206).
- Node.js v24, npm v11.
- Git is installed and configured with your identity.
- Three real projects already tracked in git: Elevate WebWorks, Ingoplan, Waraqah (see `PROJECTS.md`).
- Supabase MCP is connected and can already see the Waraqah project.
- Higgsfield and Canva tools are connected and usable for content work.
- `D:\SYPHEN\`, `D:\Business\`, and `D:\Content\` folders exist.

## 1. GitHub — enable pushing from the terminal

You can already work locally (commit, diff, branch). To push/pull/open PRs without a browser
prompt every time:

1. Open a terminal.
2. Run: `gh auth login`
3. Choose **GitHub.com** → **HTTPS** → authenticate via browser (or a personal access token if
   you prefer).
4. Confirm with: `gh auth status`

Once done, tell SYPHEN "push [project] to GitHub" and it'll work directly — still only when you
say so (see `SAFETY_RULES.md`).

## 2. Supabase — connect Elevate and Ingoplan

Right now only Waraqah's Supabase project is visible to SYPHEN. Elevate's and Ingoplan's projects
are referenced in their code (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` in their `.env` files)
but under a Supabase account this session isn't connected to.

Two ways to close that gap:
- **Full MCP access** (recommended if you want SYPHEN inspecting those databases directly, like
  Waraqah): log into the Supabase account those projects belong to, and add/authorize it the same
  way Waraqah's was connected.
- **File-level only:** SYPHEN can still read/edit the code that talks to Supabase, and you can run
  SQL yourself in the Supabase dashboard when needed — just without SYPHEN querying the live DB directly.

## 3. Email — Gmail (recommended path)

1. Go to [Google Cloud Console](https://console.cloud.google.com/), create a project (or reuse one).
2. Enable the **Gmail API** for that project.
3. Configure the **OAuth consent screen** — since it's just you, "Internal" or "Testing" mode is enough.
4. Create **OAuth 2.0 credentials** (type: Desktop app, or Web app if a redirect URI is needed).
5. Connect it — either through a Gmail connector if one's available in your Claude account
   (check via the connector picker), or by authorizing once and storing the resulting token
   securely (never paste tokens into chat).

Until this is done, SYPHEN drafts emails for you to send manually — fully functional, just not
one-click.

## 4. Google Calendar (optional — only if markdown plans aren't enough)

Same Google Cloud project as Gmail can be reused:
1. Enable the **Google Calendar API**.
2. Add the Calendar scope to the same OAuth consent screen/credentials.
3. Authorize once; SYPHEN can then read/create events (always with your approval for anything
   that notifies other people — solo reminders are lower-stakes).

## 5. Google Drive (optional)

Only needed if you want SYPHEN searching/organizing files that live in Drive rather than this PC.
Same pattern: enable the Drive API in the same Cloud project, add the scope, authorize once.

## 6. YouTube (optional, for direct upload/analytics)

See `YOUTUBE_WORKFLOW.md` for the full steps — same Google Cloud project, enable **YouTube Data
API v3**, OAuth consent, authorize your channel. Not required to start producing content — manual
upload works fine to begin with.

## 7. TikTok

No clean self-serve API path for a personal account (see `TIKTOK_WORKFLOW.md`). Skip this —
SYPHEN prepares content, you post manually.

## 8. Folder organization

Already done — see `FILE_ORGANIZATION.md`. One remaining decision: whether to move the existing
proposal/pricing files out of Downloads into `D:\Business\...` now or later. Say the word and
I'll do it.

## 9. Daily workflow, once set up

A realistic day-one routine:
1. Morning: "SYPHEN, organize my tasks for today" — pulls from active project state + anything
   you tell it about deadlines.
2. Working session: name a project/file, SYPHEN opens/edits/tests it, shows diffs, commits on request.
3. Client comms as they come up: SYPHEN drafts, you review, you say send (once email is connected)
   or copy-paste manually.
4. End of day / weekly: "SYPHEN, what's left before launch on [project]?" or "make next week's plan."

## What can be automated vs. what can't (summary)

| Automatable | Stays manual |
|---|---|
| Code edits, tests, diffs, commits | Pushing to GitHub (always asked) |
| Draft generation (email/DM/proposal/contract) | Sending anything (always asked) |
| Content ideation/scripting/asset generation | TikTok posting, most DM sending |
| Waraqah DB queries | Elevate/Ingoplan DB queries, until connected |
| Planning docs | Calendar reminders, until Calendar is connected |
