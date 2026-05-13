# Faceless TikTok Video — built with Frameloop API

Generate vertical faceless videos for TikTok, Instagram Reels, and YouTube Shorts at scale. Send a script, get back a 9:16 MP4 with AI visuals, voiceover, and captions — ready to post without recording anything.

## What you'll generate

A 9:16 portrait video under 60 seconds, optimized for TikTok's feed. Bright captions, punchy pacing, AI-generated scene imagery.

## Credits estimate

~8–20 credits per short video. Estimate first with `POST /api/v1/project/estimate`.

---

## Step 1 — Fetch valid option values

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    voices: .data.voiceOptions.premium,
    styles: .data.visualStyles,
    captions: .data.captionOptions.styles
  }'
```

Pick a `voiceId`, `visualStyle`, and note the available caption `style` ids.

---

## Step 2 — Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "3 habits that made me $10k last month. Number one: I stopped checking email in the morning. Number two: I automated my invoicing. Number three: I said no to low-ticket clients.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "ai_image_video",
    "imageModel": "advanced",
    "music": {
      "id": "auto",
      "volume": 0.10
    },
    "captions": {
      "enabled": true,
      "style": "<caption style id from options>",
      "alignment": "bottom",
      "highlightColor": "#FF2D55",
      "fontSizeScale": 1.2,
      "textCase": "uppercase"
    },
    "idempotencyKey": "tiktok-20240115-001"
  }'
```

---

## What each field does

- **`aspectRatio: "9:16"`** — vertical portrait format for TikTok, Reels, and Shorts.
- **`voiceProvider: "premium"`** — higher-fidelity narration for short-form where voice quality is immediately noticeable.
- **`imageModel: "advanced"`** — mid-tier image quality. Better scene detail than `standard` for short clips where each frame gets more screen time.
- **`captions.fontSizeScale: 1.2`** — slightly larger text for mobile viewing. Range is 0–2 in steps of 0.05.
- **`captions.textCase: "uppercase"`** — all-caps captions are the TikTok convention. Other values: `lowercase`, `titlecase`, `default`.
- **`captions.highlightColor: "#FF2D55"`** — TikTok red highlight on the active word. Replace with your brand color.
- **`captions.style`** — choose from `captionOptions.styles` in `GET /api/v1/options`; different styles have different animation and font treatments.

---

## Step 3 — Poll for completion

```bash
curl https://frameloop.ai/api/v1/project/<projectId> \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

Poll every 10–15 seconds. Vertical AI image videos are typically ready in 60–120 seconds for short scripts.

---

## Step 4 — Render

```bash
curl -X POST https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "idempotencyKey": "tiktok-20240115-render-001" }'
```

---

## Step 5 — Get the output

```bash
curl https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

```json
{
  "data": {
    "status": "completed",
    "progress": 100,
    "outputUrl": "https://cdn.frameloop.ai/renders/proj_xyz/output.mp4"
  }
}
```

---

## Variations

- **Idea input** — swap `"inputType": "script"` for `"inputType": "idea"`, add `"duration": 45`, `"language": "en"`, `"storyType": "<from options>"`.
- **No captions** — set `"captions": { "enabled": false }` if you plan to add captions in a third-party tool.
- **Stock footage** — change `"videoType"` to `"stock_video"` to use licensed B-roll instead of AI images.
- **Animated scenes** — change `"videoType"` to `"ai_animated_video"` with `"animationModel": "standard"` for moving visuals.

## When to use this vs [Faceless YouTube Short](../faceless-youtube-short/)

Use this recipe for portrait (9:16) content with punchy pacing and high-contrast captions suited to TikTok and Reels. Use the YouTube recipe for landscape (16:9) with more cinematic pacing and lower caption prominence.
