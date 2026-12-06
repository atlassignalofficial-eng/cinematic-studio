# Cinematic Studio: how to continue from here

This repo has been laid out to match the structure of [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar). Its folders and the existing style files are in place. Most of the docs, code and metadata are still to be written. This file explains what's here and what to do next.

## Current state

| Path | Status |
|---|---|
| `styles/<slug>/` (57 styles) | Each style has `STYLE.md` (short, 2 lines), `poster.jpg` and `demo/index.html` (an animated Canvas demo). |
| `styles/<slug>/SKILL.md` | 10 of 57 are done: art-nouveau assembly before-after blueprint-tech brutalist calligraphic charcoal circuit-trace claymation comic-panel . The other 47 are still to do. |
| `styles/_template/` | Empty. |
| `styleboard/gallery-legacy.html` | The old flat gallery page. Its links point to `<slug>/` and `<slug>/demo.jpg` and need updating. |
| `core/`, `plugin/`, `.claude-plugin/`, `tools/`, `docs/`, `.github/`, `LICENSES/` | Empty folders (each holds a `.gitkeep`). |

**Live site:** https://atlassignalofficial-eng.github.io/cinematic-studio/. It still serves the old flat layout from the repo root on `main`. Pushing this structure will break that layout until step 5 is done.

## Next steps (in order)

1. **Style metadata.** For each style, add `style.json` (slug, num, name, category, uses, dur, frame_sec, needs) and `DEMO.md` (what the demo shows and how to rebuild it). Fill in `styles/_template/` with STYLE.md, style.json, DEMO.md and demo/index.html as the starting point for new styles.
2. **Style rules.** Expand each `STYLE.md` to cover essence, palette (hex codes), materials and texture in code, typography, composition (1080x1920 and 16:9), motion and pacing, signature moves, sound, engine notes, do/don't, and a sample shot list.
3. **Skills.** Write `SKILL.md` for the remaining 47 styles, using the 10 finished ones as the model (frontmatter `name` and `description`, the rules, and a workflow from script to final render).
4. **Core pipeline** (`core/`):
   - `render/`: Playwright frame capture to ffmpeg MP4 (`browser.mjs`, `page.mjs`, `still.mjs`, `video.mjs`, `serve.mjs`, `mux.sh`, `srt.py`).
   - `tts/`: edge-tts or Kokoro voiceover.
   - `audio/`: sound effects and music.
   - `post/`: subtitles and loudness at -14 LUFS.
   - Every demo page exposes `window.READY`, `DUR` and `render(t)`.
5. **Gallery and Pages.** Write a generator in `styleboard/` (e.g. `build.py`) that reads `styles/*/style.json` and outputs the gallery. Add `.github/workflows/pages.yml` to build and deploy it, then switch Pages to "GitHub Actions" in the repo settings.
6. **Claude Code plugin.**
   - Add `.claude-plugin/marketplace.json` and `plugin/.claude-plugin/plugin.json`.
   - Add `plugin/skills/cinematic-studio/SKILL.md`, which routes to the style skills.
   - It then installs with `claude plugin marketplace add atlassignalofficial-eng/cinematic-studio`.
7. **Docs.** Add these, in this order:
   - `AGENTS.md` / `CLAUDE.md`: rules for AI agents.
   - `DIRECTOR.md`: how to plan a film.
   - `TECHNIQUE.md`: rendering techniques.
   - `MAINTAINING.md`: how to add or release a style.
   - `MY-STYLES.md`: user styles.
   - `LICENSE`, `package.json` and `requirements*.txt`.
8. **Tools.** Add `tools/setup.sh`, which installs node, ffmpeg, python deps and Chromium, and `tools/release.py`, which checks that every style has all its files.

## Publishing

The GitHub connector here can read this repo but can't write to it. Push from a machine or Codespace where `git` is signed in as `atlassignalofficial-eng`, or use the web upload page, which takes at most 100 files per commit.

## Reference

Clone Lemo Opuscar to compare against its real files (`git clone --depth 1 https://github.com/lemomo-ai/lemo-opuscar`). Write your own content and only borrow its layout.
