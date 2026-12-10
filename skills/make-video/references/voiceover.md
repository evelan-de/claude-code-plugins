# Voiceover

**Never add a voice unless the person asks for one.**

When they do, there are two providers. If the person didn't say which, ask.

| | Local Kokoro (default) | Gemini (option) |
| --- | --- | --- |
| Where it runs | On the person's computer, through HyperFrames' own `npx hyperframes tts`; nothing leaves it | Google's cloud |
| Cost | Free | Free tier, then a few cents per video (see below) |
| Voice | Kokoro 82M, voice "Heart" (`af_heart`, American English, female) | `gemini-3.8-flash-tts`, voice "Kore" (what we tested) |
| Languages | English US/UK, Spanish, French, Hindi, Italian, Brazilian Portuguese, Japanese, Chinese. **No German.** | 100+ languages, German included |
| Needs | Python with two packages and about 1.2 GB of models, once (setup below) | A Gemini API key |

- Default to local Kokoro: local first. This overrides `/media-use`'s advice to try a
  HeyGen sign-in before the local voice; the local voice needs no sign-in.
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
- Transcribe every take to catch swallowed words: `npx hyperframes transcribe <file> --json`.
  Transcripts write numbers as digits ("1147") and split contractions ("studio is"):
  compare the words, not the formatting. Record any wrong line again.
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
- **German or any other non-English transcription:** Parakeet (below) detects the language
  itself and covers German. Only if Whisper is used instead: `--model small --language de`,
  because Whisper's default `small.en` silently translates German into English.

## Local Kokoro (checked 10 Dec 2026)

### Setup, only when the person asks for a voice

Run `npx hyperframes doctor` and `npx hyperframes models list`. Ask before each install.

1. **The voice.** Doctor's "TTS (Kokoro)" line says "Kokoro deps installed" when it is
   ready. Otherwise:
   - Python 3.8 or newer: `py --version` on Windows, `python3 --version` on a Mac.
     Missing: on Windows the person installs it from https://www.python.org/downloads/;
     on a Mac, `brew install python`. A new Python means quitting and reopening Claude
     (setup.md step 5).
   - The two packages, about 200 MB: `py -m pip install kokoro-onnx soundfile` on
     Windows, `python3 -m pip install kokoro-onnx soundfile` on a Mac. No restart needed.
   - Mac only, if pip refuses with "externally-managed-environment": run
     `python3 -m venv ~/.hyperframes-kokoro`, then
     `~/.hyperframes-kokoro/bin/pip install kokoro-onnx soundfile`, add
     `export HYPERFRAMES_PYTHON=~/.hyperframes-kokoro/bin/python` to `~/.zshrc`, and
     reopen Claude. (Not yet tried on a Mac.)
2. **Checking takes.** `models list` shows `parakeet` as installed. Otherwise run
   `npx hyperframes models install parakeet` (about 640 MB). Don't set up Whisper on
   Windows: it needs Visual Studio build tools.

The Kokoro model itself (about 340 MB) downloads on the first line by itself. That line
takes about half a minute; later lines take a few seconds.

### Recording

1. One file per line:
   `npx hyperframes tts "<line>" --voice af_heart -o assets/vo/raw/<nn>-<name>.wav --json`.
   The JSON gives `durationSeconds` for the anchor check.
2. A line that sounds rushed: rewrite it first; `--speed 0.95` only as a last step.
3. Transcribe each take and compare the words.
4. Claude can't hear the takes. Give the person the file paths to listen to, or let them
   listen in the preview.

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
  out of free-tier scripts, or use the local voice.
