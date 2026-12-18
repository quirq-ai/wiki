<!-- quirq-wiki-generated repo=project-films dir=claude-code-mods/assets/plates/src -->

# project-films / claude-code-mods/assets/plates/src

Source: [claude-code-mods/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/claude-code-mods/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### chest-geo.mjs

Where things are on "chest" (frame 01): the team's work as an iron-bound chest, seen from
the front with the same small depth as the blocks of work in the other frames. Plate units;
the scene mounts the plate at 1:1, so screen = plate + M (160, 40). Notable exports: `X`,
`YB`, `DX`, `DR`, `H`, `CX`, `STAPLE`, `STEPS`.

[`claude-code-mods/assets/plates/src/chest-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/chest-geo.mjs) · code · 840 bytes

### chest.mjs

chest: the team's work as an iron-bound chest. Its hasp goes over a staple where a padlock
should hang; in the film a paper tag hangs there instead. The lid is drawn in ten positions,
each turned about its hinge at the back, so the scene can lift it without a trick. node
assets/plates/src/chest.mjs.

[`claude-code-mods/assets/plates/src/chest.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/chest.mjs) · code · 7551 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`claude-code-mods/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`claude-code-mods/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/lib.mjs) · code · 9082 bytes

### line-geo.mjs

Where things are on "the line": the wire that carries a command from the asking (left) to
the doing (right), the gantry in the middle, and the two stacks of work under the two ends.
Plate units; the scenes mount the plate at 1:1, so screen = plate + M. Notable exports: `M`,
`CX`, `WIRE`, `G`, `ENDS`, `LEGS`, `LINTEL`, `DECK`, and 10 more.

[`claude-code-mods/assets/plates/src/line-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/line-geo.mjs) · code · 1585 bytes

### line.mjs

line: one wire from the asking to the doing. A command hangs from it on a paper slip, as
bills once did in a shop. In the middle stands a gantry: its bell is the event, rung just
before a command runs; under the bell is an empty bay; the mod is the small machine that is
put there, with an eye, its works, and one arm. Nothing here is in the five layers but
construction, the rest is keyed so that the scenes can build it up on their words.

[`claude-code-mods/assets/plates/src/line.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/line.mjs) · code · 8497 bytes

### night-geo.mjs

Where things are on "night" (frames 14 and 15): two houses behind the two stacks of work,
each with one window. The wire runs from one window to the other, through the same gantry as
by day. Plate units; mounted at 1:1, so screen = plate + M (160, 40), like "line". Notable
exports: `HOUSE`, `EAVES`, `WIN`, `MID`, `WHEEL`, `WIRE`.

[`claude-code-mods/assets/plates/src/night-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/night-geo.mjs) · code · 694 bytes

### night.mjs

night: the same street after dark. Two houses stand behind the two stacks of work, and in
each a window: one session in the left one, a second session in the right one. The wire is
strung from window to window, as washing lines were, and it passes through the gantry of
"line". The glass is a group of its own, so that the scene can light it. node
assets/plates/src/night.mjs.

[`claude-code-mods/assets/plates/src/night.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/night.mjs) · code · 5427 bytes

### parts.mjs

Things this film draws more than once, each as one function, so the same thing is the same
drawing in every plate: a lattice post, a wheel, a bell, a padlock, a block of work, a
paper. Notable exports: `post`, `wheel`, `gear`, `bell`, `padlock`, `block`, `PAPER`,
`SHEET`, and 4 more.

[`claude-code-mods/assets/plates/src/parts.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/parts.mjs) · code · 5002 bytes

### safe-geo.mjs

Where things are on "safe" (frame 16). It stands between the gantry and the team's copy, on
the same ground. Plate units; mounted at 1:1, so screen = plate + M (160, 40), like "line".
Notable exports: `S`, `D`, `LOCK`, `SIGN`.

[`claude-code-mods/assets/plates/src/safe-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/safe-geo.mjs) · code · 530 bytes

### safe.mjs

safe: a file you have closed to Claude, drawn as a small iron safe. A plate on its roof says
who may not open it; a padlock holds its door. The mod runs as you, so it carries your key.
There is nothing to read inside: an empty shelf and shade. node assets/plates/src/safe.mjs.

[`claude-code-mods/assets/plates/src/safe.mjs`](https://github.com/quirq-ai/project-films/blob/main/claude-code-mods/assets/plates/src/safe.mjs) · code · 4256 bytes

_Generated 2026-12-18 11:42 UTC from `main`._
