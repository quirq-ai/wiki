<!-- quirq-wiki-generated repo=project-films dir=grovesong/assets/plates/src -->

# project-films / grovesong/assets/plates/src

Source: [grovesong/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/grovesong/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### beat.mjs

beat: ONE NOTE PER BEAT. The composer (app.pretty.js:4175 to :4283): a song of up to 32
trees (DT) saved in the browser as tree ids and a tempo (key grovesong.song.v1); playing
books each note on the audio clock while it is less than 0.15 s ahead (OT), checked every 25
ms, one beat (60 / bpm) apart, at velocity 0.85, and loops (index % length).

[`grovesong/assets/plates/src/beat.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/assets/plates/src/beat.mjs) · code · 5111 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`grovesong/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/assets/plates/src/example.mjs) · code · 2455 bytes

### height.mjs

height: TALLER TREES SING LOWER.

[`grovesong/assets/plates/src/height.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/assets/plates/src/height.mjs) · code · 5454 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`grovesong/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`grovesong/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/assets/plates/src/lib.mjs) · code · 9082 bytes

### voices.mjs

voices: NINE VOICES. Grovesong's nine instruments as a table, one row per region, in the
app's own order (the instrument list `ww`, .src/served/app.pretty.js:1 to :11). For each:
what it is built from (oscillators, noise, a plucked string), how (the voice function,
app.pretty.js:111 to :310), and the shape of its D4 as the app's own code makes it, dry
(tools/envelopes.mjs, each row scaled to its own peak).

[`grovesong/assets/plates/src/voices.mjs`](https://github.com/quirq-ai/project-films/blob/main/grovesong/assets/plates/src/voices.mjs) · code · 6649 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
