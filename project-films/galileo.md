<!-- quirq-wiki-generated repo=project-films dir=galileo -->

# project-films / galileo

Source: [galileo](https://github.com/quirq-ai/project-films/tree/main/galileo) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`galileo/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/galileo/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`galileo/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/galileo/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One short film for the portfolio entry galileo ("The inspector of a
space"). It shows what the code at main (10b5507, the only branch) really is: galileo v0, a
small local server with no dependencies that keeps a list of sources (apps on ports, files
and folders), gives each its own hostname under localhost, and shows them one at a time
under telescope's bar.

[`galileo/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/galileo/BRIEF.md) · code · 3251 bytes

### FACTS.md

Markdown page “galileo: the facts”. The single source of truth for the narrator, the plate,
the terminal card and every on-screen label. Every claim here was checked on 10 Dec 2026
against the read only clone in .src/galileo (quirq-ai/galileo, branch main, commit
10b5507494752406af83285c6f261b86281c9412, 1 Oct 2026), its docs, and a LOCAL RUN of that
commit from a scratch copy (logged below). Paths are relative to .src/galileo/.

[`galileo/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/galileo/FACTS.md) · code · 15461 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`galileo/README.md`](https://github.com/quirq-ai/project-films/blob/main/galileo/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “GALILEO · A field guide in plates”. Message. galileo v0 (quirq-ai/galileo at
10b5507) keeps a list of sources, apps on ports and files or folders, gives each a hostname
of its own under localhost, and shows them one at a time under telescope's bar. It starts
nothing and only reads files. One short chapter shows how: the addresses, the frame and the
bridge, the bar following a click, and the waiting page.

[`galileo/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/galileo/STORYBOARD.md) · code · 7230 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`galileo/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/galileo/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`galileo/meta.json`](https://github.com/quirq-ai/project-films/blob/main/galileo/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`galileo/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/galileo/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`galileo/package.json`](https://github.com/quirq-ai/project-films/blob/main/galileo/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
