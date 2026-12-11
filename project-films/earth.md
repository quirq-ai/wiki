<!-- quirq-wiki-generated repo=project-films dir=earth -->

# project-films / earth

Source: [earth](https://github.com/quirq-ai/project-films/tree/main/earth) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`earth/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/earth/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`earth/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/earth/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A 92-second field guide to XO Earth for the portfolio, in the
series' paper look. It opens on the live globe turning, then two chapters.

[`earth/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/earth/BRIEF.md) · code · 3297 bytes

### FACTS.md

Markdown page “XO Earth: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. There is no public repo.

[`earth/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/earth/FACTS.md) · code · 13705 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`earth/README.md`](https://github.com/quirq-ai/project-films/blob/main/earth/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO Earth · A field guide in plates”. Message. XO Earth is a 3D globe in the
browser (CesiumJS, Esri imagery). It switches between satellite imagery and a street map,
flies in 2.4 s to any of 20 curated places, runs four guided journeys, measures distances
along the Earth's surface, and keeps saved places and projects in one localStorage key, with
no account.

[`earth/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/earth/STORYBOARD.md) · code · 9047 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`earth/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/earth/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`earth/meta.json`](https://github.com/quirq-ai/project-films/blob/main/earth/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`earth/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/earth/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`earth/package.json`](https://github.com/quirq-ai/project-films/blob/main/earth/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
