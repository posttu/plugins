# Posttu Workflows

Build, test, troubleshoot, and ship reliable social media automation workflows in your Posttu workspace directly from your AI assistant.

## What this plugin does

Posttu Workflows focuses specifically on Posttu's workflow automation engine so you can go from idea to tested production automation without guessing piece schemas or expression syntax:

- **Guided workflow construction**: Discovers live integration pieces, action settings, connected channels, and workspace connections before creating triggers and steps.
- **Validated expressions and flow control**: Configures `schedule`, `webhook`, `rss_new_item`, and inbox event triggers alongside AI transformations, `condition` routers, `loop` iterators, and social publishing actions with accurate `{{...}}` bindings.
- **Draft testing and run diagnostics**: Runs simulated test executions with `test_workflow`, inspects per-step inputs and outputs with `get_workflow_run_details`, and pinpoints broken expressions or missing settings before production rollout.
- **Reusable blueprints**: Includes battle-tested patterns for RSS-to-social digests, webhook release announcements, weekly AI content recaps, and inbox sentiment alerts.

## How to use it

1. Install the plugin and sign in to your Posttu workspace through the OAuth 2.1 prompt in the plugin's **Connectors** or authentication settings.
2. Describe the automation you want to build (for example: *"Build an RSS-to-social workflow in Posttu that summarizes new blog posts with AI and drafts a post for X"*), or ask to inspect a failing workflow run.
3. Review the draft graph and test-run results, then explicitly confirm when you are ready to publish the workflow to production.

## Advanced MCP access

For custom automations that also need platform-specific actions or data extraction, you can use Posttu’s full MCP server.

Add `https://posttu.com/api/v1/mcp` as a separate server in your MCP client. Sign in with OAuth or use a scoped developer API key. Grant only the permissions your integration needs. The installed plugin connection stays unchanged.

[See the MCP setup guide](https://docs.posttu.com/mcp-server)

## Data and privacy

This plugin communicates exclusively with Posttu's authenticated MCP server at `https://posttu.com/api/v1/mcp/public` using your authorized OAuth 2.1 session and granted workflow/channel scopes. It sends only the workflow definitions, test payloads, and queries you request and stores no credentials or workspace data locally.

Review the [Posttu Privacy Policy](https://posttu.com/privacy), [Terms of Service](https://posttu.com/terms), and [Workflow Automation Guide](https://docs.posttu.com/guides/building-workflows).
