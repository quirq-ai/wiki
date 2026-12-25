<!-- quirq-wiki-generated repo=project-films dir=pierre/assets/plates/src -->

# project-films / pierre/assets/plates/src

Source: [pierre/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/pierre/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cabinet-geo.mjs

The list of files as one tall cabinet: every top folder is a set of drawers as high as the
rows it shows, to scale. Units are screen pixels; the plate is mounted at 1 with its corner
at (CAB.x, CAB.y). Notable exports: `CAB`, `C`, `PER`, `yOf`, `NAMED`, `DROP`, `GONE`.

[`pierre/assets/plates/src/cabinet-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/cabinet-geo.mjs) · code · 931 bytes

### cabinet.mjs

cabinet: THE LIST OF FILES. 82,612 rows as one cabinet, to scale: each top folder is as high
as the rows it shows, and the lines inside it are the folders one level down, at their real
places. `drivers` is a group of its own, so it can be shut; so is everything below it, so it
can move up. 12 shows the cabinet as the list, 13 puts a counter on every folder. node
assets/plates/src/cabinet.mjs.

[`pierre/assets/plates/src/cabinet.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/cabinet.mjs) · code · 3999 bytes

### data.json

JSON document `data.json` whose top-level keys are `note`, `total`, `files`, `bins`,
`towns`, `first`, `rows`, `list`. Structured data consumed by the surrounding app or
tooling.

[`pierre/assets/plates/src/data.json`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/data.json) · code · 7421 bytes

### geo.mjs

Places shared by the plates and the scenes. The road is drawn to one scale in every frame
that shows it: 391,316,711 px (103.5 km) from screen x 130 to 1790. Notable exports: `DATA`,
`TOTAL`, `PX_KM`, `km`, `ROAD`, `sx`, `rx`, `roadBox`, and 5 more.

[`pierre/assets/plates/src/geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/geo.mjs) · code · 1487 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`pierre/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`pierre/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/lib.mjs) · code · 9082 bytes

### looks.json

JSON array `looks.json` with 17 items; first item keys: .

[`pierre/assets/plates/src/looks.json`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/looks.json) · code · 1370 bytes

### mill-geo.mjs

The treadmill's places, in plate units. A million pixels of page is MU units of belt.
Notable exports: `M`, `mx`, `WIN`, `SLIDE`.

[`pierre/assets/plates/src/mill-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/mill-geo.mjs) · code · 484 bytes

### mill.mjs

mill: THE TREADMILL. DiffsHub's real page, 12,000,000 px long (3.2 km), as a walking
machine: the belt is the page, the tab that stands on it is what you see, and the panel
keeps the distance that the belt has taken back. The belt is keyed so it can run. node
assets/plates/src/mill.mjs.

[`pierre/assets/plates/src/mill.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/mill.mjs) · code · 5044 bytes

### parts.mjs

Drawn things that come back in several plates and scenes: the counting wheel and the browser
tab. Each returns SVG strings in its own small coordinates. Notable exports: `wheel`, `tab`.

[`pierre/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/parts.mjs) · code · 2845 bytes

### road.mjs

road: THE WHOLE CHANGE AS A ROAD, TO SCALE. 103.5 km from left to right. The folders are the
country it runs through, at their real places; the hills are the files in each quarter of a
kilometre, counted. It comes back in 06, 10, 11, 15 and 17 at the same scale and place. node
assets/plates/src/road.mjs.

[`pierre/assets/plates/src/road.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/road.mjs) · code · 4228 bytes

### sheet-geo.mjs

The first file of the change as it would lie on the page, cut in the middle. One real pixel
is SP units, so a line of 20 is 24 units high. Rows and gaps are the real first ones.
Notable exports: `SH`, `TOP`, `END`, `CUT`, `A`.

[`pierre/assets/plates/src/sheet-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/sheet-geo.mjs) · code · 937 bytes

### sheet.mjs

sheet: A HEIGHT WITH NOTHING DRAWN. The first file of the change, .clang-format, as a survey
of an empty page: where its header, its 503 lines and its 30 gaps would be, at the page's
own sizes, with the middle left out. Every line is a dashed place, because none is drawn.
node assets/plates/src/sheet.mjs.

[`pierre/assets/plates/src/sheet.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/sheet.mjs) · code · 3234 bytes

### vista-geo.mjs

The browser tab in front of the road, in plate units. Notable exports: `TAB`.

[`pierre/assets/plates/src/vista-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/vista-geo.mjs) · code · 125 bytes

### vista.mjs

vista: THE CHANGE AS A ROAD OF TEXT, and the browser tab held up in front of it. Two lanes,
because a diff has two sides: how a line was, and how it is now. The film opens on it with
every line drawn and the tab empty; it closes on the same road with nothing drawn but the
lines inside the tab. Two plates from one geometry, so the lit lines are the same lines.
node assets/plates/src/vista.mjs.

[`pierre/assets/plates/src/vista.mjs`](https://github.com/quirq-ai/project-films/blob/main/pierre/assets/plates/src/vista.mjs) · code · 8940 bytes

_Generated 2026-12-25 12:45 UTC from `main`._
