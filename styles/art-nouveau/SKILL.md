---
name: art-nouveau
description: "Makes decorative Art Nouveau explainer and storytelling Shorts with whiplash curves, gold halos, lilies and arched panels. Use when the user asks for art nouveau, Mucha-style, botanical ornament, elegant heritage, perfume, tea or cultural videos."
---

# Art Nouveau — video style skill

Art Nouveau is the 1890s poster look: long sinuous whiplash lines, flowers and stems that grow into the frame itself, flat jewel-like colour held in dark olive outlines, and a circular halo behind the hero. Think of Alphonse Mucha's lithograph posters and Parisian metro entrances — calm, ornamental, handmade, and slightly sentimental. Everything curves; nothing is a hard rectangle except the type banner.

## When to use
- **Suits:** heritage and luxury brands (tea, perfume, cosmetics, jewellery); poetry, literature and art-history explainers; seasonal or nature stories and quote cards; music and festival announcements with a romantic tone.
- **Avoid for:** fast technical or data-heavy content; anything that needs a modern, neutral or gritty feel.

## Palette
- **Parchment** `#efe0bd` — paper background, never pure white
- **Olive ink** `#3b4526` — all outlines, banner fill, text on light
- **Gold** `#d9a441` — halo rim, dots, banner lettering
- **Sage teal** `#6f9a8b` — panel field behind the hero
- **Terracotta** `#c2603b` — lily petals, side vines, secondary accent
- **Leaf green** `#7d9b4c` — stems and foliage

Rules:
- Fill shapes with flat colour only; depth comes from outline weight (3–11 px) and a second thinner inner stroke, not from gradients.
- Use at most four hues per frame plus the olive ink; gold is reserved for the halo and the title.

## Materials and texture (in code)
- Draw every plant stem as a cubic Bezier sampled to a polyline and stroke it twice: olive 11 px underneath, leaf green 5 px on top, for the classic double-line look.
- Animate growth by tracing the polyline to a progress value (partial arc-length stroke) with an ease-out cubic; bloom flowers afterwards with a back-ease scale from the stem tip.
- Petals are teardrop paths made from two cubic curves, filled flat with a 3 px olive outline and a faint centre vein at 50% alpha.
- Add a dot-matrix wallpaper (2 px gold dots at 25% alpha on a 36 px staggered grid) and 5% overlay grain to fake printed paper.
- Frame the hero in an arch: a rectangle capped with a semicircle (arc radius = half the panel width), olive border 14 px outside the sage fill.

## Typography
- Display: Cinzel (or Poiret One / Playfair Display SC), tracked +10 px, uppercase, gold on olive banner; fallback `serif`.
- Body and captions: Cormorant Garamond italic, olive on parchment; fallback Georgia.
- Sizes — 1080x1920: title 88 px, caption 44 px; 1920x1080: title 56 px, caption 30 px.
- Titles slide up inside the banner behind a clip rectangle (0.5 s ease-out); captions fade in 12 frames and exit by fading while drifting up 16 px.

## Composition and framing
- **1080x1920 vertical (Shorts):** keep titles and key subjects inside x 64–1016 and y 220–1500; YouTube UI covers roughly the bottom 420 px and the top 140 px.
- **1920x1080 landscape:** use a 160 px action-safe margin and 96 px for text; centre-weighted compositions survive a 9:16 crop.
- Centre one arched panel and let ornament bleed past its edges; side vines frame it symmetrically on the left and right.
- Keep the hero's halo centre at roughly 38% from the top so the banner can sit at the bottom third.
- Layer order, back to front: wallpaper dots, side vines, arch fill, halo, stems, leaves, flowers, banner.
- For vertical, stack arch above and put banner and caption in the lower third; for landscape, put the arch left of centre and text on the right.

## Motion and pacing
- Everything eases with ease-out cubic or back-out; no linear moves except slow idle sway.
- Growth beats run 2–2.5 s, blooms 1.5–2 s, then hold 2 s with a gentle sway (±0.06 rad) and a halo rotation of ~14 degrees per second.
- Cuts are rare: transition by growing a new vine across the frame, which wipes the old scene.
- Run at 30 fps; idle motion should never stop completely, so the poster feels alive.

## Signature moves
1. **Vine grow-on** — trace stem polylines from the bottom centre outward, stagger starts by 0.15–0.3 s.
2. **Halo spin** — rotate a ring of alternating cream and terracotta dots at 14 degrees per second inside the gold ring.
3. **Bloom** — scale lily groups from 0 to 1 with back-ease while their rotation settles from 0.2 rad.
4. **Banner reveal** — olive banner wipes in from the centre, then lettering fades up in gold with letter-spacing easing from 20 to 10 px.

