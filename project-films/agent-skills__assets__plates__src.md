<!-- quirq-wiki-generated repo=project-films dir=agent-skills/assets/plates/src -->

# project-films / agent-skills/assets/plates/src

Source: [agent-skills/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/agent-skills/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### anatomy.mjs

anatomy: INSIDE A SKILL. The folder skills/explainer-film/ on main (4e2b006): SKILL.md on
the left, its own first lines legible (SKILL.md:1-6) and its run as ten numbered rows
(SKILL.md:74-142); beside it, what it needs (README.md:3-5): template/ (41 files: scripts/
12, src/ 14, assets/ 5), references/ (22 files: craft.md and two example films) and
ASSETS.md (third-party material, README.md:31). Counts from `git ls-tree` (FACTS.md).

[`agent-skills/assets/plates/src/anatomy.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/anatomy.mjs) · code · 3899 bytes

### glyphs.mjs

The ten steps of the skill's run (SKILL.md:87-142 on main), shortened to one word each, and
a small engraved glyph for each: the rail in 01 and 13, the stepper in 08 to 11. Helpers
only: this file writes no plate. Notable exports: `glyph`, `STEPS`, `monoW`, `ticks`.

[`agent-skills/assets/plates/src/glyphs.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/glyphs.mjs) · code · 5003 bytes

### heard.mjs

heard: CHECKED, THEN HEARD. Under the stepper, the two checks the run makes on its words.
Left, step 3's rule (SKILL.md:98-100, 155): a line of the script traces to a row of FACTS.md
and where it was checked.

[`agent-skills/assets/plates/src/heard.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/heard.mjs) · code · 3904 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`agent-skills/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`agent-skills/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/lib.mjs) · code · 9082 bytes

### make.mjs

make: STEPS 5 TO 8 (SKILL.md:108-132).

[`agent-skills/assets/plates/src/make.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/make.mjs) · code · 4297 bytes

### plan.mjs

plan: STEPS 1 TO 4 (SKILL.md:87-107).

[`agent-skills/assets/plates/src/plan.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/plan.mjs) · code · 3977 bytes

### rail.mjs

rail: THE RUN. The ten steps of SKILL.md's run (SKILL.md:87-142) as a rail of engraved
glyphs, read left to right from the prompt to the film: read, brief, facts, storyboard,
voice, plates, scenes, music, gate, render. The film frame at the end (step 10) is the
accent: the whole job, done. Used by 01 (drawn on "does the whole job") and 13 (a ghost).
node assets/plates/src/rail.mjs.

[`agent-skills/assets/plates/src/rail.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/rail.mjs) · code · 1519 bytes

### ship.mjs

ship: STEPS 9 AND 10 (SKILL.md:133-142).

[`agent-skills/assets/plates/src/ship.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/ship.mjs) · code · 4010 bytes

### steps.mjs

steps: the stepper across the top of chapter II (08 to 11). The prompt, then the ten steps
of SKILL.md's run (SKILL.md:87-142) as numbered stations on one line.

[`agent-skills/assets/plates/src/steps.mjs`](https://github.com/quirq-ai/project-films/blob/main/agent-skills/assets/plates/src/steps.mjs) · code · 1778 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
