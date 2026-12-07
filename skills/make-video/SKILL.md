---
name: make-video
description: >-
  Use when someone wants to make, change or render a video, showreel, explainer,
  help-center clip, product teaser or social clip with HyperFrames. Triggers on
  "make a video", "create a video", "showreel", "explainer video", "video with
  HyperFrames", "Video erstellen", "mach ein Video", "Erklärvideo", "Showreel",
  "Video mit HyperFrames".
---

# Make a video

Evelan's house rules on top of HeyGen's HyperFrames skills: `/hyperframes` builds,
`/media-use` does sound and voice, `/figma` reads Figma files. HeyGen updates those
skills several times a week, so call them and follow what they say; this skill adds only
what Evelan decided. It works in any project. Jexity Chat is the worked example.

The person may not be a developer. Explain each step in one or two plain sentences, ask
before installing anything, and never show terminal output: say what it means.

A person stuck on a setup step gets the team guide with screenshots:
https://claude.ai/artifact/QaZQNtZ6qMoAqXeDzVDXVJ (Evelan members only). Don't rely on
opening it yourself; every rule is in this skill's files.

When the person has to restart Claude in the middle of a video, the project files stay.
Tell them what to type in the new session, for example "Continue the video in
<folder>: add the voiceover".

## 1. Setup check

Follow references/setup.md. If anything was installed, tell the person to quit and
reopen Claude, then ask for the video again in a new session. Stop there.

## 2. The brief

Follow references/brief.md: ask only for what is missing, all in one message. When
nothing is missing, ask nothing and go on.

## 3. Build with /hyperframes

Follow references/house-style.md: three storylines in words first, the person picks
one, build it, `npx hyperframes check` until it has no errors, then the preview. Render
only after the person approves the preview.

## 4. Voiceover, only when the person asks for one

Follow references/voiceover.md. Without a request, the video has no voice.

## 5. Figma, only when the person gives a Figma link

Follow references/figma.md.

## 6. Handover

Follow references/handover.md: the preview link, where to edit, how to ask Claude for
changes.

When something goes wrong, look in references/fixes.md first.
