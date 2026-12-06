---
name: brutalist
description: "Makes loud brutalist graphic-design Shorts with concrete texture, giant condensed type and hard black offset shadows. Use for brutalist, raw, concrete, bold announcements, streetwear drops, architecture or anti-polish campaigns."
---

# Brutalist — video style skill

Brutalist style takes the poured-concrete ethos into graphic design: unfinished grey concrete texture, slabs with hard black offset shadows, shouting condensed type, monospace footnotes, and hazard-orange as the only colour. It rejects polish on purpose — it is honest, heavy and loud, like brutalist architecture and 'ugly' web design from the 2010s.

## When to use
- **Suits:** streetwear, music and event announcements; architecture and design-culture stories; manifestos and punchy opinion videos; tech launches that want an anti-corporate tone.
- **Avoid for:** soft wellness or luxury content; anything that must feel delicate or friendly.

## Palette
- **Concrete** `#767470` — base texture, varied by noise
- **Slab grey** `#9f9c96` — building blocks, alternating with #b3b0aa
- **Hazard orange** `#ff5a1f` — single accent: headline slab and hazard tape
- **Pure black** `#111111` — hard shadows, outlines, text
- **Paper** `#efece4` — label slabs

Rules:
- Orange appears on at most two objects per frame; everything else is grey, black or paper.
- Never use gradients or blur; shadows are solid black offsets of 12–18 px.

## Materials and texture (in code)
- Build the concrete once: per-pixel `0.7*fbm + 0.3*hash` noise around grey 118, then add a few jagged crack polylines and 3 px bolt holes on a 240x140 grid; draw it every frame as a cached canvas.
- Slabs are rectangles with a 5 px black stroke and a black rectangle offset (+14, +14) behind them for the hard shadow.
- Window slits on towers are black rectangles on a 46 px rhythm; alternate slab greys per level for the stacked cantilever look.
- Hazard tape: orange bar with black parallelograms every 52 px, grown left-to-right as a progress device.
- Finish with a 10% overlay grain at 8 fps and a flat 8% black wash so nothing looks glossy.

## Typography
- Display: Anton or Archivo Black, uppercase, tight; fallback Impact. Mono details: Space Mono 700.
- Sizes — 1080x1920: headline 220 px, sublines 44 px, mono 28 px; 1920x1080: headline 150 px, sublines 26 px.
- Headlines enter by sliding slabs in from the left (0.7 s ease-out, 700 px offset) with no fade; exits are a hard cut.
- Always full-stop headlines (RAW.) and use slashes in sublines.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Asymmetry: tower stack on the right, text slabs stacked at left, hazard tape across the bottom.
- Slabs overlap text rows on purpose; stacking order is tower, text slabs, tape.
- Keep 60 px outer margin; text slabs can bleed off the left edge.
- Vertical layout: tower fills the upper half, three text slabs below, tape at y ≈ 1500.

## Motion and pacing
- Slabs arrive with ease-out cubic over 0.7–1.1 s, staggered 0.35 s; there is no overshoot.
- Cuts are hard, on the beat; no dissolves.
- Idle state is static — brutalism does not breathe; motion happens only on beats.
- Shots hold 1.5–2.5 s; run at 24 or 30 fps.

## Signature moves
1. **Slab slam** — slide a slab in from off-frame and stop dead on the beat; add a 3 px camera shake for two frames.
2. **Tower stack** — build the cantilever tower level by level, alternating left and right entrances.
3. **Tape grow** — hazard tape extends across the bottom as the timer.
4. **Hard cut stutter** — repeat a headline three times at 4-frame intervals before settling.

## Sound
- **Music:** distorted bass, industrial percussion or heavy minimal techno (120–140 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** concrete thuds on slab landings, metal scrapes on slides, a camera-flash click on cuts
- **Voiceover:** flat, blunt, almost deadpan — short sentences (edge-tts voice `en-US-GuyNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; light (about 6 ms) because the concrete is a cached image.
- Never regenerate the concrete per frame; build it in `init()` and `drawImage` it.
- Keep slab geometry in data so the same layout can scale to vertical.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — a grey concrete wall with a stacked slab tower, an orange RAW. headline slab, two label slabs, a BRUTALIST tag and a growing hazard-tape bar.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 6 s).
- Loop length `DUR = 8` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Use hard offsets and flat colours.
- Let type be oversized and cropped.
- Keep to one accent.
- Cut on the beat.

**Don't**
- Don't blur, glow or gradient.
- Don't center everything symmetrically.
- Don't use rounded corners.

## Example 30 s shot list
- 0–2 s: concrete wall only; tape begins growing; VO starts with a blunt claim.
- 2–6 s: tower levels slam in alternately.
- 6–12 s: orange headline slab arrives with the key word.
- 12–18 s: two label slabs add the details.
- 18–25 s: stutter-repeat the headline on the beat, stats in mono.
- 25–30 s: tape completes; hard cut to black.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Change the headline strings and slab sizes; keep the `slab()` helper and concrete cache; for vertical, move the tower to the top and re-stack slabs by changing x/y only. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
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
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Space Mono 700, 28 px, black on paper-coloured rectangle with a hard offset shadow, bottom third.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Every shadow is a solid black offset, no soft edges anywhere.
- Orange is used on no more than two elements per frame.
