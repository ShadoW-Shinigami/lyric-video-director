# Audio Analysis and Timeline Construction

## Purpose

Turn rough lyric timestamps and a song into a coverage-complete editorial map. Analysis serves direction; it is not an excuse to invent false precision.

## Technical inspection

Collect media facts first:

```bash
ffprobe -v error -show_entries \
  format=duration,start_time,format_name:stream=index,codec_name,codec_type,sample_rate,channels \
  -of json song.wav
```

Decode a mono analysis WAV without modifying the source:

```bash
ffmpeg -y -i song.wav -vn -ac 1 -ar 44100 analysis/mono.wav
```

Keep the original file untouched for final muxing.

## Analysis layers

Use several layers rather than treating a spectrogram as an oracle:

| Layer | Reveals | Useful visual decisions |
|---|---|---|
| Loudness/RMS | Macro dynamics, silence, swells | Density, scale, brightness, restraint |
| Onset strength | Hits, plucks, drum fills | Cuts, impacts, sequential reveals |
| Beat/downbeat | Rhythmic grid | Word accents, camera pulses, transitions |
| Spectral flux | Timbral change | Material transformation, visual reset |
| HPSS | Harmonic vs percussive dominance | Flowing vs sharp motion |
| Chroma | Harmonic movement/repetition | Recurring palette or shape motifs |
| Self-similarity | Repeated sections | Chorus recurrence and evolution |
| Waveform tail | True decay and fade | Outro timing and closure |

When `songsee` is installed:

```bash
songsee song.wav \
  --viz spectrogram,mel,chroma,hpss,selfsim,loudness,tempogram,flux \
  --style magma --width 2400 --height 1800 \
  -o analysis/song-map.png
```

Inspect the map visually, then corroborate with listening. Never infer a specific instrument from a plot alone when uncertain; say “bright percussive fill” rather than confidently inventing “snare” or “celesta.”

## Normalize rough timings

Accept `m:ss`, `mm:ss.xxx`, raw seconds, and informal dashes. Convert to floating-point seconds and keep the original user string for auditability.

Canonical event:

```json
{
  "id": "lyric_004",
  "voice": "lead",
  "text_canonical": "Like a diamond in the sky",
  "text_display": "Like a diamond\nin the sky",
  "rough_start": 18.0,
  "rough_end": 23.0,
  "refined_start": 18.08,
  "refined_end": 22.72,
  "timing_source": "audio-assisted line refinement",
  "confidence": 0.84
}
```

Never modify `text_canonical` to create line breaks. Display formatting belongs in `text_display`.

## Refinement policy

Rough timings may include breaths and tails. Refine only when evidence supports it:

- Align onset near a clear vocal or phrase attack.
- Preserve intentional pickup words before a downbeat.
- Let a held final vowel retain visual presence through its sustain.
- Do not snap expressive rubato mechanically to the beat grid.
- Record whether timings are user-supplied, inferred, or manually corrected.
- When confidence is low, keep line-level timing and avoid fake word-level animation.

## Build the complement: every gap

Sort lyric ranges, then compute their complement inside `[0, duration]`. Classify each non-lyric interval by listening and analysis.

Example:

```text
Lyrics: [0,5], [5,10], [13,18], [18,23]
Song:   [0,30]
Gaps:   [10,13], [23,30]
```

Do not create zero-length gaps at touching boundaries.

## Gap function vocabulary

Describe both **sound** and **narrative function**:

```yaml
sound: "three-note ascending synth figure ending in a soft impact"
function: "lifts from intimate verse framing into a wider sky reveal"
energy_start: 0.38
energy_peak: 0.62
energy_end: 0.58
visual_role: "transition and expansion"
```

Useful functions:

- establish
- breathe
- answer the vocal
- accelerate
- build tension
- release tension
- bridge sections
- create impact
- showcase solo
- recall motif
- resolve
- decay

## Shot segmentation

A timeline interval and a generated clip are different objects.

Split when:

- A strong musical event changes the visual purpose.
- A line contains a clear phrase-level turn.
- A long interval exceeds supported generation duration.
- A transition needs its own handle.

Combine when:

- Several short lines are one call-and-response composition.
- Cutting would fight a sustained musical phrase.
- A chorus needs a single hero composition that evolves.

Avoid arbitrary equal-size chunks. If a 12-second line must be split, create semantic stages such as reveal → emphasis → release.

## Coverage validation algorithm

For sorted coverage intervals, use a small tolerance such as half a frame:

```text
expected_start = 0
for interval in timeline:
    assert abs(interval.start - expected_start) <= tolerance
    assert interval.end > interval.start
    expected_start = interval.end
assert abs(expected_start - duration) <= tolerance
```

Intentional visual overlap belongs inside transitions; the editorial coverage manifest should remain unambiguous.

## Intro and outro

### Intro

Decide whether to show:

- title/artist
- a motif with no text
- immediate lyric composition
- a restrained cold open

Never add title cards automatically if they consume the first lyric's reading time.

### Outro

Measure the real decay. Give it a closure action:

- return to opening motif
- deconstruct the lyric world
- leave a final symbol
- recede into darkness
- reveal credits after the final lyric

Do not simply freeze the final lyric for every remaining second unless the hold is musically justified.

## Overlapping vocals

Store channels independently and give them a visual relationship:

```yaml
- voice: lead
  text: "I keep running"
  start: 42.10
  end: 45.00
- voice: backing
  text: "running, running"
  start: 43.20
  end: 45.00
```

Possible hierarchy:

- Lead centered, backing at edges.
- Lead in primary color, backing in accent color.
- Lead stable, ad-lib more kinetic.
- Call and response on opposite sides.

Do not flatten overlapping lyrics into one malformed sentence.

## Completion checklist

- [ ] Exact duration and audio properties recorded.
- [ ] Lyrics normalized without altering canonical text.
- [ ] Every lyric-free interval is identified.
- [ ] Each gap has an audible description and narrative function.
- [ ] Shot boundaries follow musical or semantic events.
- [ ] Timeline covers the full duration with no accidental holes.
