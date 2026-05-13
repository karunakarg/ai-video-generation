# Music Video from Lyrics — built with Frameloop API

Turn song lyrics or a poem into a cinematic AI-animated music video. Frameloop's `ai_animated_video` type generates image-to-video scenes that move — drifting clouds, shifting light, flowing water — synced to a narration track or left silent for your own audio mix.

## What you'll generate

A 16:9 animated video where each lyric section becomes a distinct animated scene. Suitable as a lyric video, visualizer, or B-roll for a music release.

## Credits estimate

~30–80 credits per minute of video depending on `animationModel`. `premium` and `max` tiers cost significantly more per second. Run `POST /api/v1/project/estimate` before committing.

---

## Step 1 — Fetch valid option values

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    animationModels: .data.requestFields.animationModel,
    voices: .data.voiceOptions.standard[:3],
    styles: .data.visualStyles
  }'
```

Note: `animationModel` values are `standard`, `advanced`, `premium`, `max`.

---

## Step 2 — Estimate credits first

```bash
curl -X POST https://frameloop.ai/api/v1/project/estimate \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "In the city of fading lights, we searched for something real. Between the shadows and the sirens, we forgot how to feel. But the music kept us breathing when the silence grew too loud. And we danced alone together, lost inside the crowd.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_animated_video",
    "animationModel": "premium",
    "animationResolution": "720p",
    "idempotencyKey": "music-video-estimate-001"
  }'
```

```json
{
  "data": {
    "estimatedCredits": 54.0,
    "hasSufficientCredits": true,
    "availableCredits": 150.0
  }
}
```

---

## Step 3 — Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "In the city of fading lights, we searched for something real. Between the shadows and the sirens, we forgot how to feel. But the music kept us breathing when the silence grew too loud. And we danced alone together, lost inside the crowd.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_animated_video",
    "animationModel": "premium",
    "animationResolution": "720p",
    "music": {
      "id": "no_music",
      "volume": 0
    },
    "captions": { "enabled": false },
    "idempotencyKey": "music-video-20240115-001"
  }'
```

---

## What each field does

- **`videoType: "ai_animated_video"`** — generates animated scenes using image-to-video AI. Each scene moves, unlike the static `ai_image_video` type.
- **`animationModel: "premium"`** — cinematic motion with native audio. Other tiers:
  - `standard` — budget motion, minimum ~4s billed per animated scene
  - `advanced` — richer motion with ambient sound effects added
  - `max` — highest-tier motion, most credits per second
- **`animationResolution: "720p"`** — default output resolution. Set `"1080p"` for higher quality (requires Standard plan or above, costs more per second).
- **`music.id: "no_music"`** — silence in the rendered video so you can mix in your actual track externally. Use `"auto"` or a system track id to include background music.
- **`captions.enabled: false`** — for lyric videos you typically burn in your own styled text, not Frameloop's caption overlay.

---

## Step 4 — Poll for completion

Animated video generation takes longer than still images — expect 3–8 minutes.

```bash
curl https://frameloop.ai/api/v1/project/<projectId> \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

Poll every 20 seconds. When `status` is `"complete"`, each scene in `data.scenes` has a `media[0].url` pointing to the animated clip.

---

## Step 5 — Render

```bash
curl -X POST https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "idempotencyKey": "music-video-render-001" }'
```

---

## Step 6 — Get the output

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

Download the MP4 and mix in your audio track with any video editor or ffmpeg.

---

## Variations

- **With narration** — use a real `voiceId` and set `"voiceProvider": "standard"` to have the lyrics spoken as narration over the visuals. Good for poetry or spoken word.
- **Square format** — set `"aspectRatio": "1:1"` for Instagram feed posts.
- **Budget version** — `"animationModel": "standard"` cuts credit cost significantly. Motion is simpler but still animated.
- **1080p output** — set `"animationResolution": "1080p"` for a higher-resolution master (requires Standard subscription or higher).

## When to use this vs [Animated Explainer](../animated-explainer/)

Use this recipe when the content is lyric-driven or poetic and you want cinematic, atmospheric motion. Use the Animated Explainer recipe when you need motion that emphasizes information — a product demo or how-to where clarity matters more than mood.
