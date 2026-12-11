<!-- quirq-wiki-generated repo=project-films dir=argus-code -->

# project-films / argus-code

Source: [argus-code](https://github.com/quirq-ai/project-films/tree/main/argus-code) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`argus-code/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/argus-code/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`argus-code/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/argus-code/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Argus, the GitHub repository quirq-
ai/argus-code: a fork of KrishBhimani/argus-code with no commits of its own (FACTS.md). It
is one of the quirq-ai repos batch of the project-films series. Two chapters between an open
and a close.

[`argus-code/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/argus-code/BRIEF.md) · code · 4359 bytes

### FACTS.md

Markdown page “Argus: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 11 Dec 2026 (IST; 10 Dec 2026
about 20:00 to 20:30 UTC) against the code of quirq-ai/argus-code at 24328e6 (2026-10-05,
read only in .src/argus-code/), its README, a LOCAL RUN of that code, the upstream's live
site, or the public GitHub and PyPI listings.

[`argus-code/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/argus-code/FACTS.md) · code · 16891 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`argus-code/README.md`](https://github.com/quirq-ai/project-films/blob/main/argus-code/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Argus · A field guide in plates”. Message. Claude Code and Codex already
write a transcript of every session to disk. Argus tails those files, turns each new line
into rows in one SQLite file on your machine, keeps the rows after the agents delete their
files, prices every turn from its own counts at the model's dated rates, and serves a local
dashboard of what the agents did and what it cost.

[`argus-code/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/argus-code/STORYBOARD.md) · code · 10996 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`argus-code/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/argus-code/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`argus-code/meta.json`](https://github.com/quirq-ai/project-films/blob/main/argus-code/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`argus-code/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/argus-code/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`argus-code/package.json`](https://github.com/quirq-ai/project-films/blob/main/argus-code/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
