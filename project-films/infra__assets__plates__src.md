<!-- quirq-wiki-generated repo=project-films dir=infra/assets/plates/src -->

# project-films / infra/assets/plates/src

Source: [infra/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/infra/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### canary.mjs

canary: THE DAILY CANARY (F08). The real run of 8 Dec 2026 for xo-space (release-state
canary/xo-space/runs/2026-12-08.json) as a timeline: the stages run one after another
(release src/qqrelease/canary.py:436 to 438), each bar as long as its real seconds on a 30
minute axis.

[`infra/assets/plates/src/canary.mjs`](https://github.com/quirq-ai/project-films/blob/main/infra/assets/plates/src/canary.mjs) · code · 4783 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`infra/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/infra/assets/plates/src/example.mjs) · code · 2455 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`infra/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/infra/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`infra/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/infra/assets/plates/src/lib.mjs) · code · 9082 bytes

### merge.mjs

merge: THE EXACT MERGE (F05). xo-space main with the PR's base (1fa7924), #305 landing at
08:37 (2fa1de4, three new tests) and the merge result 1d90251; PR #304 branching from the
base.

[`infra/assets/plates/src/merge.mjs`](https://github.com/quirq-ai/project-films/blob/main/infra/assets/plates/src/merge.mjs) · code · 4507 bytes

### tools.mjs

tools: THE TOOLS MOVE THE SAME WAY (F12). toolchains builds CPython 3.14.8 and publishes it
as an OCI artifact by digest (promoted.toml); rollers reads the promoted digest and edits
the pin only through sync's parser (qqsync); the roll is a pull request, where for now it
stops (rollers README:130 to 131, auto-merge off). The scene puts xo-space's real pin lines
(infra/repo.toml at 1d90251) in a card under sync.

[`infra/assets/plates/src/tools.mjs`](https://github.com/quirq-ai/project-films/blob/main/infra/assets/plates/src/tools.mjs) · code · 4544 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
