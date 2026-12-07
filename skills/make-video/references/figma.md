# Figma

Only when the person gives a Figma link.

- Use `/figma`. If it is missing and HeyGen's skills are standalone, run
  `npx hyperframes skills update figma`, then the person restarts Claude (skills load at
  session start). With HeyGen's plugin it is `/hyperframes:figma` and already bundled.
- The token is `FIGMA_TOKEN`, as a user environment variable or in the project's
  git-ignored `.env`.
  - **Never ask the person to paste it into the chat.** Check that it exists without
    printing it: `[ -n "$FIGMA_TOKEN" ] && echo set || echo missing`.
  - The person makes it in Figma: Settings → Security → Personal access tokens, with
    three read-only scopes: File content, File metadata, Library content. They save it
    the same way as the Gemini key in references/voiceover.md, then reopen Claude.
- Frames are key moments, not slides: animate what changes between them. Text placed
  under a frame is the person's motion note, not on-screen copy. Bring logos and icons
  in as SVG.
- A `BAD_TOKEN` or `FORBIDDEN` error means the token has expired or lacks a scope: make
  a new one, save it again, reopen Claude.
