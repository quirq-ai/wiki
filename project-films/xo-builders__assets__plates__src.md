<!-- quirq-wiki-generated repo=project-films dir=xo-builders/assets/plates/src -->

# project-films / xo-builders/assets/plates/src

Source: [xo-builders/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/xo-builders/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`xo-builders/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/assets/plates/src/example.mjs) · code · 2455 bytes

### height.mjs

height: CHANGES LEAVE A VISIBLE SHAPE. One section, drawn three times as an isometric block
like the app's buildings: at its starting height, after a commit adds lines (it builds up)
and after one removes lines (it comes down). The rule is the app's own guide ("Reading the
factory", 02): height estimates code volume from starting file sizes and net lines changed;
added work builds up, removed work comes down; activity is not quality or productivity.

[`xo-builders/assets/plates/src/height.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/assets/plates/src/height.mjs) · code · 6019 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`xo-builders/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`xo-builders/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/assets/plates/src/lib.mjs) · code · 9082 bytes

### sections.mjs

sections: FILES TO SECTIONS. The app's own path classifier (branch-colors chunk, function t)
sorts every file by its folder and file name into one of eight kinds, and each kind is a
named section of the factory (ui Interface, api Exchange, core Engine, data Memory, tests
Quality, infra Delivery, docs Library, assets Materials).

[`xo-builders/assets/plates/src/sections.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/assets/plates/src/sections.mjs) · code · 3257 bytes

### sha.mjs

sha: SAME SHA, SAME SNAPSHOT. The three branches of the second chapter as first-parent paths
of xo-space, oldest commit on the left, lined up commit for commit. From the saved replay
(/replays/xo-space.json, read Oct 16, 2026): main's chapter is 12 commits ending at 577850b;
channels/canary points at 3bb8687, main's 11th; lkgr points at 577850b, main's head. The app
tags main and lkgr SAME SHA.

[`xo-builders/assets/plates/src/sha.mjs`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/assets/plates/src/sha.mjs) · code · 3697 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
