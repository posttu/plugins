# Posttu

Manage your entire social media workflow directly from your AI assistant using Posttu's first-party Model Context Protocol (MCP) server and curated operational skills.

## What this plugin does

Posttu brings multi-platform social media management into one workspace across connected channels including X, LinkedIn, Instagram, TikTok, YouTube, Threads, Bluesky, Facebook, Pinterest, Mastodon, Reddit, Snapchat, and Google Business Profile.

With this plugin installed and connected to your Posttu account, you can:

- **Discover and manage connected channels**: List authorized social accounts, check connection status, and target specific channels accurately.
- **Draft, schedule, and cross-post content**: Create single posts, multi-post threads, interactive polls, and bulk schedules with per-channel text and platform settings, or submit posts for team approval.
- **Audit and organize your content calendar**: Inspect chronological schedules, identify publishing gaps, reschedule posts, and categorize assets with custom workspace tags.
- **Triage your unified inbox and social listening**: Review unread comments, mentions, reviews, and direct messages; set priority, pin, or archive threads; draft replies for approval; and track brand keywords and sentiment metrics.
- **Build and run automation workflows**: Design, test, inspect, and publish multi-step workflows combining schedules, webhooks, RSS feeds, AI transformations, conditions, loops, and connected integrations.

## How to use it

1. Install the plugin and connect your Posttu workspace through the OAuth 2.1 sign-in prompt in the plugin's **Connectors** or authentication settings.
2. Start with a workspace check by asking: *"List my connected social channels and show what is scheduled for the next 7 days."*
3. Ask the assistant to draft posts, audit your calendar, triage unread inbox items, analyze listening sentiment, or build an automation workflow.
4. Review drafts and confirm before any irreversible action such as publishing immediately, sending public replies or direct messages, or deleting posts and workflows.

## Advanced MCP access

If you need platform-specific actions or data extraction beyond this plugin’s tools, you can use Posttu’s full MCP server.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[See the MCP setup guide](https://docs.posttu.com/mcp-server)

## Data and privacy

When you invoke a Posttu tool, this plugin sends only the parameters needed to fulfill your request to Posttu's authenticated API at `https://posttu.com/api/v1/mcp/public` using your authorized OAuth 2.1 session. Access is strictly limited to your authenticated workspace and the permission scopes you approve during sign-in. This plugin stores no credentials or workspace data locally.

For full details, review the [Posttu Privacy Policy](https://posttu.com/privacy) and [Terms of Service](https://posttu.com/terms).
