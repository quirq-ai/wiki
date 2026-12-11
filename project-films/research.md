<!-- quirq-wiki-generated repo=project-films dir=research -->

# project-films / research

Source: [research](https://github.com/quirq-ai/project-films/tree/main/research) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`research/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/research/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`research/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/research/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for the Research hub (quirq-ai/research, live
at https://research.quirq.dev), in the project-films series. Two chapters between an open
and a close.

[`research/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/research/BRIEF.md) · code · 4367 bytes

### FACTS.md

Markdown page “Research hub: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked against the code (quirq-
ai/research at f7991fc, 2026-12-08, the default branch, read only in .src/research/), a
local run of that code in a scratch copy, or the live product on 10 Dec 2026.

[`research/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/research/FACTS.md) · code · 10651 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`research/README.md`](https://github.com/quirq-ai/project-films/blob/main/research/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “RESEARCH HUB · A field guide in plates”. Message. A number you can share is a
number you can trace. The hub's own finding (at most 39 short-chat requests at once) opens
the film and is followed all the way down: the topic folder it lives in, the README row that
says it is published, the source and date beside it, the pinned link, and the raw file where
the 39 sits.

[`research/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/research/STORYBOARD.md) · code · 8788 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`research/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/research/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`research/meta.json`](https://github.com/quirq-ai/project-films/blob/main/research/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`research/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/research/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`research/package.json`](https://github.com/quirq-ai/project-films/blob/main/research/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
