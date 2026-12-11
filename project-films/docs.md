<!-- quirq-wiki-generated repo=project-films dir=docs -->

# project-films / docs

Source: [docs](https://github.com/quirq-ai/project-films/tree/main/docs) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`docs/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/docs/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`docs/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/docs/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to the docs site itself, for the project-films
series. It plays on the series page beside the other quirq films. The open shows the hook (a
command picked on the live home page and its output replayed) and names the site. Chapter I,
"The replay", shows where the output comes from (recorder.py and its specs), the three
labels every command carries, typing a command, and how a typed command is match.

[`docs/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/docs/BRIEF.md) · code · 3463 bytes

### FACTS.md

Markdown page “quirq docs: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Every claim here was checked against the code, the docs or
the live product on 10 Dec 2026. Each fact names where it was checked (path:line, a command
and its output, a URL). When this file and a README disagree, this file follows the code.

[`docs/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/docs/FACTS.md) · code · 9698 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`docs/README.md`](https://github.com/quirq-ai/project-films/blob/main/docs/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “quirq docs · A field guide in plates”. Message. The site's terminals are
replays of real runs. A command is picked or typed; the page plays back what it printed when
it was recorded, labelled by where the output came from, with no wait longer than a second
and a half. A journey sets a guide's steps beside one such recording. The film shows each of
these on the live site and draws how each works from the code.

[`docs/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/docs/STORYBOARD.md) · code · 9322 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`docs/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/docs/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`docs/meta.json`](https://github.com/quirq-ai/project-films/blob/main/docs/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`docs/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/docs/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`docs/package.json`](https://github.com/quirq-ai/project-films/blob/main/docs/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
