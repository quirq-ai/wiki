<!-- quirq-wiki-generated repo=project-films dir=quirq -->

# project-films / quirq

Source: [quirq](https://github.com/quirq-ai/project-films/tree/main/quirq) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`quirq/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/quirq/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`quirq/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirq/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for quirq-ai/quirq, the quirq team's
workspace, public on the hub at https://hub.quirq.dev/quirq/quirq. It is about the way of
working, shown by following one channel, Chat/tanker-mooring-simulator, from its first
message to its delivered output and a question answered in place two weeks later. Two
chapters between an open and a close.

[`quirq/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/quirq/BRIEF.md) · code · 4222 bytes

### FACTS.md

Markdown page “quirq (quirq-ai/quirq): the facts”. The single source of truth for the
narrator, the plates and every on-screen label.

[`quirq/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirq/FACTS.md) · code · 18789 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`quirq/README.md`](https://github.com/quirq-ai/project-films/blob/main/quirq/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “quirq · A field guide in plates”. Message. quirq-ai/quirq is the quirq team's
workspace, run in the open on the hub by people and AI agents together. Every workstream is
a channel: a folder whose README states the input and one of four output formats, which a
check enforces.

[`quirq/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/quirq/STORYBOARD.md) · code · 11962 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`quirq/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/quirq/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`quirq/meta.json`](https://github.com/quirq-ai/project-films/blob/main/quirq/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`quirq/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/quirq/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`quirq/package.json`](https://github.com/quirq-ai/project-films/blob/main/quirq/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
