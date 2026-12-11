<!-- quirq-wiki-generated repo=project-films dir=research/assets/plates/src -->

# project-films / research/assets/plates/src

Source: [research/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/research/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### build.mjs

build: CHECK, BUILD, READ. Every pull request (and every push to main) runs
.github/workflows/ci.yml:3-20: npm ci, npm run check, npm test, npm run build. The check
(scripts/check.mjs:6-19) holds each topic to the rules.

[`research/assets/plates/src/build.mjs`](https://github.com/quirq-ai/project-films/blob/main/research/assets/plates/src/build.mjs) · code · 6860 bytes

### folder.mjs

folder: ONE FOLDER PER TOPIC. The template (_template/, copied by scripts/new-topic.sh) and
the topic it made, llm-serving/, with its real files: GOAL.md with the requested outputs
ticked as in llm-serving/GOAL.md:67-70, AGENTS.md with one of its own checks (llm-
serving/AGENTS.md:28), README.md with the finding format of _template/README.md:25,
package.json, and output/ with its four format folders and what they hold.

[`research/assets/plates/src/folder.mjs`](https://github.com/quirq-ai/project-films/blob/main/research/assets/plates/src/folder.mjs) · code · 6505 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`research/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/research/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`research/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/research/assets/plates/src/lib.mjs) · code · 9082 bytes

### state.mjs

state: ONE ROW, THREE STATES. A topic's state is the Status row of its README (llm-
serving/README.md:12, "| Status | Published |"; the template starts it at Proposed,
_template/README.md:7). The three states the hub shows, with the README's own meanings
(README.md:60-62), and the two side states (README.md:63-64).

[`research/assets/plates/src/state.mjs`](https://github.com/quirq-ai/project-films/blob/main/research/assets/plates/src/state.mjs) · code · 4565 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
