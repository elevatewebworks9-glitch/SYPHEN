# Client Workflow — Proposals, Contracts, Ingoplan & Waraqah

This covers client-facing work across your active client projects (Ingoplan, Waraqah, and future
clients) plus the documents that go with them.

## Ingoplan
**Path:** `D:\Work\ingoplan full` · **GitHub:** `elevatewebworks9-glitch/ingoplan-final` ·
Built with/for Eng. Mohamed Saeed's team — an LMS course marketplace.

- Frontend pages exist **twice** (root and `server/`) and must stay identical — always run
  `node scripts/check-html-parity.js` after editing an HTML page, before calling the change done.
- Payments run through **Paymob** — treat any checkout/webhook change as high-risk (see
  `SAFETY_RULES.md`). The webhook fails closed without `PAYMOB_WEBHOOK_SECRET`; don't loosen that.
- Video runs through **Bunny.net** — without its env vars set, players show a mock placeholder;
  that's expected in local dev, not a bug.
- Auth has a documented gap (local-password logins don't hold a real Supabase session) — read
  `server/lib/identity.js`'s comments before touching anything identity-related.
- Client documents (pricing sheets, proposals, checklists) found in Downloads — see `PROJECTS.md`
  for the current list; target location is `D:\Business\Ingoplan\Proposals\`.

## Waraqah
**Path:** `D:\Work\Waraqah` · **GitHub:** `elevatewebworks9-glitch/waraqah` ·
Bilingual (EN/AR) printing-store platform with a staff dashboard.

- Supabase MCP is already connected to this project — SYPHEN can query the live schema directly.
- Single shared staff login by design (no in-app account creation) — don't add a multi-user auth
  flow without discussing it first.
- Email (Resend) won't actually deliver until a domain is bought and verified in Resend — check
  `RESEND_API_KEY` status before assuming notification emails work.
- Editing UI text: both `lib/i18n/dictionaries/en.json` and `ar.json` must be updated together,
  same nested key structure.

## Proposals

Ask SYPHEN for a first draft with: client name, scope, deliverables, rough timeline, and budget
range. SYPHEN will produce a structured draft (overview → scope → deliverables → timeline →
pricing → next steps) saved to `D:\Business\<Client>\Proposals\`. Always reviewed by you before
sending — SYPHEN never sends client documents on its own.

## Contracts / service agreements

SYPHEN can draft:
- Service agreements / statements of work
- Project scopes with defined milestones
- Client handover documents

**Every contract draft is explicitly marked "DRAFT — requires review by a qualified lawyer before
use."** This isn't optional boilerplate — SYPHEN is not a lawyer and Egyptian/international
contract law specifics need a real review, especially for payment terms and IP ownership clauses.

## Invoices

SYPHEN can draft an invoice (line items, totals, payment terms, due date) as a document. It does
not connect to a payment processor or send the invoice — that's on you, or via whatever invoicing
tool you already use (ask if you want SYPHEN to help pick/set one up).

## Where things live

See `FILE_ORGANIZATION.md` and `PROJECTS.md` for the full map:
`D:\Business\<ClientName>\{Proposals,Contracts,Invoices}\`
