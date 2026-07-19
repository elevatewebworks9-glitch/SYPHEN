# Content Workflow (Cross-Platform)

Ties together `YOUTUBE_WORKFLOW.md` and `TIKTOK_WORKFLOW.md`. This is the strategy/production
layer that feeds both.

## What's already connected and usable

- **Higgsfield MCP** — image/video generation, a dedicated Shorts studio (`shorts_studio_create`
  and preset variants), a virality predictor, and video analysis tools. This is real production
  capability, not a plan — SYPHEN can generate assets today.
- **Canva MCP** — for thumbnails, cover art, and branded graphics.

Neither of these auto-uploads anywhere; they produce assets you review, then post (manually, or
via an API once connected — see `YOUTUBE_WORKFLOW.md`).

## Pipeline

1. **Strategy** — SYPHEN helps define/refine a niche, audience, and content pillars. Revisit this
   periodically, not every video.
2. **Ideation** — batches of video ideas, ideally 10-20 at a time so you're picking from options,
   not staring at a blank page.
3. **Scripting** — hook (first 1-3 seconds), body, CTA. Ask SYPHEN for 2-3 hook variants per idea.
4. **Asset generation** — Higgsfield for video/image generation where faceless production fits;
   Canva for thumbnails and text overlays.
5. **Repurposing** — one piece of source content → a YouTube Short, a TikTok cut, and any
   supporting graphics, adjusted per platform (see platform-specific docs for what changes).
6. **Calendar** — a shared posting calendar in `D:\Content\Calendar\` so both platforms' schedules
   are visible together, not tracked separately.
7. **Review before posting** — SYPHEN prepares everything; you upload/post, or approve an
   automated post if/when an upload API is connected (see `SAFETY_RULES.md` — posting always
   needs a yes regardless).

## Analytics

Not connected yet on either platform. Once YouTube Data API or a TikTok analytics export is
available, SYPHEN can fold performance data back into idea generation (what hooks/topics are
actually working). Until then, this is a manual "tell SYPHEN what performed well" loop.
