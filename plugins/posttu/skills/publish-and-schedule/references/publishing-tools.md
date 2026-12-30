# Publishing & Approval Tools Reference

Exact tool names and key parameters exposed by the Posttu MCP server (`https://posttu.com/api/v1/mcp/simple`):

## Channel & Media Discovery

Follow [Uploads and media readiness](media-uploads.md) for upload headers, per-file status and recovery.

- **`list_channels`** (`channels:read`): `{ onlySocialChannels?: boolean }` — Returns visible channels including disconnected accounts. Only target `CONNECTED` channels.
- **`finalize_media`** (`posts:write`): `{ mediaIds: string[] }` — Verifies 1–50 Posttu IDs after upload. Use the Posttu upload flow or a separate authenticated REST client for `POST /api/media/upload` and the signed PUT. Keep credentials and signed URLs out of chat. Attach IDs with `exists: true` and `PROCESSING` or `LIVE` in `postDetails.base.media`.
- **`get_media_status`** (`posts:read`) accepts `{ id: string }` for one Posttu media ID. Check the upload on `PENDING`, recheck `PROCESSING` with bounded backoff, and stop on `FAILED` or an unavailable asset. `LIVE` confirms asset readiness. Use `get_post` to verify the post separately.

## Reading Posts

- **`list_posts`** (`posts:read`): `{ from?: string, to?: string, limit?: number, cursor?: string }` — Lists drafts, scheduled posts, and approval queue items.
- **`get_post`** (`posts:read`): `{ id: string }` — Fetches full details for a single post.
- **`get_bulk_upload_status`** (`posts:read`): `{ groupId: string }` — Checks progress and per-item results for a bulk upload job.

## Creating & Updating Posts

- **`create_post`** (`posts:write`):
  - `postDetails.base`: `{ text?, title?, firstComment?, media?, timestamp?, shouldPostImmediately?, useNextSlot?, postType?, assignedApprovers?, requireAllApprovers?, generateShortLink?, thread?, poll?, other? }`
  - `postDetails.channels`: either `string[]` (array of channel IDs) or `Record<string, ChannelOverride>` where each override can set `{ text?, title?, firstComment?, media?, timestamp?, postType?, poll?, other? }`.
  - `isDraft`: boolean (default `false`; prefer `true` unless scheduling or explicitly publishing).
  - `autoShiftOnLimit`: boolean (shift to next open slot if daily limit reached).
- **`update_post`** (`posts:write`): `{ id: string, text?, title?, firstComment?, media?, timestamp?, postType?, poll?, other?, thread? }` — Updates an existing post.
- **`bulk_upload_posts`** (`posts:write`): `{ isDraft?: boolean, posts: Array<{ platform, channelId, timestamp, text?, title?, mediaUrl?, mediaId?, postImmediately?, other? }> }` — For each row use at most one of `mediaId` or `mediaUrl`. Read `bulkUploadGroupId` from the receipt and pass it as `groupId` to `get_bulk_upload_status`.

## Dispatch and retries

Inspect each returned `outcomes[].id` and `accepted` when available. A URL import can move from PROCESSING to a draft, pending approval or scheduled state, or fail with `failureReason`. Review every target separately. Never resubmit a batch to repair one failed row.

Give each approved `create_post` or `bulk_upload_posts` request a unique top-level `idempotencyKey`. Reuse it only with identical arguments. Without a key, identical inputs share a receipt for 24 hours. Reconcile uncertain writes before retrying.

## Approval Pool & Lifecycle

Approval and rejection require an active member with approval rights and a user OAuth token with `posts:write`. An organization API key alone receives 403.

- **`approve_posts`** (`posts:write`): `{ postIds: string[], scheduleMode?: "SCHEDULE_APPROVED" | "WAIT_FOR_ALL" }` — Approves pending posts.
- **`reject_posts`** (`posts:write`): `{ postIds: string[], reason?: string }` — Rejects pending posts with optional feedback.
- **`move_post_to_draft`** (`posts:write`) returns the selected `postId` to draft. For one post, use `isMultiPost: false` and `expectedRevision` from the latest `get_post` field `publishing.revision`. Set `confirmedNotPublished: true` only if the user explicitly checked the platform and confirmed this post is absent.
- **`delete_post`** (`posts:delete`): `{ id: string, isScheduled?: boolean }` — Deletes a post (always confirm with the user first).
