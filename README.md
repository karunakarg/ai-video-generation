# AI Video API Recipes

Practical, copy-paste curl recipes for building AI video automation with the [Frameloop API](https://frameloop.ai). Each recipe covers a real use case — faceless YouTube channels, product ads, animated music videos, and more — with exact payloads, field explanations, and polling patterns.

> **No SDK required.** Every recipe is plain `curl` + JSON. Drop it into any language, n8n workflow, or shell cron job.

---

## Get started

1. [Create a Frameloop account](https://frameloop.ai) and generate an API key (Settings → API)
2. Read [GETTING-STARTED.md](./GETTING-STARTED.md) — first curl call in under 5 minutes
3. Pick a recipe below and run it

---

## Recipes

### Faceless & Content

| Recipe | Format | Video type | Best for |
|--------|--------|------------|----------|
| [Faceless YouTube Short](./recipes/faceless-youtube-short/) | 16:9 | AI image | Long-form faceless channels |
| [Faceless TikTok Video](./recipes/faceless-tiktok-video/) | 9:16 | AI image | Short-form faceless creators |
| [Instagram Reel from Script](./recipes/instagram-reel-from-script/) | 9:16 | Stock | Brand reels from marketing copy |
| [Listicle Top-10 Video](./recipes/listicle-top-10-video/) | 16:9 | AI image | "Top 10" style content |
| [News Recap Daily](./recipes/news-recap-daily/) | 16:9 | Stock | Automated daily news digests |
| [Motivational Quote Video](./recipes/motivational-quote-video/) | 9:16 | AI image | Quote card → short video |
| [Blog Post to Video](./recipes/blog-post-to-video/) | 16:9 | Stock | Repurpose written content |
| [Twitter Thread to Video](./recipes/twitter-thread-to-video/) | 9:16 | AI image | Thread → shareable short |
| [Podcast Clip to Reel](./recipes/podcast-clip-to-reel/) | 9:16 | Stock | Audiogram-style social clip |
| [Course Lesson Long-form](./recipes/course-lesson-long-form/) | 16:9 | AI image | eLearning & tutorial videos |
| [Multilingual Localization](./recipes/multilingual-localization/) | Any | Any | Same script, multiple languages |

### Commerce & Ads

| Recipe | Format | Video type | Best for |
|--------|--------|------------|----------|
| [Product Ad Video](./recipes/product-ad-video/) | 9:16 | Stock | Direct-response social ads |
| [Ecommerce Product Showcase](./recipes/ecommerce-product-showcase/) | 1:1 | AI image | Product listing videos at scale |
| [Real Estate Listing Video](./recipes/real-estate-listing-video/) | 16:9 | Stock | Property walkthrough narration |

### Creative

| Recipe | Format | Video type | Best for |
|--------|--------|------------|----------|
| [Music Video from Lyrics](./recipes/music-video-from-lyrics/) | 16:9 | AI animated | Lyric visualizer, cinematic clips |
| [Animated Explainer](./recipes/animated-explainer/) | 16:9 | AI animated | Product explainers, how-tos |
| [Recipe / Cooking Short](./recipes/recipe-cooking-short/) | 9:16 | Stock | Food content, step-by-step |

---

## How a Frameloop video is made

Every recipe follows the same four-step flow:

```
1. GET  /api/v1/options           → fetch valid voice ids, styles, music ids
2. POST /api/v1/project           → create project, get projectId
3. GET  /api/v1/project/{id}      → poll until status: "complete"
4. POST /api/v1/project/{id}/render → trigger render, get renderTaskId
5. GET  /api/v1/project/{id}/render → poll until status: "completed", grab outputUrl
```

See [quickstart/README.md](./quickstart/) for the full flow end to end.

---

## AI assistant integration

This repo includes [SKILL.md](./SKILL.md) — a skill file for Claude, Cursor, and other AI coding assistants. Load it to give your assistant full knowledge of the Frameloop API so it can generate correct payloads without hallucinating field names.

For a walkthrough of using this with OpenClaw-style agent workflows, read [How to Automate Video Production Using OpenClaw](https://frameloop.ai/blog/how-to-automate-video-production-using-openclaw).

---

## Contributing

Missing a use case? [Open a recipe request](./.github/ISSUE_TEMPLATE/recipe-request.md) — community recipes are welcome.

---

Built on the [Frameloop Public API](https://frameloop.ai). Sign up at [frameloop.ai](https://frameloop.ai).
