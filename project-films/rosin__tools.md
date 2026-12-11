<!-- quirq-wiki-generated repo=project-films dir=rosin/tools -->

# project-films / rosin/tools

Source: [rosin/tools](https://github.com/quirq-ai/project-films/tree/main/rosin/tools) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### midi.mjs

Writes a small, plainly made-up MIDI file for the film's MIDI frame (tools/sample/my-
tune.mid): two tracks, a melody named "Melody" written in D major an octave or two below the
violin, and a bass line named "Bass", at 96 bpm. D major so it sits in the key of the film's
score. Then reads it back with the app's own MIDI code (TE, WE: cut unchanged from the
served bundle) to show what Rosin will do with it.

[`rosin/tools/midi.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/tools/midi.mjs) · code · 3450 bytes

### shoot.mjs

Rosin's capture tool: project-films/scripts/shoot.mjs plus what Rosin needs.

[`rosin/tools/shoot.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/tools/shoot.mjs) · code · 9695 bytes

### sound.mjs

Renders the film's violin notes with Rosin's own audio code, offline, in headless Chrome.
node tools/sound.mjs .src/site/assets/index-CZEuN3nf.js The live app makes every note in the
browser with Web Audio (its info card: "Sound is synthesised in your browser").

[`rosin/tools/sound.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/tools/sound.mjs) · code · 10697 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
