<!-- quirq-wiki-generated repo=project-films dir=cli-console/assets/plates/src -->

# project-films / cli-console/assets/plates/src

Source: [cli-console/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/cli-console/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`cli-console/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/cli-console/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`cli-console/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/cli-console/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`cli-console/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/cli-console/assets/plates/src/lib.mjs) · code · 9082 bytes

### read.mjs

read: READ, NEVER START. Where a console's text comes from (src/lib/catalog.ts:45-73). The
programs on PATH split two ways: 32 familiar names are asked for their own help (git help
-a, curl --help all, otherwise --help); any other program is only read through /usr/bin/man
and is never started. The text then becomes a console: parsed, saved (catalog.ts:90-94), and
reused while the program's fingerprint matches (catalog.ts:23-26, 105).

[`cli-console/assets/plates/src/read.mjs`](https://github.com/quirq-ai/project-films/blob/main/cli-console/assets/plates/src/read.mjs) · code · 5272 bytes

### run.mjs

run: ONE PREVIEW, ONE RUN. What happens between Review and the process (src/lib/boundary.ts,
src/lib/runner.ts). The browser reaches the console over loopback only; the console writes a
preview (the exact command, its folder, two minutes to live); a confirmed preview is used
once, and the program is spawned straight from an argument list, never through a shell. The
limits along the bottom are runner.ts's own. The command is the local run's.

[`cli-console/assets/plates/src/run.mjs`](https://github.com/quirq-ai/project-films/blob/main/cli-console/assets/plates/src/run.mjs) · code · 5266 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
