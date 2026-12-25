<!-- quirq-wiki-generated repo=project-films dir=hardest-problems/assets/plates/src -->

# project-films / hardest-problems/assets/plates/src

Source: [hardest-problems/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/hardest-problems/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### banks.mjs

What stands at each end of three bridges, drawn in the map's own coordinates so that the
camera finds it there: a torus and its equation, the same curve and the triangle of area 7
that it counts (lab step 1), the sevenths and the one ring of digits that makes them.

[`hardest-problems/assets/plates/src/banks.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/banks.mjs) · code · 4868 bytes

### book-geo.mjs

The open book of frame 16: where its pages are and how they bend. Plate units. Notable
exports: `SPINE`, `bend`, `on`.

[`hardest-problems/assets/plates/src/book-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/book-geo.mjs) · code · 559 bytes

### book.mjs

An open book. The left page can be filled by a machine: 1,405 dots (what a count sees), then
the lines of a proof with a tick for each row. The right page stays nearly empty, with a
pencil on it: that part is for people.

[`hardest-problems/assets/plates/src/book.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/book.mjs) · code · 3682 bytes

### climb-geo.mjs

Seven's walk in the Collatz puzzle as a mountain ridge (lab step 1), and the primes up to
100 on a rule, with an arc over every two that stand two apart. Notable exports: `WALK`,
`X0`, `X`, `RULE`, `RX`, `PRIMES`, `TWINS`.

[`hardest-problems/assets/plates/src/climb-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/climb-geo.mjs) · code · 710 bytes

### climb.mjs

const g = {}, con = []; height lines, every ten for (let v = 10; v { const x = Math.sin(n *
91.7 + 4.2) * 43758.5; return x - Math.floor(x); }; for (let i = 0; i = 10) { let q =
M${P(x1, y1 + 4)}, x = x1, y = y1 + 4; for (let k = 0; k /
d="([^"]+)"/.exec(p)[1]).join("").replace(/(?!^)M[^L]+/g, ""))] }; // the way ahead, in
pencil g.base = { w: 2.6, items: [l.

[`hardest-problems/assets/plates/src/climb.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/climb.mjs) · code · 3812 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`hardest-problems/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/example.mjs) · code · 2455 bytes

### figures.mjs

Figures that more than one plate draws: a bridge, a whirl, a nucleus. Each returns lists of
SVG strings per layer, so the map carries them small and the close-ups carry them large.
Notable exports: `bridge`, `whirl`, `nucleus`, `rose`.

[`hardest-problems/assets/plates/src/figures.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/figures.mjs) · code · 3938 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`hardest-problems/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`hardest-problems/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/lib.mjs) · code · 9082 bytes

### map-geo.mjs

The film's one map: where the ten marks stand and where every dot lands. The plate (map.mjs)
and every scene that shows the map read this file, so a dot that has landed is in the same
place in every frame after it. Plate units (1600 x 1000). A dot is one result from
lab/ifs.tsv. Dots grow outward from their mark in a sunflower spiral, so the size of a
cluster is the size of the count.

[`hardest-problems/assets/plates/src/map-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/map-geo.mjs) · code · 8998 bytes

### map.mjs

The map: an engraved chart. Lands are parts of mathematics, five problems stand between two
of them, and the open sea is where the dots will land. Marks and dots are drawn by the
scenes (src/scenes/_map.mjs), because their state changes; everything here stays still.

[`hardest-problems/assets/plates/src/map.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/map.mjs) · code · 4421 bytes

### physics.mjs

Two problems from physics, large: a smooth flow that winds up into a whirl (streamlines of a
steady stream past a vortex that also draws in, followed step by step), and a nucleus with
its front ball cut open: three small balls held by springs. Notable exports: `C1`.

[`hardest-problems/assets/plates/src/physics.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/physics.mjs) · code · 4557 bytes

### prop-geo.mjs

Hooley's result as a stone slab on two columns: one is his proof, the other is the word IF.
Beside it, how primes are spread: the count of primes up to 100 and Riemann's curve. Notable
exports: `SLAB`, `COL`, `GRAPH`, `R`, `primes`.

[`hardest-problems/assets/plates/src/prop-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/prop-geo.mjs) · code · 975 bytes

### prop.mjs

const g = {}; const { x, y, w, h } = SLAB, dp = 30; // depth of the slab g.slab = { w: 2.8,
items: [rect(x, y, w, h), path_(M${P(x, y)}L${P(x + dp, y - dp)}L${P(x + w + dp, y -
dp)}L${P(x + w, y)}), path_(M${P(x + w + dp, y - dp)}L${P(x + w + dp, y + h - dp)}L${P(x +
w, y + h)})] }; the dark side, and a ruled border like a cut inscription const side = [];
fo.

[`hardest-problems/assets/plates/src/prop.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/prop.mjs) · code · 4707 bytes

### wheels-geo.mjs

Three wheels in mesh: the digits of 1/7, 1/17 and 1/19, one digit to a tooth (lab steps 1,
2). All teeth have one size, so each wheel is as large as its run is long, and one tooth of
one wheel moves one tooth of the others. Notable exports: `gear`, `digits`, `PITCH`,
`TEETH`, `WHEELS`.

[`hardest-problems/assets/plates/src/wheels-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/wheels-geo.mjs) · code · 2399 bytes

### wheels.mjs

const con = [], lbl = [], groups = {}; for (const [k, c] of Object.entries(WHEELS)) {
con.push(circle(c.x, c.y, c.r)); // the pitch circles touch: that is where the wheels mesh
const rim = c.r - 27 - 13, hub = c.n === 6 ? c.r * 0.34 : c.r * 0.6; const spokes = [];
const m = c.n === 6 ? 6 : c.n * 2; let d = ""; for (let i = 0; i ${spokes.join("")}`] };
groups.

[`hardest-problems/assets/plates/src/wheels.mjs`](https://github.com/quirq-ai/project-films/blob/main/hardest-problems/assets/plates/src/wheels.mjs) · code · 1701 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
