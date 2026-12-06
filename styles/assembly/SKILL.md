---
name: assembly
description: "Makes product-assembly and build-sequence Shorts where parts slide in and snap together with numbered callouts. Use for assembly, snap-fit, flat-pack, modular, how-it-is-made, step-by-step build or unboxing-adjacent explainers."
---

# Assembly — video style skill

Assembly is the instruction-sheet style brought to life: clean flat parts on a soft grey studio floor, each part sliding in from off-screen, locking into place with a tiny spark and a number tag that appears beside it. It borrows from IKEA diagrams, Lego manuals and industrial design sheets — friendly, ordered, and satisfying because every piece lands exactly where it should.

## When to use
- **Suits:** how-a-product-is-built explainers; modular or snap-fit hardware; setup tutorials and step-by-step guides; feature breakdowns where parts equal features.
- **Avoid for:** organic or emotional storytelling; scenes needing realistic lighting.

## Palette
- **Studio grey** `#e9edf0` — background top (to #c8d0d6 at the floor)
- **Slate** `#37474f` — base part, labels, shadows
- **Signal orange** `#ff7043` — hero body, progress bar
- **Teal** `#26a69a` — ring or connector parts
- **Cloud** `#eceff1` — lens or window part
- **Sun yellow** `#ffca28` — small accent part (mast)

Rules:
- One saturated hero colour (orange) plus two supporting colours; the rest stays neutral grey.
- Numbers and leader lines are always slate `#263238` on light grey so the sequence reads instantly.

## Materials and texture (in code)
- Parts are flat rounded rectangles with a 6 px lighter top strip (white at 18% alpha) and a darker bottom strip (black at 15%) — that is the only shading.
- A single soft elliptical shadow (slate at 25% alpha) sits under the stack; it never moves.
- Slide-ins use `ease-out cubic` from an off-frame offset; fade alpha with `clamp(progress*3)` so a part appears as it enters.
- Snap spark: eight short white radial strokes whose radius grows 30–60 px while alpha drops from 1 to 0 over 0.5 s.
- Number tags are 18 px circles in slate with white digits, joined to the part by a 1.5 px leader that stops 14 px before it.

## Typography
- Display: Inter 900 (or Archivo Black / Montserrat ExtraBold); labels in Inter 600 with +3 px tracking; fallback `system-ui`.
- Sizes — 1080x1920: title 96 px, label 28 px, step counter 30 px; 1920x1080: title 54 px, label 16 px.
- Titles slide in from the right with a 10 frame ease-out; step counter updates instantly on each snap.
- Captions are sentence case, one line, placed under the title block rather than over the parts.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Stack the build vertically on the centre line so each new part lands on top of the previous one.
- Reserve a text column (right in landscape, top third in vertical) for title, subtitle, progress bar and step counter.
- Number tags sit on the left, parts on the centre, so leaders never cross.
- Depth order is simply bottom part first; no part ever overlaps the text column.

## Motion and pacing
- Each part: 0.6 s slide-in, then a 0.5 s spark; start the next part 1.0 s after the previous one.
- Use ease-out cubic for slides; do not overshoot — precision is the joke.
- No camera moves; the stage is fixed so the viewer tracks parts, not the frame.
- Hold the finished object for 2 s, then fade to the floor colour to loop at 30 fps.

## Signature moves
1. **Snap-in** — slide a part from an off-screen offset, land exactly on its anchor, then fire the spark ring.
2. **Numbered callout** — draw leader and circle tag 0.1 s after the part lands, fade in over 0.4 s.
3. **Progress bar** — a slim bar fills across the step range while the counter reads STEP n/5.
4. **Exploded reverse** — play parts out in reverse order at 2x speed to show disassembly or a reset.

## Sound
- **Music:** light electronic with marimba or clicky percussion (100–118 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** a short plastic click on every snap, soft whoosh on slides, ascending three-note chime on completion
- **Voiceover:** clear, friendly instructor, slightly brisk (edge-tts voice `en-US-GuyNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; trivial cost (under 10 ms per frame).
- Define parts as data (`n`, `col`, `w`, `h`, `from`, `t`, `y`) so a new product is just a new array.
- Keep the part count at 4–7; more reads as clutter in a 9:16 frame.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — five stacked parts (base, body, ring, lens, mast) snapping together with spark rings, number tags 1–5, a title block and a STEP counter on a grey studio floor.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 7 s).
- Loop length `DUR = 9` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Land every part exactly on its anchor.
- Number the parts in build order.
- Keep one hero colour.
- End with a clean hold of the completed object.

**Don't**
- Don't use perspective or 3D rotation.
- Don't let parts overshoot or bounce.
- Don't add more than two lines of text per step.

## Example 30 s shot list
- 0–2 s: empty floor, title block slides in; VO states the thing being built.
- 2–8 s: base then body slide in and snap (steps 1–2).
- 8–14 s: ring and lens land with sparks (steps 3–4).
- 14–19 s: mast drops in; progress bar completes.
- 19–25 s: hold on finished product; callout labels name each feature.
- 25–30 s: reverse-explode 2x speed or end card with the call to action.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace the `parts` array with your product's pieces and offsets, keep the spark, tag and progress code unchanged, and move the title block to the top third for vertical output. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
4. **Make it deterministic.** `render(t)` must be a pure function of `t`; test it by calling `render(1.3)`, `render(5)`, `render(1.3)` and diffing the pixels (they must match). Check that `?t=0` and `?t=DUR` give a clean first and last frame.
5. **Render frames and encode.** Capture with Playwright, then encode silent video:
```bash
node capture.js            # for i in 0..DUR*30: page.evaluate(`render(${i/30})`); save frames/%05d.png
ffmpeg -framerate 30 -i frames/%05d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 silent.mp4
```
6. **Voiceover.** Generate speech and word timings, then retime beats if the audio is longer than the plan:
```bash
edge-tts --voice en-US-GuyNeural --rate=+0% --file vo.txt --write-media vo.mp3 --write-subtitles vo.vtt
```
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Inter 600, 28 px, white on slate pill, one line, centred under the title block.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Every part has a number tag and leader, and the tags are in order.
- The spark appears on the frame the part lands, not before.
