<!-- quirq-wiki-generated repo=project-films dir=flow-lab/assets/plates/src -->

# project-films / flow-lab/assets/plates/src

Source: [flow-lab/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/flow-lab/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### edges.mjs

edges: THE EDGES, for the channel experiments (cylinder, opening), lib/fluid.ts:52 to :72:
inlet the inlet face is set to u = U before and after every part of the step (:56) outlet
the last column is copied outward, u and v (:57 to :58), with zero pressure beyond it in the
pressure solve (:90): an approximate open outlet (README :44) walls no flow through any face
next to a wall or solid cell (:60 to :63); the tangential ghost values are copied (:68 to

[`flow-lab/assets/plates/src/edges.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/edges.mjs) · code · 4291 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`flow-lab/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/example.mjs) · code · 2455 bytes

### grid.mjs

grid: THE GRID. The whole computational box at true count: 152 by 80 square cells of side h
= 1/80 over a box 1.9 by 1 (lib/fluid.ts:14 to :15), with the cylinder exactly as the code
marks it: every cell whose centre lies within 0.105 of (0.56, 0.5), 220 cells, a staircase
(lib/fluid.ts:29, :155 to :159).

[`flow-lab/assets/plates/src/grid.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/grid.mjs) · code · 7042 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`flow-lab/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`flow-lab/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/lib.mjs) · code · 9082 bytes

### pressure.mjs

pressure: THE PRESSURE SOLVE (lib/fluid.ts:80 to :95). Left: a patch of cells and the order
one sweep visits them, row by row from the bottom, each row left to right, updating in
place; 45 sweeps a step (defaults, :4), 100 at a restart (:43). Right: one cell, enlarged.

[`flow-lab/assets/plates/src/pressure.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/pressure.mjs) · code · 4936 bytes

### step.mjs

step: ONE STEP.

[`flow-lab/assets/plates/src/step.mjs`](https://github.com/quirq-ai/project-films/blob/main/flow-lab/assets/plates/src/step.mjs) · code · 7045 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
