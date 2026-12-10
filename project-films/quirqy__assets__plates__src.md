<!-- quirq-wiki-generated repo=project-films dir=quirqy/assets/plates/src -->

# project-films / quirqy/assets/plates/src

Source: [quirqy/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/quirqy/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### elements.mjs

elements: FILE ELEMENTS. Quirqy's fileAtomKind (molecule-layout.js:12-19) as a sieve: the
file's name is tested for data, then documents, then images, media and fonts; anything else
is code. Each kind is a keyed row (K-code, K-data, K-doc, K-asset) that the scene draws on
the word that names it, with the kind's element, colour and display radius from
FILE_ATOM_KINDS (molecule-layout.js:5-10).

[`quirqy/assets/plates/src/elements.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/elements.mjs) · code · 4305 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`quirqy/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`quirqy/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/keyed.mjs) · code · 1293 bytes

### layout.mjs

layout: SIZE AND PLACE. One worked example run through Quirqy's own rules: a folder holding
a sub-folder (three files) and four files of its own. Plan (molecule-layout.js:51-98):
children pack onto shelves with a gap of 7; the target width is max(widest child, 1.35 x the
square root of the area); rows are balanced by occupied width. Here: shelf 1 is the sub-
folder (30.4 wide), shelf 2 the four files.

[`quirqy/assets/plates/src/layout.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/layout.mjs) · code · 11000 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`quirqy/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/lib.mjs) · code · 9082 bytes

### light.mjs

light: HOW A COMMIT IS LIT. The route a commit's current takes (molecule-activity.js:17-54:
root, its folder chain, the file's slot), drawn as a keyed accent (K-route); the brightness
that touches build (K-glow: opacity 0.27 + 0.68 x level, glow 0.035 + 0.55 x level plus 0.2
in the commit on screen, molecule-scene.js:381-386); and the one fixed curve, level = 1 -
e^(-n/4) (molecule-activity.js:11-15), as a keyed accent (K-curve).

[`quirqy/assets/plates/src/light.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/light.mjs) · code · 6816 bytes

### pipeline.mjs

pipeline: HOW CHANGES ARE FOUND.

[`quirqy/assets/plates/src/pipeline.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirqy/assets/plates/src/pipeline.mjs) · code · 5146 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
