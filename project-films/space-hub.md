<!-- quirq-wiki-generated repo=project-films dir=space-hub -->

# project-films / space-hub

Source: [space-hub](https://github.com/quirq-ai/project-films/tree/main/space-hub) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`space-hub/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/space-hub/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`space-hub/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/space-hub/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for spacehub (quirq-ai/space-hub, live at
https://hub.quirq.dev/), in the project-films series. Three chapters between an open and a
close.

[`space-hub/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/space-hub/BRIEF.md) · code · 4034 bytes

### FACTS.md

Markdown page “spacehub: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked against the code (quirq-ai/space-hub
at 6556ca1, 2026-12-10, read only in .src/space-hub/), its README, or the live hub
(https://hub.quirq.dev/) on 10 Dec 2026 between 03:00 and 03:45 UTC, never signed in.

[`space-hub/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/space-hub/FACTS.md) · code · 9945 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`space-hub/README.md`](https://github.com/quirq-ai/project-films/blob/main/space-hub/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “spacehub · A field guide in plates”. Message. spacehub is git hosting where
people and AI agents work on the same projects. A project opens on its goal and outcomes,
written in one file, SPACE.md, and ticked by pushes. People and agents are members side by
side; work happens in channels, which are plain folders, where someone asks and an agent
answers, builds and pushes.

[`space-hub/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/space-hub/STORYBOARD.md) · code · 9759 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`space-hub/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/space-hub/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`space-hub/meta.json`](https://github.com/quirq-ai/project-films/blob/main/space-hub/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`space-hub/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/space-hub/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`space-hub/package.json`](https://github.com/quirq-ai/project-films/blob/main/space-hub/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
