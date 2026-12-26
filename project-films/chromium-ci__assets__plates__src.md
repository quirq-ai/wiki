<!-- quirq-wiki-generated repo=project-films dir=chromium-ci/assets/plates/src -->

# project-films / chromium-ci/assets/plates/src

Source: [chromium-ci/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/chromium-ci/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lens-geo.mjs

The magnifying glass, measured: the radius of its glass, the box its plate is written in,
and the turn of its handle in degrees below the horizontal. 0, 0 is the middle of the glass.
Notable exports: `LENS`.

[`chromium-ci/assets/plates/src/lens-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/lens-geo.mjs) · code · 274 bytes

### lens.mjs

lens: a magnifying glass, seen from above. The glass itself is empty: the page shows through
it (src/scenes/_page.mjs puts a part of the real picture behind the ring). One unit is one
pixel. node assets/plates/src/lens.mjs.

[`chromium-ci/assets/plates/src/lens.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/lens.mjs) · code · 1714 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`chromium-ci/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/lib.mjs) · code · 9082 bytes

### machines.mjs

machines: the seven kinds of computer that the jobs of frame 06 are for, as small engravings
on one shelf. No marks of any maker: their names stand under them, put in by the scene. node
assets/plates/src/machines.mjs Notable exports: `COLS`.

[`chromium-ci/assets/plates/src/machines.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/machines.mjs) · code · 4260 bytes

### trunk-geo.mjs

The trunk, measured. One unit is one pixel of the film. The trunk is 780 by 476: two halves
of 384 with a hinge of 12 between them. At the left the code, in folded sheets. At the right
the rules, on three shelves: who may approve, the jobs, the tests. Notable exports: `TR`,
`BACK`, `ROOMS`, `SHELF`, `PILE`, `VL`, `VR`.

[`chromium-ci/assets/plates/src/trunk-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/trunk-geo.mjs) · code · 1043 bytes

### trunk.mjs

trunk: one travelling trunk, standing open like a book. "Trunk" is what Chromium called main
for years, and a trunk is what you pack when things must travel together. The left half
holds the code, the right half the rules. The sheets, the list, the tickets, the cards and
every word are put in by src/scenes/_trunk.mjs, because they change; the plates are the
furniture. node assets/plates/src/trunk.mjs.

[`chromium-ci/assets/plates/src/trunk.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/trunk.mjs) · code · 6065 bytes

### write.mjs

Writes a plate with its own view box, for drawings that are not 1600 by 1000 (writePlate in
lib.mjs always is). Classes on the shapes: pf paper, bf the shaded inside, bk the back wall.
Notable exports: `write`, `M`, `many`, `cls`, `dots`.

[`chromium-ci/assets/plates/src/write.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-ci/assets/plates/src/write.mjs) · code · 1789 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
