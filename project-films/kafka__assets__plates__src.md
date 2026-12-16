<!-- quirq-wiki-generated repo=project-films dir=kafka/assets/plates/src -->

# project-films / kafka/assets/plates/src

Source: [kafka/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/kafka/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### desk.mjs

desk: ONE MACHINE. The drawing the whole film hangs on. A lamp lights a desk (the computer's
memory: what lies on it lasts as long as the light), a paper roll runs along it (the list),
and the paper's other end goes down into an iron chest (the disk), where one crank winds a
reel. Messages, the stamp and the crank are the scenes' own, from src/scenes/_world.mjs.
node assets/plates/src/desk.mjs Notable exports: `LAMP`.

[`kafka/assets/plates/src/desk.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/desk.mjs) · code · 1477 bytes

### dials-geo.mjs

Where the dials are on their plate, and the angle of each number (from the top, clockwise).
Notable exports: `PANEL`, `DIALS`, `angleOf`.

[`kafka/assets/plates/src/dials-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/dials-geo.mjs) · code · 285 bytes

### dials.mjs

dials: THE TWO NUMBERS YOU CHOOSE. One panel, two dials, each from 1 to 5: how many copies
to keep, and the fewest that will do. The knobs are keyed (knob0, knob1) and drawn pointing
at 1, so that a scene turns each one to its number: 48 degrees a step. node
assets/plates/src/dials.mjs.

[`kafka/assets/plates/src/dials.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/dials.mjs) · code · 2845 bytes

### engrave.mjs

engrave: the drawing engine behind this film's plates. A drawing is a list of strokes and
faces, painted back to front in one oblique projection. A face hides whatever was drawn
before it, the way an engraver leaves out the lines behind a box, so nothing needs a fill
and every plate keeps the film's light and its draw-on. Plain Node, no dependencies,
deterministic.

[`kafka/assets/plates/src/engrave.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/engrave.mjs) · code · 8394 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`kafka/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/example.mjs) · code · 2455 bytes

### joined-geo.mjs

Two papers on one wide desk: the results behind, the saved places in front. Notable exports:
`clipPts`, `J`, `CLIP`, `ROWS`, `pj`, `cellJ`.

[`kafka/assets/plates/src/joined-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/joined-geo.mjs) · code · 1265 bytes

### joined.mjs

joined: TWO PAPERS, ONE CLIP. The saved places are a paper of their own, so a result and the
place that goes with it can be held together. The scene puts the clip on (joined-geo.mjs).
node assets/plates/src/joined.mjs.

[`kafka/assets/plates/src/joined.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/joined.mjs) · code · 1550 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`kafka/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/lib.mjs) · code · 9082 bytes

### near.mjs

near: THE LIST, FROM CLOSE BY. The same desk and the same roll as `desk`, twice as large: a
clean start at the left, five cells, and the blank roll. The list begins empty here, so its
paper has not reached the chest yet. node assets/plates/src/near.mjs.

[`kafka/assets/plates/src/near.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/near.mjs) · code · 1180 bytes

### one.mjs

one: THE FIRST OF THE THREE MACHINES, by itself, at the place it has in the three-machine
plate. Frames 13 and 14 stand it three times, 510 apart, so that one machine can go while
two stay. node assets/plates/src/one.mjs.

[`kafka/assets/plates/src/one.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/one.mjs) · code · 963 bytes

### reader-geo.mjs

The reader's corner, measured for the plate and for the scenes that write in its book. q(u,
v): a point on the sloped board, u from its left edge, v up the slope. Notable exports:
`BOARD`, `q`, `BOOK`, `lineAt`, `HOOK`, `LAMP_ASKED`.

[`kafka/assets/plates/src/reader-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/reader-geo.mjs) · code · 695 bytes

### reader.mjs

reader: THE PROGRAM THAT READS IT. Night. At the left the machine with its lit roll, as
before. At the right a stand with an open book and a post to hang a lantern on: the reader,
which is a program of its own, with a light of its own. The stand is keyed, so that it comes
in later. The lantern, the ribbon and the writing are the scenes'. node
assets/plates/src/reader.mjs.

[`kafka/assets/plates/src/reader.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/reader.mjs) · code · 3449 bytes

### tally-geo.mjs

Two lists of results from close by, 27 places each: a paper that runs on to its roll, and a
plain sheet. The same lean as every desk in the film. Notable exports: `T`, `pt`, `cellT`.

[`kafka/assets/plates/src/tally-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/tally-geo.mjs) · code · 564 bytes

### tally.mjs

tally: TWO LISTS OF RESULTS. Above, Kafka's paper with its roll. Below, a plain sheet with a
turned-down corner, which is any file outside Kafka. The scene writes the 27 results in
both. node assets/plates/src/tally.mjs.

[`kafka/assets/plates/src/tally.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/tally.mjs) · code · 1683 bytes

### three-geo.mjs

Where the three lamps hang, for the plate and for the scenes that put them out. Notable
exports: `LAMPS`.

[`kafka/assets/plates/src/three-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/three-geo.mjs) · code · 215 bytes

### three.mjs

three: THE SAME MACHINE, THREE TIMES. Three desks with the same paper, each under its own
lamp and with its own chest. The lights are keyed (light0, light1, light2), so that they can
go out. node assets/plates/src/three.mjs.

[`kafka/assets/plates/src/three.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/three.mjs) · code · 1045 bytes

### vault.mjs

vault: THE DISK BY ITSELF. The iron chest, large, with the paper coming down into its slot.
The crank is the scene's own: it turns once, for the one time the disk was told to save.
node assets/plates/src/vault.mjs.

[`kafka/assets/plates/src/vault.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/vault.mjs) · code · 1791 bytes

### world.mjs

world: the things this film is made of, each drawn once and used at any size.

[`kafka/assets/plates/src/world.mjs`](https://github.com/quirq-ai/project-films/blob/main/kafka/assets/plates/src/world.mjs) · code · 12510 bytes

_Generated 2026-12-16 01:40 UTC from `main`._
