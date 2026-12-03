---
name: artifact-access
description: Lists which of your claude.ai artifacts are public, makes them private again (General access "Only people invited") and invites named people, by clicking through the Share panel with agent-browser and proving each change against the artifacts server. Use when the user wants public or org-shared artifacts closed, for example because they show client names, or wants an artifact shared with a colleague. Triggers on "which of my artifacts are public", "make my artifacts private", "unshare my artifacts", "share this artifact with", "artifacts privat machen", "Freigabe der Artefakte zurücknehmen", "Artefakt teilen mit", "/artifact-access".
argument-hint: "[audit | private | invite <names> | logout] [last <N>d | <links> | title <text>]"
---

# Artifact access: audit, make private, invite

**Input:** `$ARGUMENTS`.

The artifacts server (the `claude-artifacts` MCP tools) reports who can see an artifact but
has no tool to change it. This skill changes it the way a person would, in the Share panel of
claude.ai, and accepts a change only when the server reports it afterwards. Deleting needs no
browser: that is `evelan:artifact-cleanup`.

## Arguments

| Action | Does |
| --- | --- |
| `audit` (also: no action) | lists the open artifacts (public or org-shared); changes nothing |
| `private` | General access to "Only people invited", for selected artifacts that are open |
| `invite <names>` | invites people by name or email; with `private` in the same call, closes access first |
| `logout` | closes the browser and deletes the saved claude.ai login; no selection |

Which artifacts: `last <N>d` (default `last 30d`), links, or `title <text>`, as in
`references/select-artifacts.md`. Examples: `private last 2d`, `private invite butch <link>`,
`audit title PAUL-31`.

## Before the first use

- `agent-browser` installed (`npm i -g agent-browser`, then `agent-browser install`), the
  same tool `evelan:autopilot` uses for browser checks.
- The session has the `claude-artifacts` tools (`list_artifacts`, `get_artifact`).
- claude.ai in English (Settings, Language): the names in `references/share-panel.md` are the
  English ones.
- Tell the user once: claude.ai's terms limit scripted use of the website; this runs in their
  own account, at their choice.

## Rules that protect the data

- **Never read an artifact's content.** No plain `snapshot` of the page, no `get text body`,
  no screenshot, no `read_artifact`. Snapshots are scoped to the Share panel or its menu.
  Artifacts may hold client data.
- **Only `https://claude.ai/artifact/<id>` URLs** from `get_artifact`, plus the login page.
  Never open chats, projects or settings.
- **A bot check is for the person.** Title `Just a moment...` or "Performing security
  verification": ask the user to complete it in the browser window, wait for their word.
  Never click it.
- **The login stays in its folder.** `~/.claude/artifact-access/profile` holds the user's
  claude.ai session: never read, print, copy or commit anything from it. The browser window
  is for this skill only; ask the user not to browse elsewhere in it.
- **Never widen access.** Never click "Anyone with the link" or "Anyone in <organization>".
  The only General access option this skill selects is "Only people invited", by its exact
  name.
- **Invite only confirmed addresses.** An email comes from `~/.claude/artifact-access/people.json`
  or from the user's own words. Never from Jira (it hides emails), git history, a guess like
  `firstname@company`, or an artifact.
- **Fail closed.** An element missing, named differently, or found twice in a snapshot: leave
  that artifact, report it as not changed with the reason, go on with the next. Never guess.
- **The server decides.** Private means `get_artifact` reports the artifact as restricted
  (`owner`, or `users` when people are invited). Invited means `users` and the person listed
  in the panel.
- **Close the browser when the run ends**, also when it stops early (bot check not cleared,
  no sign-in, the user stops it): `agent-browser --session artifact-access close`.

## Logout

Action `logout`: `agent-browser --session artifact-access close`, then
`rm -rf "$HOME/.claude/artifact-access/profile"` (that exact path). Say the saved login is
gone, then stop. No selection, no browser opened.

## 1. Select

Follow `references/select-artifacts.md`; add a column "will change" to the table.

