# The brief

Ask only for what is missing, all in one message, never one question at a time. An item
with a default is not missing: use the default and say so.

| Item | When the person didn't say |
| --- | --- |
| What the video is | Ask |
| Length | Ask |
| Where it will be shown | Ask, unless the request names a platform, a size or an aspect ratio (see below) |
| Who it is for | Ask, except for a single-scene video (title card, logo sting, one-line social card) |
| What they should feel or do after | Ask, except for a single-scene video |
| Two to four things it must show | Ask, except for a single-scene video |
| Exact on-screen words, in quotes | Ask if the video shows words and none were given |
| The look (brand, real app screens, a Figma link) | The project's own brand when it has one; otherwise a plain, clean look |
| Voiceover | No |
| Music | Ask, unless the request says yes or no (see below) |
| What they don't want | The house don'ts in references/house-style.md |

When nothing is missing, don't ask anything. Write the brief back as a short list, mark
each default with "(default)", leave out the items a single-scene video skips, and go
straight on to the three storylines in the same message.

## Where it will be shown

Ask for the place, not the aspect ratio: "Where will it be shown?", with the places below
as choices. The answer sets the size. Every video is 30 fps.

| Where | Size |
| --- | --- |
| Website, YouTube, a presentation, a help center | 16:9, 1920 × 1080 |
| Instagram Reels or Stories, TikTok, YouTube Shorts, Facebook Reels or Stories | 9:16, 1080 × 1920 |
| Instagram or Facebook feed post | 4:5, 1080 × 1350 |
| LinkedIn feed | 4:5, 1080 × 1350 (or 1:1, 1080 × 1080, if the person wants square) |

- An Instagram post and an Instagram Story are different sizes: when the person says only
  "Instagram", ask which one.
- Several places: one version per size. Build the first, make the others after its
  preview is approved, and recompose each for its size; never crop or squeeze one into
  another.
- A place not in the table: ask for the size, or look up the platform's current spec.
- Sizes checked 7 Dec 2026 against LinkedIn's video ad specs and current social media size
  guides. Platforms change them; check again when one looks off.

## Music

Ask "Background music?" with your suggestion and a feel to pick (calm, upbeat,
cinematic). Suggest yes for a film over about 15 seconds that tells something, with or
without a voice; suggest no for a shorter one, or one made to play muted (a feed that
autoplays without sound, a looping background).

When the answer is yes, the default is HeyGen's music library, as in HyperFrames itself.
A track the person already gave is used as given. Otherwise check
`npx hyperframes auth status`: signed in, use the library without asking. Not signed in,
offer the sources below in this order, the first as the suggestion, and wait for the
choice before signing in or installing anything.

| Source | What it needs |
| --- | --- |
| HeyGen's music library (default) | A free HeyGen sign-in, once; `/media-use` walks the person through it |
| The person's own track | The file, and the right to use it |
| Made by Gemini (Lyria) | The `GEMINI_API_KEY` from references/voiceover.md |
| Made on this computer (MusicGen) | A few hundred MB on first use, and slow on an ordinary laptop |

`/media-use` then finds or makes the track and mixes it under the voice and sound effects.

## A filled-in brief

- Make a 20-second help-center clip about the AI conversation summary for teams who
  answer chats in Jexity Chat.
- Goal: after watching, they open their inbox and trust the summary instead of reading
  every message.
- Must show: a conversation opening in the inbox, the summary writing itself, a team
  member accepting and replying.
- Shown in: the help center, so 16:9, 1920 × 1080.
- Exact words on screen: "Catch up in one glance".
- Look: the Jexity brand and the real app screens, 1:1 with the app.
- Music: yes, calm and light, from the HeyGen library.
- Sound effects: only on things that visibly happen.
- Don't: glow, particles, purple gradients, invented screens.
