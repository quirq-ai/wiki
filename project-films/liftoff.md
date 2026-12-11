<!-- quirq-wiki-generated repo=project-films dir=liftoff -->

# project-films / liftoff

Source: [liftoff](https://github.com/quirq-ai/project-films/tree/main/liftoff) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`liftoff/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/liftoff/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`liftoff/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/liftoff/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Liftoff (github.com/quirq-ai/liftoff),
part of the quirq-ai repos batch of the project-films series. Two chapters between an open
and a close.

[`liftoff/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/liftoff/BRIEF.md) · code · 4776 bytes

### FACTS.md

Markdown page “Liftoff: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked against the code (quirq-ai/liftoff
at 4f2c068, 2026-11-13, "Add the MIT licence", a public repo with two commits, read only in
.src/liftoff/), its README, or a local run of that code in a scratch folder. Each fact names
where it was checked (path:line in .src/liftoff/, or a command and its output). Liftoff.

[`liftoff/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/liftoff/FACTS.md) · code · 15732 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`liftoff/README.md`](https://github.com/quirq-ai/project-films/blob/main/liftoff/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Liftoff · A field guide in plates”. Message. Every Launchpad app comes with
three docker commands and a push password of its own. Liftoff takes the commands once, keeps
the password encrypted on your computer, and from then on deploys in one click or one
command: login, build, push, and a check that the registry really holds what was pushed.
Every deploy is kept.

[`liftoff/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/liftoff/STORYBOARD.md) · code · 10164 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`liftoff/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/liftoff/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`liftoff/meta.json`](https://github.com/quirq-ai/project-films/blob/main/liftoff/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`liftoff/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/liftoff/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`liftoff/package.json`](https://github.com/quirq-ai/project-films/blob/main/liftoff/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
