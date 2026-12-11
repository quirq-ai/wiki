<!-- quirq-wiki-generated repo=project-films dir=xo-space -->

# project-films / xo-space

Source: [xo-space](https://github.com/quirq-ai/project-films/tree/main/xo-space) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo-space/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo-space/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo-space/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-space/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film in the quirq-ai project series (SERIES.md), for the
portfolio. It explains how XO Space brokers coding agents on your own machine and how its
knowledge graph maps projects, files, todos and sessions. Three chapters.

[`xo-space/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo-space/BRIEF.md) · code · 2864 bytes

### FACTS.md

Markdown page “XO Space: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked against the code (read only clone at
.src/xo-space, commit 1d902511201b73f0a1dcd87587945c182107abe3, 7 Dec 2026), its README, the
five real screens, or the GitHub API on 10 Dec 2026. Paths below are relative to .src/xo-
space/. When the README and the code disagree, this file follows the code.

[`xo-space/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-space/FACTS.md) · code · 10764 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo-space/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo-space/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO Space · A field guide in plates”. Message. Five coding agents keep five
separate histories. XO Space is one local server and one screen over all of them: it brokers
each agent through its own adapter, watches their session files without keeping a word of
the conversation, maps the workspace into projects, files, todos and sessions, and adds up
what it all cost. Nothing leaves the machine until you sign in.

[`xo-space/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo-space/STORYBOARD.md) · code · 10858 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo-space/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo-space/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo-space/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo-space/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo-space/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo-space/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo-space/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo-space/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
