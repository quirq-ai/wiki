<!-- quirq-wiki-generated repo=project-films dir=wildfire/assets/plates/src -->

# project-films / wildfire/assets/plates/src

Source: [wildfire/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/wildfire/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### edge.mjs

edge: THE EDGE IS A CONTOUR. The arrival minutes around the ignition (patch.mjs, read off
the live app) with the edge at three minutes drawn as contours of those numbers, the way
src/contour.js:1-5 reads the perimeter: 60 min (15:00), 120 min (16:00), 240 min (18:00).
Keyed: the numbers (K-n), one group per contour with its time and legend row (K-c1..c3).
node assets/plates/src/edge.mjs.

[`wildfire/assets/plates/src/edge.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/edge.mjs) · code · 3146 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`wildfire/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`wildfire/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`wildfire/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/lib.mjs) · code · 9082 bytes

### pace.mjs

pace: THE PACE OF ONE STEP. What a step costs in src/fire.js:119-129: its distance over a
speed, and the speed is the fuel's base rate (src/field.js:11-12) times three factors:
moisture (src/fire.js:70-72), wind (src/fire.js:88-90, 120-121) and slope
(src/fire.js:122-123). Each factor is a keyed group the scene reveals on its word. node
assets/plates/src/pace.mjs.

[`wildfire/assets/plates/src/pace.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/pace.mjs) · code · 6407 bytes

### patch.mjs

The arrival minutes the live app showed around the ignition (FACTS.md, read off the hover
readout on 10 Dec 2026, minutes after 14:00): cells x 92 to 100, y 105 to 111. The ignition
is x 96, y 108. Shared by the sweep and edge plates. Notable exports: `contour`, `PATCH`,
`IG`.

[`wildfire/assets/plates/src/patch.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/patch.mjs) · code · 2451 bytes

### sweep.mjs

sweep: ONE SWEEP. The landscape the model solves (264 by 180 cells of 30 m, 7.92 by 5.40 km,
src/field.js:4-6) with the ignition (cell 96, 108; src/app.js:26), magnified to the real
arrival minutes the app showed around it (patch.mjs).

[`wildfire/assets/plates/src/sweep.mjs`](https://github.com/quirq-ai/project-films/blob/main/wildfire/assets/plates/src/sweep.mjs) · code · 5271 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
