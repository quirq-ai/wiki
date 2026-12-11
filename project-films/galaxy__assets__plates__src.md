<!-- quirq-wiki-generated repo=project-films dir=galaxy/assets/plates/src -->

# project-films / galaxy/assets/plates/src

Source: [galaxy/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/galaxy/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### disk.mjs

disk: A DISK IN BALANCE. How a galaxy starts (src/engine/sim.ts makeGalaxy): a core of mass
m, stars at r = 3 + u^0.62 R on two or three arms (22% at a random angle), each moving at
the circular speed of the softened pull, v = sqrt(a r) times 0.94 to 1.06. The accent is the
circle one star is set moving on. node assets/plates/src/disk.mjs.

[`galaxy/assets/plates/src/disk.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/disk.mjs) · code · 4467 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`galaxy/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`galaxy/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`galaxy/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/lib.mjs) · code · 9082 bytes

### merge.mjs

merge: WHEN CORES MEET. Two cores merge when they are close and slow: d² < 170 and |Δv|² < 7
(src/engine/sim.ts:492). The merged core takes both masses and the mass-weighted position
and velocity, so momentum is kept (:493 to :499); the lighter core is left with m = 0 and
keeps its stars, which now feel the merged core (:500 to :503); one merge per step (:505).
Drawn to sit left of a live clip: content stays in x 60 to 1180.

[`galaxy/assets/plates/src/merge.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/merge.mjs) · code · 4402 bytes

### pull.mjs

pull: ONLY THE CORES. Stars are test particles (src/engine/sim.ts stepOnce): each star sums
the softened pull of every core with mass, a = sum G m d / (d² + 300)^1.5, and never feels
another star. The cores pull on each other (softening 600). For the trio, 4,700 stars times
3 cores is 14,100 star and core pairs a step; every pair of 4,700 stars would be 4,700 ×
4,699 / 2 = 11,042,650, about 783 times as many: one square of a 28 by 28 grid.

[`galaxy/assets/plates/src/pull.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/pull.mjs) · code · 4876 bytes

### step.mjs

step: SMALL STEPS. Left: why softening (src/engine/sim.ts:44, :524): the plain pull 1/d² has
no limit at a core; the softened pull d / (d² + 300)^1.5 stays finite and peaks near 12 px.
Right: one frame cut into up to four substeps, n = ceil(dt / 1.1) at most 4, h = dt / n
(sim.ts:536, :537); in each one the pull turns the velocity first, then the star moves along
the new velocity (semi-implicit Euler, sim.ts:527 to :530).

[`galaxy/assets/plates/src/step.mjs`](https://github.com/quirq-ai/project-films/blob/main/galaxy/assets/plates/src/step.mjs) · code · 5241 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
