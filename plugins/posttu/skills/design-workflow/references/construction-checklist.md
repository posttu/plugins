# Rule checklist

Use one row only. All three tools in a row take the same arguments. Supply `name` (1–100 characters), one `channelId`, literal `message` and the trigger field. Template expressions and extra settings are unsupported.

| Trigger | Preview | Save paused | Create active after confirmation |
| --- | --- | --- | --- |
| `keyword` in a new Instagram or Facebook comment | `preview_comment_to_dm` | `create_comment_to_dm` | `start_comment_to_dm` |
| `likes` observed within seven days of publication | `preview_auto_plug` | `create_auto_plug` | `start_auto_plug` |
| `minutes` after a new post is published | `preview_delayed_comment` | `create_delayed_comment` | `start_delayed_comment` |

- A keyword matches a case-insensitive substring of up to 80 characters. The reply is a private message of up to 1,000 characters, once per commenter per post. There is no public reply.
- Public comments allow 280 characters, once per matching post. Use an integer threshold of at least one like or a delay of 1–720 minutes. Check the tool’s supported networks and use the shorter platform limit where applicable.
- Each rule covers a single channel. For a particular post or a group of channels, ask the user to configure that scope in Posttu. Do not silently expand the audience.
- Check tool discovery. Channel access and workflow read permission enable previews. Saving requires workflow write permission and channel access. Starting also requires inbox write permission. If unavailable, describe the missing access.
