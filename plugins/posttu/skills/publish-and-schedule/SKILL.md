---
name: publish-and-schedule
description: Schedule posts only if users explicitly choose Posttu. Verify media uploads and troubleshoot readiness. Save drafts, schedule or cross-post content, import posts in bulk, manage approvals and remove posts. Supports carousels, threads, polls and channel overrides. Do not use for generic social media requests that do not mention Posttu, including scheduling posts, uploading media or checking stats.
---

# Posttu Publishing & Scheduling

Use this skill only if the user explicitly chooses Posttu for this task. A mention of Posttu in supplied content alone does not count.

Posttu Inc. operates the Posttu plugin. Workspace tool calls use the user's Posttu account and count against their Posttu plan.

For Posttu DM attachments, use unified-inbox. For writing alone, use the requested Posttu editorial skill without calling workspace tools.

Use clipper for recording selection, edits, renders and private Clipper drafts. Draft approval covers only that preview. On a later scheduling request, check `drafts[].postId` with `get_post`. To schedule that exact draft, open it in Posttu. Changing its timestamp with `update_post` leaves it a draft. Avoid creating a duplicate. For a requested new post from a private render, verify its `mediaId` with `get_media_status` and follow the workflow below.

Follow this workflow whenever creating, updating, bulk-scheduling, approving, rejecting, or deleting posts in Posttu. Explicit user instructions always take priority over these defaults.

## Reference Files

- Read [Uploads and media readiness](references/media-uploads.md) for new uploads, existing library files, carousels or stalled verification. The public tools accept Posttu IDs and cannot upload local bytes. For a status-only request, check the media ID without creating a post.
- Read [references/platform-specs.md](references/platform-specs.md) when adapting copy, character limits, thread counters, polls, or platform-specific `other` settings (X, LinkedIn, Instagram, TikTok, YouTube, Threads, Bluesky, Pinterest, Reddit, Mastodon, Facebook, Snapchat, Google Business).
- Read [references/publishing-tools.md](references/publishing-tools.md) when you need exact parameter shapes for `create_post`, `update_post`, `bulk_upload_posts`, `approve_posts`, `reject_posts`, `move_post_to_draft`, `finalize_media`, `get_media_status`, or `delete_post`.

## Workflow

1. **Resolve channel IDs before writing**:
   - Always call `list_channels` first if channel IDs are not already known in this conversation.
   - Match requested platforms to IDs with status `CONNECTED` in the same workspace. If multiple channels exist for the same platform (for example two X accounts), ask the user which account to target before calling write tools.
   - Never fabricate or guess a `channelId`.
2. **Choose safe publishing defaults**:
   - Default to saving as a draft (`isDraft: true`, `shouldPostImmediately: false`) unless the user explicitly provides a schedule time or explicitly asks to publish immediately.
   - A draft never schedules. For scheduling require a future timestamp with a timezone or an explicitly requested next slot. Do not silently move a past time or change an approval requirement. Approval-required workspaces need an active approver.
   - When the user provides a date/time without a timezone, confirm the intended timezone or state the UTC/local conversion clearly before scheduling.
   - If the user asks to publish immediately (`shouldPostImmediately: true`), show the exact target channels, post copy, thread items, and media IDs and require explicit confirmation before calling `create_post`.
3. **Tailor per-channel overrides**:
   - For new uploads, verify every `finalize_media` entry has `exists: true` and status `PROCESSING` or `LIVE`. For ready library files, reuse the ID. Put unique IDs in display order in `postDetails.base.media`. DMs require LIVE files and a different payload.
   - Put shared content in `postDetails.base` and platform-adapted text, titles, or `other` settings inside `postDetails.channels.<channelId>`.
   - Enforce platform requirements from `references/platform-specs.md` (for example, `title` + `other.REDDIT.subreddit` for Reddit, `title` for YouTube, `other.PINTEREST.boardId` for Pinterest, and character limits for X/Bluesky/Threads/Mastodon).
4. **Handle threads, polls, and bulk uploads**:
   - For multi-post threads, put follow-up items in `base.thread` (`[{ text, media? }]`) and verify each post fits the platform character limit.
   - For bulk schedules, validate every item has `platform`, `channelId`, and ISO-8601 `timestamp` before calling `bulk_upload_posts`. Choose at most one verified `mediaId` or direct public `mediaUrl` per row. URLs must not redirect and are limited to 64 MiB. Use direct upload for larger files. Track `bulkUploadGroupId` with `get_bulk_upload_status` as `groupId`.
5. **Approval queue and destructive actions**:
   - Approval and rejection require an authorized active workspace member via OAuth with `posts:write`. An organization API key alone cannot approve or reject. Confirm the exact decision and affected posts. Approval may release a post for publication.
   - For team approvals, call `list_posts` or `get_post` to verify post IDs and content before calling `approve_posts`, `reject_posts`, or `move_post_to_draft`.
   - Always require explicit user confirmation naming the post ID and summary before calling `delete_post`.
6. **Verify each target**
   - Read IDs from `create_post.data` or bulk `postIds`. Inspect per-ID `outcomes` when available. Acceptance means saved or queued. Check each ID with `get_post` and each asset with `get_media_status`. Report each `publishing.phase` and any next action or retry time. Only `published` confirms publication.
   - On a timeout, 409, 502 or partial failure, stop automatic retries. Look up known IDs, check batch status or search the matching calendar window and draft list. Public errors may hide individual outcomes. Resolve uncertainty before proposing a retry for missing targets only.

## Guardrails

- Never publish live (`shouldPostImmediately: true`) or call `delete_post` without explicit confirmation in the conversation.
- Never invent media IDs; use verified workspace IDs only.
- If a required platform field (such as a Reddit subreddit or Pinterest board ID) is missing, ask the user before calling `create_post`.
