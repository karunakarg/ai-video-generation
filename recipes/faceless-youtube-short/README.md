# Faceless YouTube Short — built with Frameloop API

Automate a faceless YouTube channel by turning any script into a narrated AI video with matching visuals — no camera, no editing software, no face required. Frameloop handles voiceover, scene generation, and final render via API.

## What you'll generate

A 16:9 landscape video with AI-generated imagery synced to a natural voiceover, suitable for upload directly to YouTube. Typical output: 1–5 minutes depending on script length.

## Credits estimate

~10–40 credits per video (varies by script length and `imageModel`). Use `POST /api/v1/project/estimate` to check before committing.

---

## Step 1 — Fetch valid option values

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    voices: .data.voiceOptions.standard,
    styles: .data.visualStyles,
    music:  .data.musicOptions.system
  }'
```

Note a `voiceId`, a `visualStyle` id, and a `music.id` for the next step.

---

## Step 2 — Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "YOUR SCRIPT HERE — paste the full narration text. Each sentence becomes a scene.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_image_video",
    "imageModel": "standard",
    "music": {
      "id": "auto",
      "volume": 0.12,
      "enableFadeOut": true,
      "fadeOut": 2.0
    },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#FDB000",
      "fontSizeScale": 1.0,
      "textCase": "default"
    },
    "idempotencyKey": "yt-short-20240115-001"
  }'
```

Save the returned `projectId`.

---

## What each field does

- **`inputType: "script"`** — treat `content` as a finished narration, spoken verbatim. Use `"idea"` to let Frameloop write the script from a topic.
- **`voiceProvider: "standard"`** — standard voices are included in all plans. Switch to `"premium"` for higher-fidelity narration or scripts over 3,000 characters.
- **`aspectRatio: "16:9"`** — landscape format for YouTube. Use `"9:16"` for Shorts/TikTok.
- **`videoType: "ai_image_video"`** — generates a still AI image per scene. Fast and credit-efficient.
- **`imageModel: "standard"`** — fastest, lowest cost. Upgrade to `"advanced"` or `"premium"` for more realistic imagery.
- **`music.id: "auto"`** — Frameloop picks a background track that matches the script's tone. Replace with a specific track id from `musicOptions.system` for consistent branding.
- **`music.volume: 0.12`** — keeps background music subtle under the voiceover.
- **`captions.highlightColor`** — hex or CSS color for the word-highlight in burned-in captions.
- **`idempotencyKey`** — unique string per project; safe to retry with the same key if the request fails.

---

## Step 3 — Poll for completion

```bash
curl https://frameloop.ai/api/v1/project/<projectId> \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

Poll every 15 seconds. Terminal states: `complete` or `failed`.

---

## Step 4 — Render

```bash
curl -X POST https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "idempotencyKey": "yt-short-20240115-render-001" }'
```

---

## Step 5 — Get the output video

```bash
curl https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

When `status` is `"completed"`, `outputUrl` has the final MP4.

### Sample final response

```json
{
  "data": {
    "projectId": "proj_abc123",
    "status": "completed",
    "progress": 100,
    "outputUrl": "https://cdn.frameloop.ai/renders/proj_abc123/output.mp4"
  }
}
```

---

## Variations

- **Idea input** — replace `"inputType": "script"` with `"inputType": "idea"`, add `"duration": 120`, `"language": "en"`, and `"storyType": "<from options>"`. Frameloop writes the script.
- **Higher-quality imagery** — set `"imageModel": "premium"` for more photorealistic scenes.
- **No captions** — set `"captions": { "enabled": false }` to skip burned-in subtitles.
- **Branded music** — replace `"id": "auto"` with a specific id from `musicOptions.system` for a consistent sound.

## When to use this vs [Faceless TikTok Video](../faceless-tiktok-video/)

Use this recipe for landscape (16:9) content targeting YouTube's main feed or YouTube Shorts in landscape format. Use the TikTok recipe when you need vertical (9:16) aspect ratio optimized for TikTok, Instagram Reels, or YouTube Shorts in portrait mode.
