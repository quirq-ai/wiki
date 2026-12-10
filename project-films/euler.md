<!-- quirq-wiki-generated repo=project-films dir=euler -->

# project-films / euler

Source: [euler](https://github.com/quirq-ai/project-films/tree/main/euler) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`euler/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/euler/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`euler/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/euler/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to Euler for the series of portfolio films
(project-films/SERIES.md). Euler has no live URL, so the film carries it from the
repository: the repo's own screenshot of Home with all three apps running (the same picture
as quirq-orbit's euler-shot1.jpg), a local run of Home from a scratch copy (nothing built,
labelled LOCAL RUN), and engraved plates of how it works, read from the code.

[`euler/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/euler/BRIEF.md) · code · 3734 bytes

### FACTS.md

Markdown page “Euler: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked against the code, the docs or a
local run on 10 Dec 2026. Each fact names where it was checked (path:line in .src/euler, a
command and its output). When this file and a README disagree, this file follows the code.

[`euler/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/euler/FACTS.md) · code · 13427 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`euler/README.md`](https://github.com/quirq-ai/project-films/blob/main/euler/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Euler · A field guide in plates”. Message. Euler puts three apps, Innernet,
Quitter and Instants, on one page on your own machine. It keeps no copy of them: each is
pinned to a commit of its own repository, set up with Euler's adapter and built as the
manifest says. One Node server on 127.0.0.1:2713 serves Home at / and every app under /app/
from inside the same process, with no proxy and no iframe.

[`euler/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/euler/STORYBOARD.md) · code · 9526 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`euler/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/euler/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`euler/meta.json`](https://github.com/quirq-ai/project-films/blob/main/euler/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`euler/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/euler/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`euler/package.json`](https://github.com/quirq-ai/project-films/blob/main/euler/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
