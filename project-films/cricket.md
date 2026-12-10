<!-- quirq-wiki-generated repo=project-films dir=cricket -->

# project-films / cricket

Source: [cricket](https://github.com/quirq-ai/project-films/tree/main/cricket) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### .gitignore

`.gitignore` tells git or Docker which paths to omit. It currently lists 14 pattern(s)
including `node_modules/`, `.env`, `.env.*`, `renders/`, `previews/`, `.hyperframes/`,
`assets/fonts/`, `assets/audio/sfx/takes/`, and 6 more. Generated and secret files matching
these patterns are not in the clone the wiki summarizes.

[`cricket/.gitignore`](https://github.com/quirq-ai/project-films/blob/main/cricket/.gitignore) · other · 192 bytes

### AGENTS.md

The agent/workspace instructions (“Agent notes for this film”). This film is built with the
explainer-film skill. Its scene contract is src/ENGINE.md; its facts are FACTS.md.
Everything below is HyperFrames' own project guidance (from hyperframes init), kept because
the engine writes a HyperFrames composition.

[`cricket/AGENTS.md`](https://github.com/quirq-ai/project-films/blob/main/cricket/AGENTS.md) · code · 4325 bytes

### BRIEF.md

Markdown page “Intent”. A short field guide to Boundary Line Cricket for the portfolio. It
opens on a real dismissal (stumps and bails flying in the game's own stump camera), names
the game and its promise over the real menu, then two chapters: I "Play" (bowl, bat, the
ball tracker and the replays, all real screens from the live game, played with real keyboard
input) and II "Physics" (what the code really runs, as engraved plates: the ball.

[`cricket/BRIEF.md`](https://github.com/quirq-ai/project-films/blob/main/cricket/BRIEF.md) · code · 3204 bytes

### FACTS.md

Markdown page “Boundary Line Cricket: the facts”. The single source of truth for the
narrator, the plates and every on-screen label. There is no public repository. Every claim
here was checked on 2026-12-10 against.

[`cricket/FACTS.md`](https://github.com/quirq-ai/project-films/blob/main/cricket/FACTS.md) · code · 13026 bytes

### README.md

The project README (“Explainer film”). A narrated explainer built as one HyperFrames
composition in an engraved-plate style, from the explainer-film skill. Read src/ENGINE.md
before writing a scene.

[`cricket/README.md`](https://github.com/quirq-ai/project-films/blob/main/cricket/README.md) · code · 2435 bytes

### STORYBOARD.md

Markdown page “Boundary Line Cricket · A field guide in plates”. Message. Boundary Line
Cricket is a limited-overs cricket match in the browser: you bowl, you bat, or you watch two
AI sides play.

[`cricket/STORYBOARD.md`](https://github.com/quirq-ai/project-films/blob/main/cricket/STORYBOARD.md) · code · 10524 bytes

### hyperframes.json

JSON document `hyperframes.json` whose top-level keys are `$schema`, `paths`, `media`,
`authoringSkill`. Looks like a route or path table.

[`cricket/hyperframes.json`](https://github.com/quirq-ai/project-films/blob/main/cricket/hyperframes.json) · code · 268 bytes

### meta.json

JSON document `meta.json` whose top-level keys are `id`, `name`. Structured data consumed by
the surrounding app or tooling.

[`cricket/meta.json`](https://github.com/quirq-ai/project-films/blob/main/cricket/meta.json) · code · 57 bytes

### package-lock.json

Package-manager lockfile (package-lock.json, 65.0 KB). It pins the exact dependency tree for
reproducible installs. Treat this as a generated blob: read the companion manifest
(`package.json`, `pyproject.toml`, or `requirements.txt`) for declared dependencies instead
of this file.

[`cricket/package-lock.json`](https://github.com/quirq-ai/project-films/blob/main/cricket/package-lock.json) · lockfile · 66540 bytes

### package.json

npm package manifest for `explainer-film`. Scripts: `postinstall`, `build`, `dev`, `lint`,
`check`, `render`.

[`cricket/package.json`](https://github.com/quirq-ai/project-films/blob/main/cricket/package.json) · code · 781 bytes

_Generated 2026-12-10 21:30 UTC from `main`._
