<!-- quirq-wiki-generated repo=project-films dir=coder/assets/plates/src -->

# project-films / coder/assets/plates/src

Source: [coder/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/coder/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### ask-geo.mjs

Where things are in the ask plate. Numbers are screen pixels; the plate is mounted at (160,
108), so the plate file subtracts that. Notable exports: `OFF`, `FLOOR`, `S`, `HALL`,
`BAYS`, `TB`, `rowTop`, `ASK`, and 2 more.

[`coder/assets/plates/src/ask-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/ask-geo.mjs) · code · 1209 bytes

### ask.mjs

ask: many workers, one table. Four halls (the same three workers as in the day plate, one
hall a server) over one table of jobs. A worker's line runs down beside the table and hops
over every row that is already held. Then the lab's run as two grids of 300 jobs: a mark for
each time a job was taken, with Coder's rule and without it (lab/out.txt, step 3, run 1 of
each). node assets/plates/src/ask.mjs.

[`coder/assets/plates/src/ask.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/ask.mjs) · code · 5444 bytes

### crane-geo.mjs

Where things are in the crane plate, in screen pixels (the plate is mounted at (160, 108)).
Notable exports: `GY`, `MAST`, `JIB`, `BX`, `HOOK`, `LIFT`, `DISK`, `TBL`, and 1 more.

[`coder/assets/plates/src/crane-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/crane-geo.mjs) · code · 770 bytes

### crane.mjs

crane: the building starts. Your worker sits in the cab of a tower crane and reads the
template; the crane is Terraform, a program of its own. It lowers a container onto the plot
and the disk goes under the ground, where everything that is kept is kept. The answer runs
down from the cab to the row in the database. Numbers are screen pixels; the plate is
mounted at (160, 108). node assets/plates/src/crane.mjs.

[`coder/assets/plates/src/crane.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/crane.mjs) · code · 7453 bytes

### day-geo.mjs

Where things are in the world plate (plate units), so scenes can point at them. Notable
exports: `G`, `HX`, `BENCH`, `TW`, `T`, `TY`, `PX`.

[`coder/assets/plates/src/day-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/day-geo.mjs) · code · 431 bytes

### day.mjs

day: THE WORLD. One picture for the whole film. Above the ground line is everything that
runs: you, the program's house, the plot where your workspace will stand. Below it is
everything that is kept: the database's three tables, and the disk with your files. All of
it is in keyed groups (_world.mjs in src/scenes places them), so a scene shows only what it
needs. node assets/plates/src/day.mjs.

[`coder/assets/plates/src/day.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/day.mjs) · code · 8872 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`coder/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`coder/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`coder/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/lib.mjs) · code · 9082 bytes

### parts.mjs

The things this film draws more than once, each as one function, so the same thing is the
same drawing in every plate: the program's house with its bell tower, a worker at a bench,
the workspace (a closed container) and its disk, a table with rows, a person, a laptop.
Every function works in its own units and is placed by a space(x, y, scale).

[`coder/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/parts.mjs) · code · 12721 bytes

### press-geo.mjs

Where things are in the press plate. Units are pixels from the window's top left corner when
the whole street is in the picture. Notable exports: `GY`, `CON`, `HX`, `BX`, `WY`, `CLK`,
`HALL`.

[`coder/assets/plates/src/press-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/press-geo.mjs) · code · 555 bytes

### press.mjs

press: the question and the answer of the film on one street. Left a big push button, in the
middle the program's house with its front shut, right your workspace. Behind the front the
house is complete, the desk and the three workers, so the last frame can open it. node
assets/plates/src/press.mjs.

[`coder/assets/plates/src/press.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/press.mjs) · code · 4673 bytes

### street-geo.mjs

Where things are in the street plate. Units are screen pixels at the last camera position,
where the whole street and the row under it are in the picture (the sheet is not offset).
Notable exports: `G`, `BX`, `CLK`, `WIRE`, `OFFICE`, `WALK`, `ROWY`, `RUL`.

[`coder/assets/plates/src/street-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/street-geo.mjs) · code · 805 bytes

### street.mjs

street: half past five, outside. Left, your workspace, still lit. In the middle a street
clock. Right, the office and the person going home. Under the ground, very large, the one
cell that decides when the workspace stops, and a ruler of the day with "now" and "stop" on
it (the scene draws the digits, the hands and the two marks). node
assets/plates/src/street.mjs Notable exports: `WALK`.

[`coder/assets/plates/src/street.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/street.mjs) · code · 8238 bytes

### wires-geo.mjs

Where things are in the wires plate, in screen pixels (the plate is mounted at (160, 108)).
The ground, the container and its disk stand exactly where the crane plate leaves them.
Notable exports: `HS`, `HX0`, `HX1`, `WY`, `LAP`, `VT`, `GY`, `BX`, and 2 more.

[`coder/assets/plates/src/wires-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/wires-geo.mjs) · code · 639 bytes

### wires.mjs

wires: who can reach whom. The closed container and its disk stand where the crane put them;
the program's house stands on the same ground. Arrows from outside bounce off; the
container's own wire goes out to the house, and a small copy of the house comes back along
it. In frame 11 the house stands between your laptop and the container, then steps aside,
and one straight wire is left.

[`coder/assets/plates/src/wires.mjs`](https://github.com/quirq-ai/project-films/blob/main/coder/assets/plates/src/wires.mjs) · code · 8407 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
