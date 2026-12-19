<!-- quirq-wiki-generated repo=project-films dir=llvm/assets/plates/src -->

# project-films / llvm/assets/plates/src

Source: [llvm/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/llvm/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### chain-geo.mjs

The chain: every form the program takes, from the six lines to the bytes, standing on one
line. Shared by the chain plate and frames 02 and 19 (plate units; mounted 1:1 at x 160).
Notable exports: `CHAIN`, `left`, `mid`, `LAST_SHEET`, `CHIP_AT`.

[`llvm/assets/plates/src/chain-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/chain-geo.mjs) · code · 414 bytes

### chain.mjs

chain: ONE PROGRAM, REWRITTEN. The eight forms of sum.c in the film, as sheets standing on
one line, with the chip at the end. Nothing is made up: every stroke is as long as the real
line it stands for (lab/out.txt), so the first list is 33 strokes, the improved one 12, the
finished one 46. The line they stand on is the answer. node assets/plates/src/chain.mjs.

[`llvm/assets/plates/src/chain.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/chain.mjs) · code · 5291 bytes

### chip-geo.mjs

Geometry the chip plate shares with the scenes that move things into it (plate units,
1600x1000). Notable exports: `PKG`, `WIN`, `MOUTH`, `RAIL`.

[`llvm/assets/plates/src/chip-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/chip-geo.mjs) · code · 409 bytes

### chip.mjs

chip: A CHIP, AND THE ONE THING IT READS. A package seen from above: legs, bond wires, the
die in the middle with a window, and on its left a mouth with a rail, the only way in. The
scenes push a line of code (01) and then four bytes (02) along that rail. The window's sum
is keyed and labelled EXAMPLE: a total of 10 (1 + 2 + 3 + 4) and the next number, 5. node
assets/plates/src/chip.mjs.

[`llvm/assets/plates/src/chip.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/chip.mjs) · code · 6671 bytes

### core-geo.mjs

The two chips of frame 16 (plate units, drawn 1:1 on screen): package, window, middle.
Notable exports: `CORE`.

[`llvm/assets/plates/src/core-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/core-geo.mjs) · code · 156 bytes

### core.mjs

core-arm, core-x86: TWO CHIPS THAT KNOW DIFFERENT INSTRUCTIONS. The chip of frames 01 and 02
seen closer, its window large enough to read four instructions in, and beside it a different
one: more and finer legs, a cut corner, its own name. The scene writes the instructions into
the windows. node assets/plates/src/core.mjs.

[`llvm/assets/plates/src/core.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/core.mjs) · code · 3610 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`llvm/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`llvm/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/lib.mjs) · code · 9082 bytes

### memory-geo.mjs

Geometry the memory cabinet shares with frames 09 and 10 (plate units; mounted at 0.9 at
370,114). Notable exports: `MOUNT`, `CAB`, `DRAWERS`, `SHELF`, `BOXES`, `FIFTH`.

[`llvm/assets/plates/src/memory-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/memory-geo.mjs) · code · 966 bytes

### memory.mjs

memory: THE CABINET THE LIST KEEPS WALKING TO. Four drawers, one per variable the first list
keeps in memory (a, n, s and i, from its four alloca lines), and under them the shelf with
the thousand numbers themselves. Nine trips go to this cabinet in frame 09; one ends at the
shelf. node assets/plates/src/memory.mjs.

[`llvm/assets/plates/src/memory.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/memory.mjs) · code · 2846 bytes

### places-geo.mjs

The rack of frame 17 (plate units, 1:1 on screen at MOUNT): the chip's 63 places, 31 + 32.
Notable exports: `MOUNT`, `FR`, `CELL`, `BLOCK`, `cell`, `token`.

[`llvm/assets/plates/src/places-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/places-geo.mjs) · code · 835 bytes

### places.mjs

places: ALL THE PLACES A CHIP HAS. One chip opened up as a rack: 31 drawers for whole
numbers and addresses, 32 wide ones for four numbers at once (AArch64RegisterInfo.td). None
has a name, only a number. The scene fills fourteen of them. node
assets/plates/src/places.mjs.

[`llvm/assets/plates/src/places.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/places.mjs) · code · 1872 bytes

### tools-geo.mjs

Geometry the tool wall shares with frame 07 (plate units, 1600x1000; mounted at 0.9 at
368,114). Three rows of lists on the left, one set of six tools on the right, one frame
round both. Notable exports: `MOUNT`, `ROWS`, `SHEET`, `WALL`, `FRAME`, `CELL`, `TOOLS`.

[`llvm/assets/plates/src/tools-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/tools-geo.mjs) · code · 939 bytes

### tools.mjs

tools: ONE WALL OF TOOLS FOR EVERY LIST. Six hand tools on a pegboard, each with the name of
a real pass of this run: a saw that splits (SROA), a plane that smooths (SimplifyCFG), a
clamp that joins (InstCombine), a glass that finds twins (GVN), shears that cut off (ADCE)
and a pen with four nibs (LoopVectorize). One bus runs from the wall to all three lists; the
frame is keyed.

[`llvm/assets/plates/src/tools.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/tools.mjs) · code · 9453 bytes

### tree-geo.mjs

The tree clang builds for sum.c: the 29 parts of lab/out.txt, step 3, in its order and with
its own names for them. `tok` is the word of the file the part stands for (its place among
the 41 of step 2, from 0); the six without one are reads the compiler adds itself
(ImplicitCastExpr). col and level place it: shared by the tree plate, the chain plate and
frames 05 and 06. Notable exports: `NODES`, `TREE`, `pos`, `node`, `ADDING`, `text`.

[`llvm/assets/plates/src/tree-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/tree-geo.mjs) · code · 2669 bytes

### tree.mjs

tree: WHAT BELONGS WHERE. The 29 parts clang makes of sum.c, hung from the function down
(lab/out.txt, step 3). Boxes are for words of the file, dots for the six reads the compiler
adds. Every level is a keyed group, so the tree grows on the voice, and the adding is one
more on top. node assets/plates/src/tree.mjs.

[`llvm/assets/plates/src/tree.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/tree.mjs) · code · 4535 bytes

### watch-geo.mjs

The stopwatch of frames 11, 12 and 14 (plate units; mounted at 0.9 at 60,114). One turn is
600 ns. Notable exports: `MOUNT`, `WATCH`, `onDial`.

[`llvm/assets/plates/src/watch-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/watch-geo.mjs) · code · 460 bytes

### watch.mjs

watch: ONE STOPWATCH FOR THREE RUNS. Once round the dial is 600 billionths of a second. The
hand, the arcs and the marks of earlier runs are drawn by the scenes; the watch itself never
changes, and its hand turns at the same speed in all three frames. node
assets/plates/src/watch.mjs.

[`llvm/assets/plates/src/watch.mjs`](https://github.com/quirq-ai/project-films/blob/main/llvm/assets/plates/src/watch.mjs) · code · 2903 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
