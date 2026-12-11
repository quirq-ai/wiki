<!-- quirq-wiki-generated repo=project-films dir=infra -->

# project-films / infra

Source: [infra](https://github.com/quirq-ai/project-films/tree/main/infra) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`infra/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/infra/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`infra/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/infra/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The third film about quirq infra, made to sit beside the two already
on docs.quirq.dev (explainer.mp4, the field guide of the 13 repos, and map.mp4, the nine-
step lane map). Those explain the system in general. This one follows one real change, xo-
space pull request #304 (7 Dec 2026), from its pull request to the canary channel and an
install on this Mac, and shows which repository acts at each step, using the record.

[`infra/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/infra/BRIEF.md) · code · 3986 bytes

### FACTS.md

Markdown page “quirq infra (qq): the facts”. The single source of truth for the narrator,
the plates and every on-screen label. Every claim here was checked on 10 Dec 2026 (UTC; 11
Dec on this Mac's clock) against the shallow clones in .src/, public data branches read
without an account, the live sites, or a LOCAL RUN on this Mac. Each fact names where it was
checked. Times are UTC.

[`infra/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/infra/FACTS.md) · code · 19658 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`infra/README.md`](https://github.com/quirq-ai/project-films/blob/main/infra/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “quirq infra · One change, record by record”. Message. quirq infra (qq) is
thirteen small repos. This film follows one real change, xo-space PR #304, from its pull
request on 7 Dec 2026 to the canary channel and an install on this Mac, and names the repo
that acts at each step, using the record each step left.

[`infra/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/infra/STORYBOARD.md) · code · 9938 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`infra/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/infra/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`infra/meta.json`](https://github.com/quirq-ai/project-films/blob/main/infra/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`infra/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/infra/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`infra/package.json`](https://github.com/quirq-ai/project-films/blob/main/infra/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
