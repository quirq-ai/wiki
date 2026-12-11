<!-- quirq-wiki-generated repo=project-films dir=wildfire -->

# project-films / wildfire

Source: [wildfire](https://github.com/quirq-ai/project-films/tree/main/wildfire) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`wildfire/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/wildfire/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`wildfire/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/wildfire/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for the series portfolio (project-films). The
hook is the real fire growing from 14:00 to midnight on the live app. Then two chapters.

[`wildfire/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/wildfire/BRIEF.md) · code · 4926 bytes

### FACTS.md

Markdown page “Wildfire Spread: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Checked on 10 Dec 2026.

[`wildfire/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/wildfire/FACTS.md) · code · 9009 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`wildfire/README.md`](https://github.com/quirq-ai/project-films/blob/main/wildfire/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “WILDFIRE SPREAD · A field guide in plates”. Message. A fire starts at 14:00
with a south-west wind; the app shows where its edge is at any minute of the next 24 hours,
because one Dijkstra sweep has already given every cell its arrival minute. You scrub, watch
hot spots, drop a spot fire, cut a containment line; the model re-solves and the map
answers.

[`wildfire/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/wildfire/STORYBOARD.md) · code · 9698 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`wildfire/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/wildfire/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`wildfire/meta.json`](https://github.com/quirq-ai/project-films/blob/main/wildfire/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`wildfire/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/wildfire/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`wildfire/package.json`](https://github.com/quirq-ai/project-films/blob/main/wildfire/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
