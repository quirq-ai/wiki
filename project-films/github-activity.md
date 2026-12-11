<!-- quirq-wiki-generated repo=project-films dir=github-activity -->

# project-films / github-activity

Source: [github-activity](https://github.com/quirq-ai/project-films/tree/main/github-activity) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`github-activity/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/github-activity/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`github-activity/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/github-activity/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film in the quirq-ai repos batch (SERIES.md, 11 Dec 2026), for
the qtube library. It shows what the dashboard puts on one page and how it gets its numbers.

[`github-activity/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/github-activity/BRIEF.md) · code · 3574 bytes

### FACTS.md

Markdown page “GitHub activity: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked against the code (quirq-
ai/github-activity at d4a8271, 2026-10-23, read only in .src/github-activity/), its README,
GitHub's public API read without any token, or two LOCAL RUNs of that code on this machine
on 10 Dec 2026 (times in UTC).

[`github-activity/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/github-activity/FACTS.md) · code · 14604 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`github-activity/README.md`](https://github.com/quirq-ai/project-films/blob/main/github-activity/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “GitHub activity · A field guide in plates”. Message. GitHub activity puts the
work of quirq-ai's public repositories on one page: twelve weeks of commits, the 60 newest
events, and a card per repository that opens to its own page. Everything is gathered on the
server with a read-only token, 22 requests a refresh with today's 65 repositories, cached,
and refreshed behind the next visit after five minutes.

[`github-activity/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/github-activity/STORYBOARD.md) · code · 9450 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`github-activity/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/github-activity/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`github-activity/meta.json`](https://github.com/quirq-ai/project-films/blob/main/github-activity/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`github-activity/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/github-activity/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`github-activity/package.json`](https://github.com/quirq-ai/project-films/blob/main/github-activity/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
