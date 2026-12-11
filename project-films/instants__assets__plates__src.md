<!-- quirq-wiki-generated repo=project-films dir=instants/assets/plates/src -->

# project-films / instants/assets/plates/src

Source: [instants/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/instants/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### collect.mjs

collect: WHERE A POST COMES FROM. What the collector does with one folder
(research/collect.mjs), shown on the real folder behind the Solar Claude Observatory post
(its record in Curie, posts/solar-claude.json, FACTS.md): 140 files, 32 MB, 16 commits.

[`instants/assets/plates/src/collect.mjs`](https://github.com/quirq-ai/project-films/blob/main/instants/assets/plates/src/collect.mjs) · code · 6110 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`instants/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/instants/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`instants/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/instants/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`instants/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/instants/assets/plates/src/lib.mjs) · code · 9082 bytes

### topics.mjs

topics: HOW A TOPIC IS PICKED. The ten topics are a fixed list in the prompt
(research/generate.mjs:7-10), offered to Claude with a guide that says to pick the single
best fit and settles ties in brackets (generate.mjs:120-131); the schema only allows those
ten (generate.mjs:87), and a topic outside the list becomes Other when the post is checked
(generate.mjs:518).

[`instants/assets/plates/src/topics.mjs`](https://github.com/quirq-ai/project-films/blob/main/instants/assets/plates/src/topics.mjs) · code · 3860 bytes

### write.mjs

write: WRITE, THEN CHECK. What happens to the collected material (research/generate.mjs,
research/engine.mjs), shown on the Solar Claude Observatory record (posts/solar-claude.json
in Curie, FACTS.md). Claude writes one post as JSON against a fixed schema: through the API
with a tool call when ANTHROPIC_API_KEY is set, else through the claude CLI with --json-
schema (generate.mjs:226-233, 254-262, 531-544).

[`instants/assets/plates/src/write.mjs`](https://github.com/quirq-ai/project-films/blob/main/instants/assets/plates/src/write.mjs) · code · 6890 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
