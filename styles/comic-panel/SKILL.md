---
name: comic-panel
description: "Makes comic-book Shorts built from inked panels, halftone dots, speech bubbles and POW! bursts. Use for comic, superhero, panel layout, Ben-Day dots, pop action, storytelling or meme-style explainers."
---

# Comic Panel — video style skill

Comic Panel is a printed comic page in motion: panels pop onto cream paper with thick black borders, shaded with Ben-Day halftone dots, filled with primary colours, and punctuated by speech bubbles, caption boxes, speed lines and hand-lettered impact words. Think Silver Age superhero comics and Lichtenstein — loud, graphic, and very readable.

## When to use
- **Suits:** action beats and hero stories; jokes, memes and reactions; step-by-step stories told in panels; product callouts that want a pop-culture tone.
- **Avoid for:** quiet, contemplative content; realistic photography.

## Palette
- **Page cream** `#f6efd8` — page background
- **Ink black** `#111111` — panel borders, outlines, text
- **Hero red** `#d62828` — burst, cape and lettering
- **Sun yellow** `#ffd23f` — sky, burst and glow
- **Action blue** `#2d9cdb` — speed-line panel
- **Ben-Day pink** `#ff4d6d` — dots over pale yellow

Rules:
- Use flat primaries and halftone dots for shading; no gradients except as dot density.
- Outlines are always black, 4–8 px.

## Materials and texture (in code)
- Halftone: draw circles on a staggered grid (12–16 px) with radius = value*size*0.62 using a gradient function `fn(u, v)`; clip them to the panel.
- Panels are rectangles with 8 px black borders; each panel pops with `ebk` scale from its centre over 0.7 s.
- Speed lines: 48 triangular wedges radiating from a focal point, re-seeded at 10 fps for flicker, white at 55% alpha on blue.
- Starburst: `burst(x, y, innerR, outerR, points, rot)` polygons, yellow fill with 6 px black stroke, layered with a white smaller burst.
- Add 6% paper grain and a 3 px shake that decays exponentially after the POW! lands.

## Typography
- Lettering: Bangers (or Comic Neue Bold, Luckiest Guy); fallback `cursive`; caption boxes use Bangers at 22 px with +1 tracking.
- Sizes — 1080x1920: impact word 220 px, bubbles 54 px, captions 38 px; 1920x1080: 124 px, 38 px, 22 px.
- Impact words slam in with a back-ease scale and an outline stroke (10 px black, white inner); bubbles pop 6 frames after their panel.
- Use ALL CAPS, exclamation marks and ellipses.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Panel grid with 20 px gutters: one wide panel on top, two below; variations are 1+3 or 2x2.
- Keep action diagonal; point speed lines toward the subject.
- Vertical: stack panels top-to-bottom with 1–3 panels per beat; the largest panel gets the key moment.
- Bubbles overlap panel borders occasionally; tails point at speakers.

## Motion and pacing
- Panels enter with back-ease pops, 0.2–0.4 s apart; the page builds in the first 3 s.
- Hold each beat 1–1.5 s; use hard cuts or page-turn wipes for new pages.
- Speed lines and shakes run at 10 fps; everything else at 30 fps.
- POW! gets a 3 px shake decaying over 0.3 s.

## Signature moves
1. **Panel pop** — scale a bordered panel in with back-ease from its centre.
2. **Speed lines** — flickering radial wedges around the subject.
3. **POW burst** — yellow-white starburst with a lettered impact word that slams in.
4. **Halftone shade** — dot grid with radius following a gradient function.

## Sound
- **Music:** big-band brass stabs, surf guitar or energetic breakbeat (120–150 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** paper slaps on panel pops, whooshes on speed lines, a big punch hit on POW!
- **Voiceover:** excited announcer with a theatrical delivery (edge-tts voice `en-US-GuyNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; light to moderate (16 ms).
- Clip halftone drawing to the panel rectangle so dot loops stay small.
- Use fixed seeds for speed lines per 10 fps tick.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — four panels on a cream page: a halftone sunset skyline with caption box, a blue speed-line hero panel, a bubble panel and a red POW! burst with screen shake.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 6 s).
- Loop length `DUR = 8` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Use heavy black outlines.
- Pop panels in with overshoot.
- Put impact words on starbursts.
- Use halftone for every tone.

**Don't**
- Don't use soft gradients.
- Don't leave panels empty.
- Don't use more than three bubbles per page.

## Example 30 s shot list
- 0–3 s: top panel pops with a caption; VO sets up the problem.
- 3–8 s: second panel with speed lines introduces the hero.
- 8–14 s: bubble panel — hero asks the audience's question.
- 14–20 s: POW! panel answers it; shake and flash.
- 20–26 s: new page: stats in caption boxes.
- 26–30 s: final panel with the call to action; hard cut.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace panel callbacks with your own scenes (they receive `ctx, w, h, t`), reuse `dots()` and `burst()`, and edit bubble text and timings. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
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
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Bangers 38 px, black on yellow caption box with a black border, top or bottom, max two lines.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Every tone is built from halftone dots or flat fills, no smooth gradients.
- Bubble tails point to a character.
