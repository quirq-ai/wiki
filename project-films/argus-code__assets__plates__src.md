<!-- quirq-wiki-generated repo=project-films dir=argus-code/assets/plates/src -->

# project-films / argus-code/assets/plates/src

Source: [argus-code/assets/plates/src](https://github.com/quirq-ai/project-films/tree/main/argus-code/assets/plates/src) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### detectors.mjs

detectors: KEEPING WATCH.

[`argus-code/assets/plates/src/detectors.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/detectors.mjs) · code · 4274 bytes

### example.mjs

example: THE IDEA. A starter plate to copy: three stations (what goes in, the one step that
matters, what comes out), engraved in the five layers, with the accent on the step the
narration names. Replace the labels with the product's real ones from FACTS.md. node
assets/plates/src/example.mjs.

[`argus-code/assets/plates/src/example.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/example.mjs) · code · 2455 bytes

### kept.mjs

kept: KEPT FOR GOOD. Claude Code keeps session transcripts under ~/.claude/projects/ for 30
days by default, adjustable with cleanupPeriodDays (code.claude.com/docs/en/data-usage, read
11 Dec 2026; README:73). Argus ingests each session into ~/.argus/argus.db and the row stays
(README:72-75; the watcher reacts only to created and modified files,
collector/watcher.py:78,82).

[`argus-code/assets/plates/src/kept.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/kept.mjs) · code · 3827 bytes

### keyed.mjs

Keyed groups: parts of a plate that a scene reveals on a word of its own, kept out of the
five layers so k.drawPlate leaves them alone. Each group is written as <g class="K K-<key>"
...> after the layers; the scene draws its strokes with k.draw and fades its text in on the
word. Colours come from the scene's CSS (currentColor). Notable exports: `appendKeyed`.

[`argus-code/assets/plates/src/keyed.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/keyed.mjs) · code · 1020 bytes

### lib.mjs

Shared toolkit for the engraved plates. Plain Node, no dependencies, deterministic.

[`argus-code/assets/plates/src/lib.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/lib.mjs) · code · 9082 bytes

### machine.mjs

machine: ONE MACHINE. What stays on it (README.md:227-237, each checked in code): Argus
reads ~/.claude and ~/.codex, writes one SQLite file, ~/.argus/argus.db (cli.py:77), and
serves the dashboard on 127.0.0.1 only (cli.py:84-87; a non-loopback Host header gets 421,
server/app.py:43,102-118). Nothing goes out: no telemetry, no analytics, no LLM calls.

[`argus-code/assets/plates/src/machine.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/machine.mjs) · code · 4393 bytes

### pipeline.mjs

pipeline: THE WRITE PATH.

[`argus-code/assets/plates/src/pipeline.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/pipeline.mjs) · code · 6164 bytes

### price.mjs

price: ONE TURN, PRICED. Exactly as python/argus/pricing/compute.py:47-63 prices a turn:
each count times the model's rate in USD per million tokens, summed, over 1,000,000. The
rates are claude-opus-5-5's in the newest table bundled with the fork's commit,
pricing/2026-10-04.json:5 (input 4, output 20, cache_write_5m 5, cache_write_1h 8,
cache_read 0.20).

[`argus-code/assets/plates/src/price.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/price.mjs) · code · 3849 bytes

### transcripts.mjs

transcripts: TRANSCRIPTS ON DISK. Where Claude Code and Codex write their session
transcripts, as Argus reads them: ~/.claude/projects/<project>/<session>.jsonl with the sub-
agents' files beside it (adapters/claude_code/discover.py:43-77) and Codex's rollouts under
~/.codex/sessions/ (adapters/codex/discover.py:21; the dated folders as in
tests/collector/test_pipeline_codex.py:35-36).

[`argus-code/assets/plates/src/transcripts.mjs`](https://github.com/quirq-ai/project-films/blob/main/argus-code/assets/plates/src/transcripts.mjs) · code · 4001 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
