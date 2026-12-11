<!-- quirq-wiki-generated repo=project-films dir=bench/assets/plates/src -->

# project-films / bench/assets/plates/src

Source: [bench/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/bench/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`bench/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/example.mjs) · code · 2455 bytes

### gpu.mjs

gpu: NINE MODELS, ONE CARD. The hook plate (frame 01) and the close (frame 16). The nine
models on the board (10 Dec 2026) stand in a column, each with its maker, precision and
size, and nine traces run from them into the one GPU on an engraved graphics card. The card
is a diagram of a graphics card, not a drawing of the RTX PRO 6000's real board (FACTS.md,
"Illustrative").

[`bench/assets/plates/src/gpu.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/gpu.mjs) · code · 5744 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`bench/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/lib.mjs) · code · 9082 bytes

### more.mjs

writePlate with extra named groups: the five layers as lib.mjs writes them, plus groups the
scene draws on its own words (class X-<name>, never L-*, so k.drawPlate leaves them alone).
Each extra group: { name, w, items, color } where color is a CSS variable the scene sets.
Also: monoWidth(), the advance of a mono label (JetBrains Mono is 0.6 em a glyph). Notable
exports: `writePlateX`, `monoWidth`.

[`bench/assets/plates/src/more.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/more.mjs) · code · 1620 bytes

### rig.mjs

rig: HOW ONE RUN IS SERVED. Frame 04. The vLLM server holds one model at a time on the one
card; a benchmark client (`vllm bench serve`) sends the requests and times each one as the
tokens stream back; every step is summed up in the run's files (README:64-69, columns from
runs/inkling-2-mini__20261209-212414/users.csv:1).

[`bench/assets/plates/src/rig.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/rig.mjs) · code · 6774 bytes

### score.mjs

score: AGAINST THE BEST. Frame 09. One metric worked through: Speed for one user (tok/s,
balanced, 10 Dec 2026, tools/metrics.mjs) on two scales of the same length, tok/s above and
score below, so the best run sits at 100 and every other run drops straight down to its
share of it. Below, the rules of src/scoring.js (README:47-55) worked for gpt-oss-20b: value
÷ best, best ÷ value, the log rule for counts, a category's mean, and the overall.

[`bench/assets/plates/src/score.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/score.mjs) · code · 5100 bytes

### store.mjs

store: EVERY RUN KEPT. Frame 15 (night). The repo's runs/ folder, its 11 runs listed by
timestamp (ls runs/, 10 Dec 2026): the ten on the README board of 8 Dec 2026 and the
eleventh, inkling-2-mini__20261209-212414, opened to its five files. Adding a run is copying
those files in and running `npm run build`, which validates every meta.json; the board, the
ranks and the charts update by themselves (README:94-101).

[`bench/assets/plates/src/store.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/store.mjs) · code · 4964 bytes

### swe.mjs

swe: FIFTY REAL BUGS. Frame 13 (night).

[`bench/assets/plates/src/swe.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/swe.mjs) · code · 6189 bytes

### tests.mjs

tests: THREE TESTS. Frame 05.

[`bench/assets/plates/src/tests.mjs`](https://github.com/quirq-ai/project-films/blob/main/bench/assets/plates/src/tests.mjs) · code · 4887 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
