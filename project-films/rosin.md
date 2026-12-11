<!-- quirq-wiki-generated repo=project-films dir=rosin -->

# project-films / rosin

Source: [rosin](https://github.com/quirq-ai/project-films/tree/main/rosin) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`rosin/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/rosin/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`rosin/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/rosin/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Rosin (no repository; live at
https://rosin-xo-2goqhdp.dev.apps.hello-xo.nl), in the project-films series. The live site
is the source: what it serves is saved in .src/site/ and every claim names its served file
in FACTS.md.

[`rosin/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/rosin/BRIEF.md) · code · 6171 bytes

### FACTS.md

Markdown page “Rosin: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Rosin has no repository (projects.json: the dev Launchpad app
runs a pushed image; no source on GitHub or on this Mac, checked 2026-12-10), so every claim
here was checked against what the live app serves and what it does, on 10 Dec 2026: the page
and its scripts, saved read only in .src/site/ (index.html, sha256 5ea812ab16d4e75dedbd19.

[`rosin/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/rosin/FACTS.md) · code · 19098 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`rosin/README.md`](https://github.com/quirq-ai/project-films/blob/main/rosin/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Rosin · A field guide in plates”. Message. Rosin puts a real violin, scanned
as two million Gaussian splats, in the browser and teaches it one note at a time.

[`rosin/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/rosin/STORYBOARD.md) · code · 15344 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`rosin/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/rosin/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`rosin/meta.json`](https://github.com/quirq-ai/project-films/blob/main/rosin/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`rosin/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/rosin/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`rosin/package.json`](https://github.com/quirq-ai/project-films/blob/main/rosin/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
