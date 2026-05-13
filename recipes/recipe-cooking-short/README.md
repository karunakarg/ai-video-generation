# Recipe / Cooking Short — built with Frameloop API

Turn a recipe or cooking how-to into a step-by-step vertical video. Each instruction maps to a scene with matching food and cooking stock footage. Great for food channels, meal kit brands, and nutrition apps.

## What you'll generate

A 9:16 video of 30–60 seconds walking through a recipe step-by-step with stock footage, narration, and captions. Suitable for TikTok, Instagram Reels, and YouTube Shorts.

## Credits estimate

~8–18 credits per recipe video with `stock_video`.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions.standard'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Quick 15-minute garlic butter shrimp. You need shrimp, butter, garlic, lemon, and parsley. Step one: heat butter in a pan over medium-high heat. Step two: add minced garlic and cook for one minute until fragrant. Step three: add shrimp in a single layer, cook two minutes per side. Step four: squeeze lemon juice over the pan, toss, and finish with fresh parsley. Serve immediately over pasta or rice.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "stock_video",
    "music": { "id": "auto", "volume": 0.12 },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#F97316",
      "fontSizeScale": 1.1,
      "textCase": "default"
    },
    "idempotencyKey": "recipe-garlic-shrimp-001"
  }'
```

## Tips for recipe scripts

- Write each step as a distinct sentence — Frameloop uses punctuation to split scenes, and clean step breaks produce better-matched footage.
- Include ingredient intro at the start: stock matching works better when ingredients are named explicitly.
- Keep scripts under 150 words for a 30–45 second Short. Longer recipes work better as blog-post-to-video format.

## Poll, render, and download

Follow the [quickstart](../../quickstart/).

## Variations

- **AI imagery** — swap `"videoType"` to `"ai_image_video"` for stylized food photography look instead of stock footage.
- **Idea input** — use `"inputType": "idea"` with a dish name as `content`, `"duration": 45`, `"language": "en"`, `"storyType": "<from options>"` and let Frameloop write the recipe narration.
- **Batch a cookbook** — loop over 20+ recipes, one project per dish, with dish-name-scoped `idempotencyKey` values.

## When to use this vs [Listicle Top-10 Video](../listicle-top-10-video/)

Cooking short is procedural — it teaches a skill in order. Listicle is comparative — it ranks or lists independent items. Both are step-structured, but cooking short assumes the viewer is following along in real time.
