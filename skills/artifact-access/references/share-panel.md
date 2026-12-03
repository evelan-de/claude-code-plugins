# The claude.ai Share panel

What the skill relies on, as seen in the English interface. claude.ai changes; when a name
here no longer matches, the skill stops (fail closed) and this file gets the new name.
**Seen** marks what a run observed, with its date; **expected** marks what comes from a
screenshot and still waits for a run to confirm it. Rely on an expected name only after the
panel snapshot shows it.

## Signed out, bot check

| What | How it shows | Status |
| --- | --- | --- |
| Bot check | title `Just a moment...`, heading "Performing security verification", checkbox "Verify you are human" | seen 2026-12-03 |
| Signed out on a public artifact | the Share button exists too; its panel shows "Copy link" and "Sign in to make a copy" instead of General access | seen 2026-12-03 |

The bot check is for the person: never click it. A fresh or headless browser gets it more
often than the signed-in profile.

## The Share button

| What | Name | Status |
| --- | --- | --- |
| Share button, artifact public | button "Share, shared with anyone who has the link" | seen 2026-12-03 |
| Share button, artifact private | starts with "Share" | expected |

Find it by role and a name containing "Share" (`find role button click --name "Share"`, a
case-insensitive substring match). Whether `find` refuses or picks one when two buttons
match is not documented, so the panel snapshot decides: only a dialog showing "General
access" lets the run go on. Wait for pages with `wait --load load` and then for the element
(`wait '[role="dialog"]'`), never `networkidle`: claude.ai keeps connections open and that
wait times out.

## The panel (signed in)

| What | Name | Status |
| --- | --- | --- |
| Panel | `[role="dialog"]`, heading "Share this artifact" | dialog seen, heading expected |
| Invite field | placeholder "Add emails separated by commas" | expected |
| People list | "People with access", the owner's row ends "(you)", "Owner" | expected |
| General access control | shows the current value: "Only you", "Anyone with the link" or "Anyone in <organization>" | expected |
| Option that restricts | "Only people invited" | expected |
| Options never to click | "Anyone with the link" ("People with the link can view, but not edit."), "Anyone in <organization>" | expected |
| German interface | "Teilen", "Allgemeiner Zugriff" | expected; the skill stops and asks for English |

The control and its menu: the menu may open outside the dialog. After clicking the control,
snapshot `-s '[role="menu"], [role="listbox"], [role="dialog"]'` to find the option, and click
it by the role that snapshot shows and its exact name.
