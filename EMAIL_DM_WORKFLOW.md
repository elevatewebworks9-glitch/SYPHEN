# Email & DM Workflow

## The rule

SYPHEN drafts everything. SYPHEN sends nothing unless you explicitly say "send it" (or equivalent)
in chat, for that specific message. See `SAFETY_RULES.md` — this isn't per-channel, it's universal.

## What SYPHEN can draft today (no setup needed)

- Professional emails (cold, warm, follow-up)
- Client follow-ups and status updates
- Sales / outreach messages
- Support replies
- Partnership pitches
- Instagram / TikTok / LinkedIn / WhatsApp DM copy
- Reusable message templates for recurring situations
- Outreach campaign sequences (e.g., a 3-touch follow-up sequence)

Give SYPHEN: who it's to, the context/history, the goal of the message, and desired tone. It'll
give you a draft, not a final answer — iterate on it like you would with a human copywriter.

## What's needed to actually send, by channel

| Channel | Status | To connect |
|---|---|---|
| Gmail | Not connected | Google Cloud project → enable Gmail API → OAuth consent screen → connect via a Gmail connector or authorized script. See `SYPHEN_SETUP.md`. |
| Resend (transactional) | Already wired into Elevate/Ingoplan/Waraqah code | This is for app-generated email (receipts, verification codes), not ad-hoc personal sending — leave it doing its current job |
| SMTP | Elevate has SMTP env vars defined | Works for automated sending from that app; not a good fit for "send this one email now" from chat |
| Instagram DMs | Not connected | Requires a Meta Business/Developer account, app review, Instagram Graph API DM permissions — heavier lift, approval-gated |
| TikTok DMs | No public API for this | Realistically stays manual — draft in SYPHEN, send yourself in the app |
| LinkedIn DMs | No sanctioned API for personal DM sending | Stays manual — LinkedIn actively blocks this kind of automation |
| WhatsApp | Not connected | WhatsApp Business API requires a Meta Business account and approval; for low volume, WhatsApp Business app + manual send is more practical |

## Recommended order

1. Connect Gmail first — highest value, most realistic to set up cleanly.
2. Leave DMs manual for now: SYPHEN drafts the message, you paste and send. This is the honest
   state of Instagram/TikTok/LinkedIn/WhatsApp automation for a personal account — the "official
   API" paths are gated, reviewed, or against platform ToS for casual DM automation.
3. Revisit Instagram/WhatsApp Business API only if DM volume genuinely justifies the setup cost
   (Meta app review, business verification).

## Templates

Save reusable templates to a `Templates/` folder under `D:\Business\Templates\` (created during
setup) as you and SYPHEN develop ones that work well — cold outreach, proposal follow-up,
post-project check-in, etc.
