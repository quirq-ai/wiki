<!-- quirq-wiki-generated repo=project-films dir=tech-atlas/assets/plates/src -->

# project-films / tech-atlas/assets/plates/src

Source: [tech-atlas/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/tech-atlas/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### constellation.mjs

constellation: THE CONSTELLATION LAYOUT (GraphView.tsx computePositions, lines 63 to 141).

[`tech-atlas/assets/plates/src/constellation.mjs`](https://github.com/quirq-ai/project-films/blob/main/tech-atlas/assets/plates/src/constellation.mjs) · code · 9117 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`tech-atlas/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/tech-atlas/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`tech-atlas/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/tech-atlas/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`tech-atlas/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/tech-atlas/assets/plates/src/lib.mjs) · code · 9082 bytes

### longarc.mjs

longarc: THE LONG ARC. How the timeline places and orders the 150 nodes. Top: the bent time
scale of src/lib/time.ts (yearPosition, lines 14 to 38): nine segments, the first
logarithmic, with their shares of the width; the accent brackets the two that get 0.12 each:
3,290,000 years of deep time and the 50 years from 1950 to 2000. Under it, the ten eras of
eraDefinitions laid on that scale, with their years and node counts.

[`tech-atlas/assets/plates/src/longarc.mjs`](https://github.com/quirq-ai/project-films/blob/main/tech-atlas/assets/plates/src/longarc.mjs) · code · 8497 bytes

### onefile.mjs

onefile: ONE FILE. Where the atlas's data lives: src/data/technologyGraph.ts (733 lines),
drawn as a page with its five exports bracketed at their real line ranges (9 to 23, 25 to
36, 64 to 234, 253 to 660, 662 to 733), each led out to what it holds: 13 domains (with
their node counts), 10 eras (start and end years), 150 nodes (impact and confidence
tallies), 402 links in six kinds (bars to scale), 10 story tours.

[`tech-atlas/assets/plates/src/onefile.mjs`](https://github.com/quirq-ai/project-films/blob/main/tech-atlas/assets/plates/src/onefile.mjs) · code · 7596 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
