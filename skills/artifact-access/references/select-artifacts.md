# Selecting artifacts

How `evelan:artifact-access` reads its selection words and finds the artifacts. Uses only the
artifacts server: `list_artifacts`, `get_artifact`.

## Selection words

| Words | Means |
| --- | --- |
| `last <N>d` | changed within the last N days |
| `https://claude.ai/artifact/<id>` or a slug (UUID) | exactly these artifacts, any age |
| `title <text>` | title contains the text, case ignored; quote text with spaces |

- Links and `title` narrow the selection; without a time word they ignore age.
- A word that fits nowhere: ask. Never guess a selection.

## Access

`get_artifact` returns `read`. The skill uses the two groups, not the raw values:

| `read` | Access | Group |
| --- | --- | --- |
| `owner` | private (only you) | restricted |
| `users` | named people | restricted |
| `org` | the whole organization | open |
| `public` | anyone with the link | open |

## Steps

1. For a time word or `title` (links alone: go to 3): `list_artifacts` with `paged: true` and
   `limit: 100`, then again with `cursor` set to each `next_cursor`, the other arguments
   unchanged, until a page has none; never stop at a page because of its count. With
   `title <text>`, add `query: "<text>"` (it searches titles and descriptions), then keep
   only entries whose title contains the text. Keep entries with `"rel": "mine"` and without
   `soft_deleted`.
2. The only date is `updated_at`, the last change, not the creation. Compare it with today's
   date and say once that "last 30d" means "changed in the last 30 days".
3. Links and slugs need no full listing: `get_artifact` takes either (the id in a link is
   not the slug) and returns slug and title; then `list_artifacts` with `paged: true` and
   `query: "<title>"` must show that slug with `"rel": "mine"`. Not found, or not the
   user's own: report "not yours or not found" and leave it out.
4. `get_artifact` for each remaining entry: its `read` gives the access and the group.
5. Say how the arguments were read, in one line: "Read as: make private, changed in the
   last 2 days, yours, currently open".
6. Show one table: number, title, access, last changed (date), link, plus the columns the
   skill adds. The user may strike rows ("not 2 and 5"). An action waits for their yes; an
   audit ends here.
