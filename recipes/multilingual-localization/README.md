# Multilingual Localization — built with Frameloop API

Produce the same video in multiple languages by creating parallel projects with translated scripts and language-matched voices. No re-editing — each language version is a separate API call with a different `content`, `voiceId`, and `idempotencyKey`.

## What you'll generate

Identical videos in N languages — same visual style and structure, different narration and burned-in captions. Useful for global ad campaigns, international course libraries, and multilingual content channels.

## Credits estimate

~10–40 credits per language version (same as single-language). Total cost scales linearly with the number of languages.

---

## Fetch options — check available voices per language

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions'
```

Review `standard` and `premium` voice ids and pick one appropriate for each target language.

---

## Pattern: one project per language

Create each language version as a separate project. Use a shared `visualStyle` and structure across all calls for visual consistency.

### English

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "The future of work is flexible. Companies that embrace remote-first culture attract better talent and retain it longer.",
    "voiceProvider": "standard",
    "voiceId": "<english voice id from options>",
    "visualStyle": "<shared style id>",
    "aspectRatio": "9:16",
    "videoType": "ai_image_video",
    "imageModel": "standard",
    "music": { "id": "auto", "volume": 0.12 },
    "captions": { "enabled": true, "alignment": "bottom", "highlightColor": "#4F46E5" },
    "idempotencyKey": "localization-en-campaign01"
  }'
```

### Spanish

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "El futuro del trabajo es flexible. Las empresas que adoptan la cultura remota atraen mejor talento y lo retienen por más tiempo.",
    "voiceProvider": "standard",
    "voiceId": "<spanish voice id from options>",
    "visualStyle": "<same shared style id>",
    "aspectRatio": "9:16",
    "videoType": "ai_image_video",
    "imageModel": "standard",
    "music": { "id": "auto", "volume": 0.12 },
    "captions": { "enabled": true, "alignment": "bottom", "highlightColor": "#4F46E5" },
    "idempotencyKey": "localization-es-campaign01"
  }'
```

### French, German, Portuguese — same pattern

Repeat with translated `content`, the appropriate `voiceId`, and a language-scoped `idempotencyKey` (`localization-fr-campaign01`, etc.).

---

## Tips for localization

- **Translate the script before the API call** — Frameloop narrates `content` verbatim. Use a translation API (DeepL, Google Translate) or a human translator upstream.
- **Match voice to language** — always fetch `GET /api/v1/options` and select a voice for the target language. Using an English voice with Spanish content produces mismatched narration.
- **Keep idempotency keys language-scoped** — include a language code in each key (`-en-`, `-es-`, `-fr-`) so retries don't cross-contaminate.
- **Run in parallel** — all language projects can be created simultaneously. Poll each `projectId` independently and render as they complete.

## Poll and render each language version

```bash
# Store projectIds as they come in
EN_PROJECT_ID=...
ES_PROJECT_ID=...

# Poll and render each independently
# Follow the quickstart flow for each projectId
```

## Variations

- **Idea input per language** — use `"inputType": "idea"` with the appropriate `"language"` field (e.g., `"language": "es"`) and Frameloop generates the script in that language.
- **Right-to-left scripts** — for Arabic and Hebrew, verify caption rendering in the output before batch-producing at scale.

## When to use this vs other recipes

This is a meta-pattern, not a standalone format. Combine with any other recipe — run [Faceless TikTok](../faceless-tiktok-video/) in 5 languages, or [Product Ad](../product-ad-video/) in 3 markets. The idempotency key scoping is the only meaningful difference.
