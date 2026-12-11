<!-- quirq-wiki-generated repo=project-films dir=notebook-chess -->

# project-films / notebook-chess

Source: [notebook-chess](https://github.com/quirq-ai/project-films/tree/main/notebook-chess) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`notebook-chess/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`notebook-chess/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for the portfolio entry notebook-chess
("Chess played on the back page of a maths book"), in the series made in project-films/
(SERIES.md). It plays where the portfolio embeds it.

[`notebook-chess/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/BRIEF.md) · code · 4549 bytes

### FACTS.md

Markdown page “Notebook Chess: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. There is no public repository. Every claim here was
checked on 10 Dec 2026 against the live app at https://notebook-chess-xo-
jw9nj8l.dev.apps.hello-xo.nl (played in headless Chrome and captured) or against the files
that address serves.

[`notebook-chess/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/FACTS.md) · code · 19406 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`notebook-chess/README.md`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Notebook Chess · A field guide in plates”. Message. Notebook Chess is chess
on a page of lined paper, drawn in blue biro. Underneath it is a complete engine in three
plain JavaScript files with no build step.

[`notebook-chess/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/STORYBOARD.md) · code · 12598 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`notebook-chess/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`notebook-chess/meta.json`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`notebook-chess/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`notebook-chess/package.json`](https://github.com/quirq-ai/project-films/blob/main/notebook-chess/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
