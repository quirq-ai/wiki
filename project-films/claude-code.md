<!-- quirq-wiki-generated repo=project-films dir=claude-code -->

# project-films / claude-code

Source: [claude-code](https://github.com/quirq-ai/project-films/tree/main/claude-code) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`claude-code/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/claude-code/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`claude-code/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/claude-code/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film in the quirq-ai repos batch of project-films (SERIES.md),
played on qtube. The repo has no live site, so its frames are plates, code cards, terminal
cards and a LOCAL RUN of its one screen, the connect page.

[`claude-code/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/claude-code/BRIEF.md) · code · 3828 bytes

### FACTS.md

Markdown page “claude-code container: the facts”. The single source of truth for the
narrator, the plates and every on-screen label. Checked on 11 Dec 2026 (local time; 10 Dec
22:40 to 23:00 UTC) against the shallow clone of github.com/quirq-ai/claude-code at 2b7fda8
in .src/claude-code/ (paths below are relative to it), a LOCAL RUN of that commit (below),
and two public pages read without signing in.

[`claude-code/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/claude-code/FACTS.md) · code · 12087 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`claude-code/README.md`](https://github.com/quirq-ai/project-films/blob/main/claude-code/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “claude-code container · A field guide in plates”. Message. quirq-ai/claude-
code is one small container: a 28 line Dockerfile that pins Claude Code to one version and
runs as an ordinary user with one volume, and one 200 line Node script.

[`claude-code/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/claude-code/STORYBOARD.md) · code · 12792 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`claude-code/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/claude-code/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`claude-code/meta.json`](https://github.com/quirq-ai/project-films/blob/main/claude-code/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`claude-code/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/claude-code/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`claude-code/package.json`](https://github.com/quirq-ai/project-films/blob/main/claude-code/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
