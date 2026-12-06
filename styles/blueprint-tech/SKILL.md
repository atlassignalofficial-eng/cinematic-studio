---
name: blueprint-tech
description: "Makes technical-drawing explainer Shorts: white linework on cobalt blueprint paper with dimension lines and title blocks. Use for blueprint, engineering, schematic, CAD, architecture, mechanism, how-it-works or specs videos."
---

# Blueprint Tech — video style skill

Blueprint Tech is the cyanotype engineering drawing: cobalt paper, a fine drafting grid, white hairline geometry that draws itself on, dimension arrows, centre-lines and a title block in the corner. Think of old draughtsman's plans and modern CAD sheet exports — precise, cold, trustworthy. It makes mechanisms and systems feel designed rather than illustrated.

## When to use
- **Suits:** how-it-works and mechanism explainers; hardware, architecture and engineering stories; spec sheets and feature breakdowns; tech history and patents.
- **Avoid for:** emotive human stories; bright consumer lifestyle content.

## Palette
- **Cobalt paper** `#0f3d8c` — background (with a radial lift to #3c78dc at 35%)
- **Chalk white** `#ffffff` — all geometry, labels and borders
- **Soft blue** `#cfe3ff` — secondary notes and revision text
- **Grid blue** `rgba(255,255,255,0.08)` — minor grid; 0.2 alpha for 100 px majors
- **Signal cyan** `#7fd8ff` — optional highlight for the part being discussed

Rules:
- Only white (and rarely cyan) draws; never fill shapes except the title block.
- Line weight carries hierarchy: 2.5 px for part outlines, 1.5 px for dimensions, dashed 1.3 px for centre-lines.

## Materials and texture (in code)
- Draw the grid every 20 px with 8% white and every 100 px with 20% white; a radial gradient adds a gentle paper vignette.
- Line drawing uses partial polylines or `setLineDash([L, L])` with an animated `lineDashOffset`; gears are generated as polygons with `teeth*4` points.
- Dimension lines: two extension lines, one dimension line offset by 100–235 px, filled arrowheads 14 px long, text rotated for vertical dims.
- Centre-lines use dash pattern `[16, 6, 3, 6]` at 70% alpha.
- Frame the sheet with a 2.5 px outer border plus a 1 px inner border 10 px inside, and a title block of three cells.

## Typography
- Mono only: IBM Plex Mono or Share Tech Mono; fallback `monospace`. Titles 700 with +6 px tracking.
- Sizes — 1080x1920: title 44 px, dimensions 26 px, notes 22 px; 1920x1080: title 30 px, dimensions 15 px, notes 13 px.
- Annotations type on with a 0.25 s alpha fade after their line finishes; titles never animate position.
- Use uppercase drawing numbers (BP-0426), scale ratios and unit tags to sell authenticity.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Place the main assembly slightly left of centre with the secondary view right and a title block bottom-right.
- Keep 40 px between content and the double border.
- Dimensions stack outward from the part so nothing crosses linework.
- For vertical, stack the views top-to-bottom and shrink the title block to a strip above y 1500.

## Motion and pacing
- Line draws use ease-out cubic over 1.5–2.5 s, staggered 0.5–1 s apart.
- Gears rotate at 0.15 rad/s with a meshing ratio (-1.6) once drawn; they never stop turning.
- Dimensions appear only after their part completes; title block last at 6–7.5 s.
- 30 fps; a slow 2% zoom is acceptable, nothing else moves.

## Signature moves
1. **Draw-on** — stroke geometry progressively with dash offset so lines draw themselves.
2. **Dimension snap** — extension lines and arrows scale from the part outward over 0.4 s with the text popping in last.
3. **Leader callout** — a 1.5 px elbow line from a feature to an uppercase mono note.
4. **Title block fill** — three cells draw, then text types in with sheet number, scale and revision.

## Sound
- **Music:** minimal synth pulses with a ticking hi-hat (90–110 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** pencil scratch on line draws, soft click on dimension snaps, a low relay thunk on the title block
- **Voiceover:** calm, precise, engineer-like with flat intonation (edge-tts voice `en-US-ChristopherNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; cost is low (about 7 ms per frame).
- Use integer coordinates and `lineWidth` multiples of 0.5 to avoid blurry hairlines.
- Pre-compute gear polygons per tooth count; only the rotation changes per frame.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — two meshing gear schematics, a shaft side view with centre-lines, three dimension callouts, an elbow note and a drawing title block on a cobalt grid sheet.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 7 s).
- Loop length `DUR = 9` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Draw geometry on rather than fading it in.
- Use real-looking units, tolerances and drawing numbers.
- Keep everything in white on blue.
- Show at least one dimension per part.

**Don't**
- Don't add colour fills or photos.
- Don't use proportional fonts.
- Don't let dimension text overlap lines.

## Example 30 s shot list
- 0–3 s: grid and border appear; the first outline begins to draw while VO names the system.
- 3–9 s: main assembly finishes drawing; gears start to turn.
- 9–15 s: centre-lines and the secondary view draw on.
- 15–21 s: dimensions snap in one by one with the key numbers spoken.
- 21–26 s: elbow note and title block fill.
- 26–30 s: hold; the sheet fades to blue and loops.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace the `gear()` calls with your own outlines (polylines or paths with known length), keep `dim()`, the grid and the title block, and update the drawing number and scale text. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
4. **Make it deterministic.** `render(t)` must be a pure function of `t`; test it by calling `render(1.3)`, `render(5)`, `render(1.3)` and diffing the pixels (they must match). Check that `?t=0` and `?t=DUR` give a clean first and last frame.
5. **Render frames and encode.** Capture with Playwright, then encode silent video:
```bash
node capture.js            # for i in 0..DUR*30: page.evaluate(`render(${i/30})`); save frames/%05d.png
ffmpeg -framerate 30 -i frames/%05d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 silent.mp4
```
6. **Voiceover.** Generate speech and word timings, then retime beats if the audio is longer than the plan:
```bash
edge-tts --voice en-US-ChristopherNeural --rate=+0% --file vo.txt --write-media vo.mp3 --write-subtitles vo.vtt
```
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: IBM Plex Mono 600, 26 px, white text on translucent cobalt strip, bottom third.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- No line is blurry (check at 100% zoom) and every dimension has two arrowheads.
- Title block text is legible at phone size.
