# House style

`/hyperframes` decides how a video is built. These are Evelan's rules on top; where they
differ, these win.

## Order of work

1. **Three storylines, words only.** For each: a name, the scenes with their times, what
   is on screen, and the on-screen words. The person picks one (or mixes two). Build
   nothing before the pick.
2. **Build the pick** with `/hyperframes`.
3. **`npx hyperframes check`.** Fix every error before showing anything, the preview
   included.
4. **Open the preview** and hand over (references/handover.md).
5. **Render only after the person approves the preview.**

## Every video

- The size from the brief (where it will be shown), always 30 fps.
- Sound effects only on things that visibly happen: a click, a message landing, a
  toggle switching. Music only as the brief says (references/brief.md). No voice unless
  the person asked for one (references/voiceover.md).
- Show real things from their source. In a product repo, read the app's own components,
  styles and copy so every screen is 1:1 with the app. Never invent a screen, a button,
  a logo or data. If the source can't be found, ask for a screenshot or a Figma link.
- Words the person put in quotes appear exactly as written: spelling, capitals,
  punctuation.

## Don'ts, unless the person asks for them

- Glow
- Particles
- Purple gradients
- Invented screens

Add whatever the person listed under "don't" in the brief.

## Proof it works

The 30-second Jexity Chat showreel was built this way, in the jexity-chatbot repo under
`marketing/video/jexity-showreel/`. When you work in that repo, look at it to see these
rules in practice.
