# Listicle Top-10 Video — built with Frameloop API

Generate "Top 10" and numbered listicle videos automatically. A structured listicle script maps naturally to Frameloop scenes — one scene per item — making this one of the easiest formats to automate at scale.

## What you'll generate

A 16:9 video of 2–5 minutes with a distinct visual scene per list item, narrated voiceover, and captions. Classic format for YouTube, Facebook, and LinkedIn.

## Credits estimate

~15–40 credits for a 10-item listicle with `ai_image_video`.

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
    "content": "Number 10: The Great Barrier Reef. Spanning 2,300 kilometers, it'\''s the world'\''s largest coral system. Number 9: The Amazon Rainforest. Home to 10% of all species on Earth. Number 8: Mount Everest. At 8,849 meters, it'\''s the highest point on the planet. Number 7: The Sahara Desert. The largest hot desert in the world, covering 9 million square kilometers. Number 6: Angel Falls. The world'\''s highest uninterrupted waterfall at 979 meters. Number 5: The Northern Lights. A natural light display caused by solar particles hitting Earth'\''s atmosphere. Number 4: Victoria Falls. The largest curtain of falling water on Earth. Number 3: The Grand Canyon. Carved over 5 to 6 million years by the Colorado River. Number 2: The Dead Sea. The lowest point on Earth'\''s surface and 10 times saltier than the ocean. Number 1: Antarctica. The coldest, windiest, and driest continent — and 98% of it is covered in ice.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_image_video",
    "imageModel": "advanced",
    "music": { "id": "auto", "volume": 0.12 },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#FFD700",
      "textCase": "default"
    },
    "idempotencyKey": "top10-20240115-001"
  }'
```

## Tip: structure your script for clean scene breaks

Frameloop splits narration into scenes based on natural pauses and punctuation. For listicles, start each item with its number on a new sentence — this helps scene detection assign one visual per list item.

## Poll, render, and download

Follow Steps 3–5 from the [quickstart](../../quickstart/).

## Variations

- **Idea input** — use `"inputType": "idea"` with a topic like `"top 10 productivity habits"`, `"duration": 180`, `"language": "en"` and let Frameloop write the list.
- **Stock footage** — swap `"videoType"` to `"stock_video"` for real-world B-roll per item.
- **Countdown format** — phrase the script in reverse order (10 down to 1) for tension. Same API call.

## When to use this vs [Blog Post to Video](../blog-post-to-video/)

Listicle recipe is optimized for numbered, parallel structure where each item is self-contained. Blog Post recipe handles longer-form prose with varied paragraph structure.
