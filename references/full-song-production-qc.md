# Full-Song Production, Provenance, and Creative-Parity QC

Use this reference when expanding an approved kinetic-typography tracer into a multi-minute video.

## Why the tracer-to-master handoff fails

A good tracer can be made shot by shot, then silently degraded during full-song production when an agent optimizes for runtime coverage. The characteristic failure is:

1. Generate a small number of attractive motion backgrounds.
2. Loop or stretch them across large sections.
3. Render canonical lyrics as deterministic PNG cards.
4. Fade those cards over the backgrounds.
5. Report technical completion and call palette/alignment changes “layout families.”

This is not a lower-quality version of the approved concept. It is a different product: captions over wallpaper.

## Production architecture for long songs

Split the song into independently produced section ranges, normally 45–75 seconds each. Give every section producer:

- Exact song range and canonical timeline.
- Approved tracer as the gold-standard artifact.
- Allowed section layout families and refresh points.
- Explicit prohibition on generic loops and global static overlays.
- A dedicated output directory to avoid collisions.
- A provenance and QC contract.

Parallel section production is acceptable when outputs are isolated. Do not assemble automatically when workers finish. Each segment must pass independent creative QC first.

## Shot provenance contract

Every shot entry should record:

```json
{
  "id": "shot-id",
  "start_song_seconds": 0,
  "end_song_seconds": 5,
  "canonical_text": "Exact lyric or null",
  "gpt_image_2": [
    {"id": "open", "url": "...", "local_file": "..."},
    {"id": "final", "url": "...", "local_file": "..."}
  ],
  "omni": {
    "request_id": "...",
    "output_url": "...",
    "local_file": "..."
  },
  "qc_contact_sheet": "...",
  "retry_repair_notes": []
}
```

An entry is incomplete if it claims a kinetic lyric shot but lacks actual GPT references or an Omni reference-to-video generation. Provenance is necessary but not sufficient; inspect the pixels.

## Creative-parity gate

Technical QC cannot approve creative work. Duration, codec, decode, black-frame, freeze, and audio checks only show that a valid media file exists.

For every segment:

1. Create a contact sheet at least every two seconds.
2. Keep per-shot half-second contact sheets for typography inspection.
3. Compare against the approved tracer, not merely the written visual bible.
4. Reject if any of these are true:
   - Lyrics mostly appear as complete static cards.
   - Words do not physically perform meaning.
   - Backgrounds repeat while only text changes.
   - “Layout refreshes” are only palette or alignment swaps.
   - Instrumentals are wallpaper loops.
   - Transitions merely fade overlays.
   - The final composition never resolves to exact canonical text.

A worker’s `pass` report is evidence to investigate, not authority. Independently inspect its contact sheets and representative clips.

### Review hierarchy

Review from local to global:

1. **Reference QC:** exact text, no pseudo-writing, strong opening/final states, crop safety.
2. **Half-second shot QC:** word mutation, duplicates, missing letters, choreography, and final-state hold.
3. **Timing-window QC:** sample contiguous lyric clusters to confirm each phrase appears during the correct vocal interval and old text clears promptly.
4. **Segment QC:** inspect a contact sheet sampled at least every two seconds.
5. **Seam QC:** sample roughly four seconds on both sides of every segment boundary at 0.5-second intervals.
6. **Whole-video QC:** sample every five seconds to expose repeated templates, wallpaper loops, weak refreshes, or style collapse.
7. **Technical QC:** only after the visual gates pass, verify duration, streams, decode, source-audio match, black frames, and freezes.

The artifact outranks the report. A producer may claim it repaired `PAYING` while the rendered frames still read `PAYNG`; inspect the repaired frames themselves before acceptance.

## Typography QC and repair hierarchy

Use this order:

1. Inspect GPT references before video generation.
2. Prompt Omni with immutable canonical text and explicit `<IMAGE_REF_N>` bindings.
3. Retry once with fewer simultaneous transformations.
4. Split an overloaded lyric/transition into separate shots.
5. If motion is good and one static glyph fails, perform a localized tracked repair.
6. If a kinetic assembly ends misspelled but the GPT final reference is exact, transition the final portion into that exact composition with a subtle crop/zoom. The incomplete intermediate state may remain if it clearly reads as assembly, but the held final state must be exact.
7. Never replace the whole lyric layer with deterministic subtitles.

After repair, regenerate the half-second contact sheet and update provenance truthfully. Do not preserve an earlier false note such as “repaired” when the pixels still show the error.

## Instrumental requirements

Long gaps need directed arcs, not filler:

- Divide them into development, escalation, climax, and release.
- Use multiple GPT references and unique Omni generations.
- Clear old lyric text completely before the text-free arc.
- Preserve visual DNA through motifs, not by looping footage.
- Design the instrumental ending to land into the next lyric composition.

## Final assembly gate

Assemble only segments that passed creative-parity QC. When formats match, concatenate the video streams and mux the original full song **once**. Do not concatenate separately encoded AAC segment audio, which can introduce encoder-delay seams.

Then verify:

- Exact total duration and contiguous coverage.
- Original song is the sole soundtrack.
- Correct resolution, frame rate, codec, and pixel format.
- No unintended black or frozen intervals.
- Section boundaries do not repeat audio or create visual discontinuity.
- A full-song contact sheet still shows clear layout refreshes and no regression to template behavior.

Keep two delivery artifacts when necessary:

- A high-quality 1080p local master.
- A smaller streaming copy if the upload tool times out on the master.

Verify the public URL with an HTTP fetch and report clearly which file is the master versus the streaming copy. Upload only after final visual review. Never label a technically valid but creatively failed render as the final master.
