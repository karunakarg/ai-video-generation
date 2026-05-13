# Blog Post to Video — built with Frameloop API

Repurpose written blog content into narrated videos for YouTube, LinkedIn, or your newsletter. Paste the blog body as the script — Frameloop handles scene segmentation, imagery, and voiceover automatically.

## What you'll generate

A 2–8 minute 16:9 video that walks through the blog's key points with matching stock footage or AI imagery and natural narration. Great for content teams repurposing SEO articles into video without re-writing.

## Credits estimate

~20–60 credits for a full blog post, depending on word count and `videoType`. Long-form scripts (over 3,000 characters) require `voiceProvider: "premium"`.

---

## Check script length before choosing voice provider

```bash
echo -n "YOUR BLOG CONTENT HERE" | wc -c
```

If the character count exceeds 3,000, set `"voiceProvider": "premium"` — standard voices are not supported for long-form content.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "PASTE YOUR BLOG POST TEXT HERE. Keep it to the key points — cut filler, CTAs, and image captions before pasting. The narration should read naturally when spoken aloud.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "stock_video",
    "music": {
      "id": "auto",
      "volume": 0.08,
      "enableFadeOut": true,
      "fadeOut": 2.0
    },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#3B82F6",
      "fontSizeScale": 0.9,
      "textCase": "default"
    },
    "idempotencyKey": "blog-to-video-20240115-001"
  }'
```

## Tips for blog content

- Remove image alt text, links, headings markers (`#`), and HTML tags before passing as `content`.
- Trim CTAs like "click here" or "subscribe" — they sound awkward narrated and don't serve the video format.
- Aim for 300–800 words for a 2–5 minute video. Longer posts benefit from being split into a series.

## Poll, render, and download

Blog posts generate longer projects. Poll every 20 seconds; longer scripts can take 3–5 minutes to reach `complete`. Follow the [quickstart](../../quickstart/) for the full polling loop.

## Variations

- **Short teaser** — take just the intro paragraph, set `"aspectRatio": "9:16"`, and use it as a social teaser that links back to the full article.
- **AI imagery** — swap `"videoType"` to `"ai_image_video"` for unique visuals instead of stock clips.
- **Series** — split a long post into 3-part segments, each with its own `idempotencyKey`, and render them as a playlist.

## When to use this vs [Course Lesson Long-form](../course-lesson-long-form/)

Blog-to-video is conversational and editorial — best for opinion pieces, guides, and thought leadership. Course lessons need a more structured delivery with clear section breaks.
