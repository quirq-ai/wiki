<!-- quirq-wiki-generated repo=project-films dir=openworld -->

# project-films / openworld

Source: [openworld](https://github.com/quirq-ai/project-films/tree/main/openworld) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`openworld/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/openworld/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`openworld/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/openworld/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A field guide to a desktop game that cannot be run here. One real
screen (the portfolio screenshot) carries the open and the close; plates drawn from the
repo's own data carry the rest.

[`openworld/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/openworld/BRIEF.md) · code · 2806 bytes

### FACTS.md

Markdown page “Open World: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Checked on 10 Dec 2026 against the public repo
sharmasuraj0123/openworld at 95653d42c500bb70f1c8d21d61e97af2a59303e2 (cloned read only into
.src/openworld/; paths below are relative to it), the island data committed in world/, and
the portfolio screenshot project-films/_portfolio/img/openworld.jpg.

[`openworld/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/openworld/FACTS.md) · code · 16068 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`openworld/README.md`](https://github.com/quirq-ai/project-films/blob/main/openworld/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Open World · A field guide in plates”. Message. Open World is a desktop game
made with Godot 4.7.2: a 2,048 m island grown from one seed, twelve light beacons to find
(three on the highest summits), explored on foot or in a four-by-four truck that Jolt
simulates. A day lasts 24 minutes; six villagers keep the camp on a navmesh; setup is one
PowerShell command that pins and checks every download.

[`openworld/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/openworld/STORYBOARD.md) · code · 9717 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`openworld/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/openworld/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`openworld/meta.json`](https://github.com/quirq-ai/project-films/blob/main/openworld/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`openworld/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/openworld/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`openworld/package.json`](https://github.com/quirq-ai/project-films/blob/main/openworld/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
