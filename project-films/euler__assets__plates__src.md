<!-- quirq-wiki-generated repo=project-films dir=euler/assets/plates/src -->

# project-films / euler/assets/plates/src

Source: [euler/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/euler/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`euler/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/example.mjs) · code · 2455 bytes

### glyphs.mjs

Small engraved glyphs shared by Euler's plates: a browser window, a gear (a prepared
runtime), a stack of built files, a git line of commits. Each returns SVG strings for the
lib's layers; they carry no colour (currentColor) and no text. Notable exports: `browser`,
`gear`, `stack`, `gitLine`.

[`euler/assets/plates/src/glyphs.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/glyphs.mjs) · code · 1913 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Text in a group gets stroke="none",
as the label layer has, so it never inherits the group's stroke.

[`euler/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/keyed.mjs) · code · 1181 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`euler/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/lib.mjs) · code · 9082 bytes

### pins.mjs

pins: PINNED, NOT COPIED. How Euler knows each app (FACTS.md, How it knows each app). Three
rows, one per app, in four columns: the app's own repository (a git line of commits), the
pin in infra/repo.toml (its real digest), setup (app/<id> plus Euler's adapter patch), and
the build named in euler.workspace.json (its real command and output folder).

[`euler/assets/plates/src/pins.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/pins.mjs) · code · 6097 bytes

### server.mjs

server: ONE SERVER, ONE PORT. Where each app runs (FACTS.md, Where each app runs). A browser
asks localhost:2713; one Node process (node bin/euler.mjs) listens on 127.0.0.1:2713 and
sends each path to its handler inside the same process: / to Euler Home, /app/innernet/ and
/app/instants/ to their prepared Next.js handlers, /app/quitter/ to its built files
(src/server.mjs:29-33,76, src/compiled.mjs:60-112,174-190).

[`euler/assets/plates/src/server.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/server.mjs) · code · 6301 bytes

### switch.mjs

switch: START, STOP, RESTART. What the controls do to one app (FACTS.md, Start, stop,
restart; src/compiled.mjs:133-159). Innernet's build on disk, its prepared runtime in
Euler's process, and its route, joined by a switch: the route's handler.

[`euler/assets/plates/src/switch.mjs`](https://github.com/quirq-ai/project-films/blob/main/euler/assets/plates/src/switch.mjs) · code · 5553 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
