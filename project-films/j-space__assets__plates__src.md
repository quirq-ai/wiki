<!-- quirq-wiki-generated repo=project-films dir=j-space/assets/plates/src -->

# project-films / j-space/assets/plates/src

Source: [j-space/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/j-space/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`j-space/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/example.mjs) · code · 2455 bytes

### floor-geo.mjs

Floor 67 pulled out of the tower, end to end and to scale: 1200 px stand for all of the
floor's activity, and the room takes its measured share, 5.0% of it, 60 px. Notable exports:
`FLOOR`, `SHARE`, `CELL`, `N`, `R`, `dial`, `LEAN`.

[`j-space/assets/plates/src/floor-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/floor-geo.mjs) · code · 604 bytes

### floor.mjs

floor: FLOOR 67, END TO END. Nineteen of its dials and, at the far end, the one small room,
drawn to the scale the paper measured: 5.0% of the floor. The pointers belong to the scenes,
so that they can turn in frame 14. node assets/plates/src/floor.mjs.

[`j-space/assets/plates/src/floor.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/floor.mjs) · code · 2019 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`j-space/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`j-space/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/lib.mjs) · code · 9082 bytes

### rack-geo.mjs

One floor, enlarged: twelve of its dials, two rows of six, between two slabs. Screen
coordinates at the size of frame 02; frames 04 and 05 mount it smaller. Notable exports:
`RACK`, `DIAL`, `cell`.

[`j-space/assets/plates/src/rack-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/rack-geo.mjs) · code · 352 bytes

### rack.mjs

rack: ONE FLOOR, ENLARGED. Twelve dials with a window for a number and a label holder with
no label in it. The floor goes on to both sides, so its ends are break lines. The pointers
and the numbers belong to the scenes. node assets/plates/src/rack.mjs.

[`j-space/assets/plates/src/rack.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/rack.mjs) · code · 2149 bytes

### room-geo.mjs

The small room on floor 67, enlarged: a wall of twenty-five places, five by five. The same
drawing, in the same place on the screen, in 07, 10 and 14. Notable exports: `ROOMBOX`,
`HOLE`, `hole`, `MID`, `inHole`.

[`j-space/assets/plates/src/room-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/room-geo.mjs) · code · 606 bytes

### room.mjs

room: THE SMALL ROOM, ENLARGED. A wall of twenty-five pigeonholes on floor 67, between the
last dial of the floor and the tower's outer wall. node assets/plates/src/room.mjs.

[`j-space/assets/plates/src/room.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/room.mjs) · code · 2956 bytes

### sc.mjs

The plate library in screen coordinates: every point is moved by the mount's corner. Notable
exports: `Q`, `line`, `circle`, `ellipse`, `rect`, `path_`, `hatch`, `ticks`, and 11 more.

[`j-space/assets/plates/src/sc.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/sc.mjs) · code · 1797 bytes

### tower-geo.mjs

The tower, the one building of this film, in SCREEN coordinates (1920x1080). Plates are
drawn at 1:1 and mounted at OX, OY, so a scene and a plate can use the same numbers. The
floors stand at the paper's true depths: 25 layers were read, from 0 (the question) to 100
(the answer). The lit room is on floor 67 and takes 5.0% of its floor, the share measured
there.

[`j-space/assets/plates/src/tower-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/tower-geo.mjs) · code · 1757 bytes

### tower.mjs

tower: THE AI, CUT OPEN. Twenty-five floors at the depths the paper read, each a row of
unmarked dials; a shaft the question climbs; a sign on top for the answer; and on floor 67
one small room, 5% of its floor wide. node assets/plates/src/tower.mjs writes tower.svg and
facade.svg.

[`j-space/assets/plates/src/tower.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/tower.mjs) · code · 5000 bytes

### tower2-geo.mjs

The second tower (frame 16): an AI whose numbers anyone can open up. Thirty-four floors, for
the thirty-four layers of the model David Louapre read. Notable exports: `T2`, `y2`, `LIT2`.

[`j-space/assets/plates/src/tower2-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/tower2-geo.mjs) · code · 436 bytes

### tower2.mjs

tower2: ANOTHER AI, ONE THAT ANYONE CAN OPEN UP. Slimmer, with a gable, thirty-four floors,
and a pair of doors down its whole front that frame 16 swings open. node
assets/plates/src/tower2.mjs.

[`j-space/assets/plates/src/tower2.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/tower2.mjs) · code · 2758 bytes

### web-geo.mjs

The web of frames 01 and 18: its hub, and the empty place in the middle, the size of a card.
Notable exports: `HUB`, `SLOT`.

[`j-space/assets/plates/src/web-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/web-geo.mjs) · code · 198 bytes

### web.mjs

web: AN EMPTY WEB between the tower's wall and a bare branch. The spider is missing, and so
is the word. Its middle is left open for the card of frame 18. node
assets/plates/src/web.mjs.

[`j-space/assets/plates/src/web.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/web.mjs) · code · 6112 bytes

### window-geo.mjs

The one lit window of frame 17, enlarged: a wall of dressed stone, and a drawn blind.
Notable exports: `WALL`, `OPEN`, `BLIND`.

[`j-space/assets/plates/src/window-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/window-geo.mjs) · code · 258 bytes

### window.mjs

window: A LIT WINDOW, ITS BLIND DRAWN. Nothing is inside it on purpose: the film says that
nobody knows, so the drawing must not answer. node assets/plates/src/window.mjs.

[`j-space/assets/plates/src/window.mjs`](https://github.com/quirq-ai/project-films/blob/main/j-space/assets/plates/src/window.mjs) · code · 4418 bytes

_Generated 2026-12-24 12:53 UTC from `main`._
