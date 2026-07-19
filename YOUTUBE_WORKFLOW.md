# YouTube Shorts Workflow (Faceless Channel)

## What SYPHEN helps with today (no setup needed)

- Channel strategy and niche research
- Video ideas, in batches
- Shorts scripts, hooks, titles, descriptions, hashtags
- Thumbnail ideas (and actual thumbnails via Canva — connected)
- Posting schedule and content calendar (`D:\Content\Calendar\`)
- Editing instructions for a human editor, or generated assets via Higgsfield (connected)
- Repurposing into TikTok — see `TIKTOK_WORKFLOW.md`

## Upload path — two options

**Now (no API setup): manual upload.** SYPHEN prepares the video/asset, title, description,
tags, and thumbnail, saved to `D:\Content\YouTube\Published\` staging. You upload through YouTube
Studio directly. This is the realistic default until the API is connected.

**Later: YouTube Data API v3, for direct upload/management.** Setup:
1. Create a project in [Google Cloud Console](https://console.cloud.google.com/).
2. Enable **YouTube Data API v3** for that project.
3. Configure the OAuth consent screen (you'll be the only user — internal/testing mode is fine
   initially).
4. Create OAuth 2.0 credentials (Desktop app type works for local scripts).
5. Authorize the channel once via the OAuth flow; SYPHEN (or a script it writes) can then use the
   resulting token to upload videos, set metadata, and pull analytics.
6. Even once this is connected, actual publishing still requires your explicit go-ahead each time
   — see `SAFETY_RULES.md`.

Even with the API connected, uploads default to **unlisted or scheduled**, never public-immediate,
unless you say otherwise.

## Working folder

```
D:\Content\YouTube\
  Ideas\        ← batches of raw ideas
  Scripts\      ← finished scripts, one file per video
  Thumbnails\   ← Canva exports / generated images
  Published\    ← staged, ready-to-upload assets + metadata
```
