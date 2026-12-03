# Selecting artifacts

Shared by `evelan:artifact-access` and `evelan:artifact-cleanup`, so both read the same words
the same way. Uses only the artifacts server: `list_artifacts`, `get_artifact`. Each skill
states its own default.

## Selection words

| Words | Means | Used by |
| --- | --- | --- |
| `last <N>d` | changed within the last N days | artifact-access |
| `older than <N>d` | not changed for N days or more | artifact-cleanup |
| `https://claude.ai/artifact/<id>` or a slug (UUID) | exactly these artifacts, any age | both |
| `title <text>` | title contains the text, case ignored; quote text with spaces | both |
| `include pinned` | keep pinned artifacts in the selection | artifact-cleanup |

- Links and `title` narrow the selection; without a time word they ignore age.
- `last` in artifact-cleanup or `older than` in artifact-access: ask which was meant. The two
  point in opposite directions; a mix-up would act on the wrong end of the list.
- A word that fits nowhere: ask. Never guess a selection.

## Access

`get_artifact` returns `read`. Both skills use the two groups, not the raw values:

| `read` | Access | Group |
| --- | --- | --- |
| `owner` | private (only you) | restricted |
| `users` | named people | restricted |
| `org` | the whole organization | open |
| `public` | anyone with the link | open |

## Steps

1. For a time word or `title` (links alone: go to 4): `list_artifacts` with `paged: true` and
   `limit: 100`, then again with `cursor` set to each
   `next_cursor`, the other arguments unchanged, until a page has none; never stop at a page
   because of its count. With `title <text>`, add
   `query: "<text>"` (it searches titles and descriptions), then keep only entries whose title
   contains the text. Keep entries with `"rel": "mine"` and without `soft_deleted`.
2. Pinned entries carry `pinned: true`. artifact-cleanup drops them here, unless
   `include pinned` was given or the artifact was named by its link or slug.
3. The only date is `updated_at`, the last change, not the creation. Compare it with today's
   date and say once that "older than" means "not changed for".
4. Links and slugs need no full listing: `get_artifact` takes either (the id in a link is
   not the slug) and returns slug and title; then `list_artifacts` with `paged: true` and
   `query: "<title>"` must show that slug with `"rel": "mine"`. Not found, or not the
   user's own: report "not yours or not found" and leave it out.
5. `get_artifact` for each remaining entry: its `read` gives the access and the group.
6. Say how the arguments were read, in one line: "Read as: make private, changed in the
   last 2 days, yours, currently open".
7. Show one table: number, title, access, last changed (date), link, plus the columns the
   skill adds. The user may strike rows ("not 2 and 5"). An action waits for their yes; an
   audit or a list-only run ends here.
