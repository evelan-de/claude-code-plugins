# Fixes

| When this happens | Do this |
| --- | --- |
| Typing /hyperframes shows nothing | Skills load at session start. Quit and reopen Claude and start a new session. Still missing: `npx hyperframes skills check`. With HeyGen's plugin the name is `/hyperframes:hyperframes`. |
| "ffprobe not found" or "FFmpeg not found" | FFmpeg was installed after Claude started. Quit Claude completely and reopen it. |
| "The kokoro-onnx package is not installed" | `py -m pip install kokoro-onnx soundfile` (Mac: `python3 -m pip install ...`). No Python at all: install it first and reopen Claude (references/voiceover.md). |
| pip says "externally-managed-environment" (Mac) | Install into its own environment and point `HYPERFRAMES_PYTHON` at it, as references/voiceover.md says. |
| Transcribe says "whisper_unavailable" | `npx hyperframes models install parakeet`, then transcribe again. |
| Gemini says the key is missing or invalid | Check `GEMINI_API_KEY` is set (without printing it), then reopen Claude. Make a new key in AI Studio if needed. |
| Gemini says quota exceeded | The free tier's daily cap is used up. Wait until tomorrow, use the local voice, or link billing (a few cents per video). |
| German voiceover sounds English | Kokoro has no German. Use Gemini with `"lang": "de"`. |
| The voice sounds rushed or robotic | Shorter sentences, a comma where you'd breathe, numbers as words. Record that line again. |
| The preview link stopped working | "Start the HyperFrames preview again and give me the link." |
| Saving the MP4 fails | Run `npx hyperframes doctor` and fix what it reports. |

Still stuck on a setup step: give the person the team guide with screenshots,
https://claude.ai/artifact/QaZQNtZ6qMoAqXeDzVDXVJ (Evelan members only).
