<!-- quirq-wiki-generated repo=project-films dir=turborepo-vs-nx/assets/plates/src -->

# project-films / turborepo-vs-nx/assets/plates/src

Source: [turborepo-vs-nx/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/turborepo-vs-nx/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`turborepo-vs-nx/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/example.mjs) · code · 2455 bytes

### front-geo.mjs

The front of the price's workshop, close up: the list hangs on its door, the code lies
inside, behind the window. Frames 10 to 12 play here, with the sheet at the right. In screen
pixels. Notable exports: `FRONT`, `DOOR`, `LIST`, `WIN`, `DESK`, `ROW`.

[`turborepo-vs-nx/assets/plates/src/front-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/front-geo.mjs) · code · 658 bytes

### front.mjs

Plate "front": the price's workshop, close up. A door for the list, a window for the code.
The two leaves of the shutter are keyed groups, so that they can open ("it also opens the
code").

[`turborepo-vs-nx/assets/plates/src/front.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/front.mjs) · code · 7905 bytes

### hand.mjs

Plate "hand": a printer's fist, pointing down at the flag on the tax's house (frame 18). It
is drawn lying down, pointing right, in a box of its own, then turned and put in its place.

[`turborepo-vs-nx/assets/plates/src/hand.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/hand.mjs) · code · 3094 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`turborepo-vs-nx/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`turborepo-vs-nx/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/lib.mjs) · code · 9082 bytes

### sheet.mjs

Plate "sheet": the tool's map, a sheet on a roller like a school map. Only the paper, the
roller and the batten are engraved here; the twelve marks and the lines between them change
from frame to frame, so the stage draws them (src/scenes/_stage.mjs), in places from town-
geo.mjs.

[`turborepo-vs-nx/assets/plates/src/sheet.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/sheet.mjs) · code · 2522 bytes

### stick-geo.mjs

A printer's composing stick with one line of type in it: Nx's real setting (frame 16). In
screen pixels. Each character stands in a cell of its own. Notable exports: `LINE`, `CELL`,
`STICK`, `PIECE`.

[`turborepo-vs-nx/assets/plates/src/stick-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/stick-geo.mjs) · code · 474 bytes

### stick.mjs

Plate "stick": a composing stick, the tray in which a printer sets a line of type letter by
letter. The letters are the scene's, because one of them falls out.

[`turborepo-vs-nx/assets/plates/src/stick.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/stick.mjs) · code · 2323 bytes

### town-geo.mjs

The one stage of this film, in screen pixels: a hill town of twelve workshops on four
terraces, seen from the side, and the sheet with the same twelve marks (the tool's map).
Every frame takes its places from here, so a house, a path or a mark can never sit somewhere
else in another frame. The plates are mounted at 0,0 and full size: a plate's numbers are
the screen's numbers.

[`turborepo-vs-nx/assets/plates/src/town-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/town-geo.mjs) · code · 6724 bytes

### town.mjs

Plates "hill" and "houses": the town. The hill has the terraces, their walls, grass and
trees; the paths are drawn by the stage between the two plates, because they belong to the
film's argument (src/scenes/_stage.mjs). Each house is a keyed group (K-h-<part>), so a
scene can bring it in alone. Fills are classes, so the page colours them for day and night:
wall, roof, stone, glass, board, slope, leaf.

[`turborepo-vs-nx/assets/plates/src/town.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/town.mjs) · code · 12839 bytes

### works-geo.mjs

One workshop at work (frame 02): a page of code goes in on a belt, a finished part comes
out. In screen pixels. Notable exports: `BELT`, `WORKS`, `PAGE`, `BOX`.

[`turborepo-vs-nx/assets/plates/src/works-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/works-geo.mjs) · code · 451 bytes

### works.mjs

Plate "works": one workshop at work. Its window shows the gears, which turn while it builds
(keyed groups ga and gb); the page and the finished part are the scene's.

[`turborepo-vs-nx/assets/plates/src/works.mjs`](https://github.com/quirq-ai/project-films/blob/main/turborepo-vs-nx/assets/plates/src/works.mjs) · code · 5637 bytes

_Generated 2026-12-22 13:04 UTC from `main`._
