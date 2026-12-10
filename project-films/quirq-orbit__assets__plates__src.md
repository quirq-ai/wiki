<!-- quirq-wiki-generated repo=project-films dir=quirq-orbit/assets/plates/src -->

# project-films / quirq-orbit/assets/plates/src

Source: [quirq-orbit/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/quirq-orbit/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`quirq-orbit/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/assets/plates/src/example.mjs) · code · 2455 bytes

### globe.mjs

globe: A GLOBE OF DOTS.

[`quirq-orbit/assets/plates/src/globe.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/assets/plates/src/globe.mjs) · code · 7528 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`quirq-orbit/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/assets/plates/src/keyed.mjs) · code · 1293 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`quirq-orbit/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/assets/plates/src/lib.mjs) · code · 9082 bytes

### list.mjs

list: THE LIST.

[`quirq-orbit/assets/plates/src/list.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/assets/plates/src/list.mjs) · code · 5331 bytes

### nobuild.mjs

nobuild: NO BUILD STEP. quirq orbit is plain HTML, CSS and JS (README.md:3): index.html maps
"three" to Three.js 0.160.0 on jsDelivr (index.html:15-17) and loads js/main.js as a module
(index.html:168), which imports the rest as written. The Docker image is Caddy 2.11.9
copying the folders to /srv and serving them on :3000 with "Cache-Control: no-cache"
(Dockerfile, deploy/Caddyfile).

[`quirq-orbit/assets/plates/src/nobuild.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq-orbit/assets/plates/src/nobuild.mjs) · code · 7094 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
