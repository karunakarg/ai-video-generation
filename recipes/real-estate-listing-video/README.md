# Real Estate Listing Video — built with Frameloop API

Turn a property description into a narrated listing video for Zillow, Realtor.com, or your agency's social channels. No videographer required — Frameloop sources real estate stock footage matched to the property's features and narrates the listing copy.

## What you'll generate

A 16:9 video of 45–90 seconds walking through the property's highlights — beds, baths, kitchen, outdoor space — with stock footage B-roll and a professional voiceover.

## Credits estimate

~12–25 credits per listing video with `stock_video`.

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions.premium, .data.visualStyles'
```

Premium voices are recommended — real estate buyers expect polished, trustworthy narration.

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Welcome to 142 Maple Grove Drive. This stunning 4-bedroom, 3-bathroom home sits on half an acre in one of the most sought-after neighborhoods in Austin. The open-plan kitchen features quartz countertops, a waterfall island, and chef-grade appliances. The primary suite spans the entire east wing with a spa bathroom and walk-in closet. Step outside to a heated pool, covered patio, and mature oak trees for year-round shade. Listed at 1.2 million. Schedule a private showing today.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "stock_video",
    "music": {
      "id": "auto",
      "volume": 0.08,
      "enableFadeIn": true,
      "fadeIn": 1.5,
      "enableFadeOut": true,
      "fadeOut": 2.0
    },
    "captions": {
      "enabled": false
    },
    "idempotencyKey": "listing-142-maple-grove-001"
  }'
```

## What each field does

- **`captions.enabled: false`** — property videos typically don't use burned-in captions. The narration carries the content.
- **`music.volume: 0.08`** — very low background music so the property narration is clear and uncluttered.
- **`music.enableFadeIn/Out`** — smooth intro and outro for a polished, broadcast feel.
- **`idempotencyKey`** — include the property address or MLS number for easy retry tracking.

## Poll, render, and download

Follow the [quickstart](../../quickstart/). Stock video projects complete in ~60–90 seconds.

## Variations

- **9:16 for Instagram** — change `"aspectRatio"` to `"9:16"` to create a Reel-optimized version for Instagram and TikTok real estate content.
- **Multiple listings per batch** — generate one project per listing with address-scoped `idempotencyKey` values. Poll and render in parallel.
- **Commercial real estate** — same structure works for office space and retail listings. Adjust the `content` tone to business-focused language.

## When to use this vs [Product Ad Video](../product-ad-video/)

Listing video is informational and walkthrough-style — it describes the property as a tour guide would. Ad recipe is persuasion-first with a hook and urgency. Use listing video for MLS and property sites; use ad recipe for paid social targeting buyers.