## Sound
- **Music:** harp, pizzicato strings or solo flute in a waltz feel (70–90 BPM). Duck it 8–10 dB under the voiceover.
- **Effects:** soft chimes on blooms, a breathy swish on vine growth, paper rustle on cuts
- **Voiceover:** warm, unhurried narrator with a slight smile (edge-tts voice `en-GB-SoniaNeural`).

## Engine notes
- Default delivery is 1080x1920 at 30 fps for Shorts; export 1920x1080 only when the brief says landscape.
- Renderer: Canvas 2D; cost is light (about 13 ms per frame worst case in testing).
- Pre-sample Bezier polylines once in module scope; do not rebuild them per frame.
- Keep line joins round and caps round to avoid miter spikes at tight curves.
- **Determinism contract:** every frame comes from `render(t)` with `t` in seconds; seed all randomness with `rng(seed)` (no `Math.random`, `Date.now` or `performance.now` inside drawing code), set `window.READY = true` only after `document.fonts.ready`, and export `window.DUR`.

## Demo
- Animated template: `./index.html` — an olive-outlined arched panel with a rotating gold halo, three lilies growing on whiplash stems, terracotta side vines and an ART NOUVEAU banner.
- Thumbnail: `./demo.jpg` (rendered from `./index.html` at t = 6 s).
- Loop length `DUR = 8` s; the page exposes `window.READY`, `window.DUR` and `window.render(t)`, and also animates itself in a browser (append `?t=SECONDS` for a single still frame).
- Original one-paragraph rules (kept unchanged): `./STYLE.md`. Back to the gallery: `../index.html`.

## Do / Don't
**Do**
- Surround the hero with a halo or circular frame.
- Keep outlines consistent and slightly heavier than interior detail.
- Use symmetry or near-symmetry for the main panel.
- Finish with a banner that carries the title.

**Don't**
- Don't use photographs or hard drop shadows.
- Don't use sans-serif display type.
- Don't mix more than one decorative border style.

## Example 30 s shot list
- 0–3 s: parchment empty, side vines start growing, title banner hidden (hook line spoken).
- 3–8 s: arch fills in; first stem grows to a lily — introduce the subject.
- 8–14 s: halo spins in; supporting stems bloom with one fact each.
- 14–20 s: camera nudges 4% closer; a second lily blooms for the key claim.
- 20–26 s: banner slides up with the title or call-to-action.
- 26–30 s: hold with idle sway; fade to parchment for the loop.

## Workflow
Follow these steps in order to produce a finished video in this style.

1. **Script and beats.** Take the topic or script and cut it into 6–9 beats of at most 15 spoken words each (about 2.5 words per second, so ~75 words for 30 s). 
2. **Shot list.** Assign every beat one signature move from the list above and a length from the pacing rules; write it down as `shots.json` (`t0`, `t1`, `move`, `text`, `vo`). Total length must equal the voiceover length plus a 0.5 s tail.
3. **Build the page.** Copy `./index.html` to the project as `index.html`. Swap the lily/halo group for your subject (an icon, product or portrait cut-out) and keep the stems, halo and banner; change banner text and the arch fill colour per scene. Set the canvas to 1080x1920 (or 1920x1080) and scale the demo's 1280x720 coordinates through one `ctx.scale` or by replacing `W`/`H`; keep `DUR` equal to the shot-list total.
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
7. **Subtitle and Whisper check.** Run `whisper vo.mp3 --model small --output_format srt` and compare the transcript with `vo.txt`: every script word must appear and no word may be misheard (fix spelling or add punctuation, then regenerate). Captions: Cormorant italic 44 px, olive on a parchment pill (80% opacity), max two lines, bottom third above y 1500.
8. **Mux at -14 LUFS.** Mix music under the voice, then normalise in two passes:
```bash
ffmpeg -i silent.mp4 -i vo.mp3 -i music.mp3 -filter_complex "[2:a]volume=-22dB[m];[1:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy -shortest mix.mp4
ffmpeg -i mix.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=9 -c:v copy -c:a aac -b:a 192k final.mp4
```
9. **Final QA.** Verify: duration within 15–60 s; 1080x1920 (or 1920x1080) and 30 fps; loudness reads -14 LUFS (±1) with true peak below -1 dBTP; first frame already shows the hook; no black or blank frames; captions inside the safe area and matching the audio; audio and picture in sync at the end. Style checks:
- Outlines are visibly doubled on every stem and nothing is filled with a gradient.
- Gold appears only on the halo, dots and title.
