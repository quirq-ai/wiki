<!-- quirq-wiki-generated repo=project-films dir=grovesong/tools -->

# project-films / grovesong/tools

Source: [grovesong/tools](https://github.com/quirq-ai/project-films/tree/main/grovesong/tools) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### envelopes.mjs

The shape of each instrument's D4, for the voices plate: Grovesong's own voice functions (Iw
and the nine voices it picks from, cut unchanged from the served bundle as in
tools/notes.mjs) each play one D4 (293.66 Hz) dry into an OfflineAudioContext in headless
Chrome, without the engine's reverb and compressor, so the drawing is the instrument alone.

[`grovesong/tools/envelopes.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/tools/envelopes.mjs) · code · 3326 bytes

### facts.mjs

Prints the planet's numbers with Grovesong's own world code, cut unchanged from the bundle
the live app serves (the same span tools/notes.mjs uses). FACTS.md quotes this output. node
tools/facts.mjs .src/served/assets/index-MnVsmvq2.js [--json].

[`grovesong/tools/facts.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/tools/facts.mjs) · code · 2493 bytes

### grove-shoot.mjs

Captures the live Grovesong app for this film: ../scripts/shoot.mjs with the same Chrome
flags (GPU on, real time), plus steps that click a tree by its id and a log of when each
action happened inside each recording, so the film can place the app's own notes under them.

[`grovesong/tools/grove-shoot.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/tools/grove-shoot.mjs) · code · 14446 bytes

### notes.mjs

Renders the film's tree notes with Grovesong's own audio code, offline, in headless Chrome.
node tools/notes.mjs <served index-*.js> [capture log.json ...] The live app makes every
note in the browser with Web Audio: nine voice functions (oscillators, noise and plucked-
string buffers), a reverb built from noise, a compressor.

[`grovesong/tools/notes.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/tools/notes.mjs) · code · 11506 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
