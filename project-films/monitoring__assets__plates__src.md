<!-- quirq-wiki-generated repo=project-films dir=monitoring/assets/plates/src -->

# project-films / monitoring/assets/plates/src

Source: [monitoring/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/monitoring/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### counts.mjs

counts: WHAT FEEDS THE THREE BLOCKERS COUNTS, drawn under the live tiles the scene mounts
above it (columns centred under them). Waiting on you (lib/model/build.ts:426-459): a review
requested of you, a PR assigned to you, your approval on an older head, a held canary, an
open qq-failure issue. Red or held (:497): the CI, tree, canary and deploy cells that are
red or held.

[`monitoring/assets/plates/src/counts.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/counts.mjs) · code · 2962 bytes

### day.mjs

day: A DAY'S CHANGES. How the Calendar gathers and groups (lib/model/build.ts:369-424,
lib/model/calendar.ts:5-32, build.ts:149-168): nine kinds of change, each with the state it
carries; every change lands on its UTC date, newest first; for a tree, canary or deploy the
newest event per repo is the current one, and an older alarm is "since cleared" only when
that newest one is green (red after red is replaced, not cleared).

[`monitoring/assets/plates/src/day.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/day.mjs) · code · 7436 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`monitoring/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/example.mjs) · code · 2455 bytes

### fresh.mjs

fresh: WRITERS ON TIME. Health judges each of the nine scheduled writers
(config/freshness.ts:22-103, their intervals and windows) on its newest completed run,
cancelled and skipped set aside (lib/model/freshness.ts:8-39): unreadable runs are unknown
with the reason; no run inside the window is stale; success inside it is green; any other
conclusion inside it is red, "the data may still be current".

[`monitoring/assets/plates/src/fresh.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/fresh.mjs) · code · 4469 bytes

### gardener.mjs

gardener: WHAT THE GARDENER DOES, as Monitoring reads it.

[`monitoring/assets/plates/src/gardener.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/gardener.mjs) · code · 5145 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`monitoring/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`monitoring/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/lib.mjs) · code · 9082 bytes

### sources.mjs

sources: ONE SOURCE EACH. README:120-133 ("Only public data, from the repos that own it.
Nothing is restated here."): state branches and config on main, read raw from
raw.githubusercontent.com with no token, and the GitHub API with a read-only token
(lib/github.ts:5-7, GET only).

[`monitoring/assets/plates/src/sources.mjs`](https://github.com/quirq-ai/project-films/blob/main/monitoring/assets/plates/src/sources.mjs) · code · 5374 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
