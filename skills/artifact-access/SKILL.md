---
name: artifact-access
description: Lists which of your claude.ai artifacts are public, guides you through making them private again (General access "Only people invited") and inviting named people in your own browser, and proves each result against the artifacts server. Use when the user wants public or org-shared artifacts closed, for example because they show client names, or wants an artifact shared with a colleague. Triggers on "which of my artifacts are public", "make my artifacts private", "unshare my artifacts", "share this artifact with", "artifacts privat machen", "Freigabe der Artefakte zurücknehmen", "Artefakt teilen mit", "/artifact-access".
argument-hint: "[audit | private | invite <names>] [last <N>d | <links> | title <text>]"
---

# Artifact access: audit, make private, invite

**Input:** `$ARGUMENTS`.

The artifacts server (the `claude-artifacts` MCP tools) reports who can see an artifact but
has no tool to change it. The change is three clicks in the Share panel of claude.ai, made by
the user in their own browser. This skill finds every artifact that needs it, tells the user
exactly what to click, and counts an artifact as done only when the server reports it.
To browse every artifact with its access, or to delete one, point the user to Claude Code's
built-in Artifacts panel (`/artifacts`; `d` deletes the selected artifact).

Why not click for the user: claude.ai's bot check stops browsers a tool controls (seen
2026-12-03: the Cloudflare check never completed), and its terms limit scripted use. Never
try to get past the check.

## Arguments

| Action | Does |
| --- | --- |
| `audit` (also: no action) | lists the open artifacts (public or org-shared); changes nothing |
| `private` | guides General access to "Only people invited", for selected artifacts that are open |
| `invite <names>` | guides inviting people by name or email; with `private` in the same call, closes access first |

Which artifacts: `last <N>d` (default `last 30d`), links, or `title <text>`, as in
`references/select-artifacts.md`. Examples: `private last 2d`, `private invite butch <link>`,
`audit title PAUL-31`.

## Rules that protect the data

- **Never read an artifact's content**: no `read_artifact`. Artifacts may hold client data.
- **Never point to a wider option.** The instructions name only "Only people invited";
  never "Anyone with the link" or "Anyone in <organization>".
- **Invite only confirmed addresses.** An email comes from `~/.claude/artifact-access/people.json`,
  from the user's own words, or from a Jira profile that shows it, confirmed by the user.
  Never from git history, a guess like `firstname@company`, or an artifact.
- **The server decides.** An artifact is private only when `get_artifact` reports it as
  restricted (`owner`, or `users` when people are invited), never on the user's "done"
  alone. Invited means `users` and the user confirming each person is listed.

## 1. Select

Follow `references/select-artifacts.md`; add a column "to do" to the table.

- `audit`: list the open ones, then stop.
- `private`: targets are the open ones; restricted ones are listed and left alone.
- `invite`: resolve every entry first. An entry with `@` is an email, used as given; offer
  to save it under a name. Any other entry is a name looked up in `people.json` (a name to
  email map, case ignored: `{"Butch": "butch@example.com"}`). Not there and the Atlassian
  tools are connected: `getPeopleInfo` with the name. Its `email` is often `null` (the
  person's profile hides it); a shown one is a candidate: ask the user to confirm it is the
  address the person signs in to claude.ai with. Still none: ask the user. Offer to save a
  confirmed email (create the file with mode 600). The owner's own email: leave it out, the
  owner already has access. A target still open without
  `private` in the call: say inviting does not close the link and ask whether to add
  `private`.

Wait for the yes.

## 2. Make private, guided

1. Show the click path once: open the link, **Share** (top right), **General access**,
   choose **Only people invited**. The panel then shows "Only you" for an artifact nobody is
   invited to.
2. Show the targets as a numbered checklist, one link per line. The user works through them
   in their own browser and says "done", for all or for some numbers.
3. `get_artifact` for every artifact the user called done. Restricted: checked off. Still
   `public` or `org`: say so with its link and keep it on the list.
4. Repeat 2 and 3 with what is left until the list is empty or the user stops.

## 3. Invite, guided (after 2 when both were asked)

1. Per target, show the artifact and the people with their emails, comma-separated, ready to
   paste. Inviting may email each person a notice.
2. Click path: open the link, **Share**, paste into **Add emails separated by commas**, send.
   Leave the permission at its default (view).
3. When the user says "done": `get_artifact` must report `users`. The server does not say who
   is invited: ask the user to confirm each person appears under **People with access**.
   Not `users`, or someone missing: say what is missing and keep the target open.

## 4. Report

One table: title, access before, server `read` after, people invited (confirmed by the
user), link. Not done first, each with its link and what is left to click. Making an artifact
private stops new visits; anyone who already opened it may have kept a copy.
