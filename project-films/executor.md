<!-- quirq-wiki-generated repo=project-films dir=executor -->

# project-films / executor

Source: [executor](https://github.com/quirq-ai/project-films/tree/main/executor) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`executor/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/executor/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`executor/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/executor/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The explainer film for quirq-ai/executor, one of the 19 quirq-ai
repository films added to the series on 11 Dec 2026 (project-films, SERIES.md). The repo is
small (one commit, about 7 KB): a supervisor of about 100 lines, its config check, a
Dockerfile and a Launchpad template. An open (somewhere for the agent's commands to run; the
name), two chapters and a close.

[`executor/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/executor/BRIEF.md) · code · 4179 bytes

### FACTS.md

Markdown page “Executor: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 11 Dec 2026 (IST; 10 Dec, 22:35
to 22:50 UTC) against the shallow clone of github.com/quirq-ai/executor at
2cbd2cffe3410ad61340263d8d3d514eefd6e4c1 (13 Nov 2026, the repo's only commit) in
.src/executor/, or against commands run on this Mac (section "Local runs").

[`executor/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/executor/FACTS.md) · code · 21145 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`executor/README.md`](https://github.com/quirq-ai/project-films/blob/main/executor/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Executor · A field guide in plates”. Message. Executor is the sandbox an AI
coding agent works in. One runs for each chat: a container that Launchpad starts when the
Agents Hub opens an OpenAI Agents API session, and that dials out to that session.

[`executor/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/executor/STORYBOARD.md) · code · 9107 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`executor/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/executor/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`executor/meta.json`](https://github.com/quirq-ai/project-films/blob/main/executor/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`executor/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/executor/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`executor/package.json`](https://github.com/quirq-ai/project-films/blob/main/executor/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
