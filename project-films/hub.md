<!-- quirq-wiki-generated repo=project-films dir=hub -->

# project-films / hub

Source: [hub](https://github.com/quirq-ai/project-films/tree/main/hub) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`hub/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/hub/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`hub/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/hub/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for hub (quirq-ai/hub at 37485d1, a cut-down
spacehub). The series already has a spacehub film (goals and SPACE.md, channels, one
SpacetimeDB database, a push re-hashed and compare-and-swapped, autosync rebasing onto every
push). This film is about what is different, as the code does it, and does not repeat those.
Two chapters between an open and a close.

[`hub/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/hub/BRIEF.md) · code · 5671 bytes

### FACTS.md

Markdown page “hub: the facts”. The single source of truth for the narrator, the plates and
every on-screen label. Every claim here was checked against the code (quirq-ai/hub at
37485d1, read only in .src/hub/), its README, a LOCAL RUN of that code from a scratch copy,
or the live hub at https://data.quirq.dev/ on 10 Dec 2026. Each fact names where it was
checked (path:line in .src/hub/, a command and its output, a URL).

[`hub/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/hub/FACTS.md) · code · 12583 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`hub/README.md`](https://github.com/quirq-ai/project-films/blob/main/hub/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “hub · A field guide in plates”. Message. hub is a git server for one team.
The first person to sign in owns it, owners add the others, and agents join the same team as
members: each with a fresh identity whose token only owners can read, and a home project
holding who it is, how it works and what it remembers.

[`hub/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/hub/STORYBOARD.md) · code · 12382 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`hub/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/hub/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`hub/meta.json`](https://github.com/quirq-ai/project-films/blob/main/hub/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`hub/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/hub/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`hub/package.json`](https://github.com/quirq-ai/project-films/blob/main/hub/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
