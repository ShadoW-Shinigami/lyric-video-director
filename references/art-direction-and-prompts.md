# Art Direction and Prompt Engineering

## Visual concept before shots

A concept must connect the song's sound, lyric imagery, and motion language. “Cinematic,” “dreamy,” and “beautiful” are adjectives, not concepts.

Weak:

> Dreamy cinematic lyric video with cool typography.

Strong:

> A weathered motel sign remembers a vanished relationship: each lyric flickers into different panes of neon while desert dust slowly erases the world.

The strong version tells the team what exists, how lyrics inhabit it, and how the video can evolve.

## Generate candidate directions

Develop 2–3 directions with meaningful differences:

| Direction | Strength | Risk |
|---|---|---|
| Material world | Lyrics physically embedded in paper, cloth, glass, chrome, ink | Continuity requires consistent references |
| Graphic system | Bold layouts, shape language, controlled palettes | Can feel like an ad if too polished |
| Narrative environment | Locations and objects carry emotional progression | Exact text integration can be harder |

Each candidate should specify:

- one-sentence logline
- palette
- materials/world
- typography personality
- camera language
- motion language
- recurring motif
- transition family
- how the final chorus/outro transforms the concept

## Visual bible schema

```yaml
concept:
  logline: "A handmade celestial nursery book awakens under moonlight."
  emotional_arc: "wonder -> expansion -> radiance -> peaceful return"

palette:
  primary: ["midnight blue", "inky violet"]
  accents: ["warm gold", "silver-white"]
  forbidden: ["neon green", "corporate cyan"]

materials:
  world: ["layered paper", "vellum", "stitched cloth", "gold foil"]
  text: "warm-gold cut-paper serif"

composition:
  perspective: "top-down miniature storybook"
  safe_margin_percent: 8
  lyric_quiet_zone: true
  maximum_lyric_lines: 2

motion:
  baseline: "subtle handcrafted stop-motion and shallow parallax"
  impact: "brief paper snap or foil flash on major transients"
  prohibited: ["random morphing", "constant shake", "spinning lyrics"]

camera:
  movement: ["slow push-in", "gentle lateral track", "macro orbit"]
  prohibited: ["unmotivated whip pans", "extreme lens changes"]

transitions:
  family: ["page turn", "paper tear", "star iris", "glitter wipe"]

recurring_motifs:
  - name: "five-point paper star"
    progression: "small guide -> constellation -> diamond -> final lone star"
```

## GPT Image 2: lyric-sheet prompt anatomy

A motion-ready image prompt should include these blocks:

1. **Role and purpose** — keyframe for a lyric video.
2. **Exact text contract** — delimited and repeated once, not scattered.
3. **Visual bible** — materials, palette, world, perspective.
4. **Composition** — location, hierarchy, negative space, safe margins.
5. **Depth layers** — foreground, midground, background.
6. **Motion affordances** — elements expected to move later.
7. **Transition affordance** — an exit edge or motif.
8. **Exclusions** — no other writing, logo, signature, border, watermark.

### Full example

```text
Create a motion-ready keyframe for a premium lyric video in a handcrafted
celestial storybook world made from layered paper, translucent vellum,
stitched cloth, and warm gold foil. Top-down miniature perspective,
midnight-blue and inky-violet palette, warm silver-gold highlights.

RENDER EXACTLY THIS LYRIC, INCLUDING CAPITALIZATION AND PUNCTUATION:
<<<Twinkle twinkle little star>>>
Do not render any other letters, words, numbers, labels, logos, or signatures.

The lyric is the dominant focal element in the upper-middle third, set as
large irregular warm-gold storybook serif lettering. Maximum two display
lines, generous word spacing, eight-percent safe margins, and an uncluttered
dark quiet zone behind every letter. Preserve strong legibility at phone size.

Build separate depth planes: a soft cloud layer in the foreground, the lyric
and five distinct paper stars in the midground, and a deep layered-paper sky
in the background. Place a crescent moon in the lower-right foreground.
These layers should support subtle parallax animation without obscuring text.

Reserve the top-left corner for a star-shaped light transition. Keep the
composition elegant and restrained. No border, watermark, signature,
incidental writing, duplicate lyric, or decorative pseudo-text.
```

