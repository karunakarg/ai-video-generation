# Course Lesson Long-form — built with Frameloop API

Generate structured eLearning and tutorial videos from lesson scripts. Frameloop handles narration and visual scene generation — you supply the teaching content. Suitable for online courses, internal training, and YouTube tutorials.

## What you'll generate

A 16:9 video of 3–10 minutes with a clear lesson structure, professional narration, and matched imagery. Works for Teachable, Udemy, LinkedIn Learning uploads, or a YouTube channel.

## Credits estimate

~30–100 credits for a full lesson depending on length and `videoType`. Long scripts (over 3,000 characters) require `"voiceProvider": "premium"`.

---

## Check your script length first

```bash
echo -n "YOUR LESSON SCRIPT" | wc -c
# If over 3000, use voiceProvider: "premium"
```

---

## Fetch options

```bash
curl -s https://frameloop.ai/api/v1/options \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" | jq '.data.voiceOptions, .data.visualStyles'
```

---

## Create the project

```bash
curl -X POST https://frameloop.ai/api/v1/project \
  -H "Authorization: Bearer $FRAMELOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputType": "script",
    "content": "Welcome to Lesson 3: Understanding Compound Interest. In this lesson you will learn what compound interest is, how to calculate it, and why starting early makes such a dramatic difference. Compound interest is interest calculated on both the initial principal and the accumulated interest from previous periods. The formula is A equals P times one plus r over n, raised to the power of n times t. Where A is the final amount, P is principal, r is annual interest rate, n is compounding frequency per year, and t is time in years. Here is why this matters. If you invest ten thousand dollars at 8 percent annual return compounded monthly for 30 years, you end up with over one hundred thousand dollars — ten times your original investment. Wait 10 years to start, and that same investment only grows to forty-five thousand. Time is the most powerful variable in this equation. In the next lesson, we will look at how to use this formula to plan for retirement.",
    "voiceProvider": "premium",
    "voiceId": "<id from options>",
    "visualStyle": "<id from options>",
    "aspectRatio": "16:9",
    "videoType": "ai_image_video",
    "imageModel": "advanced",
    "music": { "id": "no_music" },
    "captions": {
      "enabled": true,
      "alignment": "bottom",
      "highlightColor": "#10B981",
      "fontSizeScale": 0.9,
      "textCase": "default"
    },
    "idempotencyKey": "course-lesson3-001"
  }'
```

## What each field does

- **`music.id: "no_music"`** — no background music for educational content. Learners need to focus on the narration.
- **`imageModel: "advanced"`** — better visual quality for instructional content where learners will pause and study frames.
- **`captions.fontSizeScale: 0.9`** — slightly smaller captions so they don't compete with the educational imagery.
- **`voiceProvider: "premium"`** — long-form learning requires clear, natural narration. Standard voices can sound fatiguing over 5+ minutes.

## Poll, render, and download

Long scripts take longer to generate — expect 3–7 minutes to reach `complete`. Poll every 20–30 seconds. Follow the [quickstart](../../quickstart/).

## Variations

- **Series structure** — use a consistent `voiceId` and `visualStyle` across all lessons in a course for a unified look and feel.
- **Animated diagrams** — for lessons about processes (e.g., how the human body works), swap to `"videoType": "ai_animated_video"` with `"animationModel": "advanced"` for more engaging visuals.
- **Shorter modules** — split long lessons into 5-minute segments. Learners retain more with shorter modules and you stay under the standard voice provider limit.

## When to use this vs [Blog Post to Video](../blog-post-to-video/)

Course lessons are structured for learning — they have an objective, explain a concept, and end with a preview of the next lesson. Blog post videos are editorial and conversational. If your content has numbered steps or a teaching goal, use this recipe.
