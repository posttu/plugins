---
name: publish-and-schedule
description: Draft, schedule, cross-post, update, bulk-upload, approve, reject, or delete social media posts across connected Posttu channels, including multi-post threads, polls, and per-channel overrides. Use when the user wants to create, edit, schedule, publish, review, or remove posts in Posttu. Do not use for writing copy only when the user does not want to interact with their Posttu workspace.
---

# Posttu Publishing & Scheduling

Follow this workflow whenever creating, updating, bulk-scheduling, approving, rejecting, or deleting posts in Posttu. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [references/platform-specs.md](references/platform-specs.md) when adapting copy, character limits, thread counters, polls, or platform-specific `other` settings (X, LinkedIn, Instagram, TikTok, YouTube, Threads, Bluesky, Pinterest, Reddit, Mastodon, Facebook, Snapchat, Google Business).
- Read [references/publishing-tools.md](references/publishing-tools.md) when you need exact parameter shapes for `create_post`, `update_post`, `bulk_upload_posts`, `approve_posts`, `reject_posts`, `move_post_to_draft`, `finalize_media`, `get_media_status`, or `delete_post`.

## Workflow

1. **Resolve channel IDs before writing**:
   - Always call `list_channels` first if channel IDs are not already known in this conversation.
   - Match requested platforms to real connected channel IDs. If multiple channels exist for the same platform (for example two X accounts), ask the user which account to target before calling write tools.
   - Never fabricate or guess a `channelId`.
2. **Choose safe publishing defaults**:
   - Default to saving as a draft (`isDraft: true`, `shouldPostImmediately: false`) unless the user explicitly provides a schedule time or explicitly asks to publish immediately.
   - When the user provides a date/time without a timezone, confirm the intended timezone or state the UTC/local conversion clearly before scheduling.
   - If the user asks to publish immediately (`shouldPostImmediately: true`), show the exact target channels, post copy, thread items, and media IDs and require explicit confirmation before calling `create_post`.
3. **Tailor per-channel overrides**:
   - Put shared content in `postDetails.base` and platform-adapted text, titles, or `other` settings inside `postDetails.channels.<channelId>`.
   - Enforce platform requirements from `references/platform-specs.md` (for example, `title` + `other.REDDIT.subreddit` for Reddit, `title` for YouTube, `other.PINTEREST.boardId` for Pinterest, and character limits for X/Bluesky/Threads/Mastodon).
4. **Handle threads, polls, and bulk uploads**:
   - For multi-post threads, put follow-up items in `base.thread` (`[{ text, media? }]`) and verify each post fits the platform character limit.
   - For bulk schedules, validate every item has `platform`, `channelId`, and ISO-8601 `timestamp` before calling `bulk_upload_posts`, then offer to check progress with `get_bulk_upload_status`.
5. **Approval queue and destructive actions**:
   - For team approvals, call `list_posts` or `get_post` to verify post IDs and content before calling `approve_posts`, `reject_posts`, or `move_post_to_draft`.
   - Always require explicit user confirmation naming the post ID and summary before calling `delete_post`.
6. **Report concise results**:
   - Check each returned post ID with `get_post` and each uploaded asset with `get_media_status`. A `LIVE` asset alone never confirms a post was scheduled. Check `get_schedule` after a timeout before retrying a write.
   - Return created/updated post IDs, target channels, status (`DRAFT`, `SCHEDULED`, `APPROVED`, or `PUBLISHED`), and scheduled timestamps. Do not dump raw JSON responses unless requested.

## Guardrails

- Never publish live (`shouldPostImmediately: true`) or call `delete_post` without explicit confirmation in the conversation.
- Never invent media IDs; only attach `media` IDs returned by Posttu or finalized via `finalize_media`.
- If a required platform field (such as a Reddit subreddit or Pinterest board ID) is missing, ask the user before calling `create_post`.
