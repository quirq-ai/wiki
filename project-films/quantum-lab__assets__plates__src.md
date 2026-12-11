<!-- quirq-wiki-generated repo=project-films dir=quantum-lab/assets/plates/src -->

# project-films / quantum-lab/assets/plates/src

Source: [quantum-lab/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/quantum-lab/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cn.mjs

cn: CRANK-NICOLSON. The one-dimensional benches (src/engines/wave1d.js:1 to :5): i dψ/dt =
[-½ d²/dx² + V - iW] ψ, advanced by (1 + i dt/2 H) ψ(t+dt) = (1 - i dt/2 H) ψ(t). H on the
grid has three diagonals, so each step is one tridiagonal solve, a forward sweep then back
substitution with coefficients prepared once per step size (wave1d.js:62 to :114).

[`quantum-lab/assets/plates/src/cn.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/cn.mjs) · code · 5068 bytes

### draw.mjs

draw: A FAIR DRAW. How the double slit turns a wave into one dot (src/core/math.js:88 to
:106, used at src/stations/double-slit.js:464 and :474). Each of the 520 screen rows (PAD 40
to NY - PAD) gets a weight, the current through it, max(0, J) (double-slit.js:452 to :454).
M.cdf keeps the running sum; M.sample takes u from Math.random(), multiplies by the total,
binary-searches the running sum and returns a fractional row.

[`quantum-lab/assets/plates/src/draw.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/draw.mjs) · code · 4267 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`quantum-lab/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/example.mjs) · code · 2455 bytes

### grid.mjs

grid: THE GRID. The double slit bench as the code lays it out (src/stations/double-
slit.js:9, :11): 720 by 600 cells of 0.0625 nm, a 40 cell absorbing border, the source line
at column 56, the wall at column 230 (6 thick) with two 22 cell slits 80 apart, the screen
at column 678.

[`quantum-lab/assets/plates/src/grid.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/grid.mjs) · code · 6683 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`quantum-lab/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`quantum-lab/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/lib.mjs) · code · 9082 bytes

### paths.mjs

paths: TWO WAVES A CELL. Each texel of the state texture holds two complex fields, RG and BA
(src/engines/wave2d.js:3 to :4, RGBA32F at :168). Unwatched, only wave 1 is driven and its
mask opens both slits (src/stations/double-slit.js:61, :125 returns [a, 0]): one wave
crosses both slits and its current at the screen carries the stripes.

[`quantum-lab/assets/plates/src/paths.mjs`](https://github.com/quirq-ai/project-films/blob/main/quantum-lab/assets/plates/src/paths.mjs) · code · 5460 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
