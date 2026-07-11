# Retrofitting Non-Lyric Sections Without Rebuilding Approved Lyrics

Use this workflow when a user approves the lyric sections of an existing master but rejects its intros, gaps, solos, transitions, or outro. The goal is a **surgical visual retrofit**, not a second full-song production.

## 1. Lock the approved baseline

- Record the exact approved master path, duration, frame rate, resolution, and decoded audio hash.
- Treat every lyric-bearing interval as immutable unless the user explicitly expands scope.
- Build a sorted replacement manifest containing only non-lyric ranges.
- Extract frames immediately before and after every replacement boundary. These are continuity references, not optional QC.

Keep project-specific narratives, symbols, and story beats in the project brief. This reusable workflow should govern replacement mechanics and verification, not prescribe one song's creative concept.

## 2. Classify replacement ranges

- `<1.5s`: transition punctuation attached to surrounding lyric shots. Use the outgoing final state and incoming opening state; do not launch an unrelated scene.
- `1.5–3s`: compact causal answer and handoff.
- `>3s`: directed wordless arc with internal phases and multiple references.
- Long solo/outro: setup, development, escalation or reversal, payoff, and a deliberate landing into the next lyric or final state.

A replacement fails if it could be moved elsewhere unchanged, exposes the next lyric early, adds incidental writing, or merely animates attractive wallpaper.

## 3. Isolate parallel production

Give each worker:

- exact replacement intervals;
- the approved master and adjacent boundary frames;
- project visual bible and relevant prior motifs;
- permission to write only inside its own output directory;
- a requirement to output one silent, exact-frame clip per interval;
- GPT Image 2 references, real Omni request/output IDs, half-second contact sheets, and truthful retry/repair notes.

Workers must not patch the master themselves unless producing a clearly marked preview. Final assembly remains a separate independently verified step.

## 4. Text safety inside wordless gaps

Instrumental clips should normally contain no generated writing. Omni may leak or mutate the next lyric near an exit even when references are clean.

Repair hierarchy:

1. Regenerate with fewer references and explicit prohibition on writing.
2. Split the final transition from the preceding narrative phase.
3. If the motion is otherwise strong, replace only the contaminated final frames with subtle motion derived from the clean text-free GPT landing composition.
4. Never expose the next canonical lyric early merely to hide a mutation.

Record the localized repair in provenance.

## 5. Assemble by frame, not by approximate timestamps

For constant-frame-rate masters:

1. Convert each boundary to an integer frame index.
2. Trim immutable source ranges by `start_frame`/`end_frame`.
3. Insert exact-frame silent replacements.
4. Concatenate all video pieces in one filter graph and encode once to the delivery format.
5. Copy or mux the approved audio stream once. Do not concatenate separately encoded audio segments.

At 30 fps, the video endpoint may differ from the audio/container endpoint by less than one frame. Preserve the complete approved audio tail. Do **not** use `-shortest` if it truncates a few milliseconds of approved audio; allow the container duration to follow the full audio stream.

## 6. Independent acceptance gates

Do not trust worker PASS reports without inspecting:

- every long-range half-second contact sheet;
- a combined micro-gap sheet;
- GPT reference contact sheets;
- provenance and localized repairs;
- boundary/seam samples;
- a whole-video 2–5 second contact sheet.

For retained lyric sections, compare representative old/new frames with SSIM or another pixel metric. Do not impose a universal numeric threshold, but investigate outliers; high similarity across samples confirms that only normal re-encoding loss occurred.

Verify:

- full decode;
- exact frame count and container/audio duration;
- no black or unintended frozen intervals;
- decoded audio hash matches the approved baseline when stream-copied;
- lyric onset and composition timing are unchanged;
- replacement arcs causally enter and exit surrounding scenes;
- no next-lyric leakage in instrumental gaps.

## 7. Delivery

Keep:

- a full-resolution local master;
- a smaller streaming copy if upload limits require it;
- the replacement manifest;
- assembly script/filter graph;
- final QC report and checksums.

State clearly which artifact is the master and which is the streaming copy.
