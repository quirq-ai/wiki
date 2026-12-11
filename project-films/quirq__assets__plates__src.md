<!-- quirq-wiki-generated repo=project-films dir=quirq/assets/plates/src -->

# project-films / quirq/assets/plates/src

Source: [quirq/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/quirq/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`quirq/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq/assets/plates/src/example.mjs) · code · 2455 bytes

### formats.mjs

formats: FOUR FORMATS. The only four output formats a channel may name, each with its one
output file and what the checker requires of it (CONTRIBUTING.md:57-64,
.github/scripts/check_structure.py:53-58 and 327-340). Drawn in the top half of the plate:
the scene puts the checker's real output (a local run) under it.

[`quirq/assets/plates/src/formats.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq/assets/plates/src/formats.mjs) · code · 4637 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`quirq/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq/assets/plates/src/keyed.mjs) · code · 1063 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`quirq/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq/assets/plates/src/lib.mjs) · code · 9082 bytes

### reuse.mjs

reuse: REUSE FIRST. CONTRIBUTING.md:112-117 as a staircase, tried from the top: reply in
place, extend a channel, open a sub-channel, open a channel. Each step is a keyed group (K-1
to K-4) the scene draws on the word that names it; K-t, in the accent, marks where the
tanker request landed: a new channel (step 4, a new deliverable) with its build as a sub-
channel (step 3, its own output and owner). FACTS.md, "How it works".

[`quirq/assets/plates/src/reuse.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq/assets/plates/src/reuse.mjs) · code · 4962 bytes

### run.mjs

run: ONE WORKER RUN. The five worker steps of CONTRIBUTING.md:102-108, as the build sub-
channel of Chat/tanker-mooring-simulator ran them on 29 Oct 2026 (UTC, commit times): opened
and started at 18:37:40 (045e633), collected and closed at 18:54:57 (c96f665). The task's
own notes come from build/chat.log.jsonl and PR #13 (FACTS.md). The OPEN row engraves with
the plate.

[`quirq/assets/plates/src/run.mjs`](https://github.com/quirq-ai/project-films/blob/main/quirq/assets/plates/src/run.mjs) · code · 4651 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
