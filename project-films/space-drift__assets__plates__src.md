<!-- quirq-wiki-generated repo=project-films dir=space-drift/assets/plates/src -->

# project-films / space-drift/assets/plates/src

Source: [space-drift/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/space-drift/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`space-drift/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-drift/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`space-drift/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-drift/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`space-drift/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-drift/assets/plates/src/lib.mjs) · code · 9082 bytes

### molecule.mjs

molecule: A FOLDER IS A MOLECULE, A FILE IS AN ATOM. A diagram of the packing rule, not a
real folder: a molecule's atoms and child molecules sit on concentric rings, largest first
(public/bodies.js:115, :133, packRings :91 to :110); each atom bonds to at most 3 of its
nearest siblings (bondsFor, :166 to :184, replayed here on the diagram's own positions); a
subfolder is a smaller molecule in the same rings.

[`space-drift/assets/plates/src/molecule.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-drift/assets/plates/src/molecule.mjs) · code · 9034 bytes

### planets.mjs

planets: REPOSITORIES BECOME PLANETS. The scratch folder public-repos/ and its six Git
repositories (FACTS.md, live 10 Dec 2026), each drawn as a planet at its true relative
radius r = 12 + 8 · log10(1 + bytes / 1024), at most 64 (public/bodies.js:12), above a graph
of that curve with the six repositories on it.

[`space-drift/assets/plates/src/planets.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-drift/assets/plates/src/planets.mjs) · code · 6028 bytes

### privacy.mjs

privacy: NOTHING UPLOADED. Inside the device: the chosen folder is opened with read
permission only (live main.js:994, showDirectoryPicker({ mode: "read" })) and the map is
built from names and sizes, no file bytes (public/folder-source.js:150); hidden names, build
folders and key files are skipped (folder-source.js:6 to :12).

[`space-drift/assets/plates/src/privacy.mjs`](https://github.com/quirq-ai/project-films/blob/main/space-drift/assets/plates/src/privacy.mjs) · code · 5985 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
