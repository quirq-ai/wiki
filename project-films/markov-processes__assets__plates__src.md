<!-- quirq-wiki-generated repo=project-films dir=markov-processes/assets/plates/src -->

# project-films / markov-processes/assets/plates/src

Source: [markov-processes/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/markov-processes/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cats-geo.mjs

The film's five pages: tiger, lion, leopard, jaguar, cheetah, always in this order. Each is
a head seen from the front, drawn here in the film's engraved line: outlines that the ink
draws, and marks (stripes, spots, tear lines) that are filled shapes with pointed ends, the
way a burin cuts them. A head lives in a box of 200 by 200 around (0, 0).

[`markov-processes/assets/plates/src/cats-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/assets/plates/src/cats-geo.mjs) · code · 15564 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`markov-processes/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`markov-processes/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/assets/plates/src/lib.mjs) · code · 9082 bytes

### web-geo.mjs

The small made-up web of lab/web.py, drawn: 96 pages, 216 links, each page as big as the
share of the visits it has after a given round. Used in frame 02 (small) and frame 09 (the
plate). Notable exports: `linkPath`, `WEB`, `ASPECT`, `places`, `radius`, `pageMark`.

[`markov-processes/assets/plates/src/web-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/markov-processes/assets/plates/src/web-geo.mjs) · code · 1766 bytes

_Generated 2026-12-18 11:42 UTC from `main`._
