# Motivational Quote Video — built with Frameloop API

Turn a single quote or affirmation into a short vertical video. High output, low credit cost — ideal for accounts that post daily motivation content on TikTok, Instagram, or YouTube Shorts.

## What you'll generate

A 15–30 second 9:16 video with AI-generated imagery, narrated quote, and large caption overlay. One of the cheapest formats to produce at volume.

## Credits estimate

~4–10 credits per video. At this cost, you can produce 50+ videos on a modest credit balance.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions.standard, .data.visualStyles'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "You do not rise to the level of your goals. You fall to the level of your systems. Build better systems.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "ai_image_video",
    "imageModel": "standard",
    "music": { "id": "auto", "volume": 0.15 },
    "captions": {
      "enabled": true,
      "alignment": "middle",
      "highlightColor": "#FFFFFF",
      "fontSizeScale": 1.4,
      "textCase": "uppercase"
    },
    "idempotencyKey": "quote-20240115-001"
  }'
```

## What each field does

- **`captions.alignment: "middle"`** — centered captions look better on quote videos than bottom-aligned.
- **`captions.fontSizeScale: 1.4`** — large text lets the quote dominate the frame.
- **`captions.textCase: "uppercase"`** — all-caps adds authority and is standard for motivational content.
- **`imageModel: "standard"`** — lowest cost. Quote videos are brief and the imagery is secondary to the words.

## Poll, render, and download

Follow the [quickstart](../../quickstart/). Short scripts finish quickly — typically under 60 seconds to project completion.

## Variations

- **Batch a week of content** — loop over an array of quotes, generating one project per quote with unique `idempotencyKey` values. Each render runs in parallel.
- **Cinematic feel** — swap `"videoType"` to `"ai_animated_video"` with `"animationModel": "standard"` for subtle motion behind the text.
- **Dark aesthetic** — pick a darker `visualStyle` from options and use `"highlightColor": "#FF0000"` for a red highlight.

## When to use this vs [Twitter Thread to Video](../twitter-thread-to-video/)

Quote videos are single-thought, under 30 seconds. Thread-to-video is multi-point, structured content that needs several scenes to tell a story.
