# Twitter Thread to Video — built with Frameloop API

Convert a Twitter/X thread into a vertical video recap. Thread format maps naturally to Frameloop scenes — each tweet becomes a talking point. High-engagement threads make great short-form videos with zero additional writing.

## What you'll generate

A 9:16 video of 30–90 seconds that walks through the thread's key points with AI imagery and narration. Popular format for building cross-platform audience from Twitter content.

## Credits estimate

~8–20 credits per thread video with `ai_image_video`.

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
    "content": "I studied 100 viral Twitter threads to find what they have in common. Here is what I found. One: they open with a contrarian claim, not a question. Two: every tweet ends mid-thought so you have to click next. Three: the last tweet always gives away the framework — the thing people will screenshot and share. Four: the best threads are 8 to 12 tweets, never longer. Five: the author'\''s opinion is present in every line. That'\''s it. That'\''s the formula.",
    "voiceProvider": "standard",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "9:16",
    "videoType": "ai_image_video",
    "imageModel": "standard",
    "music": { "id": "auto", "volume": 0.10 },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#1D9BF0",
      "fontSizeScale": 1.15,
      "textCase": "default"
    },
    "idempotencyKey": "thread-video-20240115-001"
  }'
```

## Tips for thread content

- Join tweets into continuous prose — remove tweet numbers and `1/`, `2/` markers before passing as `content`.
- Drop reply tweets and engagement hooks like "RT if you agree" — they don't narrate well.
- `highlightColor: "#1D9BF0"` is Twitter/X blue, useful for brand consistency when repurposing thread content.

## Poll, render, and download

Follow Steps 3–5 from the [quickstart](../../quickstart/).

## Variations

- **LinkedIn format** — swap `"aspectRatio"` to `"16:9"` and adjust `fontSizeScale` to `1.0` for a more professional look.
- **Animated** — `"videoType": "ai_animated_video"` with `"animationModel": "standard"` for motion on each scene.

## When to use this vs [Motivational Quote Video](../motivational-quote-video/)

Thread-to-video covers multi-point arguments and insights (5+ talking points). Quote videos are for single, punchy thoughts under 30 seconds.
