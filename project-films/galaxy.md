<!-- quirq-wiki-generated repo=project-films dir=galaxy -->

# project-films / galaxy

Source: [galaxy](https://github.com/quirq-ai/project-films/tree/main/galaxy) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`galaxy/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/galaxy/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`galaxy/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/galaxy/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to Galaxy Sandbox for the QuirqAI portfolio. It
opens on a real collision, names the app and its promise, then two chapters: I "Play" (throw
a galaxy, pick a preset, tune the sliders; all real screens from the live app) and II
"Gravity" (the physics the code really runs, as engraved plates: a disk in balance, only the
cores pull, softened small steps, and the merge rule, with a real merge beside i.

[`galaxy/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/galaxy/BRIEF.md) · code · 2355 bytes

### FACTS.md

Markdown page “Galaxy Sandbox: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked on 2026-12-10 against the
source at .src/experiments (quirq-ai/experiments, branch galaxy-sandbox, commit
5487dd6b334fbef3114e79cca14273c202a25e2f, 2026-10-16) or the live app at https://exp-galaxy-
sandbox-xo-2rnfs8j.dev.apps.hello-xo.nl (headless Chrome, 1600x1000 viewport).

[`galaxy/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/galaxy/FACTS.md) · code · 8228 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`galaxy/README.md`](https://github.com/quirq-ai/project-films/blob/main/galaxy/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “GALAXY SANDBOX · A field guide in plates”. Message. You throw galaxies; the
code does honest, cheap gravity: stars feel only the cores, pulls are softened, each frame
takes small steps, and slow close cores merge.

[`galaxy/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/galaxy/STORYBOARD.md) · code · 5650 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`galaxy/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/galaxy/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`galaxy/meta.json`](https://github.com/quirq-ai/project-films/blob/main/galaxy/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`galaxy/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/galaxy/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`galaxy/package.json`](https://github.com/quirq-ai/project-films/blob/main/galaxy/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
