# Ecommerce Product Showcase — built with Frameloop API

Generate product showcase videos at scale for ecommerce listings, Amazon storefronts, and Shopify product pages. One API call per SKU — describe the product, get back a narrated video with matched imagery.

## What you'll generate

A 30–60 second 1:1 or 16:9 video highlighting product features with AI-generated imagery or stock footage and a clear, benefit-focused narration.

## Credits estimate

~8–20 credits per product video using `ai_image_video` standard tier. At scale (hundreds of SKUs), estimate first and batch overnight.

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
    "content": "Meet the Apex Pro Desk Chair. Engineered for all-day comfort with a lumbar support system that adjusts in three directions. The breathable mesh back keeps you cool during long sessions. The 4D armrests move with you, not against you. Available in five colors, ships in 3 days. Built for the way you actually work.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "1:1",
    "videoType": "ai_image_video",
    "imageModel": "advanced",
    "music": { "id": "auto", "volume": 0.10 },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#000000",
      "fontSizeScale": 1.0,
      "textCase": "titlecase"
    },
    "idempotencyKey": "product-showcase-apex-chair-001"
  }'
```

## What each field does

- **`aspectRatio: "1:1"`** — square format is standard for ecommerce listing videos on Amazon and Instagram shopping.
- **`imageModel: "advanced"`** — mid-tier image quality for products where visual fidelity matters. Use `"premium"` for hero products where the video is a primary conversion driver.
- **`captions.textCase: "titlecase"`** — title case suits the professional, retail tone of product content.

## Poll, render, and download

Follow the [quickstart](../../quickstart/). For batch SKU processing, generate each project sequentially or in parallel, storing the `projectId` per SKU for polling.

## Variations

- **9:16 for TikTok Shop** — change `"aspectRatio"` to `"9:16"` for TikTok Shop and Instagram Shopping videos.
- **16:9 for Amazon** — use `"aspectRatio": "16:9"` for Amazon Product Videos (main image video format).
- **Batch by category** — loop over a product JSON feed, creating one project per SKU with a `idempotencyKey` derived from the SKU id (e.g., `showcase-SKU-123456`).

## When to use this vs [Product Ad Video](../product-ad-video/)

Showcase recipe is feature-led and informational — it describes what the product does. Ad recipe is desire-led with a hook and call to action — it sells. Use showcase for PDPs and listings; use ad for paid traffic.
