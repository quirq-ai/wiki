<!-- quirq-wiki-generated repo=project-films dir=html/assets/plates/src -->

# project-films / html/assets/plates/src

Source: [html/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/html/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### book.mjs

book: THE RULE BOOK. An open book on a table, its two pages left blank for type: the scene
sets them. In frame 06 the left page is the title and the right page is section 13.2, what a
browser does; in 22 the left page turns to 13.1, what a writer should do. The ribbon is the
accent. node assets/plates/src/book.mjs.

[`html/assets/plates/src/book.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/book.mjs) · code · 2625 bytes

### cabinet-geo.mjs

The cabinet of frame 13: 24 columns of 20 drawers, 480 in all, one for each setting Chrome
holds for the heading (lab 6). Shared by the plate and the scene. OUT is the five drawers
that stand open, [column, row]. Notable exports: `CAB`, `OUT`, `cell`.

[`html/assets/plates/src/cabinet-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/cabinet-geo.mjs) · code · 447 bytes

### cabinet.mjs

cabinet: A READY ANSWER FOR EVERY GAP. A cabinet of 480 small places, 24 across and 20 down.
The layers draw it empty: the gaps. The drawers are keyed, row by row, and five of them
stand open with a slip in each: in frame 13 Chrome fills the rows, and the five slips answer
the five questions. node assets/plates/src/cabinet.mjs (content x 646 to 1554, y 126 to
848).

[`html/assets/plates/src/cabinet.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/cabinet.mjs) · code · 2725 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`html/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`html/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`html/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/lib.mjs) · code · 9082 bytes

### lids.mjs

lids: ANY OF THE SIX WILL DO. The rule for a heading's closing tag as six lids on a rack, h1
to h6, all the same width, and the heading's box waiting open beside them. The second lid is
keyed: in frame 08 it leaves the rack and shuts the box it was not made for. node
assets/plates/src/lids.mjs (content x 40 to 1570, y 236 to 840: frame 08 mounts it low)
Notable exports: `LID`, `BOX`.

[`html/assets/plates/src/lids.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/lids.mjs) · code · 3760 bytes

### tray-geo.mjs

The boxes of kettle.html, all fifteen, as the three browsers build them (lab 2): where each
one lies in the plan. Shared by the plate and by the scenes that draw the plan again (11,
23). [id, label, x, y, w, h, words?] Notable exports: `BOXES`.

[`html/assets/plates/src/tray-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/tray-geo.mjs) · code · 963 bytes

### tray.mjs

tray: THE BOXES. The page as a fitted tray seen from above: every element a box, every box
inside another, laid out by tray-geo.mjs. The walls are doubled and shaded on their inner
top and left edges, like a real tray. The words that sit in the boxes are the page's own.
node assets/plates/src/tray.mjs.

[`html/assets/plates/src/tray.mjs`](https://github.com/quirq-ai/project-films/blob/main/html/assets/plates/src/tray.mjs) · code · 2460 bytes

_Generated 2026-12-16 01:40 UTC from `main`._
