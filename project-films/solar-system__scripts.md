<!-- quirq-wiki-generated repo=project-films dir=solar-system/scripts -->

# project-films / solar-system/scripts

Source: [solar-system/scripts](https://github.com/quirq-ai/project-films/tree/main/solar-system/scripts) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### capture.mjs

Captures a real product screen for assets/captures/ with the same headless Chrome the frame
scripts use. Run the product first (from a scratch copy if its repo must stay untouched: git
archive HEAD | tar -x -C <dir>). node scripts/capture.mjs <url> <name> [--size 1600x1000]
[--scale 2] [--wait 4000] [--dark] Writes assets/captures/<name>@2x.png at the given scale
(3200 px wide by default) and a 1x copy, <name>.png.

[`solar-system/scripts/capture.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/capture.mjs) · code · 2889 bytes

### chrome.mjs

Finds a headless Chrome for the screenshot scripts: $CHROME if set, else the newest
Playwright build in $PLAYWRIGHT_BROWSERS_PATH, ~/Library/Caches/ms-playwright (macOS) or
~/.cache/ms-playwright (Linux), else Chrome or Chromium on the PATH. Notable exports:
`chrome`, `chromeFlags`.

[`solar-system/scripts/chrome.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/chrome.mjs) · code · 1999 bytes

### contact.mjs

A contact sheet of a rendered film: one frame every few seconds, tiled three across, so you
(or a reviewer that cannot watch video) can look at the whole film at once. node
scripts/contact.mjs <film.mp4> [out.png] [--every 5] Writes .hyperframes/contact.png by
default and prints its path. Read it before calling the film done.

[`solar-system/scripts/contact.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/contact.mjs) · code · 1747 bytes

### deliver.mjs

Delivers a rendered film for the web: node scripts/deliver.mjs <render.mp4> [--poster
seconds] [--to folder] From the delivery-quality master it makes the web copy (H.264 CRF 24,
loudness normalised to -16 LUFS / -1.5 dBTP), WebVTT captions (from the narration word
timings, the same phrasing the film shows) and a poster JPEG, all named after BRAND.slug in
src/film.mjs, in renders/.

[`solar-system/scripts/deliver.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/deliver.mjs) · code · 3793 bytes

### finish.sh

Rebuild the film and lint it. The music bed needs no carve here: bed.mjs bakes its own duck
under the voice. HyperFrames telemetry stays off. Shebang `#!/usr/bin/env bash`. Fails fast
(`set -e`).

[`solar-system/scripts/finish.sh`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/finish.sh) · code · 298 bytes

### frame.mjs

Screenshot a built page at given times, in parallel, without HyperFrames: node
scripts/frame.mjs <page.html> <t1,t2,...> [outDir] [--sheet sheet.png] The page's runtime
seeks to ?t= once fonts are ready. Prints the PNG paths. With --sheet, also tiles the frames
into one contact sheet (needs ffmpeg).

[`solar-system/scripts/frame.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/frame.mjs) · code · 3191 bytes

### hear.mjs

The ear: transcribes a take on this machine with `hyperframes transcribe` (Parakeet when it
is installed, else whisper.cpp small.en; the first run downloads the model) and lines the
heard words up with the words that were sent to the voice. voice.mjs uses the word timings
for captions and scene cues; stt-check.mjs uses the transcript to find words the voice got
wrong. Notable exports: `transcribe`, `lcs`, `timings`, `norm`.

[`solar-system/scripts/hear.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/hear.mjs) · code · 4561 bytes

### hf.mjs

Runs the pinned HyperFrames CLI (node_modules/.bin/hyperframes, else npx
hyperframes@0.8.111) with telemetry off. The voice (`tts`, Kokoro-82M) and the ear
(`transcribe`, Parakeet or whisper.cpp) both run on this machine: no key, no account,
nothing uploaded. Notable exports: `hf`, `pool`, `root`.

[`solar-system/scripts/hf.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/hf.mjs) · code · 1923 bytes

### kokoro.mjs

The narrator: Kokoro-82M, run on this machine through `hyperframes tts`. No key, no account,
nothing leaves the machine. The first run downloads the model and voice pack (about 350 MB)
into ~/.cache/hyperframes/tts and sets up its Python runtime; later takes start in a few
seconds.

[`solar-system/scripts/kokoro.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/kokoro.mjs) · code · 5556 bytes

### plate-preview.mjs

Preview a plate the way the film colours it: the theme's day and night palettes, its fonts
and its accent. node scripts/plate-preview.mjs <id> [out.png] Writes a 1600x2000 PNG (day
palette on top, night below) and prints its path.

[`solar-system/scripts/plate-preview.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/plate-preview.mjs) · code · 2628 bytes

### setup.mjs

Copies what the film loads from disk out of node_modules: the fonts (Latin subset, from the
@fontsource packages, under the names src/build.mjs uses) into assets/fonts, and GSAP into
assets/vendor, so renders never depend on a CDN. It also draws the film grain texture
(assets/tex/grain.png, random noise) with ffmpeg. Runs on npm install. The fonts are SIL
Open Font License; each package's LICENSE travels with it in node_modules.

[`solar-system/scripts/setup.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/setup.mjs) · code · 3036 bytes

### step-shoot.mjs

Frame-stepped captures of the live Solar System app (react-three-fiber, GPU on). Like
../../scripts/shoot.mjs, but the page's animation clock is virtual: before the page loads,
performance.now and requestAnimationFrame are replaced so that, while recording, each video
frame hands the app exactly one 1/fps step and is then screenshotted. The recording is
smooth whatever the screenshot costs, and the app's own code and UI run unchanged.

[`solar-system/scripts/step-shoot.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/step-shoot.mjs) · code · 9962 bytes

### stt-check.mjs

Hears the narration back: compares what each line says with what the local transcriber heard
and lists the words that disagree, which is where the voice mispronounced or slurred
something. A reviewer that cannot listen can still read this. Runs on this machine.

[`solar-system/scripts/stt-check.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/stt-check.mjs) · code · 2905 bytes

### voice.mjs

Renders the narration on this machine: Kokoro speaks each line (VOICE in src/script.mjs),
the local transcriber hears it back, and the heard words give the word timings.

[`solar-system/scripts/voice.mjs`](https://github.com/quirq-ai/project-films/blob/main/solar-system/scripts/voice.mjs) · code · 3078 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
