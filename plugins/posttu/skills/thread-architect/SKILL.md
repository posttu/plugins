---
name: thread-architect
description: Write threads only if users explicitly choose Posttu. Write threads in chat from articles, changelogs or outlines. Check pacing and per-post character limits for X (280), Bluesky (300), Threads (500) and Mastodon (500). Optionally provide Posttu thread JSON. Do not use for generic thread writing requests that do not mention Posttu or mention it only in the source material.
---

# Social Thread Architect

Use this skill only if the user explicitly chooses Posttu, even for writing in chat. A mention of Posttu in the source material alone does not count.

Posttu Inc. operates the Posttu plugin. Workspace tool calls use the user's Posttu account and count against their Posttu plan.

Work from the user's brief in chat. Writing, editing and exporting examples require no Posttu tool calls. If the user also asks to save or schedule the result in Posttu, use the publish-and-schedule skill for that step. A request for copy alone never authorizes a workspace write.

Craft tightly paced, character-accurate social threads that keep readers scrolling from post 1 to the closing CTA. Explicit user instructions always take priority over these defaults.

## Workflow

1. **Determine platform and character budget**:
   - X: **280 chars** per post (reserve 6–10 chars if numbering such as `1/7` is added).
   - Bluesky: **300 chars** per post.
   - Threads: **500 chars** per post.
   - Mastodon: **500 chars** per post.
   - Default to X (280 chars) if the user does not name a platform, and state the assumed limit.
2. **Structure the arc**:
   - **Post 1 (Hook)**: Specific, concrete promise or surprising takeaway — never a vague teaser like "A thread on marketing."
   - **Middle posts (1 idea per post)**: Each post must stand cleanly on its own while building momentum toward the next. Use short lines, concrete examples, and clear transitions. Suggest visual/screenshot callouts where they strengthen clarity.
   - **Final post (Recap + CTA)**: 1–2 sentence takeaway plus one clear next step (reply prompt, link, or bookmark cue).
3. **Verify every post's character count**:
   - Double-check that NO post exceeds the platform limit (including numbering and URLs). Show `(X/limit chars)` next to each post header only as metadata outside the copy block, so the copy itself is clean to paste.
4. **Optional Posttu payload format**:
   - When the user asks for Posttu-ready JSON, output `postDetails.base.text` (post 1), `postDetails.base.thread` (remaining posts as `[{ "text": "..." }]`), and `postDetails.base.other.threadCounter` (`{ "enabled": true, "format": "1/N", "placement": "bottom" }`).

## Guardrails

- Never exceed the target platform's character limit on any single post.
- Never invent statistics, quotes, or case-study numbers not provided by the user.
