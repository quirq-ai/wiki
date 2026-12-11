<!-- quirq-wiki-generated repo=project-films dir=ui -->

# project-films / ui

Source: [ui](https://github.com/quirq-ai/project-films/tree/main/ui) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`ui/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/ui/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`ui/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/ui/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. An explainer for github.com/quirq-ai/ui, the Quirq UI registry, as
it is live on 11 Dec 2026 (ui.quirq.dev, the same deployment as the repo's homepage ui-
flame-nine.vercel.app). Two chapters between an open and a close.

[`ui/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/ui/BRIEF.md) · code · 4304 bytes

### FACTS.md

Markdown page “Quirq UI registry: the facts”. The single source of truth for the narrator,
the plates and every on-screen label. Every claim here was checked against the code, the
docs or the live product on 11 Dec 2026 (IST; the servers' clocks read 10 Dec, about 20:10
to 21:00 UTC). Each fact names where it was checked (path:line in .src/ui/, a command and
its output, a URL). When this file and a README disagree, this file follows the code.

[`ui/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/ui/FACTS.md) · code · 13825 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`ui/README.md`](https://github.com/quirq-ai/project-films/blob/main/ui/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “QUIRQ UI · A field guide in plates”. Message. Quirq UI is the Astryx design
system (Meta Open Source, MIT) served as a shadcn registry at ui.quirq.dev: 166 components,
659 blocks and 55 page templates, each one JSON file that the shadcn CLI turns into source
code in your own app.

[`ui/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/ui/STORYBOARD.md) · code · 8962 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`ui/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/ui/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`ui/meta.json`](https://github.com/quirq-ai/project-films/blob/main/ui/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`ui/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/ui/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`ui/package.json`](https://github.com/quirq-ai/project-films/blob/main/ui/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