## Instrumental-frame prompt anatomy

Do not insert placeholder lyrics. Describe the musical event and visual handoff.

```text
Create a three-second instrumental transition keyframe in the same layered
celestial storybook world. There is no text in this shot.

The preceding scene ends on a paper telescope; the next scene opens into a
wide high sky. Build a tunnel of layered midnight-blue paper clouds leading
upward. Three small gold stars mark an ascending diagonal path, matching a
three-note rising musical figure. The final star sits against a perforated
paper seam that can tear open into the next composition.

Preserve the established materials, palette, top-down miniature perspective,
and handcrafted imperfections. No words, letters, numbers, watermark,
signature, or logo.
```

## Image inspection gate

Before animation, inspect:

- exact spelling and punctuation
- duplicate or incidental text
- text size at phone scale
- contrast and quiet zone
- safe margins
- visual-bible consistency
- depth planes and motion potential
- transition affordance

Retry the image before video if any foundational defect exists.

## Gemini Omni prompt anatomy

Omni prompts should be bounded and temporal:

1. Immutable text contract.
2. Timestamped motion choreography.
3. Camera behavior.
4. Transition behavior.
5. Negative constraints.
6. Final sentence: “Keep everything else the same.”

### Five-second lyric animation

```text
Animate this handcrafted celestial lyric composition for five seconds.

The exact lyric must remain unchanged, correctly spelled, fully legible, and
structurally stable throughout:
<<<Twinkle twinkle little star>>>
Do not add, delete, rewrite, duplicate, melt, rotate, replace, or obscure any
letter. Keep the quiet area behind the lyric uncluttered.

0.0–0.8s: a gentle camera push-in begins; foreground paper clouds drift left.
0.8–2.0s: the first two paper stars brighten separately with soft foil glints.
2.0–3.6s: a warm reflected glint travels across “little star” without changing
the letter shapes.
3.6–4.6s: the crescent moon tilts slightly and sparse glitter rises.
4.6–5.0s: a star-shaped patch of light expands from the top-left as a clean
transition handle.

Preserve shallow parallax, stable lighting, handmade materials, and the
original composition. No random scene change, camera shake, extra objects,
new text, or typography deformation. Keep everything else the same.
```

### Three-second instrumental transition

```text
Animate this text-free handcrafted paper-cloud tunnel for three seconds.
There must be no writing or pseudo-writing anywhere.

0.0–0.7s: the camera eases upward into the layered tunnel.
0.7–2.2s: three gold stars illuminate one-by-one along the diagonal path,
with crisp restrained timing as if answering three ascending notes.
2.2–3.0s: the camera reaches the perforated seam; it tears open in one clean
upward motion to a bright sky, creating a compositional reset for the next shot.

Maintain the established paper materials, midnight palette, top-down miniature
logic, and stable lighting. Avoid extra stars, chaotic particles, shaking,
or any text. Keep everything else the same.
```

## Continuity strategy

Prefer robust continuity:

- repeated motifs
- matched movement direction
- stable palette/materials
- compatible entry/exit shapes
- paper wipes, light blooms, tears, occlusion, passing objects
- clean compositional resets

Avoid requiring every generated shot to begin from the exact final pixels of the prior shot. Long chains of final-frame continuation compound mutations and style drift.

## Chorus evolution examples

### Material growth

- Chorus 1: lyric cut from plain paper.
- Chorus 2: same layout gains foil edges and deeper layers.
- Final chorus: letters become architectural objects inside the world.

### Camera growth

- Chorus 1: medium framing.
- Chorus 2: wider reveal.
- Final chorus: camera passes through the motif into a transformed space.

### Emotional inversion

- Chorus 1: motif intact.
- Chorus 2: motif begins cracking.
- Final chorus: motif breaks, then reassembles in a new form.

## Prompting pitfalls

- Do not say only “animate cinematically.”
- Do not move text, camera, particles, background, and every prop simultaneously.
- Do not put transition instructions before protecting the text.
- Do not request incidental signs, book pages, newspapers, or labels unless their text is controlled.
- Do not use unrelated style adjectives that contradict the visual bible.
- Do not use artist names when a descriptive visual vocabulary is sufficient.
