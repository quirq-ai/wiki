<!-- quirq-wiki-generated repo=project-films dir=unit-of-work/assets/plates/src -->

# project-films / unit-of-work/assets/plates/src

Source: [unit-of-work/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/unit-of-work/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### engrave.mjs

engrave: the drawing engine behind this film's plates. A drawing is a list of strokes and
faces, painted back to front in one oblique projection. A face hides whatever was drawn
before it, the way an engraver leaves out the lines behind a box, so nothing needs a fill
and every plate keeps the film's light and its draw-on. Plain Node, no dependencies,
deterministic.

[`unit-of-work/assets/plates/src/engrave.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/engrave.mjs) · code · 8394 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`unit-of-work/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`unit-of-work/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`unit-of-work/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/lib.mjs) · code · 9082 bytes

### parcel.mjs

A parcel, shut or open, as a box {X, Y, W, D, H} in the shop's space. The same drawing at
every size: frames 02 to 12 show it on the counter, frame 14 small, once for every try.
Notable exports: `shut`, `open`.

[`unit-of-work/assets/plates/src/parcel.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/parcel.mjs) · code · 3490 bytes

### printer.mjs

printer: THE BILL, PRINTED. One housing with four paper rolls on top and four slots in
front. The receipts themselves are the scene's (frame 09): they come out of the slots to the
length of what each try cost. node assets/plates/src/printer.mjs Notable exports: `SLOT`.

[`unit-of-work/assets/plates/src/printer.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/printer.mjs) · code · 2868 bytes

### shop-geo.mjs

The shop: one counter, two parcels, the closed record and a bell. World units are screen
pixels: X runs along the counter, Y away from us, Z up. The plate is mounted one to one at
(0, 0). Notable exports: `V`, `LEN`, `BOX`, `P1`, `P2`, `BOOK`, `BELL`, `PANELS`, and 6
more.

[`unit-of-work/assets/plates/src/shop-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/shop-geo.mjs) · code · 1314 bytes

### shop.mjs

shop: THE COUNTER OF A MADE-UP SHOP. Two parcels stand on it, one for each order, and beside
them the shop's own record, a closed book, and a bell. Keyed parts: each parcel shut and
open, the things in the first one, the mouse in the second (seen through the card, because
nobody opened it), the hanging sign, and the book. node assets/plates/src/shop.mjs.

[`unit-of-work/assets/plates/src/shop.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/shop.mjs) · code · 7386 bytes

### things.mjs

The five things of the job, each drawn standing on (x, y): x is its middle, y its foot. They
are line drawings with a face, so whatever stands behind them is left out. `k` scales them.
Notable exports: `bottle`, `keyboard`, `camera`, `backpack`, `mouse`.

[`unit-of-work/assets/plates/src/things.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/things.mjs) · code · 5025 bytes

### till.mjs

till: THE MOMENT A CHAT IS CHARGED FOR. An old cash register with its flag up. The flag's
price is set by the scene in frame 05; it is the only part that moves. node
assets/plates/src/till.mjs.

[`unit-of-work/assets/plates/src/till.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/till.mjs) · code · 5026 bytes

### wall-geo.mjs

Where the two meters hang, in screen pixels: the plate "wall" is mounted one to one at (0,
0). The left meter runs from the first frame to the last. The right place is an empty mount
until frame 15. Notable exports: `M1`, `M2`, `R`, `FACE`, `PIPE`, `NECK`, `BOARD`, `JOINTS`,
and 5 more.

[`unit-of-work/assets/plates/src/wall-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/wall-geo.mjs) · code · 1368 bytes

### wall.mjs

wall: TWO METERS ON ONE WALL. A pipe runs along a wall past two places for a meter. The left
one has its meter, and it runs: what AI uses. The right one is a bare mount: the bracket,
two open unions and the clean patch of board where nobody has ever hung anything. Frame 15
hangs the second meter there (keyed "m2").

[`unit-of-work/assets/plates/src/wall.mjs`](https://github.com/quirq-ai/project-films/blob/main/unit-of-work/assets/plates/src/wall.mjs) · code · 7367 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
