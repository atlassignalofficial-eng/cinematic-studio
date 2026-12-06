---
name: charcoal
description: "Makes smudgy charcoal-drawing Shorts built stroke by stroke with soft shadows and paper grain. Use for charcoal, sketchbook, art-process, moody studies, portraits or atmospheric educational videos."
---

# Charcoal — video style skill

Charcoal is a drawing that builds itself: pale newsprint-grey paper, hundreds of semi-transparent smudged strokes forming a sphere and cube, deep soft shadows, and highlights lifted out with an eraser. It evokes academic still-life studies and gestural figure drawing — moody, tactile, monochrome, and a little imperfect.

## When to use
- **Suits:** art-process and study videos; moody atmospheric intros and chapter cards; portrait or still-life reveals; quiet educational explainers about form and light.
- **Avoid for:** bright playful promos; text-dense data content.

## Palette
- **Newsprint** `#e9e6df` — paper
- **Charcoal black** `#1a1a1a` — stroke colour at 5–25% alpha
- **Smudge grey** `#555555` — blurred mid-tones
- **Eraser white** `#ffffff` — lifted highlights at 55% alpha
- **Shadow ink** `rgba(30,30,30,0.55)` — ground line

Rules:
- Stay monochrome; use alpha, not new hues, to make tones.
- Darkest values must come from overlapping many strokes, never a flat fill.

## Materials and texture (in code)
- Pre-generate strokes in `init()`: each has position, angle (about −0.8 rad for hatching), length 20–60 px, width 5–14 px, alpha 0.05–0.45; probability follows a Lambert term so shadow sides get more strokes.
- Draw the first `k` strokes each frame (`k = N * eio(progress)`) into an offscreen layer with round caps, then composite the layer with `filter: blur(2.5px)` plus a second unblurred pass at 55% alpha for smudge-plus-grit.
- Paper grain: per-pixel ±13 noise in `init()`; overlay it again with `screen` at 35% to let paper tooth break the strokes.
- Cast shadows are horizontal stroke fields clipped to an ellipse; cube faces use different densities (light top, mid left, dark right).
- Draw contour strokes last in short overlapping dabs with 50% alpha, then add a 25% vignette.

## Typography
- Display: Cormorant Garamond italic (or EB Garamond italic); fallback `serif`; lowercase titles feel like pencilled captions.
- Sizes — 1080x1920: title 72 px, caption 40 px; 1920x1080: title 44 px, caption 28 px.
- Titles fade in over 12 frames at 70% alpha and exit by fading out 8 frames — never slide.
- Captions sit low-contrast grey; avoid pure black text.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Place objects on a low table line at ~75% height with 20% empty paper above for breathing room.
- Use the rule of thirds: sphere left third, cube right third, cast shadow bridging them.
- Vertical: stack sphere above cube or draw a single hero centrally with the table line at y ≈ 1300.
- Leave 100 px blank margin; charcoal drawings bleed softly, not to the edge.

## Motion and pacing
- Stroke build follows ease-in-out across 7+ seconds; early strokes are big gestures, later ones fine detail.
- Hold at least 1.5 s on the finished drawing.
- No camera motion; optionally breathe the vignette ±3%.
- 24 fps suits the sketchy feel; 30 is fine for Shorts.

## Signature moves
1. **Gesture build** — render strokes in shuffled order so form emerges from scribble.
2. **Smudge pass** — blur the stroke layer 2.5 px then re-draw sharp at 55% alpha.
3. **Eraser lift** — draw white strokes at 55% alpha along the light side near the end.
4. **Ground line draw** — a 5 px dark stroke traced left to right under the objects in the first 2 s.

## Sound
- **Music:** sparse piano, bowed double bass or ambient drone (60–80 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** dry charcoal scratch for strokes, a soft paper tap, finger-smudge swishes
- **Voiceover:** low, reflective whisper-adjacent narration (edge-tts voice `en-GB-RyanNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; moderate cost (up to ~56 ms per frame near the end).
- Drawing up to thousands of strokes per frame is the cost driver; cap at ~3,500 and use `lineCap = 'round'` strokes only.
- The stroke layer is rebuilt every frame (determinism) — use one offscreen canvas and clear it, not a new canvas.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — a charcoal sphere and a cube with a long cast shadow on newsprint paper, built stroke by stroke over 7 s with a pencil-grey caption.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 7.5 s).
- Loop length `DUR = 9` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Build the drawing progressively.
- Keep tonal range soft and smoky.
- Use eraser highlights sparingly.
- Show paper texture in light areas.

**Don't**
- Don't use hard vector outlines for everything.
- Don't introduce colour.
- Don't over-sharpen strokes.

## Example 30 s shot list
- 0–3 s: blank paper, ground line draws; VO hooks.
- 3–9 s: broad gestural masses of the first object appear.
- 9–15 s: the second object and cast shadow build.
- 15–22 s: tonal refinement and cross strokes; key facts as captions.
- 22–27 s: eraser highlights and contour dabs.
- 27–30 s: hold, fade to paper.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace the sphere/cube stroke generators with your subject (a silhouette mask or lighting function) and keep the layer, blur and tooth compositing. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
4. **Make it deterministic.** `render(t)` must be a pure function of `t`; test it by calling `render(1.3)`, `render(5)`, `render(1.3)` and diffing the pixels (they must match). Check that `?t=0` and `?t=DUR` give a clean first and last frame.
5. **Render frames and encode.** Capture with Playwright, then encode silent video:
```bash
node capture.js            # for i in 0..DUR*30: page.evaluate(`render(${i/30})`); save frames/%05d.png
ffmpeg -framerate 30 -i frames/%05d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 silent.mp4
```
6. **Voiceover.** Generate speech and word timings, then retime beats if the audio is longer than the plan:
```bash
edge-tts --voice en-GB-RyanNeural --rate=+0% --file vo.txt --write-media vo.mp3 --write-subtitles vo.vtt
```
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Cormorant italic 40 px, 70% grey on newsprint with no background pill, bottom third.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Strokes are visible (not a smooth gradient) at 100% zoom.
- Whites are paper-coloured, not pure white.
