# Instagram Reel from Script — built with Frameloop API

Convert any marketing copy, caption, or brand script into a vertical Instagram Reel with licensed stock footage and professional narration. Ideal for brands that publish daily social content but lack video production capacity.

## What you'll generate

A 9:16 Reel under 60 seconds with stock B-roll, voiceover, and branded captions — ready to upload to Instagram.

## Credits estimate

~8–18 credits per Reel using `stock_video`.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions, .data.visualStyles'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Spring is here and so is our new collection. Clean lines, sustainable fabric, made to last. Shop the drop — link in bio.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "stock_video",
    "music": { "id": "auto", "volume": 0.10 },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#FFFFFF",
      "textCase": "titlecase"
    },
    "idempotencyKey": "reel-20240115-001"
  }'
```

## What each field does

- **`videoType: "stock_video"`** — licensed B-roll sourced to match your script scenes. Consistent and fast.
- **`textCase: "titlecase"`** — title-case captions suit Instagram's aesthetic better than all-caps.
- **`captions.highlightColor: "#FFFFFF"`** — white highlight for clean brand look. Swap for your brand color.

## Poll, render, and download

Follow Steps 3–5 from the [quickstart](../../quickstart/). Stock videos complete in ~60–90 seconds.

## Variations

- **Idea input** — replace with `"inputType": "idea"`, `"duration": 30`, `"language": "en"`, `"storyType": "<from options>"` to let Frameloop write the script from a topic.
- **AI imagery** — swap `"videoType"` to `"ai_image_video"` for unique visuals not tied to stock libraries.
- **Square format** — `"aspectRatio": "1:1"` for Instagram feed posts.

## When to use this vs [Faceless TikTok Video](../faceless-tiktok-video/)

Use this recipe when the brand voice and stock footage matter — polished, editorial feel. Use TikTok recipe when you want raw, punchy, creator-style energy with high-contrast captions.
