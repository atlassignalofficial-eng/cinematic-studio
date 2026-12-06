---
name: before-after
description: "Makes transformation Shorts with a split-screen wipe between a dull before and a vivid after. Use for before and after, makeover, renovation, edit, grade, restoration, glow-up, results or comparison videos."
---

# Before / After — video style skill

Before / After is a single scene told twice: the left side is dim, grey and noisy, the right side is warm, saturated and crisp, and a glowing divider sweeps between them. The pleasure is the contrast and the wipe itself — referencing renovation reels, photo-editor demos and product result ads. The scene must be identical in both states so the viewer's eye only reads the change.

## When to use
- **Suits:** makeovers, renovations, restorations and edits; skincare, fitness or habit results; software or grading demos; side-by-side product comparisons.
- **Avoid for:** stories with no measurable change; scenes where before and after cannot share the same framing.

## Palette
- **Before grey** `#6c7076` — desaturated sky and mood
- **Before dust** `#8a8c8d` — ground, walls and distant surfaces
- **After sky blue** `#2f80ed` — top of the vivid sky gradient
- **After glow** `#ffb36b` — horizon warmth in the after state
- **After grass** `#43a85f` — saturated foliage and ground
- **Divider white** `#ffffff` — slider line, handle and labels

Rules:
- Both halves share exactly the same geometry; only colour, light, noise and clutter change.
- The after state may use at most one warm accent (orange labels) so the grade is the hero.

## Materials and texture (in code)
- Render the scene twice with one function `scene(ctx, after)`; the before pass clips to the left of the slider and draws 25% overlay grain at 12 fps.
- Desaturate by choosing grey palettes, not CSS filters, so output stays deterministic and cheap.
- Add clutter only to the before state (dark smudges, dull cloud shapes) and sparkle details (flowers, bright windows) only to the after state.
- The divider is a 4 px white line plus a 28 px handle with a 16 px shadow blur and two tiny chevrons.
- Sky and cloud drift continue behind the wipe, so the scene feels live rather than two stills.

## Typography
- Display: Inter 800 (or Poppins SemiBold) uppercase with +4 px tracking inside 150x48 px pills.
- Sizes — 1080x1920: labels 28 px, headline 72 px; 1920x1080: labels 22 px, headline 48 px.
- BEFORE pill is dark translucent, AFTER pill is orange; they fade out when the slider gets within 200 px of their edge.
- Headline text is placed in the sky area and never crosses the divider.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Divider travels the full width on a sine so it spends the most time near centre and the extremes are brief.
- Keep the focal subject (house, face or product) on the centre line so the wipe crosses it mid-reveal.
- For vertical, rotate the wipe to horizontal (top = before, bottom = after) and keep the handle on the right edge.
- Reserve a headline strip at the top 220 px, labels at the corners.

## Motion and pacing
- Slider motion: sinusoidal, one full sweep per 8 s loop; use slow-in slow-out only.
- A hard cut between the two states is also allowed at beat drops — a 2-frame white flash.
- Background drift (clouds 14 px/s) must continue during holds.
- Run at 30 fps; film grain on the before side at 12 fps for a stuttering analog feel.

## Signature moves
1. **Slider sweep** — a sine-driven wipe that reveals the after state with a white handle.
2. **Flash cut** — a two-frame white flash on the beat followed by the after state fully shown.
3. **Grade pop** — animate saturation by crossfading palettes over 0.4 s at the moment the divider passes.
4. **Hold and compare** — park the slider at 50% for 1 s so both states can be read.

## Sound
- **Music:** uplifting pop-electronic that builds, with a riser before the reveal (105–125 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** whoosh on the sweep, a bright shimmer when the divider passes the subject, soft thud on the flash cut
- **Voiceover:** confident, proud, a little amazed (edge-tts voice `en-US-AriaNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; two scene passes per frame, about 10 ms in testing.
- Draw the after scene once as the base, then clip and redraw only the before side.
- Use `fbm` and fixed seeds for clouds and hills so both states match exactly.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — a house, trees and hills drawn in a grey, grainy before state on the left and a golden-hour after state on the right, with a moving white slider and BEFORE/AFTER pills.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 4 s).
- Loop length `DUR = 8` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Keep identical framing in both states.
- Show the unattractive state first and long enough to feel it.
- Let the divider pass the subject slowly.
- Label both halves.

**Don't**
- Don't change the camera between before and after.
- Don't over-grade the before state to the point of absurdity.
- Don't cover the divider with captions.

## Example 30 s shot list
- 0–3 s: full before, slider at left; hook asks what changed.
- 3–8 s: slow reveal sweep with VO naming the first improvement.
- 8–14 s: slider returns to centre and pauses; compare detail on the subject.
- 14–20 s: flash cut to full after; name the second improvement.
- 20–26 s: a gentle push-in on the after state with the result stat.
- 26–30 s: call to action over the after state; loop back to grey.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace `scene()` with your subject drawn as `scene(ctx, after)`; keep the slider, clip and label code; add a second `after2` state if you need a three-way reveal. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
4. **Make it deterministic.** `render(t)` must be a pure function of `t`; test it by calling `render(1.3)`, `render(5)`, `render(1.3)` and diffing the pixels (they must match). Check that `?t=0` and `?t=DUR` give a clean first and last frame.
5. **Render frames and encode.** Capture with Playwright, then encode silent video:
```bash
node capture.js            # for i in 0..DUR*30: page.evaluate(`render(${i/30})`); save frames/%05d.png
ffmpeg -framerate 30 -i frames/%05d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 silent.mp4
```
6. **Voiceover.** Generate speech and word timings, then retime beats if the audio is longer than the plan:
```bash
edge-tts --voice en-US-AriaNeural --rate=+0% --file vo.txt --write-media vo.mp3 --write-subtitles vo.vtt
```
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Inter 800, 28 px, white with 8 px black shadow, at top 260 px, 1–2 lines.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Left and right geometry matches pixel for pixel.
- Labels hide before they collide with the slider.
