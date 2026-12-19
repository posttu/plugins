# Unified Inbox & Social Listening Tools Reference

## Reading & History

- **`list_inbox`** (`inbox:read`): `{ type?: string, limit?: number, offset?: number, sort?: "asc" | "desc", isRead?: boolean, isPinned?: boolean, isArchived?: boolean, start?: string, end?: string, conversationCursor?: string, commentAndMentionCursor?: string }`
  - `type` accepts comma-separated values: `MESSAGE`, `COMMENT`, `MENTION`, `REVIEW`.
- **`get_message_history`** (`inbox:read`): `{ platform: string, channelId: string, platformId: string, chatId?: string, limit?: number }`

## Triage & Organization

- **`mark_thread_read`** (`inbox:write`): `{ inboxItemId: string, type: "MESSAGE" | "COMMENT" | "MENTION" | "REVIEW" | "KEYWORD", read?: boolean }`
- **`update_thread_pin`** (`inbox:write`): `{ inboxItemId: string, isPinned?: boolean }`
- **`update_thread_priority`** (`inbox:write`): `{ inboxItemId: string, priority: "LOW" | "NORMAL" | "MEDIUM" | "HIGH" | "URGENT" }`
- **`update_thread_archived`** (`inbox:write`): `{ inboxItemId: string, isArchived: boolean }`

## Outbound Replies & Engagement (Confirm Before Sending)

- **`send_message`** (`inbox:write`): `{ platform: string, channelId: string, chatId: string, messageData: { message?: string, media?: Array<{ item: { id: string, source?: "POSTTU" }, order?: number }> }, recipientId?: string, skipFollowUpCancellation?: boolean }`
  - Supply text or at least one ready file. See [Attachments and receipts](message-delivery.md) before sending or retrying.
- **`send_comment`** (`inbox:write`): `{ platform: string, channelId: string, messageData: { message?: string, text?: string }, inboxItemId?: string, externalPostId?: string, externalCommentId?: string, isReply?: boolean }`
- **`like_inbox_item`** / **`unlike_inbox_item`** (`inbox:write`): `{ inboxItemId: string, channelId: string, platform: string, externalCommentId?: string, externalPostId?: string }`

## Moderation (Confirm Before Executing)

- **`hide_inbox_item`** (`inbox:write`): `{ inboxItemId: string, channelId: string, platform: string, isHiding: boolean, externalCommentId?: string, externalPostId?: string, syncToPlatform?: boolean }`
- **`delete_inbox_item`** (`inbox:write`): `{ inboxItemId: string, channelId: string, platform: string, externalCommentId?: string, externalPostId?: string, deleteFromPlatform?: boolean }`
- **`report_inbox_item`** (`inbox:write`): `{ inboxItemId: string, channelId: string, platform: string, reason?: string }`

## Social Listening

- **`list_tracked_keywords`** (`inbox:read`): `{ status?: "active" | "paused" }`
- **`create_tracked_keyword`** (`inbox:write`): `{ name: string, query: string, platforms: string[], negativeKeywords?: string[], color?: string, isActive?: boolean }`
- **`get_listening_analytics`** (`inbox:read`): `{ days?: number, keywordId?: string, platform?: string }`
