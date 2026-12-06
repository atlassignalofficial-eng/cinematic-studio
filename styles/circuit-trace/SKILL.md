---
name: circuit-trace
description: "Makes PCB-themed tech Shorts with copper traces, glowing data pulses and a chip. Use for circuit, electronics, PCB, chip, hardware, AI-compute, IoT or maker-culture videos."
---

# Circuit Trace — video style skill

Circuit Trace is the green-board look: dark solder-mask green, gold copper traces routed at 45 degrees, ring-shaped vias, a black QFP chip in the middle, white silkscreen labels, and bright pulses racing along the lines. It references PCB design software and macro photos of motherboards — dense, orderly, nerdy and quietly glowing.

## When to use
- **Suits:** hardware, chip and electronics explainers; AI and compute infrastructure stories; maker and repair videos; network or data-flow concepts.
- **Avoid for:** organic, handmade or romantic topics; daylight lifestyle content.

## Palette
- **Solder-mask green** `#04251a` — board base, gradient to #073a28
- **Copper gold** `#e8b94a` — trace core (outline #b8860b)
- **Pulse mint** `#3cffaa` — travelling signal glow
- **Chip black** `#14171a` — IC package
- **Silkscreen white** `#ffffff` — labels at 75–85% alpha
- **Pin brass** `#d6a53a` — pins and mounting holes

Rules:
- Traces stay gold; only pulses and tiny LEDs may glow.
- All geometry follows orthogonal or 45 degree directions.

## Materials and texture (in code)
- Build traces as polylines with right and 45 degree bends from every chip pin; draw two strokes (7 px dark gold, 4 px bright gold) with round joins.
- Vias are an 18 px gold disc with a 8 px board-coloured hole at each trace end.
- Pulses use `polyAt(path, d)` to find their point; draw a radial gradient glow (22 px radius) so it reads as light.
- The chip is a rounded rectangle with 16x10 px pins; add a 12 px LED square whose alpha follows `0.4 + 0.4*sin(5t)`.
- Add a faint 24 px grid and 4 gold mounting holes in the corners; finish with a green-tinted vignette.

## Typography
- Mono: IBM Plex Mono 600–700 (or Share Tech Mono); fallback `monospace`; uppercase refs like R12, C7, U1.
- Sizes — 1080x1920: title 56 px, refs 26 px, chip label 34 px; 1920x1080: title 26 px, refs 14 px.
- Labels appear when their component finishes drawing: fade in over 8 frames, never slide.
- Titles are letter-spaced +6 px and sit at the bottom-left like silkscreen.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Centre the chip; fan traces left and right and up and down so the layout is balanced.
- Place a single power label top-right and the title bottom-left.
- Keep traces at least 14 px apart, with outer traces curving to the borders.
- Vertical: rotate the board 90 degrees so the chip sits at 45% height and the fans run up and down.

## Motion and pacing
- Traces draw on over 1.7 s, staggered 0.05 s per trace; chip pops in at 1.5–2.5 s.
- Pulses travel at 220 px/s, one per trace with phase offset; they loop forever.
- No camera move; at most a slow 1.02x zoom into the chip.
- 30 fps; pulses should never freeze, only the draw-on is a one-shot.

## Signature moves
1. **Route-on** — draw each trace polyline from the chip outward with ease-out.
2. **Data pulse** — radial glow dot that travels along every finished trace.
3. **Chip boot** — chip fades in then the LED starts to blink.
4. **Silkscreen stamp** — white labels and rectangles fade in at 75% alpha.

## Sound
- **Music:** arpeggiated synthwave or glitchy IDM (110–128 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** short digital blips as traces finish, soft relay clicks on the chip boot, data-whoosh pulses
- **Voiceover:** crisp, informed engineer with a quick tempo (edge-tts voice `en-US-ChristopherNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; light (about 12 ms).
- Pre-build trace polylines once in `init()`; compute lengths once for the pulse code.
- Use at most ~30 traces; glows on each pulse are the main cost.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — a green PCB with 28 gold traces fanning out from a CT-8800 chip, vias, glowing pulses, silkscreen labels and corner mounting holes.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 5 s).
- Loop length `DUR = 8` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Route traces at 45 degrees only.
- Light pulses, not traces.
- Use silkscreen labels to explain parts.
- Keep the layout balanced around the chip.

**Don't**
- Don't use curved traces.
- Don't introduce non-green board colours.
- Don't flood the frame with pulses.

## Example 30 s shot list
- 0–2 s: bare green board; first traces start; VO hooks.
- 2–7 s: left and right fans draw on and chip appears.
- 7–13 s: pulses start; callout labels explain inputs.
- 13–19 s: top and bottom fans complete; LED starts blinking.
- 19–26 s: zoom 2% to the chip as the key stat appears.
- 26–30 s: hold with pulses, fade to board colour.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace the trace generator with routes to your own component positions, rename the chip and silkscreen labels, and keep `trace()`/`polyAt()` for draw-on and pulses. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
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
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: IBM Plex Mono 600, 26 px, white on 60% board-green strip, bottom third.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Every trace bend is orthogonal or 45 degrees.
- Pulses stay on the trace path with no sideways drift.
