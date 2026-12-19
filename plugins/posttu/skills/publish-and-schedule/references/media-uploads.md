# Uploads and media readiness

First identify the destination and workspace. A chat attachment, external asset ID or signed URL is not a Posttu media ID. Reuse an existing workspace library ID when available. Check its status and skip the upload and finalize steps for a ready file.

## Uploading a new file

The public plugin can verify uploads and read status. It cannot request a signed URL or transfer local bytes. Use the Posttu uploader or an authorized external client following the [media upload guide](https://docs.posttu.com/guides/media-uploads). Ask for the resulting media ID only. Never request credentials or signed URLs in chat.

1. For an external upload, use `posts:write` to request `POST /api/media/upload` with filename, content type, extension, session ID and exact byte count (1–5,242,880,000). Save the returned `mediaId`. A replacement file needs a new ID.
2. PUT the original bytes to the signed URL before it expires (one hour). Use the returned headers exactly, including Content-Type and If-None-Match with value `*`. Never forward the Posttu bearer token to storage. On 412 check whether the earlier PUT succeeded. Do not overwrite it.
3. After confirmed upload, call `finalize_media` with `posts:write`. Verification runs independently of post creation. Check every ID in `data` even if some failed. Metadata can be null during processing.

Example arguments for `finalize_media`

```json
{"mediaIds":["media_abc123","media_def456"]}
```

Finalize 1–50 IDs per call. On mixed 404 responses, check `missingIds` and returned entries if visible. Some files may already be processing. Public MCP can hide error details, so check individual statuses before proceeding. On a temporary 503 retry finalization with the same IDs after backoff. Do not upload another copy to trigger verification.

## Reading status

Example arguments for `get_media_status` with `posts:read`

```json
{"id":"media_abc123"}
```

Read the returned `status`. Status checks do not start verification. Each check can count against usage.

| State | Next step |
| --- | --- |
| PENDING | Verify the PUT succeeded and finalize the ID. |
| PROCESSING | A new upload with `exists: true` from finalization can be used in a post. Wait for LIVE before a DM. |
| LIVE | Ready for use. Verify the post status separately. |
| FAILED | Stop and check file integrity, byte length and format. |
| DELETED, missing or unknown | Stop and verify workspace access and the original file. |

When polling is possible, wait 2, 4, 8, then 10 seconds between checks. Honor longer Retry-After values. Stop after two minutes and return the media ID for follow-up. Never claim the upload is ready without evidence.

## Attaching to a post

Use unique IDs in display order. For a new upload require `exists: true` and `PROCESSING` or `LIVE` for every file. Resolve missing files before creating the post. The following example uses illustrative IDs for a draft.

Example arguments for `create_post`

```json
{
  "isDraft": true,
  "postDetails": {
    "base": {
      "text": "Two views of our new collection.",
      "media": ["media_abc123", "media_def456"],
      "shouldPostImmediately": false
    },
    "channels": ["ch_ig_brand"]
  }
}
```

A DM instead takes ordered objects under `messageData.media`. Use the unified-inbox skill and wait for every file to be LIVE. Bulk post rows use one `mediaId` or one direct public `mediaUrl`. Deleting or rejecting a post does not guarantee removal of its original library file.
