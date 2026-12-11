<!-- quirq-wiki-generated repo=project-films dir=paper/assets/plates/src -->

# project-films / paper/assets/plates/src

Source: [paper/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/paper/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### backup.mjs

backup: WHAT THE BACKUP HOLDS. "Back up all notes" (index.html:57) runs exportBackup()
(app.js:366-371): the whole notebook as JSON.stringify(notebook, null, 2) in one file named
paper-backup-<date>.json. The file this film's session downloaded (tools/session/ paper-
backup.json, FACTS.md): 75,213 bytes, 2,921 lines; version 1, one note "Paper plane" with 51
elements: 50 strokes (49 pen, 1 eraser) holding 612 points, and 1 text.

[`paper/assets/plates/src/backup.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/assets/plates/src/backup.mjs) · code · 4155 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`paper/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`paper/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`paper/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/assets/plates/src/lib.mjs) · code · 9082 bytes

### saved.mjs

saved: WHERE A STROKE GOES. Lifting the pen ends the gesture (app.js:288, :251-260), which
commits the elements (app.js:157-164) and persists (app.js:71-84): saveNotebook() snapshots
the whole notebook into one record (storage.js:251-257, :278-284) and puts it in IndexedDB,
database paper-notes, store notebooks, key main (storage.js:3-5, :169-175).

[`paper/assets/plates/src/saved.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/assets/plates/src/saved.mjs) · code · 5753 bytes

### stroke.mjs

stroke: A STROKE, AS STORED. Everything here is real data from this film's own session
(tools/session/paper-backup.json, FACTS.md). Top: the paper plane, its first stroke in ink
and the other four faint; the first stroke's 26 points (element 0, x and y in Paper's 1600 x
1000 world, app.js:7, :200-202, :270, :283) and its record as the backup holds it.

[`paper/assets/plates/src/stroke.mjs`](https://github.com/quirq-ai/project-films/blob/main/paper/assets/plates/src/stroke.mjs) · code · 4798 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
