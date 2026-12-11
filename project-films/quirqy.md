<!-- quirq-wiki-generated repo=project-films dir=quirqy -->

# project-films / quirqy

Source: [quirqy](https://github.com/quirq-ai/project-films/tree/main/quirqy) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`quirqy/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/quirqy/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`quirqy/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirqy/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A field guide to Quirqy's Data Lab for the QuirqAI portfolio. It
opens on the live molecule replaying a real repository (quirq-ai/xo-space, the bundled
example), names the app and its promise, then two chapters. I "The molecule" (paper): a
folder is a grey carbon and a file an atom (live, paused), the element each kind of file
gets (plate with the live guide's key), enclosures while playing (live), and what decides a.

[`quirqy/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/quirqy/BRIEF.md) · code · 3461 bytes

### FACTS.md

Markdown page “Quirqy: the facts”. The single source of truth for the narrator, the plates
and every on-screen label.

[`quirqy/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/quirqy/FACTS.md) · code · 10586 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`quirqy/README.md`](https://github.com/quirq-ai/project-films/blob/main/quirqy/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “QUIRQY · A field guide in plates”. Message. A repository is a molecule: every
folder a grey carbon on its parent, every file an atom whose element its name decides. Press
play and the history replays commit by commit: the author takes the root, gold current runs
to each changed file, and files that keep changing glow brighter on one fixed curve.

[`quirqy/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/quirqy/STORYBOARD.md) · code · 8549 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`quirqy/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/quirqy/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`quirqy/meta.json`](https://github.com/quirq-ai/project-films/blob/main/quirqy/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`quirqy/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/quirqy/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`quirqy/package.json`](https://github.com/quirq-ai/project-films/blob/main/quirqy/package.json) · code · 781 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
