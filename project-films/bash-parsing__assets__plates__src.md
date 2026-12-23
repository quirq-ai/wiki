<!-- quirq-wiki-generated repo=project-films dir=bash-parsing/assets/plates/src -->

# project-films / bash-parsing/assets/plates/src

Source: [bash-parsing/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/bash-parsing/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### bench.mjs

bench: THE READING BENCH. A ledge that holds one typed line as 47 pieces of type, and above
it a rail with a mark for every piece, for the reading glass to ride on. The type and the
glass are the scene's (src/scenes/_stage.mjs): they move, the bench does not. bench-49 is
the same bench for the mended line, two pieces longer: one more place at each end. node
assets/plates/src/bench.mjs.

[`bash-parsing/assets/plates/src/bench.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/bench.mjs) · code · 2373 bytes

### calendar.mjs

calendar: TODAY'S DATE. The block calendar that the command in the brackets reads: what it
answers on the day of the lab, 16 Dec, is on its top leaf. node
assets/plates/src/calendar.mjs.

[`bash-parsing/assets/plates/src/calendar.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/calendar.mjs) · code · 1968 bytes

### chase.mjs

chase: THE SHAPE. The iron frame a printer locks type in: one compartment round the first
command, one round the second, hinged at the two ampersands. The wedges that lock it are
keyed (K-lock). chase-49 is the same frame for the mended line, which is two characters
longer. node assets/plates/src/chase.mjs.

[`bash-parsing/assets/plates/src/chase.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/chase.mjs) · code · 2973 bytes

### cutter.mjs

cutter: A BARE VALUE IS CUT AT ITS SPACE. A table, an arch and a blade between its posts.
The blade (K-blade) is keyed: the scene drops it, always at CUT, the space in "my
notes.txt". The rail that stops it when the value has its quote marks is K-guard. node
assets/plates/src/cutter.mjs.

[`bash-parsing/assets/plates/src/cutter.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/cutter.mjs) · code · 3435 bytes

### drawer.mjs

drawer: WHAT file STANDS FOR. One small drawer with a slot on top. The slip with the value
on it is the scene's: it comes up out of the slot at y SLOT. node
assets/plates/src/drawer.mjs.

[`bash-parsing/assets/plates/src/drawer.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/drawer.mjs) · code · 1936 bytes

### files.mjs

files: WHAT THE LINE IS FOR. A file called my notes, the dated copy that should come out of
it, and the folder that nobody mentioned. Each is keyed, so that a scene can bring it in on
its word: K-notes, K-place (the empty place of the copy), K-copy, K-folder (dashed: it is
not there). node assets/plates/src/files.mjs Notable exports: `SHEET`, `PLACES`.

[`bash-parsing/assets/plates/src/files.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/files.mjs) · code · 2391 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`bash-parsing/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`bash-parsing/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/lib.mjs) · code · 9082 bytes

### names.mjs

names: TEN THOUSAND NAMES, TWICE. One tick for each name of lab/typed.txt, in the lab's
order, column by column, 40 to a column. K-typed-on is the 5,110 whose hidden command ran
when the name was typed into the line; K-typed-off the rest; K-value all of them as a value,
none of which ran. node assets/plates/src/names.mjs Notable exports: `GRID`.

[`bash-parsing/assets/plates/src/names.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/names.mjs) · code · 1808 bytes

### press.mjs

press: cp, THE PROGRAM THAT COPIES. A copying press with a rack on its front, one shelf for
each name it is given. The third shelf (K-r3) is there only once the line asks for it. The
bar with two balls that works the screw (K-bar) turns when cp starts. node
assets/plates/src/press.mjs Notable exports: `SHELF`.

[`bash-parsing/assets/plates/src/press.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/press.mjs) · code · 3244 bytes

### stage-geo.mjs

The one place every drawing and every scene of this film takes its measures from. All
numbers are screen pixels (1920x1080): a plate's viewBox starts at MOUNT, so what is drawn
at 284 is seen at 284. The stage: the line as 47 pieces of type on a ledge, a rail above it,
and one reading glass that rides on the rail. It stands in the same place from frame 02 to
frame 19.

[`bash-parsing/assets/plates/src/stage-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/stage-geo.mjs) · code · 2044 bytes

### switch.mjs

switch: WHAT A SPACE IS. A points lever with two notches: a space ends a word, or it is just
a character. A quote mark throws it. The lever (K-lever) stands upright and the scene turns
it about PIVOT, 36 degrees either way; the two answers are K-ends and K-char. node
assets/plates/src/switch.mjs.

[`bash-parsing/assets/plates/src/switch.mjs`](https://github.com/quirq-ai/project-films/blob/main/bash-parsing/assets/plates/src/switch.mjs) · code · 3408 bytes

_Generated 2026-12-23 12:48 UTC from `main`._
