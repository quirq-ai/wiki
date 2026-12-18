<!-- quirq-wiki-generated repo=project-films dir=git/assets/plates/src -->

# project-films / git/assets/plates/src

Source: [git/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/git/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### cabinet-geo.mjs

Where each drawer of the cabinet plate is, so scenes can point at one. Notable exports:
`X0`, `drawer`, `FIRST`, `SECOND`, `BRANCHES`, `MERGE`, `USED`.

[`git/assets/plates/src/cabinet-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/cabinet-geo.mjs) · code · 744 bytes

### cabinet.mjs

cabinet: THE STORE. .git/objects as a card cabinet: 16 x 16 drawers, one for each first pair
of digits of a name (row = first digit, column = second). The drawers the lab really used
(lab/out.txt, step 9) are keyed groups, K-d-<pair>, in the order a scene wants them. node
assets/plates/src/cabinet.mjs.

[`git/assets/plates/src/cabinet.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/cabinet.mjs) · code · 3425 bytes

### commits.mjs

commits: WHAT TWO COMMITS WRITE. The lab's first commit on the left (a note, two lists, two
files), the second on the right (a note, a list, a file), and the one thing they share, the
src folder, in the middle. Every name is the lab's (lab/out.txt, steps 1 and 2). Nothing is
in the five layers except the guides: each object is a keyed group the scene draws on its
word. node assets/plates/src/commits.mjs.

[`git/assets/plates/src/commits.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/commits.mjs) · code · 3973 bytes

### graph-geo.mjs

The commits of the graph plate (plate units). Everything sits above plate y 850, so at PL
(0.9, y 114) the clock under the graph stays clear of the caption band. Notable exports:
`N`.

[`git/assets/plates/src/graph-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/graph-geo.mjs) · code · 268 bytes

### graph.mjs

graph: TWO BRANCHES, AND THE COMMIT THEY SHARE. The lab's history (lab/out.txt, step 6):
arrows point the way Git stores them, from a commit to the one before it. The two commits
both branches share are the plate; the tips, the walk back, the ring and the merge are
keyed. node assets/plates/src/graph.mjs.

[`git/assets/plates/src/graph.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/graph.mjs) · code · 3447 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`git/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`git/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/lib.mjs) · code · 9082 bytes

### limits.mjs

limits: WHAT GIT CANNOT GIVE BACK. Left: a sheet that was never added lies outside the
cabinet, so it has no drawer. Right: a commit's files sit in the machine's memory, on their
way to the disk, when the power goes. The bolt is the accent; each half is keyed to its
sentence. node assets/plates/src/limits.mjs.

[`git/assets/plates/src/limits.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/limits.mjs) · code · 4323 bytes

### name-geo.mjs

The strip of forty cells on the name plate (plate units). Notable exports: `CELL`.

[`git/assets/plates/src/name-geo.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/name-geo.mjs) · code · 114 bytes

### name.mjs

name: A NAME MADE FROM THE CONTENTS. The README goes into a press marked SHA-1 and comes out
as forty digits: the real name of the lab's first object (lab/out.txt, step 1). The cells
are keyed so the scene can print the digits one by one; the first two, which pick the
drawer, are the accent. node assets/plates/src/name.mjs.

[`git/assets/plates/src/name.mjs`](https://github.com/quirq-ai/project-films/blob/main/git/assets/plates/src/name.mjs) · code · 4352 bytes

_Generated 2026-12-18 11:42 UTC from `main`._
