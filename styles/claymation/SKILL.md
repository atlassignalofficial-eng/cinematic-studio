---
name: claymation
description: "Makes claymation-style Shorts with plasticine characters, thumbprint texture and stop-motion timing on twos. Use for claymation, plasticine, stop-motion character, Aardman-like, kids, cute explainers or playful brand mascots."
---

# Claymation — video style skill

Claymation is plasticine come alive: soft rounded forms, chunky pastel colours, visible fingerprint dimples, little lopsided eyes, and motion shot on twos at 12 frames per second so it jitters charmingly. It borrows from British stop-motion shorts and children's TV — warm, handmade, funny, and forgiving of imperfection.

## When to use
- **Suits:** mascot and character-led stories; kids' education and cute explainers; comedic product intros; playful holiday and greeting content.
- **Avoid for:** technical precision or corporate seriousness; photoreal product shots.

## Palette
- **Sky blue** `#8fd0e8` — backdrop gradient top
- **Pale blue** `#c7ecf5` — backdrop bottom
- **Hero orange** `#ff8a3d` — main character
- **Meadow green** `#78c46b` — hills (#5fb35a, #8bd17a variants)
- **Worm purple** `#b57edc` — secondary character
- **Petal pink** `#ff7aa8` — flowers and details

Rules:
- Use saturated pastel clay colours; every object must read as a lump of material, not a flat vector.
- Keep the background simpler than the characters.

## Materials and texture (in code)
- Each clay ball is a radial gradient (highlight at −35%, −40% of radius, dark rim at the edge) so it looks lit from the upper left.
- Add dimples: 40–60 translucent dark ellipses (9% black) and 40 lighter ones (10% white) at fixed seeds inside the clipped ball — the fingerprint texture.
- Quantise time: `fr = floor(t*12)`, `t = fr/12`, and re-seed jitter from `fr` so shapes wobble by ±1.5 px every frame.
- Squash and stretch: scale x/y inversely around the contact point on landings (0.78–0.88) and stretch during rises (1.1–1.2).
- Add a very subtle global light flicker (3–7% warm overlay, re-seeded per frame) to imitate lamps on a miniature set.

## Typography
- Display: Baloo 2, Fredoka or Chewy; fallback `system-ui` rounded; text can be clay letters (built from balls) for titles.
- Sizes — 1080x1920: title 140 px, caption 52 px; 1920x1080: title 90 px, caption 34 px.
- Titles pop in with a 3-frame squash overshoot at 12 fps; exits are hops off screen.
- Keep to one or two words per caption; clay type should be chunky and uneven.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Hero in the lower third on a hill line; sky takes the upper 45%.
- Secondary characters sit in the opposite third to balance the frame.
- Layering: sky, clouds, far hill, near hill, flowers, characters, foreground bits.
- Vertical: stack hills near the bottom 30% and put the hero at 60% height.

## Motion and pacing
- Everything moves on twos (12 fps); do not interpolate between frames.
- Hops: 1.25 hops per second with a 0.12 anticipation squash before takeoff.
- Use ease-out for rises and ease-in for falls; do not use smooth tweening for secondary motion.
- Hold on a character for 8–12 frames of settle after each action.

## Signature moves
1. **Hop-and-squash** — ellipse stretch on rise, squash on landing with 0.12 s anticipation.
2. **Worm wiggle** — chain of balls with a sine phase offset per segment.
3. **Boil** — re-seed ±1.5 px jitter every frame for the handmade shimmer.
4. **Clay title** — build title letters from balls and let them wobble on twos.

## Sound
- **Music:** ukulele, bassoon or quirky pizzicato with light percussion (100–125 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** squelchy boings, wet pops, tiny cartoon whistles, foley of clay being pressed
- **Voiceover:** cheerful, a little silly, enunciating with variation (edge-tts voice `en-AU-NatashaNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; cost is low (about 20 ms worst-case).
- Never use CSS filters for texture; re-seed `rng(fr*31+7)` each frame for jitter so frames are reproducible.
- Draw balls with cached gradients if you add more than ~60 clay objects.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — a bouncing orange clay character with button eyes on green clay hills, a purple clay worm, clay clouds and flowers, all jittering at 12 fps.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 2.4 s).
- Loop length `DUR = 8` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Shoot on twos and let the wobble show.
- Show fingerprints and dimples.
- Exaggerate squash and stretch.
- Pick friendly, saturated colours.

**Don't**
- Don't smooth the motion to 30 fps tweens.
- Don't use hard black outlines.
- Don't make surfaces perfectly glossy.

## Example 30 s shot list
- 0–2 s: empty hills, clouds drift; the hero hops in; VO hook.
- 2–8 s: hero hops across, pausing to look at the camera.
- 8–14 s: the worm arrives and wiggles; first fact in a clay caption.
- 14–20 s: flower pop — petals scale in; second fact.
- 20–26 s: hero reacts (squash, wide eyes) to the key claim.
- 26–30 s: hop out; end card made of clay letters.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Keep the `ball()` function, jitter and hop code; replace the character with your mascot built from balls, and replace the worm with a secondary prop. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
4. **Make it deterministic.** `render(t)` must be a pure function of `t`; test it by calling `render(1.3)`, `render(5)`, `render(1.3)` and diffing the pixels (they must match). Check that `?t=0` and `?t=DUR` give a clean first and last frame.
5. **Render frames and encode.** Capture with Playwright, then encode silent video:
```bash
node capture.js            # for i in 0..DUR*30: page.evaluate(`render(${i/30})`); save frames/%05d.png
ffmpeg -framerate 30 -i frames/%05d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 silent.mp4
```
6. **Voiceover.** Generate speech and word timings, then retime beats if the audio is longer than the plan:
```bash
edge-tts --voice en-AU-NatashaNeural --rate=+0% --file vo.txt --write-media vo.mp3 --write-subtitles vo.vtt
```
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Baloo 2 52 px, white with chunky brown outline, no background shape, bottom third.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Motion visibly steps at 12 fps (no tweening in between).
- Every object shows a highlight and dimples.
