# Direct messages with attachments

Use only the tools available to this connection. Examples use illustrative IDs. Replace them with verified values from one workspace.

## Identify the thread

Use `list_inbox` with `inbox:read` and `type: "MESSAGE"`. Copy the uppercase platform and the sending account's `channelId`. Prefer `posttuConversationId` for `chatId`, then `conversationId` or a verified native chat ID. Never use `lastMessageId` or the attachment ID. For history, `platformId` identifies the other participant, typically `platformUserId` from that thread.

Example arguments for `get_message_history`

```json
{
  "platform": "INSTAGRAM",
  "channelId": "ch_ig_brand",
  "platformId": "ig_scoped_456",
  "chatId": "conv_abc123",
  "limit": 20
}
```

- For Instagram, Facebook or Messenger, supply the other participant's scoped `recipientId` only if the conversation cannot resolve it. Text and media can arrive separately.
- Use `TWITTER` for X. Additional files may arrive as separate messages.
- For native destinations, Bluesky needs a conversation ID and Mastodon needs a full handle including the instance. Check that the channel supports the attachment type and count.

## Check each file

Text-only replies need no media permissions. Reuse a ready library ID without uploading or finalizing again. For a new file, use the Posttu uploader or follow the [upload guide](https://docs.posttu.com/guides/media-uploads) outside chat. The public tools cannot transfer bytes. Keep tokens and signed URLs private.

After a confirmed signed PUT, use `finalize_media` with `posts:write` and 1–50 IDs in `mediaIds`. Check every entry for `exists: true`. With `posts:read`, call `get_media_status` with `{"id":"media_abc123"}` for each file. Reading status never starts verification.

- `PENDING` means the upload is unconfirmed. Verify the PUT before finalizing.
- `PROCESSING` means wait. If polling is available, wait 2, 4, 8, then 10 seconds between checks, honor any longer Retry-After and stop after two minutes. Retain the ID and report the pending state if further checks are needed.
- Only send once **every** file is `LIVE`. Stop for missing, deleted, failed or unverifiable files. Do not silently drop an attachment or send the caption alone.

## Compose and confirm

Use `inbox:write` only after approval. Supply a nonempty `messageData.message`, at least one attachment, or both. Omit media for text alone. Omit the message for media alone only if supported. Use unique integer orders starting at zero. Do not send a string array, file path, raw URL, `messageData.text` or scheduling fields.

Example arguments for `send_message`

```json
{
  "platform": "INSTAGRAM",
  "channelId": "ch_ig_brand",
  "chatId": "conv_abc123",
  "messageData": {
    "message": "Here is the photo you requested.",
    "media": [
      {"item": {"id": "media_abc123", "source": "POSTTU"}, "order": 0}
    ]
  }
}
```

## Reconcile delivery

Inspect `success`, `data.platform`, `data.timestamp`, `data.messageIds` and `data.messageId` when present. A provider can omit IDs. Report acceptance separately from delivery or read status.

A 502 with `partial: true` may include IDs for parts already sent. Public MCP errors may omit receipt details. On a timeout, 409, 5xx, `retryable: false` or uncertain outcome, check history for the same participant, time, text and attachments. If only the caption arrived, verify that the photo failed before seeking confirmation for a photo-only send. Never replay the entire message automatically. If history is unavailable or inconclusive, report uncertainty and stop.

Give each approved `send_message` a unique top-level `idempotencyKey`. Reuse it only with identical arguments. Without a key, identical inputs share a receipt for 24 hours. Always reconcile first. A newly approved missing part is a different request and needs a new key. The [direct API](https://docs.posttu.com/guides/sending-messages-with-media) uses the `Idempotency-Key` header.
