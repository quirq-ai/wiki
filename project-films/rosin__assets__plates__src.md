<!-- quirq-wiki-generated repo=project-films dir=rosin/assets/plates/src -->

# project-films / rosin/assets/plates/src

Source: [rosin/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/rosin/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### auto.mjs

auto: SCORE TO STRINGS (FIG. 8).

[`rosin/assets/plates/src/auto.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/auto.mjs) · code · 7171 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`rosin/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`rosin/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`rosin/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/lib.mjs) · code · 9082 bytes

### midi.mjs

midi: YOUR OWN MIDI (FIG. 9).

[`rosin/assets/plates/src/midi.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/midi.mjs) · code · 6406 bytes

### place.mjs

place: A NOTE BECOMES A PLACE (FIG. 3).

[`rosin/assets/plates/src/place.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/place.mjs) · code · 6905 bytes

### scan.mjs

scan: THE SCAN, PACKED (FIG. 1).

[`rosin/assets/plates/src/scan.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/scan.mjs) · code · 9471 bytes

### tone.mjs

tone: HOW A NOTE IS MADE (FIG. 6). Rosin's synth, from its own code in the served bundle
(FACTS.md, "How a note is made"): no recordings; each string is a voice of two sawtooth
oscillators (the second 5 cents sharp, at 0.35), a lowpass the code calls tone, a level, and
a shared body of seven filters (highpass 190 Hz; peaks at 285, 470, 560 and 2,700 Hz; a dip
at 1,500; lowpass 6 kHz), then 0.85 dry plus a 2.6 s reverb at 0.32, and a compressor.

[`rosin/assets/plates/src/tone.mjs`](https://github.com/quirq-ai/project-films/blob/main/rosin/assets/plates/src/tone.mjs) · code · 11785 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
