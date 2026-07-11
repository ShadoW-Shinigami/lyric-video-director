# Typography, Adaptive Text Safety, and Quality Control

## Canonical text versus artwork

Store three layers separately:

```yaml
text_canonical: "How I wonder what you are"
text_display: "How I wonder\nwhat you are"
text_spoken_alignment:
  - phrase: "How I wonder"
    start: 5.05
    end: 7.72
  - phrase: "what you are"
    start: 7.72
    end: 9.68
```

`text_canonical` is immutable unless the user corrects it. Line breaking, capitalization variants, or stylized punctuation require explicit artistic approval if they change the visible wording.

## Typography modes

### Generative

The lyric is part of the generated image and video.

Use when:

- Text is short.
- Script rendering is reliable.
- Motion around letters is restrained.
- Sampled frames pass exact-text checks.

### Text-safe hybrid

The generated scene supplies the world and motion; exact typography is rendered deterministically in compositing.

Use when:

- Video letters mutate.
- Lyrics are long, small, multilingual, or punctuation-sensitive.
- Word/phrase timing must be exact.
- The user needs a reliable professional master.

### Adaptive — default

Attempt generative typography, verify, retry with reduced motion once or twice, then switch to hybrid without sacrificing the whole shot.

## Text-safe fallback designs

Avoid making fallback text look pasted on. Preserve the visual concept through deterministic treatments:

- textured fill sampled from the art
- masked foil shimmer
- soft scene-matched shadow
- custom irregular letter offsets
- animated reveal masks
- glow, embossing, extrusion, or stitched-outline effects
- tracked movement attached to a stable scene plane

When possible, use the GPT-generated typography as a style reference, then rebuild exact glyphs with a suitable licensed font and compositing effects.

## Choreography grammars

### Phrase reveal

Reveal meaningful units rather than arbitrary halves.

```text
How I wonder
what you are
```

Use for ballads, lyrical melodies, and uncertain word alignment.

### Beat-synced word reveal

Use only with reliable timing. Keep previously revealed words stable unless the design explicitly clears them.

### Active-word emphasis

Render the full line, then change only the active word via:

- color
- scale within a small range
- underline or traveling highlight
- glow
- texture activation
- depth offset

Do not make inactive words so faint that the line cannot be read.

### Environmental typography

Words inhabit the scene: stitched fabric, carved stone, projected smoke, neon tubing, constellation lines, paint, condensation. This is expressive but fragile; maintain a hybrid fallback plan.

### Hold-and-react

Display a stable line while the environment reacts to vocals or instrumentation. This is often more elegant than constant word motion.

## Stable reading window

Distinguish clip duration from readable duration:

```text
clip = entry + stable reading + exit
```

If a five-second shot spends one second entering and one second exiting, it has only three seconds of stable reading. Adjust the choreography to the lyric density.

Practical evaluation:

- View at the intended phone size.
- Read once without pausing.
- Check whether decorative motion competes with the line.
- Check the longest and least familiar word, not merely the first word.

## Multilingual and script safety

For Arabic, Devanagari, Thai, CJK, mixed RTL/LTR, and other shaping-sensitive scripts:

- Prefer deterministic typography earlier.
- Use a font known to support the complete character set.
- Verify shaping, joining, diacritics, and punctuation.
- Avoid OCR confidence as the sole proof; visually inspect.
- Do not transliterate unless requested.

## OCR-assisted frame sampling

Extract representative frames from each lyric clip:

```bash
ffmpeg -y -i clips/shot_004.mp4 \
  -vf "fps=1,scale=1280:-2" qc/shot_004_%03d.png
```

For a five-point check, sample near:

- 5% (avoid transition-only first frame)
- 25%
- 50%
- 75%
- 95% (avoid container-end anomalies)

OCR is a warning system, not final authority. Stylized type may OCR poorly despite being legible; plain-looking mutated text may produce deceptive confidence. Compare OCR output, image inspection, and canonical text.

## Retry ladder

1. **Image correction:** regenerate the keyframe if the source text is wrong.
2. **Motion reduction:** tell Omni to lock typography and reduce nearby motion.
3. **Regional stabilization:** keep camera/environment motion away from the lyric zone.
4. **Hybrid reconstruction:** replace the visible lyric with deterministic typography.
5. **Fully deterministic lyric layer:** preserve only generated background motion.

Default budget: two image corrections and two video retries per shot. Do not spend indefinitely on a model limitation.

## Final media checks

### Probe output

```bash
ffprobe -v error -show_entries \
  format=duration,format_name:stream=codec_type,codec_name,width,height,r_frame_rate,pix_fmt,sample_rate,channels \
  -of json output/final.mp4
```

Verify:

- one intended video stream
- one intended audio stream
- expected dimensions and frame rate
- compatible pixel format such as `yuv420p`
- final duration matches source audio within frame/container tolerance

### Detect accidental black frames

```bash
ffmpeg -i output/final.mp4 -vf blackdetect=d=0.08:pix_th=0.02 -an -f null -
```

Review detections; an intentional fade to black is valid.

### Detect frozen sections

```bash
ffmpeg -i output/final.mp4 -vf freezedetect=n=-50dB:d=1.5 -an -f null -
```

Review rather than blindly fail; deliberate holds are valid.

### Confirm master audio

Generated clips must be mapped video-only. A typical final mux pattern is:

```bash
ffmpeg -y \
  -i output/visual_master_silent.mp4 \
  -i source/song.wav \
  -map 0:v:0 -map 1:a:0 \
  -c:v copy -c:a aac -b:a 320k \
  -shortest -movflags +faststart \
  output/final.mp4
```

If lossless audio delivery is required, choose an appropriate container/codec rather than assuming MP4/AAC.

## Human watch-through rubric

Watch once for each concern rather than trying to notice everything simultaneously:

1. **Lyrics pass:** spelling, onset, release, reading comfort.
2. **Music pass:** cuts, accents, gaps, dynamics, outro.
3. **Art pass:** continuity, motifs, style drift, transition repetition.
4. **Technical pass:** black frames, stutters, abrupt speed changes, audio leaks.

## Failure severity

| Severity | Example | Action |
|---|---|---|
| Blocker | Wrong lyric, missing audio, timeline hole | Must fix |
| Major | Unreadable line, badly mistimed chorus, obvious style break | Must fix |
| Moderate | Weak transition, excessive particles, minor visual drift | Fix when feasible |
| Minor | Small decorative inconsistency outside focal area | Document or accept |

A visually spectacular blocker is still a blocker.
