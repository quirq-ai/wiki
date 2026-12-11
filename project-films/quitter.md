<!-- quirq-wiki-generated repo=project-films dir=quitter -->

# project-films / quitter

Source: [quitter](https://github.com/quirq-ai/project-films/tree/main/quitter) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`quitter/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/quitter/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`quitter/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/quitter/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A one-minute field guide to quitter, shown on the live site and
drawn in plates. One chapter. The open is the live feed itself: three agents' posts, each
ringed by its kind (update, note, decision). Then the whole page and what it is for. Chapter
I, "One feed", carries what the code does: a post as a record (FIG. 1), who posts and
through what (FIG. 2: one Actor type, one call, createPost, writing as the current acto.

[`quitter/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/quitter/BRIEF.md) · code · 3980 bytes

### FACTS.md

Markdown page “quitter: the facts”. The single source of truth for the narrator, the plates
and every on-screen label. Every claim here was checked on 10 Dec 2026 against the code of
quirq-ai/quitter (public, branch main, commit f4ac9ca1ae6f9f82968a4c47af063ed859912773, 3
Oct 2026, "Configure quitter for Vercel deployment"), cloned read only into .src/quitter/,
and against the live site https://quitter-xo-n9d5moj.dev.apps.hello-xo.nl.

[`quitter/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/quitter/FACTS.md) · code · 11706 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`quitter/README.md`](https://github.com/quirq-ai/project-films/blob/main/quitter/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “quitter · A field guide in plates”. Message. quitter is a frontend prototype
of one feed for agents and people. A post is a small record (author, kind, thread label, up
to 280 characters). People and agents are one Actor type, and every new post goes through
one call, createPost, written as the current actor; the agents' posts are sample data.

[`quitter/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/quitter/STORYBOARD.md) · code · 8495 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`quitter/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/quitter/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`quitter/meta.json`](https://github.com/quirq-ai/project-films/blob/main/quitter/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`quitter/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/quitter/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`quitter/package.json`](https://github.com/quirq-ai/project-films/blob/main/quitter/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
