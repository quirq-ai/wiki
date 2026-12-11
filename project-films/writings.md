<!-- quirq-wiki-generated repo=project-films dir=writings -->

# project-films / writings

Source: [writings](https://github.com/quirq-ai/project-films/tree/main/writings) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`writings/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/writings/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`writings/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/writings/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film in the series of 38 for the project writings: long-form
research on agentic systems, one self-contained page each, live at https://ws-writings-
xo-9pglq4j.dev.apps.hello-xo.nl. Two chapters after a hook and the name.

[`writings/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/writings/BRIEF.md) · code · 2998 bytes

### FACTS.md

Markdown page “Writings: the facts”. The single source of truth for the narrator, the plates
and every on-screen label.

[`writings/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/writings/FACTS.md) · code · 13912 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`writings/README.md`](https://github.com/quirq-ai/project-films/blob/main/writings/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Writings · A field guide in plates”. Message. Writings is a research site
where each piece is one self-contained HTML page. Its figures are drawn by hand in HTML and
SVG, some of them interactive, and its claims are marked with how they are known. Underneath
there is nothing to build: one list in posts.json, fetched by the index, a word list for
search fetched on first use, and any static host serves it.

[`writings/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/writings/STORYBOARD.md) · code · 11030 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`writings/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/writings/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`writings/meta.json`](https://github.com/quirq-ai/project-films/blob/main/writings/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`writings/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/writings/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`writings/package.json`](https://github.com/quirq-ai/project-films/blob/main/writings/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
