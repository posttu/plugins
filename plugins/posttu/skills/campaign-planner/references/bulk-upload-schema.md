# Posttu Bulk-Upload Schedule Schema Reference

Use this exact JSON shape when generating schedules compatible with Posttu's bulk upload endpoint (`POST /api/v1/posts/bulk`) and `bulk_upload_posts` MCP tool:

```json
{
  "isDraft": true,
  "posts": [
    {
      "platform": "TWITTER",
      "channelId": "REPLACE_WITH_TWITTER_CHANNEL_ID",
      "text": "Concise launch announcement under 280 characters.",
      "timestamp": "2030-08-04T14:00:00Z",
      "postImmediately": false
    },
    {
      "platform": "LINKEDIN",
      "channelId": "REPLACE_WITH_LINKEDIN_CHANNEL_ID",
      "text": "Longer thought-leadership announcement tailored for LinkedIn.",
      "timestamp": "2030-08-04T15:00:00Z",
      "postImmediately": false,
      "other": {
        "LINKEDIN": {
          "visibility": "PUBLIC"
        }
      }
    }
  ]
}
```

## Valid Uppercase Platform Values

`TWITTER`, `LINKEDIN`, `INSTAGRAM`, `TIKTOK`, `YOUTUBE`, `THREADS`, `BLUESKY`, `FACEBOOK`, `PINTEREST`, `MASTODON`, `REDDIT`, `SNAPCHAT`, `GOOGLE_BUSINESS`.

## Required Fields Per Post Item

- `platform` (string, required)
- `channelId` (string, required — replace placeholder with a real channel ID from `list_channels`)
- `timestamp` (ISO-8601 UTC string, required)
- Optional: `text`, `title` (required for `REDDIT` / `YOUTUBE`), `mediaUrl`, `mediaId`, `postImmediately` (default `false`), `other` (platform-specific settings).

## Media and timing

Treat example dates and account IDs as illustrative. Supply future timestamps with a timezone for scheduled rows. Keep draft exports at `isDraft: true` and `postImmediately: false`. Check for real connected accounts before a separate import.

Text-only rows need no attachment. For a media row choose one verified workspace `mediaId` or one direct public `mediaUrl` without redirects, up to 64 MiB. Larger files require direct upload. Never include credentials, private links or signed PUT URLs. Flag missing assets in the plan instead of inventing IDs. A generated file alone schedules nothing.
