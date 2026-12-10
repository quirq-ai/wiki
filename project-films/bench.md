<!-- quirq-wiki-generated repo=project-films dir=bench -->

# project-films / bench

Source: [bench](https://github.com/quirq-ai/project-films/tree/main/bench) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`bench/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/bench/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`bench/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/bench/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for the portfolio entry bench (quirq bench,
https://bench.quirq.dev), in the series look (paper, Bella, the Innernet score). An open
(the hook: nine models, one card; then the board itself), three chapters and a close.

[`bench/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/bench/BRIEF.md) · code · 3312 bytes

### FACTS.md

Markdown page “quirq bench: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked on 10 Dec 2026 against the
shallow clone of quirq-ai/llm-benchmark-dashboard in .src/llm-benchmark-dashboard/ (commit
0325386e, Thu 10 Dec 2026 01:14 UTC, read only) and the live site https://bench.quirq.dev
(data built 2026-12-10T01:14:35Z, fetched about 02:30 UTC).

[`bench/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/bench/FACTS.md) · code · 12225 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`bench/README.md`](https://github.com/quirq-ai/project-films/blob/main/bench/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “quirq bench · A field guide in plates”. Message. Nine open models run on one
graphics card under the same tests; each metric is scored against the best run, nine metrics
roll into five scores, and a use case reweights the board. Coding is tested apart on fifty
real bugs, and every run stays on the record.

[`bench/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/bench/STORYBOARD.md) · code · 11061 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`bench/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/bench/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`bench/meta.json`](https://github.com/quirq-ai/project-films/blob/main/bench/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`bench/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/bench/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`bench/package.json`](https://github.com/quirq-ai/project-films/blob/main/bench/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
