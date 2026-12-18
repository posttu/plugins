# Platform Specifications & Settings Reference

Consult this reference when tailoring `postDetails.base` and per-channel overrides (`postDetails.channels.<channelId>`) for Posttu's `create_post`, `update_post`, and `bulk_upload_posts` tools.

## Character Limits & Formats

| Platform | Text Limit | Thread Support | Key Requirements |
| --- | --- | --- | --- |
| X (`TWITTER`) | 280 chars | Yes (`base.thread`) | Supports polls, `replySettings`, `audienceSettings` |
| Bluesky (`BLUESKY`) | 300 chars | Yes (`base.thread`) | Supports `langs`, `labels`, `replySettings` |
| Threads (`THREADS`) | 500 chars | Yes (`base.thread`) | Supports `reply_control`, `topic_tag`, `crossreshare_to_ig` |
| Mastodon (`MASTODON`) | 500 chars (default) | Yes (`base.thread`) | Supports `visibility`, `sensitive`, `spoilerText`, `language` |
| LinkedIn (`LINKEDIN`) | 3,000 chars | No | Supports `visibility` (`PUBLIC` or `CONNECTIONS`) |
| Instagram (`INSTAGRAM`) | 2,200 chars | No | Requires media for feed/reel/story; supports `shareToFeed`, `firstComment` |
| TikTok (`TIKTOK`) | 2,200 chars | No | Video/photo media; supports `allowComments`, `allowDuet`, `allowStitch`, `audienceSettings` |
| YouTube (`YOUTUBE`) | 5,000 chars desc | No | Requires `title` (≤100 chars); supports `visibility`, `madeForKids`, `tags` |
| Facebook (`FACEBOOK`) | 63,206 chars | No | Supports text, links, images, video, `firstComment` |
| Pinterest (`PINTEREST`) | 500 chars desc | No | Requires `other.PINTEREST.boardId` and visual media; supports `link`, `title` |
| Reddit (`REDDIT`) | 40,000 chars | No | Requires `title` and `other.REDDIT.subreddit` (without `r/`) |
| Snapchat (`SNAPCHAT`) | Short caption | No | Visual story/spotlight formats |
| Google Business (`GOOGLE_BUSINESS`) | 1,500 chars | No | Local updates, events, and offers |

## Thread Auto-Numbering (`other.threadCounter`)

When posting a multi-item thread via `base.thread`, configure automatic numbering if desired:

```json
{
  "threadCounter": {
    "enabled": true,
    "format": "1/N",
    "placement": "bottom"
  }
}
```

Supported formats: `"1/N"`, `"(1/N)"`, `"[1/N]"`, `"1/"`, `"custom"`, `"none"`.
Supported placements: `"bottom"`, `"top"`, `"inline"`.

## Platform-Specific `other` Keys

Pass platform settings under uppercase platform keys inside `base.other` or channel override `other`:

- **`TWITTER`**: `{ replySettings?: "everyone" | "peopleYouFollow" | "onlyYourSubscribers" | "onlyPeopleYouMention", audienceSettings?: "public" | "subscribers" }`
- **`LINKEDIN`**: `{ visibility?: "PUBLIC" | "CONNECTIONS" }`
- **`INSTAGRAM`**: `{ shareToFeed?: boolean }`
- **`TIKTOK`**: `{ allowComments?: boolean, allowDuet?: boolean, allowStitch?: boolean, audienceSettings?: "PUBLIC_TO_EVERYONE" | "MUTUAL_FOLLOW_FRIENDS" | "FOLLOWER_OF_CREATOR" | "SELF_ONLY" }`
- **`YOUTUBE`**: `{ visibility?: "public" | "unlisted" | "private", madeForKids?: boolean, notifySubscribers?: boolean, tags?: string[] }`
- **`PINTEREST`**: `{ boardId: string, link?: string }`
- **`REDDIT`**: `{ subreddit: string, spoiler?: boolean, pinned?: boolean }`
- **`THREADS`**: `{ reply_control?: "everyone" | "accounts_you_follow" | "mentioned_only", topic_tag?: string, crossreshare_to_ig?: boolean }`
- **`MASTODON`**: `{ visibility?: "public" | "unlisted" | "private" | "direct", sensitive?: boolean, spoilerText?: string, language?: string }`
- **`BLUESKY`**: `{ langs?: string[], labels?: string[] }`

## Polls (`poll`)

Supported on platforms such as X, LinkedIn, Reddit, and Mastodon:

```json
{
  "options": [
    { "value": "Option A" },
    { "value": "Option B" }
  ],
  "duration": { "days": 1, "hours": 0, "minutes": 0 }
}
```
