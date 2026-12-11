<!-- quirq-wiki-generated repo=project-films dir=xo-labs/assets/plates/src -->

# project-films / xo-labs/assets/plates/src

Source: [xo-labs/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/xo-labs/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`xo-labs/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/assets/plates/src/example.mjs) · code · 2455 bytes

### globe.mjs

globe: A GLOBE OF DOTS. How the site makes and lights one globe (js/scene.js, served
unchanged at the live URL). drawIcon paints the icon on a 256 px canvas (js/icons.js:43 to
:54, the XO mark for Products); sampleDots walks latitude rings 0.043 rad apart from -1.3 to
1.3 and keeps a dot where the icon, laid head on over the sphere (half-width 0.66), has
alpha over 110, at two facing longitudes (:71 to :110).

[`xo-labs/assets/plates/src/globe.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/assets/plates/src/globe.mjs) · code · 8490 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`xo-labs/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`xo-labs/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/assets/plates/src/lib.mjs) · code · 9082 bytes

### orbit.mjs

orbit: ONE TILTED RING. How the orbit turns and how a drag moves it (js/scene.js, served
unchanged at the live URL). The ring and the five globes are drawn where the site's own
camera puts them on a 1600x1000 page (src/scenes/_orbit.mjs replays it; checked against a
capture to 2 px), at a yaw of 1.2 rad.

[`xo-labs/assets/plates/src/orbit.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/assets/plates/src/orbit.mjs) · code · 6676 bytes

### panels.mjs

panels: A PANEL EACH. What every globe opens (js/content.js SECTIONS, js/main.js). The five
globes at their content sizes (Work 0.62, Products 0.5, Solutions 0.46, Notes 0.44, Videos
0.52), each with its real front dots (tools/dots.mjs, from the live page).

[`xo-labs/assets/plates/src/panels.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-labs/assets/plates/src/panels.mjs) · code · 5236 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
