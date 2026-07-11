# Worked Examples and Direction Patterns

## Example 1 — Celestial nursery song, 30 seconds

### Input

```text
Twinkle twinkle little star | 00:00–00:05
How I wonder what you are | 00:05–00:10
Bright above the sky so high | 00:13–00:18
Like a diamond in the sky | 00:18–00:23
```

Song duration: `00:30`.

### Analysis-derived timeline

| Time | Type | Direction |
|---|---|---|
| 0–5 | Lyric | Establish handmade celestial storybook; two restrained glints answer “twinkle.” |
| 5–10 | Lyric | Telescope motif deepens curiosity; “wonder” receives expanding halo. |
| 10–13 | Instrumental | Three rising notes guide camera through paper clouds; seam tears into wider sky. |
| 13–18 | Lyric | Composition expands vertically; “above” rises and “high” occupies upper field. |
| 18–23 | Lyric | Stars fold into a paper diamond; foil payoff lands on “diamond.” |
| 23–30 | Outro | Diamond unfolds into the opening star; world recedes with the musical decay. |

### Why the gaps work

The three-second break is not generic particles; it performs the song's upward transition. The seven-second outro resolves the opening motif rather than holding a dead final frame.

---

## Example 2 — Aggressive electronic hook

### Input

```text
I built a city in the static | 00:04.2–00:07.4
Now every signal says my name | 00:07.4–00:10.8
[DROP] | 00:10.8–00:15.0
Burn it bright | 00:15.0–00:16.4
Burn it bright | 00:16.4–00:17.8
```

### Visual bible

- World: black industrial broadcast chamber.
- Materials: smoked glass, red LEDs, brushed metal, magnetic interference.
- Typography: condensed uppercase, deterministic master overlay.
- Motion: restrained scan movement in verse; severe geometric impacts at drop.
- Motif: vertical signal bar.

### Direction

`04.2–10.8`: camera tracks through a wall of signal equipment. Lyrics remain stable while interference travels behind them.

`10.8–15.0` drop:

- 10.8–11.1: one-frame-feeling blackout/impact, while respecting delivery frame rate.
- 11.1–12.6: signal bars slam outward on kick pattern.
- 12.6–13.8: camera plunges through red glass tunnel.
- 13.8–15.0: all bars align into the baseline for the next lyric.

Repeated “Burn it bright” uses the same hero layout twice. The second repetition is not a new random scene: the first lights the word `BURN`; the second overloads the entire sign and transitions onward.

### Text-safety choice

Use hybrid typography because severe distortion is part of the visual language and would otherwise corrupt letters.

---

## Example 3 — Intimate piano ballad with silence

### Input

```text
Your coat is still behind the door | 00:12–00:18
I never learned to move it | 00:19.5–00:25
```

### Gap analysis

`18.0–19.5` contains an audible breath and almost no accompaniment.

Bad choice: generate a dramatic morph to fill 1.5 seconds.

Good choice:

- Let the first line release at 18.1.
- Hold the empty coat hook in silence.
- A tiny shift of window light occurs.
- The second composition begins its background anticipation at 19.2.
- The next lyric becomes visible at 19.5.

Silence is treated as an instrument.

### Visual bible

- Muted 35mm domestic interior.
- Dust, winter window light, shallow camera movement.
- Small serif typography integrated into negative wall space.
- No particles, magical glow, or busy transitions.

---

## Example 4 — Rap with dense words and ad-libs

### Input

```text
[Lead] Count every crack in the pavement while I'm racing the clock | 00:21.0–00:24.2
[Ad-lib] Go | 00:22.4–00:22.7
[Ad-lib] Tick-tock | 00:23.5–00:24.1
```

### Direction

Do not render the lead as one tiny sentence. Use two stable phrase bands:

```text
Count every crack in the pavement
while I'm racing the clock
```

- Lead line is deterministic and phrase-highlighted.
- “Go” appears as a peripheral stamped mark, then exits.
- “Tick-tock” occupies two opposite corners in alternating beats.
- Background is generated, but all dense typography is text-safe.

### Timing confidence

If automatic alignment cannot reliably place every word, highlight phrase blocks and reserve exact accents for the supplied ad-lib timings. Honest phrase-level timing beats fake syllable precision.

---

## Example 5 — Repeated pop chorus

### Chorus text

```text
We come alive when the lights go down
```

Appears three times.

### Evolution

1. **First chorus:** silhouettes in a dark room; one strip of light draws the lyric.
2. **Second chorus:** same room and composition, but walls open into a wider stage; the light strip becomes a ribbon.
3. **Final chorus:** camera reveals the room was a small box inside a city; thousands of light ribbons echo the original line.

The audience recognizes the hook instantly while receiving escalation.

---

## Example 6 — Long instrumental solo

A 24-second guitar solo cannot be one stretched image-to-video clip.

### Internal arc

| Phase | Duration | Visual function |
|---|---:|---|
| Establish | 4s | Depart from lyric scene using its recurring object. |
| Explore | 6s | Track through new environment as solo develops. |
| Intensify | 6s | Increase depth, speed, and material response. |
| Peak | 4s | Strongest visual transformation on musical climax. |
| Return | 4s | Reassemble next lyric's composition before its onset. |

Cuts follow phrasing and musical peaks, not equal four-second slices.

---

## Example 7 — Multilingual chorus

```text
I still remember | 00:31–00:34
まだ覚えている | 00:34–00:37
```

Use a font with verified Latin and Japanese support or complementary fonts designed to coexist. Render both deterministically if image/video text reliability is uncertain. Do not romanize the Japanese. Match hierarchy and emotional weight without forcing identical glyph proportions.

---

## Example 8 — Deliberately chaotic punk aesthetic

“Messy” art direction does not waive legibility.

- Generated background: photocopied paper, staples, torn posters, handheld shake.
- Exact lyric: reconstructed from a licensed distressed typeface and composited onto tracked paper scraps.
- Shake is applied to the scrap as an object, not independently to each letter.
- OCR may be weak due to distressing; human visual comparison remains mandatory.

Controlled chaos is still controlled.

---

## Transition selection examples

| Musical relationship | Transition |
|---|---|
| Smooth continuation | Matched camera movement or foreground occlusion |
| Sudden drop | Hard cut, flash, tear, impact reset |
| Rising fill | Upward track, expanding aperture, peeling layer |
| Breath/silence | Hold, fade of one element, minimal light shift |
| Chorus return | Recognizable motif re-entry, not a random wipe |
| Outro decay | Recede, dissolve, deconstruct, return to origin |

Use a small transition family consistently. Ten different transitions in thirty seconds looks like a template demo.
