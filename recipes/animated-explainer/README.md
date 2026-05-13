# Animated Explainer — built with Frameloop API

Turn a product explanation, how-it-works script, or concept overview into a smooth animated video. Frameloop's `ai_animated_video` type adds subtle motion to each scene — suited for SaaS onboarding, explainer ads, and educational content.

## What you'll generate

A 16:9 animated video (30–90 seconds) where each scene visually illustrates a concept with AI-generated moving imagery. Works well for landing pages, LinkedIn posts, and YouTube explainers.

## Credits estimate

~20–60 credits depending on length and `animationModel`. Always run `POST /api/v1/project/estimate` first — animated video costs more per second than still image.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    animationModels: .data.requestFields.animationModel,
    voices: .data.voiceOptions.premium,
    styles: .data.visualStyles
  }'
```

---

## Estimate first

```bash
curl -X POST https://frameloop.ai/api/v1/project/estimate \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Most businesses waste 3 hours a day on manual reporting. Our platform connects to your data sources, runs the analysis automatically, and delivers a plain-English summary every morning. No dashboards to build. No spreadsheets to update. Just answers.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_animated_video",
    "animationModel": "advanced",
    "idempotencyKey": "explainer-estimate-001"
  }'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Most businesses waste 3 hours a day on manual reporting. Our platform connects to your data sources, runs the analysis automatically, and delivers a plain-English summary every morning. No dashboards to build. No spreadsheets to update. Just answers.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_animated_video",
    "animationModel": "advanced",
    "animationResolution": "720p",
    "music": { "id": "auto", "volume": 0.10 },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#4A90E2",
      "fontSizeScale": 0.95
    },
    "idempotencyKey": "explainer-20240115-001"
  }'
```

## What each field does

- **`animationModel: "advanced"`** — richer motion with ambient sound effects per scene. Good middle ground for explainers: more engaging than `standard`, lower cost than `premium`.
- **`animationResolution: "720p"`** — default. Use `"1080p"` for a sharper master (Standard plan+, costs more per second).
- **`captions.fontSizeScale: 0.95`** — slightly smaller than default so captions don't crowd the visuals.

## Poll, render, and download

Animated generation takes 3–8 minutes. Poll every 20 seconds. Follow render steps from the [quickstart](../../quickstart/).

## Variations

- **Standard tier (budget)** — set `"animationModel": "standard"` for lower credit cost. Motion is subtler.
- **Cinematic** — `"animationModel": "premium"` for more dramatic movement, best for brand films.
- **Vertical** — `"aspectRatio": "9:16"` for a LinkedIn or Instagram explainer short.

## When to use this vs [Music Video from Lyrics](../music-video-from-lyrics/)

Use this recipe when clarity and information delivery matter — explainers, product demos, how-tos. Use the Music Video recipe when you want atmospheric, mood-driven motion where the visuals are the point.
