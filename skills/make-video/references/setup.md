# Setup check

Run this at the start of every run. Tell the person in one plain sentence what you are
checking and what you found. Never paste the command output.

## 1. What HyperFrames needs

1. `node --version`. Missing, or older than 22: Node.js needs installing (step 2).
2. `npx hyperframes doctor --json`. It always exits 0: read `ok` and the checks. Only
   these three matter:
   - Node.js 22 or newer
   - FFmpeg and FFprobe
   - Chrome (the bundled one HyperFrames downloads for itself)

   Ignore everything else it reports (Docker, memory, disk, version notices) unless a
   render fails later. Its TTS (Kokoro) and whisper lines matter only when the person
   asks for a voice (references/voiceover.md).

## 2. Install what is missing

Ask before each install: say what it is, why the video needs it, and that it takes a few
minutes. Install only after a yes.

| Missing | Windows | Mac |
| --- | --- | --- |
| Node.js 22+ | The person downloads the LTS installer from https://nodejs.org and runs it | Same |
| FFmpeg | `winget install Gyan.FFmpeg` | `brew install ffmpeg` |
| Chrome | `npx hyperframes browser ensure` | Same |

- Mac without Homebrew (`brew` not found): ask before installing it from https://brew.sh,
  or give the person the team guide.
- Windows: FFmpeg installed while Claude is open is not on Claude's PATH until Claude
  restarts. The symptom is "ffprobe not found". Restart, don't reinstall.

## 3. Update HyperFrames and HeyGen's skills

`npx hyperframes@latest update --yes` updates the CLI and HeyGen's skills in one go
(`--yes` because Claude cannot answer its prompt).

If it says the CLI runs from an agent plugin, HeyGen's Claude plugin is installed: its
updates come through Claude's plugin manager. Don't run `hyperframes skills update` or
`skills check` in that case.

## 4. Check that HeyGen's skills are there

Look for `/hyperframes` in this session's skills. With HeyGen's plugin the names are
`/hyperframes:hyperframes`, `/hyperframes:media-use` and `/hyperframes:figma`. Use
whichever names exist, everywhere this skill says `/hyperframes`, `/media-use` or
`/figma`.

Neither exists: ask, then run `npx hyperframes skills update`. Skills load when a
session starts, so this counts as an install (step 5).

## 5. Restart after any install

If anything was installed in step 2 or 4, tell the person: "Quit Claude completely,
open it again, start a new session and ask for the video again." Then stop. Don't try to
continue in this session.

## Version rule

- Never write a HyperFrames version number down: not in this skill, not in a brief, not
  in a promise to the person. HeyGen publishes several releases a day.
- A new video uses the latest version. HyperFrames pins that version in the project's
  `package.json` scripts by itself, so a finished video always renders the same way.
- An existing video project keeps its pin. Offer
  `npx hyperframes@latest upgrade --project . --check` only when the person wants a new
  feature. This overrides `/hyperframes`' advice to upgrade a pinned project on its own.
