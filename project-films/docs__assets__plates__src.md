<!-- quirq-wiki-generated repo=project-films dir=docs/assets/plates/src -->

# project-films / docs/assets/plates/src

Source: [docs/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/docs/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`docs/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/assets/plates/src/example.mjs) · code · 2455 bytes

### journey.mjs

journey: HOW A JOURNEY REPLAYS. content/docs/try-first-build.mdx and
src/components/journey.tsx as a three-column plate (FACTS.md, "Journeys"): the guide's five
steps (<JourneyStep id n title>, mdx lines 30 to 68) each point by id into one recording,
src/journeys/ first-build.json ("Your first build: innernet", one cmd event per step id). A
step replays its out events, each after min(dt, 1.5) seconds (journey.tsx:145 to 147).

[`docs/assets/plates/src/journey.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/assets/plates/src/journey.mjs) · code · 5257 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>
t-<tone>"> after the layers; the scene draws its strokes with k.draw and fades its text in
on the word. Colours come from the scene's CSS (currentColor): tone is main, det, con or
acc. Notable exports: `appendKeyed`.

[`docs/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/assets/plates/src/keyed.mjs) · code · 1218 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`docs/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/assets/plates/src/lib.mjs) · code · 9082 bytes

### match.mjs

match: HOW A TYPED COMMAND IS MATCHED.

[`docs/assets/plates/src/match.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/assets/plates/src/match.mjs) · code · 5899 bytes

### recorder.mjs

recorder: HOW A RUN IS RECORDED.

[`docs/assets/plates/src/recorder.mjs`](https://github.com/quirq-ai/project-films/blob/main/docs/assets/plates/src/recorder.mjs) · code · 6695 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
