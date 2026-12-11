<!-- quirq-wiki-generated repo=project-films dir=tube/assets/plates/src -->

# project-films / tube/assets/plates/src

Source: [tube/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/tube/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### catalog.mjs

catalog: THE CATALOG.

[`tube/assets/plates/src/catalog.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/catalog.mjs) · code · 5139 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`tube/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups (after the book film's plates): parts of a plate that a scene reveals on a word
of its own, kept out of the five layers so k.drawPlate leaves them alone. Each group is
written as <g class="K K-<key> t-<tone>"> after the layers, its labels in a nested stroke-
less group; the scene draws its strokes with k.draw and fades its text in on the word. Tones
(main, det, con, acc) take their colour from the scene's CSS.

[`tube/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/keyed.mjs) · code · 1293 bytes

### layers.mjs

layers: ONE LAYER PER FILM. How the site ships (FACTS.md): one image whose layers are, from
the bottom, Node 22 on Alpine (with Alpine's latest fixes, and without npm, npx, corepack or
yarn: the site runs on node alone), then one layer per film (its video, captions and
poster), in a stable order by name, then the small parts that change: the share image, the
thumbnails, the catalog, the server and its pages.

[`tube/assets/plates/src/layers.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/layers.mjs) · code · 6430 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`tube/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/lib.mjs) · code · 9082 bytes

### player.mjs

player: THE PLAYER, ALONE.

[`tube/assets/plates/src/player.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/player.mjs) · code · 6767 bytes

### routes.mjs

routes: THE ADDRESSES. The site's public addresses as it serves them (FACTS.md): the watch
page (?t=90 starts at 1:30, /<id> leads there) with its Open Graph card, the player alone
for an iframe (any site may frame it), the media files with byte ranges (a Range request
answered 206 Partial Content, open to any site), the catalog as JSON, and oEmbed.

[`tube/assets/plates/src/routes.mjs`](https://github.com/quirq-ai/project-films/blob/main/tube/assets/plates/src/routes.mjs) · code · 6500 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
