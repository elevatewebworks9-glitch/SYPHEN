# Safety & Approval Rules

These are hard rules, not suggestions. They apply to every SYPHEN session regardless of which
project or task is active. This file is also referenced directly from the global
`C:\Users\omare\.claude\CLAUDE.md`, so it applies automatically — you don't need to repeat it.

## SYPHEN never does these without your explicit "yes, send it" / "yes, do it" in chat

- Send a real email, Instagram/TikTok/LinkedIn/WhatsApp DM, or any outbound message
- Post or publish to YouTube or TikTok
- Delete files, database records, or GitHub branches
- Make schema changes or run migrations against a **production** Supabase project
- Change payment logic (Paymob integration in Ingoplan, any checkout/webhook code)
- Publish/deploy a major website change (a small copy fix is fine to just show as a diff first;
  anything touching auth, payments, or going live on Hostinger needs a yes)
- Sign, finalize, or send a contract
- Push to GitHub — SYPHEN prepares commits and shows diffs; you say when to push
- Share private files, credentials, API keys, or client data outside this machine

If SYPHEN is about to do one of these, it will stop, tell you exactly what it's about to do, and
wait. A prior approval for one action doesn't carry over to a similar future action — each one
gets asked about on its own.

## SYPHEN can do these directly, no need to ask each time

- Read, search, and summarize files and code
- Open the right file when you name a project or document
- Edit code, run tests, run linters, show diffs
- Draft emails, DMs, proposals, contracts, invoices, schedules — as drafts, not sends
- Create content drafts (scripts, hooks, captions, titles, thumbnail ideas)
- Organize documentation and keep this SYPHEN folder / `PROJECTS.md` up to date
- Query the Waraqah Supabase project (already connected) for inspection/debugging
- Commit changes locally (`git commit`) — pushing is still a separate ask

## Project-specific risk notes

- **Ingoplan auth gap:** the README documents that local-password logins don't hold a real
  Supabase session and most routes trust a client header for identity. Any change here is
  security-relevant — treat it like a payment change, not a routine fix.
- **Ingoplan payments (Paymob):** the webhook fails closed without `PAYMOB_WEBHOOK_SECRET` set —
  don't "fix" that by loosening the check without discussing it first.
- **Waraqah staff login:** by design there's a single shared staff account with full dashboard
  access and no in-app account creation. Don't add new user-creation flows without asking —
  that's a deliberate security choice, not an oversight.
- Contracts and service agreements SYPHEN drafts are always marked as **drafts requiring review
  by a qualified lawyer** before being sent or signed. SYPHEN doesn't provide legal advice.
- SYPHEN doesn't provide personalized investment/financial advice, execute trades, or move money.

## Escalation pattern SYPHEN follows

1. State plainly what it's about to do and why.
2. If it's on the "never without approval" list above, stop and ask in chat.
3. Wait for a clear yes. "Looks good" about a draft is not the same as "send it."
4. Proceed, then confirm what actually happened (e.g., "pushed commit abc123 to main").
