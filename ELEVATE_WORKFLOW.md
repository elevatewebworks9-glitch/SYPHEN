# Elevate WebWorks Workflow

**Path:** `D:\Work\elevate-webworks` · **GitHub:** `elevatewebworks9-glitch/Elevate-Webworks` ·
**Live:** elevatewebworks.org (Hostinger)

## Stack recap
Static HTML/CSS/JS, no frontend framework or build step. Express server (`server.js`) serves the
site and a signup/login API. Data layer is Supabase (Postgres) with a SQLite fallback if
Supabase env vars aren't set — **if the live site shows `"backend": "sqlite"` at `/api/health`,
Supabase isn't actually wired up in production**, per `SUPABASE_SETUP.md`.

## Standard SYPHEN loop for this project

1. **Locate** — "open the [page]" → SYPHEN finds the right `.html`/`.js` file.
2. **Inspect** — read the relevant file(s) plus `db.js`/`email.js`/`auth.js` if the change touches
   data, email, or auth.
3. **Edit** — direct code edits, following the existing vanilla-JS style (no framework to be
   consistent with).
4. **Verify** — `npm run check-supabase` to confirm DB connectivity locally; run `npm start` and
   check `/api/health` reports `"backend": "supabase"` before treating a data-layer change as done.
5. **Diff** — SYPHEN shows `git diff` and explains what changed before any commit.
6. **Commit** — local commit only, on request.
7. **Push** — only when you explicitly say so.

## Things to check before calling a feature "done"

- Mobile responsiveness — no framework means no automatic breakpoints; check manually or ask
  SYPHEN to review the CSS for the affected page at common widths.
- Auth: Google OAuth via Supabase — Site URL and Redirect URLs in Supabase must point at
  `elevatewebworks.org`, not `localhost`, for production.
- Email: SMTP vars (`SMTP_HOST`, `SMTP_USER`, etc.) or Resend — confirm which is actually active
  before assuming contact-form emails are sending.
- Never expose `SUPABASE_SERVICE_ROLE_KEY` in any file served to the browser.

## Known gaps worth tracking

- Confirm production Hostinger env vars match `.env.example` — the setup doc describes past
  incidents where `DATABASE_URL` was misconfigured and the site silently fell back to SQLite.
- `D:\Claude\Elevate-Webworks` is a stale duplicate (2026-05-26) — don't develop against it.

## Useful commands (from `package.json`)

```bash
npm run check-supabase   # verify Supabase connectivity
npm run migrate-db       # run DB migrations
npm start                # run the server locally
npm run build:netlify    # prep a static export (if ever needed)
```
