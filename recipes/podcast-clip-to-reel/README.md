# Podcast Clip to Reel — built with Frameloop API

Turn a podcast transcript excerpt into a narrated vertical video clip. Write the transcript segment as the script, pair it with stock footage, and get a shareable Reel that drives listeners back to the full episode.

## What you'll generate

A 9:16 video of 30–90 seconds — a highlight or key insight from an episode, narrated over B-roll with captions. Works for show promotion on TikTok, Instagram, and YouTube Shorts.

## Credits estimate

~8–18 credits per clip using `stock_video`.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions, .data.captionOptions.styles'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "The biggest mistake most founders make when hiring their first salesperson? They hire someone exactly like themselves. A founder who sells by building relationships expects the salesperson to do the same. But relationship selling takes years to develop. You need a hunter, not a farmer, in year one.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "stock_video",
    "music": { "id": "no_music" },
    "captions": {
      "enabled": true,
      "style": "<caption style id from options>",
      "alignment": "bottom",
      "highlightColor": "#F59E0B",
      "fontSizeScale": 1.1,
      "textCase": "default"
    },
    "idempotencyKey": "podcast-clip-ep42-001"
  }'
```

## What each field does

- **`music.id: "no_music"`** — podcast clips often have their own background music or work better without it. Add your show's music externally via a video editor if needed.
- **`voiceProvider: "premium"`** — podcast audiences notice audio quality. Premium voiceover matches the production standard they expect.

## Poll, render, and download

Follow the [quickstart](../../quickstart/). Stock video clips complete in ~60–90 seconds.

## Variations

- **Multiple clips per episode** — create multiple projects from different transcript segments with unique `idempotencyKey` values (e.g., `podcast-clip-ep42-001`, `podcast-clip-ep42-002`).
- **Branded music** — replace `"no_music"` with a consistent track id from `musicOptions.system` for your show's sonic brand.
- **Square format** — `"aspectRatio": "1:1"` for Twitter/X video posts.

## When to use this vs [Blog Post to Video](../blog-post-to-video/)

Podcast clip is short, punchy, and designed to tease a longer piece. Blog post video is the full piece itself, typically 2–8 minutes.
