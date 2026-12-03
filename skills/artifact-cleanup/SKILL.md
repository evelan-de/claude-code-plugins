---
name: artifact-cleanup
description: Deletes your own old or unwanted claude.ai artifacts through the artifacts server, without a browser, after showing the list and getting a yes. Use when the user wants old artifacts removed, for example old evidence pages that show client names. Triggers on "delete my old artifacts", "clean up my artifacts", "remove these artifacts", "alte Artefakte löschen", "Artefakte aufräumen", "/artifact-cleanup".
argument-hint: "[older than <N>d | <links> | title <text>] [include pinned]"
---

# Artifact cleanup: delete artifacts

**Input:** `$ARGUMENTS`.

Deletes with the artifacts server's `delete_artifact` (the `claude-artifacts` MCP tools). No
browser, no login. A delete is permanent: every version and file goes, and the link stops
working for everyone it was shared with. There is no restore. To close access and keep the
artifact, use `evelan:artifact-access` instead.

## Arguments

Which artifacts: `older than <N>d`, links, or `title <text>`; `include pinned` keeps pinned
ones, which are skipped otherwise unless named by their link. The words are read as in
`${CLAUDE_PLUGIN_ROOT}/skills/artifact-access/references/select-artifacts.md`. Examples:
`older than 60d`, `title "Trigger.dev"`, `<link> <link>`.

No argument: list the artifacts not changed for 30 days and stop, without asking to delete.
Say how to delete them: run again with `older than 30d`, or with the links of the rows to go.

## Rules

- **Only the user's own artifacts**, and only the ones in the table the user said yes to.
- **Never read an artifact's content**, and keep no copy: no `read_artifact`, no backup
  file. A copy would put client data on disk.
- **The client's question is the user's.** The client asks the user to confirm each
  `delete_artifact` call. A refusal there keeps that artifact: report it as kept, never retry
  or work around it.
- **The server decides.** Deleted means the artifact is gone from `list_artifacts` or listed
  with `soft_deleted: true` afterwards.

## 1. Select

Follow the selection steps in
`${CLAUDE_PLUGIN_ROOT}/skills/artifact-access/references/select-artifacts.md`; they drop
pinned artifacts unless `include pinned` was given or the artifact was named by its link.
Add a column "note": for restricted artifacts with access `users`, and for open ones, the
note is "shared: links to it in Jira, pull requests or chats stop working". Say that a
delete cannot be undone, then wait for the yes. Nothing is deleted before it.

## 2. Delete

For each confirmed row, one at a time: `delete_artifact` with its `slug` and its title exactly
as `get_artifact` gave it (the server refuses a call whose title does not match).

## 3. Check and report

1. `list_artifacts` again (with `query: "<title>"` per deleted artifact, or the same listing as
   in step 1): each deleted slug must be absent or carry `soft_deleted: true`.
2. One table: title, access before, result (deleted, kept by the user, failed with the
   error), link. Failures and kept ones first.
