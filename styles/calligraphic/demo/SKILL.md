---
name: calligraphic
description: "Makes calligraphy Shorts where a broad-nib pen writes script on parchment with ink flourishes. Use for calligraphy, lettering, handwriting art, quotes, invitations, poetry, wedding or heritage videos."
---

# Calligraphic — video style skill

Calligraphic is the pleasure of watching a pen write: warm parchment, flowing script revealed left-to-right by a moving nib, thick-and-thin flourish strokes, and a vermilion illuminated initial. It borrows from medieval manuscripts, Spencerian script and modern lettering reels — contemplative, elegant, slightly ceremonial.

## When to use
- **Suits:** quotes, poems and invitations; heritage, wedding, luxury and stationery brands; lettering and art process videos; motivational one-liners with gravitas.
- **Avoid for:** fast data or technical explainers; hard-sell, high-energy promos.

## Palette
- **Parchment** `#f1e2bd` — centre of the page (edges fall to #cfae78)
- **Ink** `#241913` — script and flourishes
- **Vermilion** `#b3261e` — initial block, wax seal and spiral accent
- **Gilt** `#f3dfa0` — letter on the initial
- **Fibre brown** `rgba(120,80,30,0.07)` — stains and paper fibres

Rules:
- Ink is near-black brown, never pure black; red is for one element only.
- Backgrounds are warm and vignetted; keep contrast around 10:1 for the script.

## Materials and texture (in code)
- Parchment: radial gradient from #f1e2bd to #cfae78 plus ~260 tiny translucent ellipses (fibre stains) with fixed seeds.
- Script reveal: set a clip rectangle that grows with the pen position (`eio` of progress) and draw the whole text beneath it; add a nib wedge polygon at the reveal edge.
- Flourishes sample a Bezier polyline and, per segment, set `lineWidth = 2 + 9*|sin(angle - 0.75)|` — that angle-based width is the broad-nib effect.
- The spiral is a decaying radius loop drawn with the same pen function in vermilion.
- Finish with a vignette (35% brown) and slow-flickering 5% grain; add a double hairline frame at 50 px.

## Typography
- Script: Great Vibes, Alex Brush or Playlist Script; fallback `cursive`. Small caps and labels: Cinzel with +8 px tracking.
- Sizes — 1080x1920: script 150 px (two lines), label 34 px; 1920x1080: script 78 px, label 24 px.
- Text is never faded: it is written (0.9–3.5 s per line); the label fades in last.
- Exit by letting ink 'dry' — drop alpha to 0 over 0.5 s at the loop point.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Place the initial at top-left, the script right of it on a loose baseline, the flourish sweeping under it.
- Keep text lines centred vertically with at least 160 px above and below.
- Vertical: stack two or three script lines centrally; put the flourish and label in the lower half.
- Frame lines at 50 px give a manuscript page feel; never crop the script.

## Motion and pacing
- Pen speed follows ease-in-out per line (about 2.5 s for 28 characters) with a tiny vertical jitter on the nib.
- Flourishes draw after the text, 2–2.5 s, ease-out.
- Hold 1–1.5 s after the final stroke; no camera movement.
- 30 fps; slow vignette breathing is optional.

## Signature moves
1. **Pen reveal** — clip-rect progress plus nib polygon at the leading edge.
2. **Broad-nib flourish** — per-segment width driven by stroke angle.
3. **Illuminated initial** — vermilion square with a gilt letter and gold keyline, fading in at 0.2–1.2 s.
4. **Ink-dry fade** — alpha of the whole page drops over 0.5 s before looping.

## Sound
- **Music:** solo cello, lute or soft piano with a hint of reverb (60–80 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** quill scratch matched to the reveal speed, a faint paper rustle, soft wax-stamp thump for the seal
- **Voiceover:** slow, intimate and reflective, with pauses between lines (edge-tts voice `en-GB-SoniaNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; light (about 15 ms worst case).
- Cache the parchment in an offscreen canvas if you add more stains.
- Script fonts may fall back to cursive; check the fallback width so the clip rect fully reveals the text.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — a parchment page with a red illuminated S, two lines of Great Vibes script revealed by a pen nib, a thick-thin flourish, a vermilion spiral and a small caption.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 8.3 s).
- Loop length `DUR = 9` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Write text on instead of fading it.
- Keep the page warm and vignetted.
- Use one red accent.
- Leave generous margins.

**Don't**
- Don't use sans-serif or bold block fonts.
- Don't add drop shadows to the script.
- Don't speed the pen up for more words — shorten the quote.

## Example 30 s shot list
- 0–3 s: blank parchment, initial fades in; VO sets the theme.
- 3–10 s: line one is written with VO speaking it.
- 10–17 s: line two is written; pen lifts for a 0.5 s beat.
- 17–23 s: flourish draws beneath the text.
- 23–27 s: vermilion spiral or seal stamps; label fades in.
- 27–30 s: ink-dry fade to parchment.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Replace the two strings and reveal times with your quote; set a third line if needed, update the flourish polyline, and keep `pen()` for any added ornament. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
4. **Make it deterministic.** `render(t)` must be a pure function of `t`; test it by calling `render(1.3)`, `render(5)`, `render(1.3)` and diffing the pixels (they must match). Check that `?t=0` and `?t=DUR` give a clean first and last frame.
5. **Render frames and encode.** Capture with Playwright, then encode silent video:
```bash
node capture.js            # for i in 0..DUR*30: page.evaluate(`render(${i/30})`); save frames/%05d.png
ffmpeg -framerate 30 -i frames/%05d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 silent.mp4
```
6. **Voiceover.** Generate speech and word timings, then retime beats if the audio is longer than the plan:
```bash
edge-tts --voice en-GB-SoniaNeural --rate=+0% --file vo.txt --write-media vo.mp3 --write-subtitles vo.vtt
```
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Cinzel 34 px, +8 tracking, ink on parchment pill; do not caption script lines that are already on screen.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- The nib wedge sits exactly at the right edge of the reveal.
- Script remains legible at phone size (x-height over 40 px in vertical).
