# News Recap Daily — built with Frameloop API

Automate a daily news summary video from any text-based news digest, RSS feed, or newsletter. Schedule a cron job that runs the script each morning and uploads a fresh recap to YouTube or your podcast platform.

## What you'll generate

A 2–5 minute 16:9 video summarizing the day's headlines with licensed stock footage, professional narration, and captions. Works for news channels, finance recaps, tech briefings, and niche industry digests.

## Credits estimate

~15–35 credits per daily recap depending on script length.

---

## Fetch options (run once, cache the ids)

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '{
    voices: .data.voiceOptions.standard,
    music: .data.musicOptions.system
  }'
```

Pick a consistent `voiceId` and `music.id` for your show's brand. Store them in environment variables so the cron script uses the same values every day.

---

## Create the project

```bash
DATE=$(date +%Y%m%d)

curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"inputType\": \"script\",
    \"content\": \"Today is $(date +\"%B %d, %Y\"). Here are the top stories. The Federal Reserve held interest rates steady for the third consecutive meeting, citing easing inflation. In tech, a major AI lab announced a new reasoning model that outperforms existing benchmarks on math and coding tasks. And in markets, the S&P 500 closed up 0.8% driven by gains in technology stocks.\",
    \"voiceProvider\": \"standard\",
    \"voiceId\": \"$VOICE_ID\",
    \"aspectRatio\": \"16:9\",
    \"videoType\": \"stock_video\",
    \"music\": { \"id\": \"$MUSIC_ID\", \"volume\": 0.10 },
    \"captions\": {
      \"enabled\": true,
      \"alignment\": \"bottom\",
      \"highlightColor\": \"#E84040\",
      \"textCase\": \"default\"
    },
    \"idempotencyKey\": \"news-recap-$DATE\"
  }"
```

Note: the `idempotencyKey` includes the date — this makes daily runs safe to retry if they fail mid-way.

## Scheduling with cron

Add to crontab (`crontab -e`) to run at 7am daily:

```
0 7 * * * FRAMELOOP_API_KEY=flk_live_xxx VOICE_ID=xxx MUSIC_ID=xxx /path/to/news-recap.sh
```

See [shell-cron.md](../../integrations/shell-cron.md) for a full polling + download script.

## Poll, render, and download

Follow Steps 3–5 from the [quickstart](../../quickstart/). Use the date-scoped `idempotencyKey` pattern above for safe daily retries.

## Variations

- **Finance recap** — use the same structure with a finance-focused script and a `visualStyle` from your options that suits financial content.
- **Tech briefing** — shorter script (60–90 seconds), `"aspectRatio": "9:16"` for a morning LinkedIn short.
- **Webhook notification** — add `"webhookUrl": "https://your-server.com/notify"` to the render call to get a POST when the video is ready instead of polling.

## When to use this vs [Blog Post to Video](../blog-post-to-video/)

News recap is for high-frequency, short-shelf-life content run on a schedule. Blog post recipe is for longer evergreen content converted one-off or in a batch.
