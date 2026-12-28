---
name: multi-platform-adapt
description: Adapt social copy only if users explicitly choose Posttu. Adapt a brief, launch, changelog, blog post or idea in chat into native posts for X, LinkedIn, Instagram, TikTok, Threads, Bluesky, YouTube, Pinterest, Reddit, Facebook and Mastodon. Do not use for generic cross-platform writing requests that do not mention Posttu or mention it only in the source text.
---

# Multi-Platform Social Adaptation

Use this skill only if the user explicitly chooses Posttu, even for writing in chat. A mention of Posttu in the source material alone does not count.

Posttu Inc. operates the Posttu plugin. Workspace tool calls use the user's Posttu account and count against their Posttu plan.

Work from the user's brief in chat. Writing, editing and exporting examples require no Posttu tool calls. If the user also asks to save or schedule the result in Posttu, use the publish-and-schedule skill for that step. A request for copy alone never authorizes a workspace write.

Transform one core message into native-feeling posts for each requested social network rather than repeating identical copy everywhere. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/platform-limits-and-formats.md](references/platform-limits-and-formats.md) before drafting to verify exact character limits, visual cues, link placement norms, and platform-specific fields.

## Workflow

1. **Extract the core substance**:
   - Identify the concrete hook, audience benefit, proof points (metrics, examples, or quotes present in the user's input), and call to action.
   - Never invent metrics, customer testimonials, pricing, or launch dates that the user did not supply.
   - If the user did not specify target platforms, ask or default to X, LinkedIn, and Instagram/Threads and state the selection clearly.
2. **Draft genuinely native versions for each platform**:
   - **X / Bluesky / Threads / Mastodon**: Crisp opening hook, tight phrasing well under character limits, optional conversational follow-up question, minimal hashtags (0–2).
   - **LinkedIn**: Scannable first two lines (above the fold), clear takeaway structure, concrete lessons or context, natural closing question, 2–4 relevant hashtags.
   - **Instagram / TikTok**: Suggest the visual or short-form video hook/shot list first, followed by a concise caption, alt text suggestion, and optional first comment.
   - **YouTube**: Provide an engaging title (≤70 chars preferred, hard cap 100), description with timestamp/link placeholders, and topic tags.
   - **Reddit**: Match community norms — informative, non-promotional title + value-first body; note that a real subreddit must be chosen by the user.
   - **Pinterest**: Keyword-rich pin title (≤100 chars), descriptive copy (≤500 chars), and suggested visual overlay text.
3. **Verify constraints**:
   - Confirm every drafted post strictly obeys its platform character limit.
   - Offer clean Markdown sections labeled by platform so the user can copy or schedule immediately.
