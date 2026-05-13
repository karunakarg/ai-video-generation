# Getting Started

Everything you need to make your first Frameloop API call.

---

## 1. Get your API key

1. Create an account at [frameloop.ai](https://frameloop.ai)
2. Go to **Settings → API**
3. Generate a key — it starts with `flk_live_`

Store it in your environment:

```bash
export FRAMELOOP_API_KEY=flk_live_xxxxx
```

Or add it to a `.env` file and load it with `source .env` / `dotenv`.

---

## 2. Check your credit balance

```bash
curl https://frameloop.ai/api/v1/account/credits \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

```json
{
  "requestId": "...",
  "version": "v1",
  "data": {
    "subscription": "150.00",
    "topup": "0.00",
    "total": "150.00"
  }
}
```

---

## 3. Fetch valid option values

You **must** call this before creating a project. Voice ids, visual styles, music ids, and caption styles are not static — they come from this endpoint. Never guess or invent them.

```bash
curl https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

The response gives you:

| Field | Used in |
|-------|---------|
| `data.voiceOptions.standard[]` | `voiceId` + `voiceProvider: "standard"` |
| `data.voiceOptions.premium[]` | `voiceId` + `voiceProvider: "premium"` |
| `data.visualStyles[]` | `visualStyle` |
| `data.musicOptions.system[]` | `music.id` |
| `data.musicOptions.auto.id` | `music.id` (AI-picked track) |
| `data.requestFields.storyType[]` | `storyType` (idea input only) |
| `data.captionOptions.styles[]` | `captions.style` |

Save the ids you want to use — you'll pass them in project creation.

---

## 4. Your first project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "The universe is 13.8 billion years old. In that time, stars were born, lived, and died — forging the carbon in your bones.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_image_video",
    "music": { "id": "auto" },
    "captions": { "enabled": true },
    "idempotencyKey": "getting-started-001"
  }'
```

Response:

```json
{
  "data": {
    "projectId": "proj_xxxxxxxx",
    "chargedCredits": 12.5,
    "createdAt": "2025-01-01T00:00:00Z"
  }
}
```

---

## 5. Poll until complete

```bash
curl https://frameloop.ai/api/v1/project/proj_xxxxxxxx \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

Poll every 10–20 seconds. Status moves: `queued` → `in_progress` → `complete`.

When `status` is `complete`, the response includes a `scenes` array with media URLs per scene.

---

## 6. Trigger the render

```bash
curl -X POST https://frameloop.ai/api/v1/project/proj_xxxxxxxx/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "idempotencyKey": "getting-started-render-001" }'
```

---

## 7. Poll for the output video

```bash
curl https://frameloop.ai/api/v1/project/proj_xxxxxxxx/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

When `status` is `completed`, `outputUrl` contains the final MP4.

```json
{
  "data": {
    "status": "completed",
    "progress": 100,
    "outputUrl": "https://cdn.frameloop.ai/renders/..."
  }
}
```

---

## Idempotency keys

Every create and render call requires an `idempotencyKey`. Use a unique value per action — a UUID or a timestamp+label works fine:

```bash
# bash
IKEY=$(uuidgen | tr '[:upper:]' '[:lower:]')

# or a timestamp key
IKEY="$(date +%s)-project-create"
```

Replaying the same key + payload returns the original response (safe retry). Replaying with a changed payload returns `IDEMPOTENCY_CONFLICT`.

---

## Polling best practice

Wait at least 10 seconds between polls. Use exponential backoff:

```bash
for delay in 10 20 40 80 120; do
  sleep $delay
  STATUS=$(curl -s https://frameloop.ai/api/v1/project/$PROJECT_ID \
    -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq -r '.data.status')
  echo "Status: $STATUS"
  [ "$STATUS" = "complete" ] && break
done
```

---

Ready to build something specific? Pick a [recipe](./recipes/) or follow the [quickstart](./quickstart/).
