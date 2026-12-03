---
name: make-artifacts-private
description: Makes your public claude.ai web artifacts private in bulk. Takes a number of days, finds every artifact of yours that is public and has not changed in that many days, confirms the list, then sets each one to "Only people invited" in your own Chrome through Claude in Chrome, and counts it done only when the artifacts server reports it private. Use when the user wants old public artifacts unshared without clicking through each one. Triggers on "make my public artifacts private", "make artifacts older than 10 days private", "unshare my old artifacts", "alte Artefakte privat machen", "öffentliche Artefakte älter als 10 Tage privat machen", "/make-artifacts-private".
argument-hint: "<days>   (make private your public artifacts not changed for that many days, 0 = any age)"
---

# Make public artifacts private

**Input:** `$ARGUMENTS`, a whole number of days `N`. Example: `/evelan:make-artifacts-private 10`.

The artifacts server (the `claude-artifacts` MCP tools) reports who can see an artifact but
has no tool to change it. The change is made in claude.ai's Share panel. This skill clicks
through that panel in the user's own Chrome with Claude in Chrome (`mcp__claude-in-chrome__*`),
which runs with the user's own sign-in; no bot check appeared there (checked 2026-12-03).
A browser a tool starts on its own (agent-browser, Playwright, Chrome for Testing) is stopped
by claude.ai's Cloudflare check: never use one, and never try to get past a bot check.

## Rules

- **Only public, only yours.** Targets have `"rel": "mine"` and `read: "public"`. Org-shared
  (`org`) and invited-only (`users`) artifacts are left alone. Docs are left out.
- **Never read an artifact's content**: no `read_artifact`. Artifacts may hold client data.
- **Only "Only people invited".** In the Share panel never choose "Anyone with the link" or an
  organization option, and never touch the email field, Export, Delete, or anything outside
  the panel.
- **The server decides.** An artifact is done only when `get_artifact` reports `owner` (or
  `users`, when people were invited before) after the clicks. Never on a screenshot alone.
- **Nothing changes before the user's yes** to the list in step 2.

## 1. Read the number

`N` is a whole number, 0 or more; `10`, `10d`, `10 days` and `10 Tage` all mean 10. Started
from the user's own words instead of the slash command ("make my artifacts older than 10 days
private"), take it from those words. `0` means every public artifact, whatever its age.

`N` missing, or anything that is not a number of days: change nothing and answer with the
usage, then wait:

```
/evelan:make-artifacts-private <days>

  <days>  make private your public artifacts not changed for more than this many days (0 = any age)

  /evelan:make-artifacts-private 10
```

## 2. Find the candidates

1. `list_artifacts` with `paged: true` and `limit: 100`, then again with `cursor` set to each
   `next_cursor` and the other arguments unchanged, until a page has none. Never stop at a
   page because of its count.
2. Keep entries with `"rel": "mine"` and without `soft_deleted`. Leave out Docs
   (`type_title: "Docs"`, or a `kind` that names a Doc) and count them: a Doc has its own
   share panel. Web pages (`kind: "web page, not a Doc"`) and artifacts made from another
   type (a `type_title` such as "Design") stay.
3. Keep entries whose `updated_at` lies more than `N` days before now (`date -u`).
4. `get_artifact` for each one left; keep those with `read: "public"`.
5. Say once: the server has no creation date. `updated_at` is the last change of any kind,
   a sharing change included, so "older than N days" means "not changed in the last N days".
6. Show a table: number, title, last changed (date), link. None: say so and stop.
7. The user may strike rows ("not 2 and 5"). Wait for the yes.

## 3. Connect the browser

1. No `mcp__claude-in-chrome__*` tools, not even deferred ones (check with ToolSearch): Claude
   in Chrome is not connected to this session. Tell the user to install the Claude in Chrome
   extension, sign in to claude.ai in that Chrome, quit Claude Code and start it again with
   `claude --chrome --continue`. `/chrome` in a running session may not bring the tools in
   (seen 2026-12-03). It does not work when Claude Code signs in with an API key. The user
   cannot or does not want to: offer the guided way (section 6).
2. Load in one ToolSearch call: `tabs_context_mcp`, `tabs_create_mcp`, `tabs_close_mcp`,
   `navigate`, `find`, `computer`, `browser_batch`, `select_browser`, `switch_browser`.
3. `tabs_context_mcp` with `createIfEmpty: true`. Several browsers connected: follow the
   tool's answer (ask which one, then `select_browser`). Work only in a tab of the session's
   own group, never in the user's tabs.
4. The extension asks for permission on claude.ai: tell the user and wait for it.

## 4. Make each one private

One confirmed artifact at a time:

1. `navigate` the tab to the artifact's link.
2. `find` the Share button in the page header. Its name starts with "Share": "Share, shared
   with anyone who has the link" while public, "Share, private" once private. Click it by
   `ref`.
3. `find` the "General access" combobox in the share dialog (web pages and Designs alike).
   For a public artifact it shows "Anyone with the link". Click it by `ref`.
4. `find` the option "Only people invited". Click it by `ref`.
5. `screenshot`: General access now shows "Only you" and the footer "Only you can open this
   link" (nobody invited), or "Only people invited" when people were invited before.
6. `get_artifact`: `owner` or `users` means done. Still `public`: once more from 1. Still
   `public` then: mark it failed and go on.

Refs change with every page load: `find` before each click, never click by coordinates from
an earlier screenshot. `browser_batch` may combine steps that need no earlier result (for
example `navigate` with the first `find`).

Stop the whole run, go on with no further artifact, and report, when a bot check or a
sign-in page appears, when Share or General access cannot be found on two artifacts in a row
(the panel has changed), when the extension stops responding, or when a browser dialog
appears. Never repeat a failing click more than twice. Close the tabs you created at the end.

## 5. Report

One table: title, access before (`public`), server `read` after, link. Failed and skipped
ones first, each with what happened and its link. Then say that each changed artifact now
shows today as its last change, and that making an artifact private stops new visits, while
anyone who opened it before may have kept a copy.

## 6. Guided way, without Claude in Chrome

1. Show the click path once: open the link, **Share** (top right), **General access**, choose
   **Only people invited**. The panel then shows "Only you".
2. Show the confirmed artifacts as a numbered checklist, one link per line. The user clicks
   in their own browser and says "done", for all or for some numbers.
3. `get_artifact` for each artifact called done: `owner` or `users` checks it off; still
   `public` stays on the list with its link.
4. Repeat 2 and 3 until the list is empty or the user stops, then report as in section 5.
