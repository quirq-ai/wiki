<!-- quirq-wiki-generated repo=project-films dir=xo-builders -->

# project-films / xo-builders

Source: [xo-builders](https://github.com/quirq-ai/project-films/tree/main/xo-builders) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo-builders/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo-builders/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to XO Builders for the portfolio. It opens on a
real factory rising from an empty disk (quirq-ai/book, recorded live), names the app and
shows a repository being connected with no sign-in, then two chapters: I "The factory"
(files become sections, changes leave a shape, a commit is one construction moment: a plate,
a live still, a plate and a live clip) and II "Parallel worlds" (three branches rep.

[`xo-builders/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/BRIEF.md) · code · 2776 bytes

### FACTS.md

Markdown page “XO Builders: the facts”. The single source of truth for the narrator, the
plates and every on-screen label.

[`xo-builders/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/FACTS.md) · code · 11229 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo-builders/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO BUILDERS · A field guide in plates”. Message. Paste a public repository,
no sign-in: its files become a factory's sections, its commits become construction moments
by their authors, its branches become factories side by side, and the same SHA means the
same snapshot.

[`xo-builders/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/STORYBOARD.md) · code · 7586 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo-builders/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo-builders/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo-builders/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo-builders/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo-builders/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
