<!-- quirq-wiki-generated repo=project-films dir=personal-memory-engine/assets/plates/src -->

# project-films / personal-memory-engine/assets/plates/src

Source: [personal-memory-engine/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/personal-memory-engine/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### bus.mjs

bus: SHE TAKES THE BUS NOW. A small school bus, seen from the side the child gets in, drawn
with its wheels on the ground at the origin, so the scene can drive it. The child is the one
of the street plate, at the second window. node assets/plates/src/bus.mjs.

[`personal-memory-engine/assets/plates/src/bus.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/bus.mjs) · code · 1905 bytes

### drawer-geo.mjs

The big drawer of frame 06, in the film's pixels. Notable exports: `DR`.

[`personal-memory-engine/assets/plates/src/drawer-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/drawer-geo.mjs) · code · 204 bytes

### drawer.mjs

drawer: ONE DRAWER, PULLED OUT. The card stands inside it, behind the front, and the front
carries what anyone may read: a label, a knob and a keyhole. The bow of the key is a keyed
group, so the scene can turn it. The card itself is the scene's. node
assets/plates/src/drawer.mjs.

[`personal-memory-engine/assets/plates/src/drawer.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/drawer.mjs) · code · 3709 bytes

### house-geo.mjs

Where things are in the house. One plate unit is one pixel of the film and the plate's
corner is the frame's corner, so the house stands in the same place in every scene, and a
scene can put a card on a drawer by its numbers here. Notable exports: `GROUND`, `WALL`,
`FLOOR`, `APEX`, `roofY`, `CAB`, `drawer`, `drawerMid`, and 11 more.

[`personal-memory-engine/assets/plates/src/house-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/house-geo.mjs) · code · 1777 bytes

### house.mjs

house: HOME, YOUR OWN MACHINE. One house cut open from front to back, as an architect's
section: the door with its letter slot and the tray under it, the stairs, the cabinet of
drawers, the key on its hook, the desk by the one window, the lamp and the sorting table
upstairs, and the box in the attic. Every room is a keyed group, so a scene can bring one
forward and leave the rest in pencil.

[`personal-memory-engine/assets/plates/src/house.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/house.mjs) · code · 15306 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`personal-memory-engine/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`personal-memory-engine/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/lib.mjs) · code · 9082 bytes

### map-geo.mjs

The map of frame 13: the question in the middle, the forty remarks round it. How far a
remark stands from the middle is real: the likeness the lab measured (lab/picture.json). The
direction only spreads them out. Notable exports: `MAP`, `NEAR`, `ringR`, `SPOT`, `ORDER`.

[`personal-memory-engine/assets/plates/src/map-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/map-geo.mjs) · code · 916 bytes

### map.mjs

map: HOW NEAR EACH REMARK STANDS TO THE QUESTION, measured in the lab. Rings every 0.05 of
likeness; forty remarks, ours in the accent. node assets/plates/src/map.mjs (reads
lab/picture.json).

[`personal-memory-engine/assets/plates/src/map.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/map.mjs) · code · 1952 bytes

### rack-geo.mjs

Two places, first and second: the big rack of frames 14 to 16, and ten small ones side by
side for the project's own test in frame 15. In the film's pixels. Notable exports: `CARD`,
`RACK`, `WAIT`, `TEN`, `bay`.

[`personal-memory-engine/assets/plates/src/rack-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/rack-geo.mjs) · code · 597 bytes

### rack.mjs

rack: FIRST PLACE, SECOND PLACE. A letter rack with two shelves, drawn once large (K-big)
and once as a row of ten (K-ten). node assets/plates/src/rack.mjs.

[`personal-memory-engine/assets/plates/src/rack.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/rack.mjs) · code · 1996 bytes

### rule-geo.mjs

Frame 11, in the film's pixels: two shelves, and one rule for both, a day to a tick. Notable
exports: `RULE`, `dayX`, `SHELF`.

[`personal-memory-engine/assets/plates/src/rule-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/rule-geo.mjs) · code · 322 bytes

### rule.mjs

rule: THIRTY DAYS, THEN SEVEN. Two shelves with a card on each, and under them one wooden
rule with a tick for every day. The upper shelf is as long as the rule the program keeps:
thirty days of board, seven of lath, then nothing. The lower one just goes on. node
assets/plates/src/rule.mjs.

[`personal-memory-engine/assets/plates/src/rule.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/rule.mjs) · code · 1930 bytes

### sheet.mjs

A sheet is a plate drawn in the film's own pixels: 1920x1080, mounted at the frame's corner.
So the house, the yard and everything beside them share one set of numbers, and nothing
moves between scenes. writeSheet takes the five layers of lib.mjs and any keyed groups.
Notable exports: `writeSheet`, `shade`, `bumps`, `L`, `Z`, `many`, `solid`, `thin`.

[`personal-memory-engine/assets/plates/src/sheet.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/sheet.mjs) · code · 3175 bytes

### street.mjs

street: THE WALK TO SCHOOL. The same house from outside, with its shutters closed, the
street, and the school with its clock at half past eight. The parent and the child are keyed
groups, so the scene can walk them; the line they leave is the one thing in the accent. node
assets/plates/src/street.mjs Notable exports: `G0`.

[`personal-memory-engine/assets/plates/src/street.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/street.mjs) · code · 9475 bytes

### switch-geo.mjs

The switch of frame 17, in the film's pixels: where its blade turns, and where the line
runs. Notable exports: `SW`.

[`personal-memory-engine/assets/plates/src/switch-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/switch-geo.mjs) · code · 189 bytes

### switch.mjs

switch: THE ONE SWITCH. A knife switch on its board: the line to the model runs through it.
The blade is a keyed group that the scene turns about its hinge. node
assets/plates/src/switch.mjs.

[`personal-memory-engine/assets/plates/src/switch.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/switch.mjs) · code · 1357 bytes

### ticker-geo.mjs

The machine of frame 07, in the film's pixels. Notable exports: `TK`.

[`personal-memory-engine/assets/plates/src/ticker-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/ticker-geo.mjs) · code · 216 bytes

### ticker.mjs

ticker: THE MACHINE THAT MAKES THE NUMBERS. The small one under the stairs, close up: a tape
machine under its glass dome. A card goes in on the left, a tape of numbers comes out on the
right. Under it, all 512 numbers the lab got for the remark, each one a stroke up or down.
node assets/plates/src/ticker.mjs (reads lab/picture.json).

[`personal-memory-engine/assets/plates/src/ticker.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/ticker.mjs) · code · 4985 bytes

### yard-geo.mjs

Where things stand outside the house, in the film's pixels. Notable exports: `MODEL`, `BLD`.

[`personal-memory-engine/assets/plates/src/yard-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/yard-geo.mjs) · code · 248 bytes

### yard.mjs

yard: WHAT STANDS OUTSIDE THE ONE WINDOW. On a cloud, the model: an open stand with a table
and not one drawer, because it keeps nothing. On the ground, the easy place to keep a
remark: a plain building of another company, with no name on it. In frame 17 the same plot
is empty. node assets/plates/src/yard.mjs.

[`personal-memory-engine/assets/plates/src/yard.mjs`](https://github.com/quirq-ai/project-films/blob/main/personal-memory-engine/assets/plates/src/yard.mjs) · code · 5683 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
