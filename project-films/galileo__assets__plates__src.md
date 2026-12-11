<!-- quirq-wiki-generated repo=project-films dir=galileo/assets/plates/src -->

# project-films / galileo/assets/plates/src

Source: [galileo/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/galileo/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### addresses.mjs

addresses: HOW A REQUEST IS SORTED. galileo's one port, read from the code and its own
diagrams (docs/ARCHITECTURE.md "The picture" and "How a request is sorted"; src/sources.mjs
routeForHost; src/server.mjs handle and proxy; src/files.mjs serveFiles). Left, a browser
tab on galileo's page: telescope's bar and the frame under it, drawn as a diagram. Middle,
galileo on 127.0.0.1:4100, where routeForHost reads each request's Host.

[`galileo/assets/plates/src/addresses.mjs`](https://github.com/quirq-ai/project-films/blob/main/galileo/assets/plates/src/addresses.mjs) · code · 8799 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`galileo/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/galileo/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`galileo/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/galileo/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`galileo/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/galileo/assets/plates/src/lib.mjs) · code · 9082 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
