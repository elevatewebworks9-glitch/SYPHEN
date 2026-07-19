# Project Registry

## SYPHEN itself
- **Path:** `D:\SYPHEN`
- **GitHub:** `elevatewebworks9-glitch/SYPHEN` (empty repo, initialized 2026-07-20, not yet pushed)


This is the lookup table SYPHEN uses when you say things like "open the Elevate proposal" or
"work on the Ingoplan course player." Keep it up to date when project locations change.

## Active codebases

### Elevate WebWorks
- **Path:** `D:\Work\elevate-webworks`
- **GitHub:** `elevatewebworks9-glitch/Elevate-Webworks`
- **Stack:** Static HTML/CSS + vanilla JS, Express server (`server.js`), Supabase (Postgres) with
  a SQLite fallback, Nodemailer/Resend for email, Google OAuth via Supabase Auth
- **Hosting:** Hostinger, live at `elevatewebworks.org`
- **Key files:** `index.html`, `admin.html` / `admin.js`, `auth.html` / `auth.js`, `db.js`,
  `email.js`, `SUPABASE_SETUP.md`, `DEPLOY.md`
- **Note:** `D:\Claude\Elevate-Webworks` is an older duplicate snapshot from 2026-05-26 — not
  the canonical repo. Don't edit it; ask Omar before archiving/deleting it.
- **Supabase:** project `vyjbfiuxjndnjlszmsqf`. MCP connected and authenticated (2026-07-20,
  confirmed via `claude mcp list`). Local `.env` has `SUPABASE_URL` and `SUPABASE_ANON_KEY`
  filled in; `SUPABASE_SERVICE_ROLE_KEY` still needed for the app's own writes.

### Ingoplan
- **Path:** `D:\Work\ingoplan full`
- **GitHub:** `elevatewebworks9-glitch/ingoplan-final`
- **Stack:** Static HTML/JS frontend (root *and* a mirrored copy under `server/` — must be kept
  in sync, run `node scripts/check-html-parity.js` after editing either), Express backend,
  Supabase (Postgres + Auth + Storage), **Paymob** for payments (Egyptian gateway), **Bunny.net**
  for video hosting/streaming, **Resend** for transactional email
- **Hosting:** Hostinger
- **Key files:** `README.md` (detailed and current — read it first), `server/server.js`,
  `server/routes/*`, `server/.env.example`, `docs/supabase.md`, `supabase/migrations/`
- **Known issue flagged in the repo:** local-password logins don't hold a real Supabase session;
  most backend routes trust a client-supplied identity header for non-Google-OAuth users. This is
  a standing security gap — see `server/lib/identity.js`. Treat any change touching auth or
  payments as high-risk (see [`SAFETY_RULES.md`](SAFETY_RULES.md)).
- **Note:** `D:\Work\ingoplan-website` is an older, superseded Next.js attempt. `D:\Claude\INGOPLAN-Design`
  is planning documentation only (product requirements, architecture, DB schema, security,
  roadmap) — useful as background reading, not code.
- **Supabase:** project `haouhywekttejdppadqy` (already configured in `server/.env`). MCP
  connected and authenticated (confirmed 2026-07-20 via `claude mcp list`).

### Waraqah
- **Path:** `D:\Work\Waraqah`
- **GitHub:** `elevatewebworks9-glitch/waraqah`
- **Stack:** Next.js 16 (App Router, TypeScript, Tailwind v4), Supabase (Postgres + Auth +
  Storage), Resend for bilingual (EN/AR) email notifications
- **Hosting:** Hostinger (Node.js runtime — this is a server app, not a static export)
- **Key files:** `README.md` (detailed and current), `app/[locale]/`, `app/api/`, `lib/supabase/`,
  `lib/resend/`, `supabase/migrations/`
- **Already connected:** Supabase MCP is wired to this project (`.mcp.json`, project ref
  `hsylofkkkyuhtmnlqvvo`) — SYPHEN can query/inspect this database directly today.

## Where client documents live

See [`FILE_ORGANIZATION.md`](FILE_ORGANIZATION.md) for the full folder map. Short version:
`D:\Business\<ClientName>\Proposals|Contracts|Invoices\`.

Existing proposal/contract files found scattered in `Downloads` during setup (2026-07-20) and
**not yet moved** — ask before I move or copy them:
- `Elevate Webworks Added Instructor Dashboard Proposal.pdf`
- `Elevate_WebWorks Ecommerce_Proposa.pdf` / `_Updated.pdf`
- `Elevate_Webworks_Client_Proposal.pdf` / `.docx`
- `Elevate_Webworks_Updated_Proposal.pdf` / `_v2.pdf`
- `Ingoplan_Client_Proposal.xlsx`
- `Ingoplan_Final_Pricing_*.xlsx` (several pricing variants)
- `INGOPLAN_Professional_Client_Proposal.xlsx` (and `(1)` copy)
- `Ingoplan Checklist.pdf`, `INGOPLAN Mid-Development.pdf`
