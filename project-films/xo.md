<!-- quirq-wiki-generated repo=project-films dir=xo -->

# project-films / xo

Source: [xo](https://github.com/quirq-ai/project-films/tree/main/xo) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated field-guide film for the xo CLI (github.com/quirq-
ai/xo, server at https://xo.quirq.dev), part of the portfolio series in project-films/
(SERIES.md). It opens on a real terminal (xo status with nothing saved), names the product
with the help text's own first line, then two chapters.

[`xo/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo/BRIEF.md) · code · 4217 bytes

### FACTS.md

Markdown page “xo CLI: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 10 Dec 2026 against the clone in
.src/xo (commit e01146c7c6f5ce676d278306015da4d870b4b95d, 10 Dec 2026, "Cap cloud spaces per
account before open sign-up (#101)"), its real output in a scratch install, or the live
server. Paths below are under .src/xo/; src/xo/ is the package. When this file and a README.

[`xo/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo/FACTS.md) · code · 14774 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “xo · A field guide in plates”. Message. xo is the command line for the XO
Cloud API. xo login signs you in once, through your browser and Clerk, and keeps one key in
one file only you can read. A space is a name and up to ten GitHub repos at their refs; xo
install clones them, a kind makes the space on XO's cloud too, and xo share sends someone an
invite they accept as their own.

[`xo/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo/STORYBOARD.md) · code · 11754 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
