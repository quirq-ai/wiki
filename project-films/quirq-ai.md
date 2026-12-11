<!-- quirq-wiki-generated repo=project-films dir=quirq-ai -->

# project-films / quirq-ai

Source: [quirq-ai](https://github.com/quirq-ai/project-films/tree/main/quirq-ai) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`quirq-ai/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`quirq-ai/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for quirq_ai (github.com/quirq-ai/quirq_ai,
the clone at 13c26af), in the project-films series. Two chapters between an open and a
close.

[`quirq-ai/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/BRIEF.md) · code · 4874 bytes

### FACTS.md

Markdown page “quirq_ai: the facts”. The single source of truth for the narrator, the plates
and every on-screen label.

[`quirq-ai/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/FACTS.md) · code · 12822 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`quirq-ai/README.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “quirq_ai · A field guide in plates”. Message. Tokens meter what an agent
consumes; nothing on the bill says what it delivered. quirq_ai is the site for the missing
second meter, the quirq: one unit of a budget a person sets, minted only when checks read
the world's after state (never the agent's report) and find the work done.

[`quirq-ai/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/STORYBOARD.md) · code · 12261 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`quirq-ai/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`quirq-ai/meta.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`quirq-ai/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`quirq-ai/package.json`](https://github.com/quirq-ai/project-films/blob/main/quirq-ai/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
