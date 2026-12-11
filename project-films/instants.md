<!-- quirq-wiki-generated repo=project-films dir=instants -->

# project-films / instants

Source: [instants](https://github.com/quirq-ai/project-films/tree/main/instants) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`instants/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/instants/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`instants/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/instants/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Instants (quirq-ai/instants, live at
https://instants.quirq.dev), in the project-films series. Two chapters between an open and a
close.

[`instants/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/instants/BRIEF.md) · code · 4233 bytes

### FACTS.md

Markdown page “Instants: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked against the code, the docs or the
live product on 10 Dec 2026. Each fact names where it was checked (path:line, a command and
its output, a URL). Paths are in the read-only clone .src/instants (github.com/quirq-
ai/instants at 655b08b7d5282ae8d8f6e4cdfef543ee4bcc92f4, 3 Nov 2026).

[`instants/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/instants/FACTS.md) · code · 13052 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`instants/README.md`](https://github.com/quirq-ai/project-films/blob/main/instants/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Instants · A field guide in plates”. Message. Past research sits in folders;
Instants turns each one into a carousel post. A collector reads the folder in a fixed order
within a budget and numbers each file as a source; Claude writes the post as JSON; a check
deletes any figure without a real source; the record lands in Curie, the team's library on
Spacehub, which the live site reads.

[`instants/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/instants/STORYBOARD.md) · code · 9903 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`instants/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/instants/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`instants/meta.json`](https://github.com/quirq-ai/project-films/blob/main/instants/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`instants/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/instants/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`instants/package.json`](https://github.com/quirq-ai/project-films/blob/main/instants/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
