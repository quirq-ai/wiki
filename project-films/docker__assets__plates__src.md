<!-- quirq-wiki-generated repo=project-films dir=docker/assets/plates/src -->

# project-films / docker/assets/plates/src

Source: [docker/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/docker/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### booth-geo.mjs

The booth seen from its open front (plate units): one point perspective. Notable exports:
`FR`, `BK`, `CX`, `GATE`, `side`, `WIN`, `VV`, `UU`, and 1 more.

[`docker/assets/plates/src/booth-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/booth-geo.mjs) · code · 1274 bytes

### booth.mjs

booth: WHAT LINUX WILL SHOW IT. A booth seen from its open front, with one figure in it.
Three windows on each wall look out on the machine; each is a view the copy asks for, and
its shutter (K-sh-...) closes when the view becomes its own. On the back wall, left, the
shelves of files (K-old, then K-new); right, the rack of 41 keys, one for each power Linux
knows (K-key-keep, K-key-go).

[`docker/assets/plates/src/booth.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/booth.mjs) · code · 8428 bytes

### clock-geo.mjs

The traced run on one ruler: plate x for a time in ms since Enter (lab/out.txt, section 2).
Notable exports: `X0`, `xAt`, `LANE`.

[`docker/assets/plates/src/clock-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/clock-geo.mjs) · code · 297 bytes

### clock.mjs

clock: THE WHOLE RUN, 98 MILLISECONDS WIDE. One lane for each of the five programs and one
for process 92942, every end of every bar at the time the lab measured (lab/out.txt, section
2). Under them, the lane of the new computer, which is empty, and the bar of the one that
was there all along: it comes in from far off the left of the sheet. node
assets/plates/src/clock.mjs.

[`docker/assets/plates/src/clock.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/clock.mjs) · code · 3844 bytes

### computer.mjs

computer: WHAT IT SEEMS TO BE. A desk computer: a screen on its stand, the case under it, a
keyboard in front. Nothing like it was started, so the plate is all dashes; a scene puts a
real terminal in its screen. `separate` is the same computer drawn solid, with walls you
cannot see through: what frame 18 sets beside the hall. node assets/plates/src/computer.mjs
Notable exports: `SCREEN`.

[`docker/assets/plates/src/computer.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/computer.mjs) · code · 3615 bytes

### dashes.mjs

Dashed lines as real geometry: the film draws a stroke on with its own dash pattern, so a
dashed outline has to be many short strokes. Notable exports: `roundRect`, `dashed`.

[`docker/assets/plates/src/dashes.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/dashes.mjs) · code · 1500 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`docker/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/example.mjs) · code · 2455 bytes

### figures.mjs

The parts the plates share, so that the same thing is always drawn the same way. pawn a
process: a turned figure. What it is running changes; the base it stands on (the process
number) never does.

[`docker/assets/plates/src/figures.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/figures.mjs) · code · 9605 bytes

### hall-geo.mjs

The hall, seen from a gallery above it: one point perspective. A place is given on the back
wall's plane and moved toward the viewer by a scale s (1 at the back wall, NEAR at the
front). 9 rows of 26 cells make 234, and the lab counted 233 processes (lab/out.txt, section
2), so the last cell is empty. Notable exports: `VX`, `BACK`, `at`, `ROWS`, `rowScale`,
`cell`, `cellW`, `ME`, and 3 more.

[`docker/assets/plates/src/hall-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/hall-geo.mjs) · code · 1267 bytes

### hall.mjs

hall: THE MACHINE. One great hall, seen from its gallery, with the roof off: every process
running on the machine has a place on the floor. 233 of them, as the lab counted
(lab/out.txt, section 2); the 184 that are Linux's own threads are drawn plain, the rest
shaded. None is named. Yours is the keyed figure K-me. The clock on the wall is the
machine's: it is the one thing a container's uptime still shows.

[`docker/assets/plates/src/hall.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/hall.mjs) · code · 8895 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`docker/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`docker/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/lib.mjs) · code · 9082 bytes

### plinth.mjs

plinth: ONE PROCESS, TWO NUMBERS. The same figure, on one plinth with two faces. Behind it
runs the wall that Linux keeps between the two sides: on the left the covered windows of the
inside, where it is number 1; on the right the hall, where it is number 92942. node
assets/plates/src/plinth.mjs.

[`docker/assets/plates/src/plinth.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/plinth.mjs) · code · 4558 bytes

### relay-geo.mjs

The relay: five stations on one floor, under one wire (plate units). Notable exports:
`FLOOR`, `ST`.

[`docker/assets/plates/src/relay-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/relay-geo.mjs) · code · 206 bytes

### relay.mjs

relay: DOCKER RUN IS FIVE PROGRAMS.

[`docker/assets/plates/src/relay.mjs`](https://github.com/quirq-ai/project-films/blob/main/docker/assets/plates/src/relay.mjs) · code · 12032 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
