<!-- quirq-wiki-generated repo=project-films dir=library -->

# project-films / library

Source: [library](https://github.com/quirq-ai/project-films/tree/main/library) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`library/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/library/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`library/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/library/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A film for quirq-ai/library, one of the quirq-ai repos batch
(SERIES.md, 11 Dec 2026). It plays on qtube with the rest of the series. The repo is a tool
with no screen, so every frame is an engraved plate or a typeset terminal card; the cards
copy real output character for character.

[`library/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/library/BRIEF.md) · code · 4132 bytes

### FACTS.md

Markdown page “library: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 10 Dec 2026 (UTC; 11 Dec in
India, where the batch is dated) against the shallow clone in .src/library
(github.com/quirq-ai/library, public), against real output in a scratch folder (below), or
against GitHub read live without a login. Paths are under .src/library/.

[`library/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/library/FACTS.md) · code · 17031 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`library/README.md`](https://github.com/quirq-ai/project-films/blob/main/library/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “library · A field guide in plates”. Message. quirq-ai/library is one public
repository with a branch per GitHub project, named owner/repo. ./library (one Node script,
no dependencies) fetches the one upstream commit and commits its tree unchanged, so the
branch's tree id is upstream's own. A project with no open license, or over 50 MB, gets a
pointer instead: a README with the address, the commit and the tree.

[`library/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/library/STORYBOARD.md) · code · 11966 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`library/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/library/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`library/meta.json`](https://github.com/quirq-ai/project-films/blob/main/library/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`library/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/library/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`library/package.json`](https://github.com/quirq-ai/project-films/blob/main/library/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
