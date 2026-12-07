# Voiceover

**Never add a voice unless the person asks for one.**

When they do, there are two providers. If the person didn't say which, ask.

| | Voicebox (default) | Gemini (option) |
| --- | --- | --- |
| Where it runs | Locally on the person's computer; nothing leaves it | Google's cloud |
| Cost | Free | Free tier, then a few cents per video (see below) |
| Voice | Kokoro 82M, profile "Heart" (`af_heart`, American English, female) | `gemini-3.8-flash-tts`, voice "Kore" (what we tested) |
| Languages | Kokoro: English US/UK, Spanish, French, Hindi, Italian, Brazilian Portuguese, Japanese, Chinese. **No German.** | 100+ languages, German included |
| Needs | The Voicebox app installed, open and connected | A Gemini API key |

- Default to Voicebox: local first.
- Recommend Gemini when the person wants German or another language Kokoro lacks, or a
  more natural read. In our test of three voices for the showreel, the team rated
  Gemini the most natural, Kokoro "Heart" second and Qwen CustomVoice "Ryan" last (too
  casual).
- Never switch provider without asking. If the chosen one fails, say what failed and
  ask.

## Writing for any voice

- One short line per scene. Each line ends before the next scene starts.
- Numbers as words: "Eleven forty-seven", not "23:47". A comma where you'd breathe.
- Don't repeat on screen, word for word, what the voice says.
- Transcribe every take to catch swallowed words. Record any wrong line again.
- Level the finished track to -16 LUFS: two-pass ffmpeg
  `loudnorm=I=-16:TP=-1.5:LRA=11`.
- Time the picture to the voice. Give each line a fixed start time (an anchor). The
  build fails if a line runs past the next anchor minus 0.15 s: shorten that line and
  record it again; don't squeeze the picture.
- The showreel's six lines, as an example of length:
  - 0:00 Eleven forty-seven. The studio's closed. Lena has a question.
  - 0:05 Jexity Chat answers from your website, and shows the source.
  - 0:10 Need a person? One tap, and it's handed over.
  - 0:15 By morning, it's in one inbox, already summed up.
  - 0:20 Your team replies, and Lena's booked for Saturday.
  - 0:25 Jexity Chat. A person when it counts.
- **German or any other non-English transcription:**
  `npx hyperframes transcribe <file> --model small --language de`. The default
  `small.en` model silently translates German into English.

## Voicebox (checked 7 Dec 2026, Voicebox 0.6)

Before recording, find out which of these four cases it is. Say which one in plain words
and fix only that one.

1. **Not installed.** Sign: the person has no Voicebox app (ask), and Claude Code lists
   no voicebox MCP server at all. Download from https://voicebox.sh (Windows: the MSI installer;
   Mac: the DMG for Apple Silicon or Intel), install it and open it. Then Models (box
   icon) → Kokoro 82M. It shows a tick or "Loaded" when ready; otherwise download it
   (about 330 MB).
2. **Installed but closed.**
   - Signs: no `voicebox_*` tools in the session, and Claude Code lists the voicebox MCP
     server as failed with `ECONNREFUSED`. `curl -s http://127.0.0.1:17493/health`
     (or any other HTTP GET of that address) answers only while the app is open.
   - Fix: ask the person to open Voicebox, then start a new session (in the terminal
     CLI, reconnecting it in `/mcp` also works).
3. **Open but not connected to Claude.**
   - Sign: health answers, but there are no `voicebox_*` tools.
   - Fix: ask, then run
     `claude mcp add --transport http --scope user voicebox http://127.0.0.1:17493/mcp --header "X-Voicebox-Client-Id: claude-code"`,
     then start a new session. Voicebox's own Settings → MCP → "Claude Code one-liner"
     connects only the current folder; `--scope user` connects all projects.
4. **No "Heart" voice.**
   - Sign: `voicebox_list_profiles` has no profile named exactly Heart.
   - Fix, in the app: Voices (microphone icon) → New Voice → the Built-in voice tab →
     Engine: Kokoro 82M → click Heart → Name: Heart → Create Profile.

Cases 2 and 3 need a new session: say so and stop, don't record.

How we made the takes:

1. `voicebox_speak({ text, profile: "Heart", language: "en" })`. It plays aloud and
   returns a generation id.
2. Poll `http://127.0.0.1:17493/generate/{id}/status` until it is done.
3. Download the WAV from `http://127.0.0.1:17493/audio/{id}` into `assets/vo/raw/`.
4. Check each take with `voicebox_transcribe`.

Voicebox must stay open while Claude records. For German, Voicebox has Qwen3-TTS and
Chatterbox Multilingual, but both copy a voice from a 10 to 30 s recording, which needs
that person's OK. That is untested; for German, offer Gemini.

## Gemini (checked 7 Dec 2026)

Use `/media-use`'s Gemini route; don't write API code of our own. It takes a request
file with `"provider": "gemini"`, `"tts_model": "gemini-3.8-flash-tts"`,
`"voice": "Kore"`, `"lang": "en"` (or `"de"`) and a `style` line, for example "Warm,
clear, conversational. Leave a short pause between sentences."
`gemini-3.8-flash-lite-tts` is the cheaper, faster option with the same request shape.

### The key

`/media-use` reads `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) from the environment, or from
the first `.env` it finds in the project folder or up to four folders above it.

**The key never goes into the chat, a prompt, a request file or a composition.** Check
that it exists without printing it:

```bash
[ -n "$GEMINI_API_KEY$GOOGLE_API_KEY" ] && echo set || echo missing
grep -qE '^(export )?(GEMINI|GOOGLE)_API_KEY=.' .env 2>/dev/null && echo "set in .env"
```

Missing: walk the person through it.

1. Sign in at https://aistudio.google.com/api-keys with a Google account and create a
   key. That starts a free-tier project; no card needed.
2. Save it as a user environment variable named `GEMINI_API_KEY`:
   - Windows: Start → "Edit environment variables for your account" → New.
   - Mac: add `export GEMINI_API_KEY=...` to `~/.zshrc` in a text editor.

   Second option: the person writes a line `GEMINI_API_KEY=...` into the project's
   `.env` themselves (Claude never writes the key). Only when
   `git check-ignore -q .env` succeeds; otherwise add `.env` to `.gitignore` first.
3. Quit and reopen Claude (not needed for the `.env` option).

### Cost and limits

From https://aistudio.google.com/docs/pricing and /docs/rate-limits:

- Both TTS models are **free of charge on the free tier** (standard requests; Batch and
  Flex are not free).
- The daily request cap per project is shown on AI Studio's rate-limit page, not in the
  docs. A 30-second video with retakes is about 10 to 20 requests.
- On a paid project (billing linked), `gemini-3.8-flash-tts` costs about $0.00225 per
  10 s of audio until 31 Dec 2026 and $0.0045 from 1 Jan 2027. Flash-Lite is $0.0015,
  then $0.003. A 30-second video with retakes (about 2 minutes of audio) costs a few
  cents.

### Privacy: say this before the first Gemini call

From https://aistudio.google.com/docs/terms:

- On the free tier, Google may use what is sent to improve its products, and human
  reviewers may read it, so don't send confidential or personal information.
- **Exception:** for people in the EEA, Switzerland or the UK, the paid-tier data terms
  apply to the free quota too, so it is not used that way. That covers Evelan in
  Germany.
- Teammates working from outside the EEA should still keep unreleased product details
  out of free-tier scripts, or use Voicebox.
