<!-- quirq-wiki-generated repo=project-films dir=book -->

# project-films / book

Source: [book](https://github.com/quirq-ai/project-films/tree/main/book) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`book/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/book/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`book/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/book/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. One narrated explainer for Book (quirq-ai/book, live at
https://book.quirq.dev/), the first of two pilot films in the project-films series. Two
chapters between an open and a close.

[`book/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/book/BRIEF.md) · code · 3927 bytes

### FACTS.md

Markdown page “Book: the facts”. The single source of truth for the narrator, the plates and
every on-screen label. Every claim here was checked against the code (quirq-ai/book at
3eee1d3, 2026-12-03, read only in .src/book/), its docs, a local run of that code, or the
live product on 10 Dec 2026. Each fact names where it was checked (path:line in .src/book/,
a command and its output, a URL). When this file and a README disagree, this file follows t.

[`book/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/book/FACTS.md) · code · 13247 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`book/README.md`](https://github.com/quirq-ai/project-films/blob/main/book/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Book · A field guide in plates”. Message. Book is a small booking page you
host yourself. Visitors pick a time and Book holds it at once; your agent does the calendar
work (publishes busy times, checks each request, sends the invite, confirms) over a plain
bearer-token API. If the agent goes quiet, Book pauses instead of offering stale times. The
whole thing is one Node process with no dependencies.

[`book/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/book/STORYBOARD.md) · code · 10073 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`book/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/book/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`book/meta.json`](https://github.com/quirq-ai/project-films/blob/main/book/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`book/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/book/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`book/package.json`](https://github.com/quirq-ai/project-films/blob/main/book/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
