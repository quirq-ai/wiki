<!-- quirq-wiki-generated repo=project-films dir=notebook-chess/assets/plates/src -->

# project-films / notebook-chess/assets/plates/src

Source: [notebook-chess/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/notebook-chess/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### biro.mjs

biro: HOW THE HAND-DRAWN LOOK IS MADE. doodle.js:3-7: no font or image; every line is a
jittered polyline drawn twice, seeded by the thing drawn, so it wobbles the same way every
frame.

[`notebook-chess/assets/plates/src/biro.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/biro.mjs) · code · 5744 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`notebook-chess/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`notebook-chess/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`notebook-chess/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/lib.mjs) · code · 9082 bytes

### pencil.mjs

The app's own pen, for the plates. Notebook Chess draws every line the way doodle.js does
(doodle.js:9-88): a seeded xorshift generator, an FNV-1a seed from a name, each straight run
cut into points and every point nudged sideways, the points joined with curves through their
midpoints, then a second, lighter pass (0.72 of the width, 0.55 of the ink, 1.5 times the
wobble, seed + 7919).

[`notebook-chess/assets/plates/src/pencil.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/pencil.mjs) · code · 8630 bytes

### rules.mjs

rules: HOW THE RULES ARE CHECKED. The board is 64 numbers, index 0 = a8 and 63 = h1, white
positive and black negative (engine.js:5-6,70). legalMoves (engine.js:279-287): generate
every move the pieces allow (engine.js:194-277), make it, keep it only if the mover's own
king is not attacked, unmake it.

[`notebook-chess/assets/plates/src/rules.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/rules.mjs) · code · 7027 bytes

### score.mjs

score: HOW IT SCORES A POSITION. evaluate (engine.js:521-541): every piece counts its value
(engine.js:451: pawn 100, knight 320, bishop 330, rook 500, queen 900) plus the number its
square holds in that piece's table (engine.js:453-517), white minus black, from the side to
move. Left: the values as bars over the app's own piece outlines (doodle.js:147-221). Right:
the knight's table as written (engine.js:463-471), corners -50, centre +20.

[`notebook-chess/assets/plates/src/score.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/score.mjs) · code · 5485 bytes

### search.mjs

search: HOW EACH OPPONENT CHOOSES. chooseMove (engine.js:600-620): skill 0 to 3 sets the
search depth [1, 2, 3, 4] and the noise [90, 45, 14, 0] (engine.js:601-602). Every legal
move is searched to that depth (captures followed until quiet, engine.js:553-569), its score
gets (Math.random() * 2 - 1) * noise (engine.js:614) and the highest wins (engine.js:616).

[`notebook-chess/assets/plates/src/search.mjs`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/assets/plates/src/search.mjs) · code · 5439 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
