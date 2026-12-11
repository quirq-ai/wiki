<!-- quirq-wiki-generated repo=project-films dir=xo-swim -->

# project-films / xo-swim

Source: [xo-swim](https://github.com/quirq-ai/project-films/tree/main/xo-swim) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo-swim/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo-swim/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One film in the project series (SERIES.md), from the local quirq
folder batch. It explains xo-swim, a web UI for XO Space's projects chat built around one
idea: protect the person's attention. One chapter of about 50 seconds between the hook and
the close.

[`xo-swim/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/BRIEF.md) · code · 3329 bytes

### FACTS.md

Markdown page “xo-swim: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 11 Dec 2026 against the clone in
.src/xo-swim/ (github.com/dwivedi-ai/xo-swim, HEAD b9181e001b968a9db1f315138661f5b2c71d4fe1,
branch main) or against a LOCAL RUN of that commit. Paths below are relative to .src/xo-
swim/. When this file and the README disagree, this file follows the code.

[`xo-swim/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/FACTS.md) · code · 10402 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo-swim/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “xo-swim · A field guide in plates”. Message. Many agents work across many
projects, and one person answers for all of them. xo-swim is XO Space's web UI, built around
one idea: protect that person's attention. Home shows the next move and what it costs; asks
are ranked by effort, then by agent work freed per second of you; small asks that block
nobody wait.

[`xo-swim/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/STORYBOARD.md) · code · 11550 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo-swim/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo-swim/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo-swim/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo-swim/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo-swim/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
