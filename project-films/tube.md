<!-- quirq-wiki-generated repo=project-films dir=tube -->

# project-films / tube

Source: [tube](https://github.com/quirq-ai/project-films/tree/main/tube) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`tube/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/tube/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`tube/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/tube/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. The 42nd film of the quirq project-films series: one narrated
explainer for qtube (named quirq tube until the deploy that brought it to 41 films), the
site where the series' films are watched, shared and embedded, live at
https://tube.quirq.dev. It plays embedded beside the project. A hook frame shows the live
home page and the number that carries the film: 41 films. Two chapters follow.

[`tube/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/tube/BRIEF.md) · code · 5035 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`tube/README.md`](https://github.com/quirq-ai/project-films/blob/main/tube/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “QTUBE · A field guide in plates”. Message. qtube is the place the series'
films live: a home page to find them, a page for each with its chapters and what plays next,
a Share dialog with a link, the embed code and the file, and a player any page can frame and
steer. Underneath are plain addresses, a catalog read from the series' own files, and an
image that ships one layer per film.

[`tube/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/tube/STORYBOARD.md) · code · 9120 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`tube/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/tube/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`tube/meta.json`](https://github.com/quirq-ai/project-films/blob/main/tube/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`tube/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/tube/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`tube/package.json`](https://github.com/quirq-ai/project-films/blob/main/tube/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
