<!-- quirq-wiki-generated repo=project-films dir=writings/assets/plates/src -->

# project-films / writings/assets/plates/src

Source: [writings/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/writings/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`writings/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/example.mjs) · code · 2455 bytes

### figure.mjs

figure: A FIGURE, BY HAND. The house figure pattern as a diagram (AGENTS.md:33-55, README.md
5.4): one frame with a head (label, title, status pill), a body of hand-written SVG, and a
caption that states the takeaway. The body is a schematic in the house edge conventions
(AGENTS.md: thin = data, thick = control or sequence, dashed = state or effect), engraved as
line weights.

[`writings/assets/plates/src/figure.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/figure.mjs) · code · 5100 bytes

### index.mjs

index: ONE LIST. How the index is put together (README.md 2.2 and 6; index.html at main
97f869c, the file the live site serves since the redeploy of 10 Dec 2026): the manifest, one
fetch, and the page it renders: a search box and topic chips that write ?q=, ?topic= and
?kind= to the address (index.html:1149-1155), the featured lead, then the rows sorted by
published date, newest first (:1322-1324).

[`writings/assets/plates/src/index.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/index.mjs) · code · 5498 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`writings/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`writings/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/lib.mjs) · code · 9082 bytes

### onefile.mjs

onefile: ONE FILE. A post as one HTML file (AGENTS.md:12-16, README.md:35-37): the live
what-is-quirq/index.html drawn as a tall page with its three parts measured on 10 Dec 2026
(one inline <style> of 204,947 bytes, the body with 29 <figure>s, two inline <script>s of
12,629 bytes; 822,400 bytes in all), the browser it opens in (one request on load, from
file:// or http://), and what the rule leaves out.

[`writings/assets/plates/src/onefile.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/onefile.mjs) · code · 5152 bytes

### served.mjs

served: SERVED AS FILES. How the site is served (README.md 8, vercel.json, the live headers
on 10 Dec 2026): the repo as it is, handed to any static host. Vercel is pinned to plain
files (vercel.json: framework null, an empty install and build command, the output directory
"."); the live copy answers with server: Caddy and cache-control: no-cache; on your own
machine, python3 -m http.server 8000, and a post also opens straight from file://.

[`writings/assets/plates/src/served.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/served.mjs) · code · 3491 bytes

### status.mjs

status: STATUS IN THE MARKUP.

[`writings/assets/plates/src/status.mjs`](https://github.com/quirq-ai/project-films/blob/main/writings/assets/plates/src/status.mjs) · code · 4554 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
