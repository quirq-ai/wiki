<!-- quirq-wiki-generated repo=project-films dir=space-hub/assets/plates/src -->

# project-films / space-hub/assets/plates/src

Source: [space-hub/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/space-hub/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### database.mjs

database: ONE DATABASE. The hub as one SpacetimeDB database (README:78-80) holding four of
its tables (README:1328-1340, module/src/index.ts:78, 92, 156, 227): git_object, git_ref,
activity and presence. The cylinder engraves first; each table is a keyed group (K-1 to K-4)
the scene draws on the word that names it; K-5, one row lit in every table, is the accent,
on "rows". node assets/plates/src/database.mjs.

[`space-hub/assets/plates/src/database.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-hub/assets/plates/src/database.mjs) · code · 3707 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`space-hub/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-hub/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`space-hub/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-hub/assets/plates/src/lib.mjs) · code · 9082 bytes

### push.mjs

push: A PUSH.

[`space-hub/assets/plates/src/push.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-hub/assets/plates/src/push.mjs) · code · 5315 bytes

### sync.mjs

sync: IN SYNC. Every client following a project (README:1363-1372: watch_project, refs are
rows, no polling) and what autosync does with a push (README:468-473: commit, rebase onto
each push the moment the hub reports it, push; default every 3 s).

[`space-hub/assets/plates/src/sync.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-hub/assets/plates/src/sync.mjs) · code · 7085 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
