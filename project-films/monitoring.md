<!-- quirq-wiki-generated repo=project-films dir=monitoring -->

# project-films / monitoring

Source: [monitoring](https://github.com/quirq-ai/project-films/tree/main/monitoring) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`monitoring/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/monitoring/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`monitoring/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/monitoring/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Monitoring (quirq-ai/monitoring, live at
https://monitoring-lac-chi.vercel.app), in the project-films series. Two chapters between an
open and a close.

[`monitoring/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/monitoring/BRIEF.md) · code · 4135 bytes

### FACTS.md

Markdown page “Monitoring: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked against the code (quirq-
ai/monitoring at 8f14f4a, 2026-10-22, read only in .src/monitoring/), its docs, public raw
files of the repos it reads, or the live product at https://monitoring-lac-chi.vercel.app on
10 Dec 2026 (captured without signing in around 07:27 UTC, rechecked at 07:49 UTC).

[`monitoring/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/monitoring/FACTS.md) · code · 12760 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`monitoring/README.md`](https://github.com/quirq-ai/project-films/blob/main/monitoring/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Monitoring · A field guide in plates”. Message. Monitoring is one read-only
page for the quirq-ai org: what changed, one UTC day at a time, and what state each repo,
release and writer is in. It restates nothing: every value comes from a state branch, a file
on main or the GitHub API, and links back to it. When it cannot read something it says
unknown, with the reason, never a quiet green.

[`monitoring/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/monitoring/STORYBOARD.md) · code · 10987 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`monitoring/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/monitoring/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`monitoring/meta.json`](https://github.com/quirq-ai/project-films/blob/main/monitoring/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`monitoring/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/monitoring/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`monitoring/package.json`](https://github.com/quirq-ai/project-films/blob/main/monitoring/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