- `audit`: list the open ones, then stop.
- `private`: targets are the open ones; restricted ones are listed and left alone.
- `invite`: resolve every entry first. An entry with `@` is an email, used as given; offer
  to save it under a name. Any other entry is a name looked up in `people.json` (a name to
  email map, case ignored: `{"Butch": "butch@example.com"}`); an unknown name: ask for the
  email and offer to save it (create the file with mode 600). A target still open without
  `private` in the call: say inviting does not close the link and ask whether to add
  `private`.

Wait for the yes.

## 2. Open the browser

Each Bash call starts a fresh shell: write every command out in full. The first command
launches the browser with the profile in a visible window; later commands name only the
session, which keeps those settings.

```
mkdir -p -m 700 "$HOME/.claude/artifact-access"
agent-browser --session artifact-access --profile "$HOME/.claude/artifact-access/profile" --headed open <first target url>
```

## Read the panel (used by steps 3 and 4)

P1. `agent-browser --session artifact-access open <url>`, then
`agent-browser --session artifact-access wait --load load`, then
`agent-browser --session artifact-access get title`. `Just a moment...`: bot check, see the
rules, then P1 again.

P2. `agent-browser --session artifact-access find role button click --name "Share"`, then
`agent-browser --session artifact-access wait '[role="dialog"]'`.

P3. `agent-browser --session artifact-access --content-boundaries snapshot -i -s '[role="dialog"]'`,
and decide by what it shows (names in `references/share-panel.md`):

- "General access": signed in. Read the General access value and the "People with access"
  list.
- "Sign in to make a copy": signed out. `agent-browser --session artifact-access press Escape`,
  `agent-browser --session artifact-access open https://claude.ai/login`, ask the user to sign
  in in the window (an email code works; Google sign-in may refuse an automated browser),
  wait for their word, then P1 again.
- German labels ("Teilen", "Allgemeiner Zugriff"): ask the user to switch claude.ai to
  English, close the browser, stop the run.
- No dialog, or none of these: this artifact is not changed.

P4, the check after a change: `agent-browser --session artifact-access press Escape`,
`agent-browser --session artifact-access reload`,
`agent-browser --session artifact-access wait --load load`, then P2 and P3.

## 3. Make private (per target)

1. `get_artifact <slug>` again, right before the browser: restricted by now, report "already
   restricted" and go to the next. Keep `read` as the state before.
2. Read the panel (P1 to P3). General access already shows "Only you" or "Only people
   invited": the panel and the server disagree; report it, change nothing.
3. `agent-browser --session artifact-access click @<ref of the General access control>` (a ref
   from the snapshot just taken), then
   `agent-browser --session artifact-access --content-boundaries snapshot -i -s '[role="menu"], [role="listbox"], [role="dialog"]'`,
   then `agent-browser --session artifact-access find role <role it shows> click --name "Only people invited" --exact`.
   No such option: `agent-browser --session artifact-access press Escape`, not changed. A
   confirmation appears: snapshot it the same way, confirm only if it restricts access.
4. P4: General access must show "Only you" or "Only people invited". Record it.
5. `get_artifact <slug>`: `read` must be restricted.

Private only when 4 and 5 both pass; anything else is **not changed**, with the reason.

## 4. Invite (per target, after 3 when both were asked)

1. Show "artifact, name, email" for this target and wait for the yes. Inviting may email the
   person a notice.
2. Read the panel (P1 to P3).
3. `agent-browser --session artifact-access find placeholder "Add emails separated by commas" fill "<email>, <email>"`,
   snapshot the panel again (P3), and find the send button: a button the fill made appear or
   enabled, named exactly "Invite", "Send" or "Share", and only one such. Click it by that
   ref. Anything else (no such button, two of them, only the General access control or
   "Copy link"): `agent-browser --session artifact-access press Escape`, not invited, and say
   which names the snapshot showed. Leave the permission at its default (view). New names
   seen: record them in `references/share-panel.md`.
4. P4: under "People with access" each invited email must be listed.
5. `get_artifact <slug>`: `read` must be `users`.

Invited only when 4 and 5 both pass.

## 5. Report and close

1. `agent-browser --session artifact-access close`.
2. One table: title, access before, server `read` after, panel after, people invited, link.
   Failures first, each with its reason and the way to fix it by hand (Share, General access,
   Only people invited). Making an artifact private stops new visits; anyone who already
   opened it may have kept a copy.
3. Ask whether to keep the login for the next run. No: as in Logout.
