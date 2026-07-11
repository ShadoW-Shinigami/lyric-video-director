# Kinetic Typography with GPT Image 2 + Omni Reference-to-Video

## Core grammar

The lyric is the protagonist. Treat words as physical and graphic objects that perform their meaning:

- `falling` descends or loses baseline support.
- `apart` breaks into separate spatial pieces.
- `mask` hides and then peels away.
- `lie` overwrites, stamps, or obscures a prior truth.
- `trapped` becomes boxed, tied, or compressed.
- `own` can stretch across the full sustained duration.

Avoid the weak pattern “beautiful character portrait + caption.” People, faces, hands, and objects may appear as cutouts or illustrations, but they support the typography rather than replacing it.

## Reference design

For each shot, GPT Image 2 should create intentional compositional states:

1. **Start composition** — the first phrase or visual setup.
2. **Final composition** — the completed lyric idea or semantic payoff.
3. **Transition target** — optional composition showing where the next shot lands.
4. **Element sheet** — optional isolated icons, stickers, masks, letters, paper scraps, or recurring props.

Upload all states and call `mcp__fal_omni__omni_reference_to_video`. Bind them in order:

```text
<IMAGE_REF_0> is the exact opening composition.
<IMAGE_REF_1> is the exact completed lyric composition.
<IMAGE_REF_2> is the next-shot landing composition.
```

Do not merely tell Omni to “animate the image.” Direct the transformation between references.

## Prompt pattern

```text
Create a six-second kinetic lyric animation using the supplied references.

<IMAGE_REF_0> is the opening composition and establishes palette, paper texture,
type families, and the first phrase.
<IMAGE_REF_1> is the final completed lyric composition. Reach this design by 4.8s.
<IMAGE_REF_2> is the transition target for the next lyric. Introduce only its main
motif during the final second.

Exact allowed lyric text:
“...canonical lyric...”

0.0–0.8s: ...
0.8–2.2s: ...
2.2–4.0s: ...
4.0–4.8s: resolve exactly toward <IMAGE_REF_1>.
4.8–6.0s: transition toward <IMAGE_REF_2>.

Words must move as designed objects: stamp, tear, collide, stack, fold, stretch,
erase, or become illustrated objects. Do not create a character-performance scene.
No extra writing, misspellings, duplicate words, random UI labels, or unrelated
imagery. Keep every unmentioned design element consistent with the references.
```

## Composition resets

Typography-led videos benefit from clean resets. Useful transition families:

- paper tear exposing the next layout
- giant word wipes the frame
- punctuation becomes an iris or tunnel
- card flip or ID-card replacement
- stamp impact creates the next background
- zoom into a letter counter, emerge in a new composition
- object implied by a word collides with the layout
- full layout crumples, shreds, erases, or folds away

Resets should respond to music and prevent style drift. They are not continuity failures.

## Reference-inspired abstraction

Useful lessons from kinetic infographic lyric videos:

- Rapidly alternate typography, diagrams, icons, faux interfaces, print ephemera, and object metaphors.
- Let each phrase have a visual joke or semantic mechanism.
- Change composition frequently while retaining a controlled type and color system.

Useful lessons from aggressive grunge lyric videos:

- Use bold distressed type, ripped collage, rough illustration, warning colors, and physical metaphors.
- Layer text and props in shallow 2.5D space.
- Use recurring ropes, masks, ID cards, stamps, frames, or silhouettes to create continuity.

Abstract the grammar; do not copy exact frames, logos, characters, or proprietary artwork.

## Text QC

Reference-to-video is chosen because it can animate and reorganize words, not because it guarantees spelling. Sample frames throughout every word transformation. A shot fails if:

- a word changes spelling mid-motion
- letters duplicate or disappear unintentionally
- the completed line never resolves legibly
- extra pseudo-writing appears
- the animation ignores the final composition

Retry with fewer simultaneous transformations or split the lyric into shorter phrase shots. Deterministic fallback should repair specific failed layers; do not flatten the whole video into static subtitles unless necessary.
