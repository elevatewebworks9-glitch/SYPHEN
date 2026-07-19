# File Organization

## Current state (as found, 2026-07-20)

- `D:\Work\` — all three active codebases live here directly (`elevate-webworks`, `ingoplan full`,
  `Waraqah`), alongside a number of demo sites, zip archives, and one-off client projects. This
  is fine as-is — it's where git repos live, and moving them risks breaking absolute-path
  references (git's `safe.directory` config already points at exact paths for `ingoplan full`
  and `Barbary`). **Not recommending a move of active code.**
- `D:\` root — a mix of personal creative writing (`.docx` drafts), video editing projects
  (`.prproj`), coursework PDFs, and one proposal-adjacent PDF, all loose in the root. Not touched
  by this setup — outside SYPHEN's current scope unless you want it organized too.
- `Downloads` — where most client proposal/pricing documents currently live (Elevate and Ingoplan
  proposals, pricing spreadsheets, checklists). Not moved yet — see below.
- `D:\Claude\` — contains a stale Elevate duplicate and Ingoplan design docs. Left alone.

## New structure created for SYPHEN (2026-07-20)

```
D:\SYPHEN\                          ← SYPHEN's own docs/brain (this folder)
D:\Work\                            ← unchanged: active codebases (Elevate, Ingoplan, Waraqah, etc.)
D:\Business\
  Elevate-WebWorks\
    Proposals\
    Contracts\
    Invoices\
  Ingoplan\
    Proposals\
    Contracts\
    Invoices\
  Waraqah\
    Proposals\
    Contracts\
    Invoices\
  Prospective-Clients\              ← for proposals/contracts to people who aren't clients yet
  Templates\
    Proposal-Template\
    Contract-Template\
    Invoice-Template\
D:\Content\
  YouTube\
    Ideas\
    Scripts\
    Thumbnails\
    Published\
  TikTok\
    Ideas\
    Scripts\
    Published\
  Calendar\                         ← shared posting calendar across platforms
```

All of the above folders exist and are empty, ready to use.

## Not yet done — needs your go-ahead

The existing proposal/contract/pricing files sitting in `Downloads` (full list in `PROJECTS.md`)
haven't been moved or copied into `D:\Business\...` yet. Moving a batch of existing files is the
kind of bulk change I'll do on request, not by default — say "move the Elevate/Ingoplan proposal
files into D:\Business" and I'll do it (or copy, if you'd rather keep Downloads as-is).

## Naming convention going forward

- Proposals: `ClientName_Proposal_YYYY-MM-DD.md` (or `.docx`/`.pdf` once finalized)
- Contracts: `ClientName_Contract_v1_YYYY-MM-DD.md`
- Invoices: `ClientName_Invoice_YYYY-MM-DD.md`
- Content ideas/scripts: `YYYY-MM-DD_short-topic-slug.md`

## How SYPHEN finds files

`PROJECTS.md` is the lookup table for codebases. For documents, SYPHEN searches by filename
pattern and content within `D:\Business\` and `D:\Content\` first, then falls back to a broader
search (Downloads, Documents) if nothing matches — same as it did during this setup.
