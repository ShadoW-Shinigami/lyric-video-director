# Instrumental Narrative Direction

## Principle

A lyric-free interval is not permission to generate attractive filler. Treat it as a **wordless narrative sequence** with consequences.

Every substantial instrumental section must inherit a dramatic question from the preceding lyric, develop a visual mechanism through the music, and causally construct the next lyric composition.

Use narrative continuity as the foundation and music-reactive abstraction inside it.

## Gap tiers

### Micro gaps: under roughly 1.5 seconds

Keep them inside surrounding lyric choreography. Use them as punctuation:

- finish a tear, stamp, fold, blink, rebound, collapse, or card flip;
- clear outgoing text;
- expose the substrate for the next lyric;
- never introduce an unrelated scene for a fraction of a second.

### Short gaps: roughly 1.5–3 seconds

Create one compact visual answer to the outgoing line:

- `falling apart` finishes collapsing;
- a rejected ID card gets scanned, stamped, and flipped;
- a mask shuts or peels away;
- a completed sentence gets physically filed, shredded, erased, or folded.

The action should explain why the next composition exists.

### Long gaps: over roughly 3 seconds

Direct a mini-sequence with:

1. inherited dramatic question;
2. setup;
3. development tied to musical changes;
4. escalation or reversal;
5. payoff;
6. causal handoff into the next lyric/layout.

A long interval normally requires several GPT Image 2 reference compositions and more than one Omni reference-to-video shot. Do not stretch one start/end morph or loop one clip.

## Required instrumental manifest

For every lyric-free interval over three seconds, record:

```yaml
start: 74.0
end: 96.0
inherited_question: "Can the false identity escape the system that manufactures it?"
visual_mechanism: "mask assembly line becomes violin-string prison"
phases:
  - range: [74.0, 81.0]
    function: setup
    audible_driver: "steady mechanical rhythm"
    action: "blank faces receive identical smile stickers"
  - range: [81.0, 88.0]
    function: development
    audible_driver: "rising violin tension"
    action: "conveyors become strings; failed ID card is stretched"
  - range: [88.0, 92.0]
    function: reversal
    audible_driver: "glitch attacks"
    action: "card moves against conveyor but mask clamps back on"
  - range: [92.0, 96.0]
    function: payoff_and_handoff
    audible_driver: "rupture into bridge"
    action: "factory becomes corridor and creates the BREAK FREE architecture"
next_layout_created: "claustrophobic architectural typography"
```

## Audio-to-action mapping

Translate audible evidence into physical visual behavior:

| Audio event | Possible visual consequence |
|---|---|
| transient hit | stamp impact, letter collision, cut, snap |
| sustained tone | stretch, corridor extension, held tension |
| rising phrase | tightening strings, climbing mechanism, accumulating layers |
| timbral glitch | registration split, failed print, card rejection |
| drop or silence | complete clear, suspended object, visual breath |
| harmonic return | motif reassembly in a changed state |
| decay | adhesion loss, paper settling, systems stripping away |

Do not identify instruments more specifically than the evidence supports. The visual function matters more than confidently naming an uncertain sound.

## Motif accounting

Long instrumental sections should spend visual history already earned by the lyrics:

- smile sticker;
- mask halves;
- blank/rejected ID card;
- role or cue cards;
- stamp and red ink;
- surveillance eye;
- registration marks;
- snapped string;
- ripped frame;
- game token or rigged die.

Track how each motif changes. Reappearance without changed meaning is repetition; reappearance with consequences is continuity.

## Full-refresh rule

At major instrumental boundaries, completely clear the old text system and establish a different spatial grammar. Continuity comes from motifs, palette, materials, and causal action—not from keeping the same layout.

Examples:

- dossier becomes a musical machine;
- board game folds into a radial chorus system;
- identity factory stretches into architectural typography;
- evidence fragments build an interrogation mechanism;
- final identity framework destroys itself and decays to blank paper.

## Text policy during instrumentals

Default to no new readable words. Existing lyric fragments may briefly persist only as outgoing physical objects. Prefer icons, punctuation, arrows, masks, cards, strings, stamps, and diagram mechanics over invented labels or pseudo-writing.

Never show the next canonical lyric early merely to fill time.

If an otherwise successful Omni phase leaks the next lyric into the final frames, do not discard the whole narrative shot automatically. Replace only the contaminated tail with a clean, text-free GPT final composition plus subtle reference-derived motion, then regenerate the half-second contact sheet and record the repair in provenance.

## Replacement-only upgrade workflow

When the lyric sections of an existing master are approved but its instrumental sections are weak, patch only the lyric-free intervals instead of rebuilding the song:

1. Freeze the approved master and canonical lyric intervals.
2. Extract the exact frame immediately before and after every target gap.
3. Classify each gap by duration and musical function.
4. Design each replacement to inherit the outgoing motif and physically create the incoming layout.
5. Generate one silent, exact-duration, frame-rate-matched replacement clip per interval.
6. Keep long gaps multi-phase; keep micro-gaps attached to surrounding choreography.
7. Assemble replacements against the original master video while preserving all non-target ranges.
8. Mux or stream-copy the approved original audio once; never use generated audio.
9. Compare preserved lyric-frame samples against the source master using SSIM or equivalent evidence.
10. Inspect every patched seam at roughly 0.5-second spacing, then run whole-master creative and technical QC.

At constant frame rate, an interval may not be exactly representable in decimal seconds. Match the source master's frame grid, retain the exact audio/container endpoint, and document the rounding rather than inserting a duplicate or black frame.

## QC gate

Reject an instrumental section when any of these are true:

- it could be moved elsewhere in the song without changing its meaning;
- it is one generated clip looped or stretched;
- it has motion but no setup/development/payoff;
- it does not react to major musical changes;
- it introduces disposable imagery unrelated to established motifs;
- it ends without creating or motivating the next layout;
- contact sheets show decorative wallpaper rather than visual consequences.

Pass only when a viewer could describe what changed during the instrumental and why the next lyric world emerged from it.
