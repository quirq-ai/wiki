<!-- quirq-wiki-generated repo=project-films dir=xo-docs -->

# project-films / xo-docs

Source: [xo-docs](https://github.com/quirq-ai/project-films/tree/main/xo-docs) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`xo-docs/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`xo-docs/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A field guide to the docs themselves: what they teach and how they
are laid out, not the product they document (the xo-space film covers XO Space). Plays on
qtube with the rest of the series.

[`xo-docs/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/BRIEF.md) · code · 3654 bytes

### FACTS.md

Markdown page “XO Space Docs: the facts”. The single source of truth for the narrator, the
plates and every on-screen label. Checked on 11 Dec 2026 (about 17:50 to 18:30 UTC) against
the live site https://docs.xo.builders, signed out, and the public repo sharmasuraj0123/xo-
docs cloned in .src/xo-docs at commit e2b74c78206b85a446e3aa16586d62e150fd7ea8 (2026-12-11
15:09 UTC, the only commit in the clone).

[`xo-docs/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/FACTS.md) · code · 11300 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`xo-docs/README.md`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “XO Space Docs · A field guide in plates”. Message. The docs at
docs.xo.builders are one site of 184 pages in four tabs, made from three folders of MDX. The
guides folder fills two tabs, Guides and Launchpad (136 pages); it opens with ten ways in
and teaches in numbered steps, 220 of them in 41 pages, more than half with a screenshot.

[`xo-docs/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/STORYBOARD.md) · code · 11474 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`xo-docs/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`xo-docs/meta.json`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`xo-docs/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`xo-docs/package.json`](https://github.com/quirq-ai/project-films/blob/main/xo-docs/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
