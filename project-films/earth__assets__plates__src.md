<!-- quirq-wiki-generated repo=project-films dir=earth/assets/plates/src -->

# project-films / earth/assets/plates/src

Source: [earth/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/earth/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### browser.mjs

browser: IN THIS BROWSER. Where XO Earth keeps what you save: one localStorage entry, key
quirq-earth-v1, holding the whole state as JSON (FACTS.md: index @212606 and @222110; the
value is the one read back live after our save, abridged where marked).

[`earth/assets/plates/src/browser.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/browser.mjs) · code · 3872 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`earth/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`earth/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`earth/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/lib.mjs) · code · 9082 bytes

### places.mjs

places: THE TWENTY PLACES. Where XO Earth's 20 curated destinations sit on the planet, by
the app's own three categories (FACTS.md, "The 20 destinations": index `Le`, each entry's
`category`, `lat`, `lng`). The coastline is traced from the app's own fallback globe image,
/media/earth.jpg (NASA Blue Marble, see trace-coast.mjs), in a plain equirectangular
projection.

[`earth/assets/plates/src/places.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/places.mjs) · code · 5639 bytes

### sphere.mjs

sphere: ON A SPHERE. The cut through the Earth along the great circle that joins Reykjavík
and Cape Town: the two radii meet at the centre at 103.09°, and the distance the app sums is
that angle times the mean radius it uses (FACTS.md: index @197731 Ae=6371008.8, @197994 the
haversine function Ne; our measurement 11,463.59 km; the cross-check 1.79933 rad and
11,463.596 km).

[`earth/assets/plates/src/sphere.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/sphere.mjs) · code · 4753 bytes

### trace-coast.mjs

Traces coastlines from the app's own globe texture, so the world plates draw the same Earth
the app falls back to: XO Earth serves the NASA Blue Marble image as /media/earth.jpg
(2048x1024, equirectangular; credited in the app as "NASA GSFC · Reto Stöckli & Robert
Simmon"). A copy of the served file sits in .src/served/media/earth.jpg (FACTS.md).

[`earth/assets/plates/src/trace-coast.mjs`](https://github.com/quirq-ai/project-films/blob/main/earth/assets/plates/src/trace-coast.mjs) · code · 6180 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
