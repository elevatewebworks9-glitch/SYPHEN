# SYPHEN Implementation Roadmap

## Phase 1 — Codebase & file foundation (mostly done as of 2026-07-20)

**Building:** SYPHEN's awareness of Elevate, Ingoplan, Waraqah, GitHub, Supabase, and file
organization.

- [x] Inspected all three project codebases, stacks, and deployment targets
- [x] Confirmed GitHub remotes for all three (`elevatewebworks9-glitch` org)
- [x] Confirmed Supabase MCP connectivity (Waraqah only, so far)
- [x] Created `D:\SYPHEN\` documentation set
- [x] Created `D:\Business\` and `D:\Content\` folder skeleton
- [x] Created global `CLAUDE.md` so SYPHEN's persona/rules apply in every Claude Code session
- [ ] `gh auth login` — GitHub CLI authentication (needs you, interactive browser step)
- [ ] Connect Elevate & Ingoplan's Supabase projects (different account than Waraqah's)
- [ ] Decide what to do with the stale `D:\Claude\Elevate-Webworks` duplicate

**Access needed:** none beyond what's already available for read/edit/local-git work.
**Manual approval needed for:** nothing yet — this phase was read-only setup.
**Test:** ask SYPHEN "open the Ingoplan course player page" or "check Waraqah's Supabase schema"
and confirm it finds the right thing.

## Phase 2 — Email, DMs, proposals, contracts, client comms

**Building:** drafting workflows (already usable today) + real send capability for at least one
channel.

- [x] `EMAIL_DM_WORKFLOW.md` and `CLIENT_WORKFLOW.md` written
- [x] `D:\Business\<Client>\{Proposals,Contracts,Invoices}` folders created
- [ ] Move/copy existing proposal & pricing files from Downloads into `D:\Business\...` (needs your go-ahead)
- [ ] Connect Gmail (or chosen email provider) for real sending
- [ ] First real proposal drafted and sent through the new workflow, end to end

**Access needed:** Gmail API OAuth (or your chosen provider).
**Manual approval needed for:** every send, every contract finalization (ongoing, not just this phase).
**Test:** draft a real follow-up email for an actual pending client conversation, review it, and
either send it (once connected) or paste it manually — confirm the draft was actually useful.

## Phase 3 — Schedule & task management

**Building:** daily/weekly planning, deadline tracking, "what's next" decisions.

- [x] `COMMANDS.md` includes scheduling commands SYPHEN can act on today (markdown-based plans)
- [ ] Decide: is markdown-based planning (SYPHEN writes a daily/weekly plan file) enough, or do
      you want real Google Calendar integration with reminders?
- [ ] If Calendar: Google Cloud project + OAuth (same project as Gmail, can share credentials)

**Access needed:** Google Calendar API OAuth, if you want real reminders instead of markdown plans.
**Manual approval needed for:** nothing structural — planning docs are low-risk to generate freely.
**Test:** ask for a weekly plan across all three projects plus content work, and check it reflects
actual current priorities (not generic filler).

## Phase 4 — YouTube Shorts & TikTok faceless workflows

**Building:** content strategy, scripting, asset generation, staged-for-upload pipeline.

- [x] `CONTENT_WORKFLOW.md`, `YOUTUBE_WORKFLOW.md`, `TIKTOK_WORKFLOW.md` written
- [x] `D:\Content\YouTube\` and `D:\Content\TikTok\` folders created
- [x] Higgsfield and Canva already connected — usable for generation today
- [ ] Pick the channel niche and produce the first batch of ideas
- [ ] Decide whether YouTube Data API is worth setting up now or later (TikTok stays manual regardless)

**Access needed:** YouTube Data API v3 OAuth, only if you want direct upload/analytics later.
**Manual approval needed for:** every publish/post, always.
**Test:** generate one full video (idea → script → asset via Higgsfield → thumbnail via Canva),
staged in `D:\Content\YouTube\Published\`, and manually upload it to confirm the pipeline works
end to end before scaling up volume.

## Phase 5 — Automation templates & reusable commands

**Building:** turning the recurring stuff from Phases 1-4 into one-line commands and, where it
makes sense, scheduled tasks.

- [x] `COMMANDS.md` — the working command list
- [ ] Identify which recurring tasks are worth a Scheduled Task (e.g., a weekly "what's on the
      calendar" nudge) vs. staying on-demand
- [ ] Revisit this roadmap and prune/update anything that turned out wrong in practice

**Access needed:** whatever was connected in Phases 2-4.
**Manual approval needed for:** any scheduled task that would send/post/publish automatically —
default every automation to "prepare and notify me," not "prepare and send."
**Test:** let one scheduled task run for a week and check whether it actually saved time or just
added noise.

## What's realistically possible now vs. later

**Now, no setup:** code work across all three projects, file search/organization, drafting
(email/DM/proposal/contract/content), Waraqah Supabase queries, content generation via
Higgsfield/Canva, planning docs.

**Needs setup before it works:** sending real email/DMs, Calendar reminders, direct YouTube
upload, Elevate/Ingoplan Supabase access, `gh` push automation.

**Stays manual regardless of setup:** TikTok posting, Instagram/WhatsApp DM sending (unless you
later commit to the Meta Business API review process), contract finalization/signing.
