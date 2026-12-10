<!-- quirq-wiki-generated repo=project-films dir=paper -->

# project-films / paper

Source: [paper](https://github.com/quirq-ai/project-films/tree/main/paper) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`paper/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/paper/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`paper/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/paper/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A one-minute field guide to Paper, shown on the live app and drawn
in plates. One chapter. The open draws a paper plane on Paper's own blank page and names the
app; chapter I, "On this device", shows the pen and eraser shortcuts and a typed note for
real, then three plates carry what the code does: how a stroke is stored, where it goes when
the pen lifts (and that nothing is sent out), and what a backup file holds; b.

[`paper/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/paper/BRIEF.md) · code · 3604 bytes

### FACTS.md

Markdown page “Paper: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 10 Dec 2026 against the files the
live app serves and against one live session in a fresh browser profile. Each fact names
where it was checked (file:line, a session file, a command and its output).

[`paper/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/paper/FACTS.md) · code · 12556 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`paper/README.md`](https://github.com/quirq-ai/project-films/blob/main/paper/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Paper · A field guide in plates”. Message. Paper is a quiet canvas in the
browser, with no account. Each stroke is a list of points; when the pen lifts, the whole
notebook is written to IndexedDB in this browser, and the code has no way to send it
anywhere. Close it or reload it and the page comes back; export a backup and you hold every
note, stroke and point in one JSON file.

[`paper/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/paper/STORYBOARD.md) · code · 8418 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`paper/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/paper/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`paper/meta.json`](https://github.com/quirq-ai/project-films/blob/main/paper/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`paper/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/paper/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`paper/package.json`](https://github.com/quirq-ai/project-films/blob/main/paper/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
