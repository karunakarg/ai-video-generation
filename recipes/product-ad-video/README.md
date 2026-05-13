# Product Ad Video — built with Frameloop API

Automate product advertisement video creation at scale. Turn a product description or ad script into a polished 9:16 or 16:9 video with stock footage, professional voiceover, and branded captions — without a video production team.

## What you'll generate

A 15–60 second direct-response video suitable for TikTok Ads, Meta Ads, or YouTube pre-roll. Stock footage scenes matched to the script, narrated voiceover, and burned-in captions.

## Credits estimate

~10–25 credits per ad video using `stock_video`. Stock footage uses Frameloop's licensed library; no additional footage licensing cost.

---

## Step 1 — Fetch valid option values

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    premiumVoices: .data.voiceOptions.premium,
    styles: .data.visualStyles,
    captionStyles: .data.captionOptions.styles
  }'
```

Premium voices are recommended for ad content — higher fidelity, more convincing narration.

---

## Step 2 — Estimate credits

```bash
curl -X POST https://frameloop.ai/api/v1/project/estimate \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Tired of waking up exhausted? Sunrise Blend is the only morning coffee with adaptogens, lion'\''s mane, and zero crash. Thousands of founders and creators start their day with it. Try Sunrise Blend free for 30 days — link in bio.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "stock_video",
    "idempotencyKey": "ad-estimate-001"
  }'
```

---

## Step 3 — Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Tired of waking up exhausted? Sunrise Blend is the only morning coffee with adaptogens, lion'\''s mane, and zero crash. Thousands of founders and creators start their day with it. Try Sunrise Blend free for 30 days — link in bio.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "stock_video",
    "music": {
      "id": "auto",
      "volume": 0.08,
      "enableFadeOut": true,
      "fadeOut": 1.5
    },
    "captions": {
      "enabled": true,
      "style": "<caption style id from options>",
      "alignment": "bottom",
      "highlightColor": "#F5A623",
      "fontSizeScale": 1.1,
      "textCase": "default"
    },
    "idempotencyKey": "product-ad-20240115-001"
  }'
```

---

## What each field does

- **`videoType: "stock_video"`** — uses Frameloop's licensed stock footage library to source B-roll per scene. No AI generation cost, faster than `ai_image_video` for production timelines.
- **`voiceProvider: "premium"`** — higher-quality narration, critical for ads where voice is the hook. Must use `premium` if script exceeds 3,000 characters.
- **`music.volume: 0.08`** — very low background music so the voiceover hook lands clearly.
- **`captions.fontSizeScale: 1.1`** — slightly larger than default for ad legibility on mobile.
- **`captions.highlightColor`** — brand color highlight on the spoken word. Swap this for your product's primary color.

---

## Step 4 — Poll for completion

```bash
curl https://frameloop.ai/api/v1/project/<projectId> \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

Stock video projects typically complete in 60–90 seconds.

When `status: "complete"`, inspect the scene media to review the stock clips chosen:

```bash
curl -s https://frameloop.ai/api/v1/project/<projectId> \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | \
  jq '.data.scenes[] | {sceneNo, text: .dialogueText, url: .media[0].url}'
```

---

## Step 5 — Swap a stock clip (optional)

If a scene's stock clip doesn't fit the product, get alternatives and swap it before rendering:

```bash
# Get stock suggestions for a scene
curl "https://frameloop.ai/api/v1/project/<projectId>/scenes/<sceneId>/stock-suggestions" \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"

# Replace with a different clip
curl -X PATCH https://frameloop.ai/api/v1/project/<projectId> \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "actions": [{
      "action": "replace_scene_media",
      "sceneId": "<sceneId>",
      "media": { "type": "video", "stockVideoId": 12345678 }
    }]
  }'
```

---

## Step 6 — Render

```bash
curl -X POST https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "idempotencyKey": "product-ad-render-001" }'
```

---

## Step 7 — Get the output

```bash
curl https://frameloop.ai/api/v1/project/<projectId>/render \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY"
```

```json
{
  "data": {
    "status": "completed",
    "outputUrl": "https://cdn.frameloop.ai/renders/proj_xyz/output.mp4"
  }
}
```

---

## Variations

- **Landscape format** — change `"aspectRatio"` to `"16:9"` for YouTube pre-roll.
- **AI visuals instead of stock** — change `"videoType"` to `"ai_image_video"` for unique per-product imagery that doesn't look stock.
- **Consistent brand character** — add a `characters` array with a library character id to anchor a consistent face across ad variations (requires `imageModel: "advanced"` or higher and a paid plan).
- **Batch ad variants** — create multiple projects with the same structure but different `content` (e.g., different hooks) and unique `idempotencyKey` per variant.

## When to use this vs [Ecommerce Product Showcase](../ecommerce-product-showcase/)

Use this recipe for scripted direct-response ads with a strong verbal hook and call to action. Use the Ecommerce Showcase recipe for visually-led product listings where the imagery carries the message.
