# Quickstart — First video in 5 minutes

A complete end-to-end flow: fetch options, create a project, poll for completion, render, and download the output MP4.

---

## Prerequisites

```bash
export FRAMELOOP_API_KEY=flk_live_xxxxx
```

Requires `curl` and `jq`. Install jq: `brew install jq` / `apt install jq`.

---

## Step 1 — Fetch options

Pick a `voiceId`, `visualStyle`, and `music.id` from the live options endpoint. These change as Frameloop adds voices and styles, so always fetch before creating.

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    voices: .data.voiceOptions.standard[:3],
    styles: .data.visualStyles[:3],
    music:  .data.musicOptions.system[:3]
  }'
```

Copy the `id` values you want. For this quickstart, save them:

```bash
VOICE_ID="<id from above>"
STYLE_ID="<id from above>"
MUSIC_ID="auto"   # let Frameloop pick a matching track
```

---

## Step 2 — Create the project

```bash
PROJECT_RESPONSE=$(curl -s -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"inputType\": \"script\",
    \"content\": \"Did you know the human body replaces most of its cells every 7 to 10 years? Right now, your skeleton, skin, and blood are all slowly becoming new. You are, in a very real sense, not the same person you were a decade ago.\",
    \"voiceProvider\": \"standard\",
    \"voiceId\": \"$VOICE_ID\",
    \"visualStyle\": \"$STYLE_ID\",
    \"aspectRatio\": \"16:9\",
    \"videoType\": \"ai_image_video\",
    \"imageModel\": \"standard\",
    \"music\": { \"id\": \"$MUSIC_ID\", \"volume\": 0.15 },
    \"captions\": { \"enabled\": true, \"alignment\": \"bottom\" },
    \"idempotencyKey\": \"quickstart-$(date +%s)\"
  }")

PROJECT_ID=$(echo $PROJECT_RESPONSE | jq -r '.data.projectId')
echo "Project ID: $PROJECT_ID"
echo "Charged credits: $(echo $PROJECT_RESPONSE | jq -r '.data.chargedCredits')"
```

---

## Step 3 — Poll until complete

Generation takes 1–4 minutes depending on script length and video type.

```bash
while true; do
  RESPONSE=$(curl -s "https://frameloop.ai/api/v1/project/$PROJECT_ID" \
    -H "Authorization: Bearer $FRAMELOOP_API_KEY")
  STATUS=$(echo $RESPONSE | jq -r '.data.status')
  echo "$(date +%H:%M:%S) — status: $STATUS"

  if [ "$STATUS" = "complete" ]; then
    echo "Project ready. Scenes:"
    echo $RESPONSE | jq '.data.scenes[] | {sceneNo, dialogueText, mediaType: .media[0].type}'
    break
  elif [ "$STATUS" = "failed" ]; then
    echo "Project failed."
    break
  fi

  sleep 15
done
```

---

## Step 4 — Start the render

```bash
RENDER_RESPONSE=$(curl -s -X POST "https://frameloop.ai/api/v1/project/$PROJECT_ID/render" \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"idempotencyKey\": \"quickstart-render-$(date +%s)\"}")

RENDER_TASK_ID=$(echo $RENDER_RESPONSE | jq -r '.data.renderTaskId')
echo "Render task: $RENDER_TASK_ID"
```

---

## Step 5 — Poll for the output video

Render typically takes 1–3 minutes.

```bash
while true; do
  RENDER_STATUS=$(curl -s "https://frameloop.ai/api/v1/project/$PROJECT_ID/render" \
    -H "Authorization: Bearer $FRAMELOOP_API_KEY")
  STATUS=$(echo $RENDER_STATUS | jq -r '.data.status')
  PROGRESS=$(echo $RENDER_STATUS | jq -r '.data.progress')
  echo "$(date +%H:%M:%S) — render: $STATUS ($PROGRESS%)"

  if [ "$STATUS" = "completed" ]; then
    OUTPUT_URL=$(echo $RENDER_STATUS | jq -r '.data.outputUrl')
    echo "Done! Download: $OUTPUT_URL"
    curl -L "$OUTPUT_URL" -o quickstart-output.mp4
    break
  elif [ "$STATUS" = "failed" ] || [ "$STATUS" = "cancelled" ]; then
    echo "Render ended: $STATUS"
    break
  fi

  sleep 15
done
```

---

## What just happened

```
GET  /api/v1/options                      picked voice + style + music
POST /api/v1/project                      created project → got projectId
GET  /api/v1/project/{id}    (×N)         polled until status: complete
POST /api/v1/project/{id}/render          triggered render → got renderTaskId
GET  /api/v1/project/{id}/render (×N)     polled until status: completed
```

You now have `quickstart-output.mp4` — a fully rendered AI video.

---

## Next steps

- Change `aspectRatio` to `"9:16"` for a TikTok/Reels format
- Change `videoType` to `"ai_animated_video"` and add `"animationModel": "standard"` for animated scenes
- Change `videoType` to `"stock_video"` to use licensed stock footage instead of AI images
- Browse [recipes/](../recipes/) for production-ready use cases
