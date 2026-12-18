# Calendar & Tagging Tools Reference

## Content Calendar

- **`get_schedule`** (`calendar:read`):
  - `from` (ISO-8601 string, optional): Start boundary (defaults to 7 days ago).
  - `to` (ISO-8601 string, optional): End boundary (defaults to now). Always pass an explicit future `to` when inspecting upcoming posts.
  - `channelId` (string, optional): Filter to a single connected channel.
  - `limit` (number, optional): Maximum items to return.
  - `cursor` (string, optional): Pagination cursor.

## Workspace Tags

- **`list_tags`** (`tags:read`): `{ search?: string }` — List all workspace tags.
- **`create_tag`** (`tags:write`): `{ name: string, color?: string, textColor?: string }` — Create a tag with hex colors (for example `#1700CD` with `#FFFFFF`).
- **`update_tag`** (`tags:write`): `{ id: string, name?: string, color?: string, textColor?: string }` — Rename or recolor an existing tag.
- **`delete_tag`** (`tags:write`): `{ id: string }` — Permanently remove a tag (confirm with user first).
- **`tag_item`** (`tags:write`):
  - `tagId` (string, required)
  - `action` (`"add"` | `"remove"`, required)
  - `item`: `{ id: string, type: "inboxItem" | "conversation" | "post" | "workflow" | "media" }`
